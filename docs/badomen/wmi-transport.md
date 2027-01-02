---
sidebar_position: 2
title: "BIOS WMI Transport"
description: "Low-level HP ACPI BIOS WMI transport (hpqBIntM), SECU wire format, buckets, and return codes."
---
# HP ACPI BIOS WMI Transport Specification

HP OMEN and HP Victus laptops expose firmware controls through the ACPI-WMI mapper (`wmiacpi.sys`) in the Windows WMI namespace `root\wmi`. You do not need any HP driver or service to call these methods; the Windows WMI service (`Winmgmt`) forwards calls directly to the ACPI BIOS AML method.

Reference implementation: [src/wmi_bios.h](https://github.com/codefl0w/BadOmen/blob/main/src/wmi_bios.h), [src/wmi_bios.cpp](https://github.com/codefl0w/BadOmen/blob/main/src/wmi_bios.cpp).

---

## 1. WMI Namespace, Classes, and Elevation

| Property | Value |
| --- | --- |
| WMI Namespace | `ROOT\WMI` |
| Method Host Class | `hpqBIntM` |
| Input Struct Class | `hpqBDataIn` |
| Hardware Event Class | `hpqBEvnt` |
| Required Privilege | Administrator (`TokenElevation`) |

### Connecting to `hpqBIntM`

1. Initialize COM (`CoInitializeEx(nullptr, COINIT_MULTITHREADED)` or `COINIT_APARTMENTTHREADED`) and call `CoInitializeSecurity(..., RPC_C_AUTHN_LEVEL_DEFAULT, RPC_C_IMP_LEVEL_IMPERSONATE, ...)`.
2. Create `CLSID_WbemLocator` (`IID_IWbemLocator`) and call `ConnectServer("ROOT\\WMI", ...)`.
3. Call `CoSetProxyBlanket` on the returned `IWbemServices*` with `RPC_C_AUTHN_WINNT`, `RPC_C_AUTHN_LEVEL_CALL`, and `RPC_C_IMP_LEVEL_IMPERSONATE`.
4. Query `SELECT * FROM hpqBIntM` (never hardcode the `InstanceName` path, because ACPI device paths vary across models, e.g. `ACPI\PNP0C14\0_0`).
5. Read the `__RELPATH` string property of the first returned object. Pass that `__RELPATH` as the object path to `IWbemServices::ExecMethod`.

If the process is not elevated, `ExecQuery` / `Next` fails with `WBEM_E_ACCESS_DENIED` (`0x80041003`) or `E_ACCESSDENIED` (`0x80070005`).

### Performance Tip: Cache Method Metadata

Calling `GetObject("hpqBIntM")`, `GetObject("hpqBDataIn")`, and `GetMethod("hpqBIOSInt...")` on every BIOS request adds multiple COM RPC round-trips per call. Cache the `hpqBIntM` class object, `hpqBDataIn` class object, and all five `in_params` definitions once inside `Connect()`, then call `SpawnInstance(0, ...)` per execution. This makes 15-30 FPS RGB animation writes and periodic sensor polling nearly free.

---

## 2. Input Packet Schema (`hpqBDataIn`)

Every `hpqBIntM` method takes a single input parameter named `InData`, which is a spawned instance of `hpqBDataIn` with the following properties:

| Property | WMI / COM Type | Value |
| --- | --- | --- |
| `Sign` | `uint8[4]` (`VT_ARRAY \| VT_UI1`) | Constant ASCII `"SECU"`: `{0x53, 0x45, 0x43, 0x55}` |
| `Command` | `uint32` (`VT_I4`) | Command family (e.g., `0x00020008`) |
| `CommandType` | `uint32` (`VT_I4`) | Subcommand ID (e.g., `0x28` for SystemDesignData) |
| `Size` | `uint32` (`VT_I4`) | Padded byte length of `hpqBData`: must be one of `0, 4, 128, 1024, 4096` |
| `hpqBData` | `uint8[Size]` (`VT_ARRAY \| VT_UI1`) | Zero-padded input payload buffer |

### Input Payload Size Rounding

HP's BIOS rejects arbitrary payload lengths with return code `5` (`Invalid data size`). Always pad `hpqBData` with trailing `0x00` bytes up to the smallest valid bucket:

```text
len == 0           -> Size = 0
1 <= len <= 4      -> Size = 4
5 <= len <= 128    -> Size = 128
129 <= len <= 1024 -> Size = 1024
len > 1024         -> Size = 4096
```

Note: Even when `Size == 0`, pass a 0-element `VT_ARRAY | VT_UI1` `SAFEARRAY` for `hpqBData`. Some BIOS commands (such as `0x20008 / 0x28`) expect `Size = 4` with four zero bytes `{0, 0, 0, 0}`, while others (such as `0x01 / 0x52` or `0x20008 / 0x2B`) accept `Size = 0`. See [bios-commands.md](./bios-commands.md) for each command's exact tested input size.

---

## 3. Output Method Buckets (`hpqBIOSInt*`)

The WMI method name you invoke on `hpqBIntM` determines the **output** buffer size returned by the BIOS:

| WMI Method Name | Output Buffer Size (`Data`) | HSA Driver `MethodID` (internal) |
| --- | --- | --- |
| `hpqBIOSInt0` | 0 bytes (status code only) | `1` |
| `hpqBIOSInt4` | 4 bytes | `2` |
| `hpqBIOSInt128` | 128 bytes | `3` |
| `hpqBIOSInt1024` | 1024 bytes | `4` |
| `hpqBIOSInt4096` | 4096 bytes | `5` |

The HSA `MethodID` values (`1..5`) were observed in `HP.Omen.Core.Common.OmenHsaClient` (`ExecuteBiosWmiCommandThruDriver`). Direct WMI callers simply call the method by name via `IWbemServices::ExecMethod`.

### Output Object Schema (`OutData`)

`ExecMethod` returns an `out_params` object containing a single embedded WMI object property named `OutData` (`VT_UNKNOWN`, `QueryInterface` to `IWbemClassObject`):

| Property | Type | Meaning |
| --- | --- | --- |
| `rwReturnCode` | `uint32` | BIOS status code (`0` = success) |
| `Data` | `uint8[N]` (`VT_ARRAY \| VT_UI1`) | Raw output bytes (omitted or empty for `hpqBIOSInt0`) |

Note: Depending on WMI marshaling, `Data` can occasionally arrive as `VT_ARRAY | VT_I4` or `VT_ARRAY | VT_UI1`. Masking each element with `& 0xFF` handles both safely.

---

## 4. Return Codes & Common Errors

### BIOS `rwReturnCode` Values

| Code | Meaning | Typical Cause |
| --- | --- | --- |
| `0` | Success (`OK`) | Command accepted and executed |
| `1` | Unspecified BIOS error | Hardware rejected value or invalid state |
| `2` | Wrong WMI signature | `Sign` was not `{0x53, 0x45, 0x43, 0x55}` (`"SECU"`) |
| `3` | Unsupported command | `Command` family not supported by this firmware |
| `4` | Unsupported command type | `CommandType` not implemented on this laptop model/BIOS |
| `5` | Invalid data size | `Size` or output method (`hpqBIOSInt*`) does not match firmware expectations |

### Common WMI `HRESULT` Errors

| HRESULT | Meaning |
| --- | --- |
| `0x80041003` (`WBEM_E_ACCESS_DENIED`) | Process is not running as Administrator |
| `0x80041002` (`WBEM_E_NOT_FOUND`) | `hpqBIntM` not present (non-HP system or ACPI-WMI driver missing) |
| `0x8004100E` (`WBEM_E_INVALID_NAMESPACE`) | Target WMI namespace does not exist |

---

## 5. Minimal Call Flow (Language-Agnostic Pseudocode)

```text
function execute_bios_wmi(command, command_type, in_bytes, out_size):
    method_name = select_method(out_size)  // "hpqBIOSInt0", "4", "128", "1024", or "4096"
    padded_size = round_bucket(len(in_bytes))  // 0, 4, 128, 1024, or 4096
    padded_in   = zero_pad(in_bytes, padded_size)

    data_in = spawn_instance("hpqBDataIn")
    data_in.Sign        = [0x53, 0x45, 0x43, 0x55]  // "SECU"
    data_in.Command     = command
    data_in.CommandType = command_type
    data_in.Size        = padded_size
    data_in.hpqBData    = padded_in

    in_params = spawn_method_in_params("hpqBIntM", method_name)
    in_params.InData = data_in

    out_params = services.ExecMethod(hpqBIntM_relpath, method_name, in_params)
    out_data   = out_params.OutData
    return (out_data.rwReturnCode, out_data.Data)
```

---

## 6. Secondary Namespace: `root\hp\instrumentedBIOS`

Some HP business and gaming models additionally expose BIOS setup items in a separate namespace:

- **Namespace**: `ROOT\HP\InstrumentedBIOS`
- **Class**: `HP_BIOSSetting`
- **Query**: `SELECT Name, Value, IsReadOnly FROM HP_BIOSSetting`

Consumer OMEN/Victus models often leave this namespace absent or read-only, while all real-time gaming controls (fans, thermal policies, RGB, MUX, power limits, sensors) live in `root\wmi` -> `hpqBIntM`. Treat `root\hp\instrumentedBIOS` as an optional diagnostic supplement only.
