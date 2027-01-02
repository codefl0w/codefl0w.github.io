---
sidebar_position: 4
title: "Keyboard & HID Lighting"
description: "WMI 4-Zone/1-Zone keyboard RGB buffers, brightness, idle timeout, and USB HID LampArray."
---
# HP OMEN & Victus Keyboard & Lighting Protocols

HP OMEN and HP Victus laptops use two main lighting architectures:

1. **ACPI BIOS WMI LED Control (`0x20009`)**: Used by 4-Zone RGB OMEN laptops, 1-Zone RGB Victus laptops, and legacy 2018-2020 4-Zone OMEN laptops. Requires Administrator privileges.
2. **USB-IF HID LampArray (`UsagePage 0x0059`, `Usage 0x0001`)**: Used by newer per-key RGB keyboards, MCU lighting controllers, and compatible HyperX/OMEN accessories. Works **without** Administrator privileges.

Reference implementation: [src/omen_hw.cpp](https://github.com/codefl0w/BadOmen/blob/main/src/omen_hw.cpp), [src/hid_lighting.h](https://github.com/codefl0w/BadOmen/blob/main/src/hid_lighting.h), [src/hid_lighting.cpp](https://github.com/codefl0w/BadOmen/blob/main/src/hid_lighting.cpp), [src/rgb_anim.cpp](https://github.com/codefl0w/BadOmen/blob/main/src/rgb_anim.cpp).

---

## 1. Detecting Keyboard Lighting Hardware

### Step 1: Modern Probe (`0x20008 / 0x2B`)

- **Command**: `0x00020008`, `CommandType = 0x2B` (43)
- **Input**: `Size = 0`, empty buffer
- **Output**: `hpqBIOSInt4`, `data[0]` maps directly to HP's `NbKeyboardLightingType` enum:

| Value | Enum Name | WMI Zones | Control Transport |
| --- | --- | --- | --- |
| `0` | `Normal` | `0` | Non-RGB / white-only or none |
| `1` | `FourZoneWithNumpad` | `4` | BIOS WMI `0x20009` |
| `2` | `FourZoneWithoutNumpad` | `4` | BIOS WMI `0x20009` |
| `3` | `RgbPerKey` | `0` | USB HID (LampArray / MCU) |
| `4` | `OneZoneWithNumpad` | `1` | BIOS WMI `0x20009` (zone 0 at bytes `25..27`) |
| `5` | `OneZoneWithoutNumpad` | `1` | BIOS WMI `0x20009` (zone 0 at bytes `25..27`) |
| `6` | `FourZoneMCUWithNumpad` | `0` | USB HID / MCU (`McuKeyboardLightingSDK`) |
| `7` | `FourZoneMCUWithoutNumpad` | `0` | USB HID / MCU (`McuKeyboardLightingSDK`) |

### Step 2: Legacy Fallback (`0x20009 / 0x01`)

If `0x20008 / 0x2B` returns an error (common on 2018-2020 OMEN models):

- Call `Command = 0x00020009`, `CommandType = 0x01`, `Size = 0`, `hpqBIOSInt128`.
- If `(data[0] & 0x01) != 0`, treat the keyboard as **Legacy 4-Zone WMI RGB**.
- As a final fallback, if `GetBacklight` (`0x20009 / 0x04`) and `GetFourZoneColors` (`0x20009 / 0x02`) both succeed, expose 4-Zone WMI RGB.

---

## 2. BIOS WMI RGB Zone Colors (`0x20009 / 0x02` and `0x03`)

### Critical Read-Modify-Write Rule

The color payload is a **128-byte firmware state buffer**. Bytes `0..24` and `37..127` contain firmware metadata (brightness/header/reserved bytes) that vary by BIOS version. **Never write a zeroed 128-byte buffer.** Always read the current 128-byte buffer via `0x02`, modify only bytes `25..36`, and write the full 128 bytes back via `0x03`.

### Read Colors (`0x20009 / 0x02`)

- **Input**: `Size = 4`, `{0, 0, 0, 0}`
- **Output**: `hpqBIOSInt128` (128 bytes)

### Write Colors (`0x20009 / 0x03`)

- **Input**: `Size = 128` (modified copy of the buffer returned by `0x02`)
- **Output**: `hpqBIOSInt4`

### Byte Offset Map

| Zone Index | Byte Offsets (`R, G, B`) | Physical 4-Zone Area | Physical 1-Zone Area (Victus) |
| --- | --- | --- | --- |
| `0` | `25, 26, 27` | **Right / Numpad** | **All Keys** |
| `1` | `28, 29, 30` | **Center** | Unused |
| `2` | `31, 32, 33` | **Left** | Unused |
| `3` | `34, 35, 36` | **WASD** | Unused |

### Spatial Layout Note for Animations

Notice that zone indices `0..3` are **not** ordered left-to-right! For smooth spatial waves (`Rainbow Wave`, `Scanner`, `Cyber Wave`) flowing across the physical keyboard from left to right, evaluate your effect along the physical zone order:

```text
Left (Zone 2)  ->  WASD (Zone 3)  ->  Center (Zone 1)  ->  Right/Numpad (Zone 0)
```

### Optimizing High-FPS Animations

Instead of doing a WMI read (`0x02`) + WMI write (`0x03`) on every animation frame, read the 128-byte raw buffer **once** when the animation starts (and re-read if backlight state changes), overwrite bytes `25..36` in memory, skip identical frames, and call `0x03` only when at least one RGB byte changed. This sustains 15-30 FPS cleanly with minimal CPU usage.

---

## 3. BIOS WMI Backlight, Brightness & Idle Timeout

### Get Backlight & Brightness (`0x20009 / 0x04`)

- **Input**: `Size = 4`, `{0, 0, 0, 0}`
- **Output**: `hpqBIOSInt128` (read `data[0]`)

### Set Backlight & Brightness (`0x20009 / 0x05`)

- **Input**: `Size = 4`, `{encoded_byte, 0, 0, 0}`
- **Output**: `hpqBIOSInt4`

### Encoding of `byte[0]`

| Bit(s) | Mask | Meaning |
| --- | --- | --- |
| Bit `7` | `0x80` | Power state: `1` = Backlight ON, `0` = Backlight OFF |
| Bits `0..6` | `0x7F` | Brightness percentage `0..100` (clamp to `100`) |

Examples:
- `0xE4` (`0x80 | 100`): Backlight ON at 100% brightness
- `0xB2` (`0x80 | 50`): Backlight ON at 50% brightness
- `0x64` (`0x00 | 100`): Backlight OFF (preserving 100% brightness for next ON toggle)

Note: If you write RGB colors while `enabled == false`, the keyboard remains dark until you also call `0x20009 / 0x05` with bit 7 set (`0x80 | brightness`).

### BIOS Backlight Idle Auto-Off (`0x20008 / 0x31`)

Controls whether the BIOS automatically turns off keyboard backlighting after a period of keyboard inactivity (typically 30 seconds):

- **Command**: `0x00020008`, `CommandType = 0x31` (49)
- **Input**: `Size = 4`, `{enable_idle_timeout ? 1 : 0, 0, 0, 0}`
- **Output**: `hpqBIOSInt4`

---

## 4. USB-IF HID LampArray Protocol (No Admin Required)

Modern Windows 11 Dynamic Lighting and HP/OMEN per-key RGB keyboards expose standard **USB-IF HID Lighting & Illumination** collections (`UsagePage = 0x0059`, `Usage = 0x0001`).

### Enumeration

1. Obtain the HID interface GUID via `HidD_GetHidGuid(&guid)`.
2. Enumerate present HID device paths with `SetupDiGetClassDevsW(..., DIGCF_PRESENT | DIGCF_DEVICEINTERFACE)` and `SetupDiEnumDeviceInterfaces` / `SetupDiGetDeviceInterfaceDetailW`.
3. Open each device with `CreateFileW(path, GENERIC_READ | GENERIC_WRITE, FILE_SHARE_READ | FILE_SHARE_WRITE, ..., OPEN_EXISTING, ...)` (fall back to desired access `0` for read-only metadata discovery).
4. Call `HidD_GetAttributes` and `HidD_GetPreparsedData` + `HidP_GetCaps`.
5. Match devices where:
   - `caps.UsagePage == 0x0059 && caps.Usage == 0x0001` (standard LampArray), or
   - `caps.UsagePage >= 0xFF00` with a known RGB vendor ID: `0x03F0` (HP), `0x0461` (Primax / HP OMEN MCU), `0x04F2` (Chicony), `0x048D` (ITE Tech), `0x0951` (HyperX/Kingston), `0x1038` (SteelSeries).
6. **Virtual VHF filter**: Windows 11 Dynamic Lighting sometimes exposes a Virtual HID Framework mirror whose device path contains `"vhf"` (case-insensitive). Prefer physical devices (`!is_virtual_vhf`) over virtual VHF devices.

### Discovering LampArray Feature Report IDs

Scan `HidP_GetValueCaps(HidP_Feature, ...)` and `HidP_GetButtonCaps(HidP_Feature, ...)` on `UsagePage == 0x0059`, matching `LinkUsage`:

| LinkUsage | Report Purpose |
| --- | --- |
| `0x0002` | `LampArrayAttributesReport` (Feature GET) |
| `0x0060` | `LampRangeUpdateReport` (Feature SET) |
| `0x0070` | `LampArrayControlReport` (Feature SET) |

### Reading `LampCount`

Allocate a buffer of length `caps.FeatureReportByteLength`, set `buf[0] = attr_report_id`, and call `HidD_GetFeature`:

```c
uint16_t lamp_count = buf[1] | ((uint16_t)buf[2] << 8);
```

### Taking Host Control (`LampArrayControlReport`)

Before writing colors, disable firmware autonomous animations if `report_id_control != 0`:

```text
buf[0] = report_id_control
buf[1] = 0x00   // 0 = Host controlled, 1 = Autonomous firmware mode
HidD_SetFeature(handle, buf, caps.FeatureReportByteLength)
```

### Setting Solid Color Across All Lamps (`LampRangeUpdateReport`)

Allocate a zeroed buffer of `caps.FeatureReportByteLength` bytes (minimum 10 bytes):

| Byte Offset | Field | Value |
| --- | --- | --- |
| `0` | `ReportID` | `report_id_range` (from `LinkUsage 0x0060`) |
| `1` | `LampUpdateFlags` | `0x01` (bit 0 = `UpdateComplete`, commits immediately) |
| `2..3` | `LampIdStart` | `0x0000` (`uint16` LE) |
| `4..5` | `LampIdEnd` | `lamp_count - 1` (`uint16` LE) |
| `6` | `RedUpdateChannel` | `0..255` |
| `7` | `GreenUpdateChannel` | `0..255` |
| `8` | `BlueUpdateChannel` | `0..255` |
| `9` | `IntensityUpdateChannel` | `0..255` (`255` = full brightness) |

Send the buffer using `HidD_SetFeature(handle, buf, caps.FeatureReportByteLength)`.
