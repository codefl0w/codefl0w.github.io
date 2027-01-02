---
sidebar_position: 3
title: "BIOS Commands (35+)"
description: "Complete byte-by-byte catalog of HP OMEN & Victus BIOS WMI commands, offsets, and bitfields."
---
# HP OMEN & Victus BIOS WMI Command Reference

Every command below is invoked through `root\wmi` -> `hpqBIntM` using the `"SECU"` packet format described in [wmi-transport.md](./wmi-transport.md).

Reference implementation: [src/omen_hw.h](https://github.com/codefl0w/BadOmen/blob/main/src/omen_hw.h), [src/omen_hw.cpp](https://github.com/codefl0w/BadOmen/blob/main/src/omen_hw.cpp).

---

## 1. Command Families

| `Command` | Constant Name | Purpose |
| --- | --- | --- |
| `0x00000001` | `kBiosConfigRead` | Read legacy/general BIOS configuration (GPU MUX, AC adapter wattage, legacy CleanCreek, born-on date) |
| `0x00000002` | `kBiosConfigWrite` | Write legacy/general BIOS configuration (GPU MUX, legacy CleanCreek) |
| `0x00020008` | `kGamingControl` | Primary OMEN/Victus gaming control family (system design data, thermal profiles, fans, power limits, GPU power, sensors, keyboard type, idle backlight) |
| `0x00020009` | `kLedControl` | Keyboard & chassis RGB LED control (colors, brightness, legacy support probe, hardware animations) |
| `0x0002000B` | `kUsbTypeCControl` | USB Type-C power delivery / adapter scenario status |

---

## 2. Master Command Table

| Feature | Command | Type | In Size | Out Method | Status |
| --- | --- | --- | --- | --- | --- |
| AC Adapter Wattage | `0x00000001` | `0x0F` (15) | `0` | `hpqBIOSInt4` | Verified on hardware |
| Born-On Date | `0x00000001` | `0x10` (16) | `0` | `hpqBIOSInt128` | Observed in IL only |
| Legacy CleanCreek Read | `0x00000001` | `0x2C` (44) | `0` | `hpqBIOSInt4` | Verified in IL / implemented |
| Legacy CleanCreek Trigger | `0x00000002` | `0x2C` (44) | `4` | `hpqBIOSInt4` | Verified in IL / implemented |
| Get GPU MUX Mode | `0x00000001` | `0x52` (82) | `0` | `hpqBIOSInt4` | Verified on hardware |
| Set GPU MUX Mode | `0x00000002` | `0x52` (82) | `4` | `hpqBIOSInt4` | Verified on hardware |
| Chassis / Lightbar Support | `0x00020008` | `0x01` (1) | `0` | `hpqBIOSInt4` | Observed in IL only |
| Fan Count & OCP/OTP Flags | `0x00020008` | `0x10` (16) | `4` | `hpqBIOSInt4` | Verified on hardware |
| Get Memory XMP Info | `0x00020008` | `0x18` (24) | `4` | `hpqBIOSInt128` | Verified in IL / implemented |
| Set Thermal Profile | `0x00020008` | `0x1A` (26) | `4` | `hpqBIOSInt4` | Verified on hardware |
| Get GPU Power (cTGP/PPAB) | `0x00020008` | `0x21` (33) | `4` | `hpqBIOSInt4` | Verified on hardware |
| Set GPU Power (cTGP/PPAB) | `0x00020008` | `0x22` (34) | `4` | `hpqBIOSInt4` | Verified on hardware |
| Get BIOS Temp Sensor | `0x00020008` | `0x23` (35) | `4` | `hpqBIOSInt4` | Verified on hardware |
| Get Max Fan | `0x00020008` | `0x26` (38) | `4` | `hpqBIOSInt4` | Verified on hardware |
| Set Max Fan | `0x00020008` | `0x27` (39) | `4` | `hpqBIOSInt4` | Verified on hardware |
| Get System Design Data | `0x00020008` | `0x28` (40) | `4` | `hpqBIOSInt128` | Verified on hardware |
| Set Power Limits (1-Byte) | `0x00020008` | `0x29` (41) | `4` | `hpqBIOSInt4` | Verified in IL / implemented |
| Get Power Data (PL4/TDP) | `0x00020008` | `0x2A` (42) | `0` | `hpqBIOSInt128` | Verified on hardware |
| Get Keyboard Lighting Type | `0x00020008` | `0x2B` (43) | `0` | `hpqBIOSInt4` | Verified on hardware |
| Get Fan Roles & CleanCreek Mask | `0x00020008` | `0x2C` (44) | `4` | `hpqBIOSInt128` | Verified on hardware |
| Get Live Fan Speeds | `0x00020008` | `0x2D` (45) | `4` | `hpqBIOSInt128` | Verified on hardware |
| Set Manual Fan / Modern CleanCreek | `0x00020008` | `0x2E` (46) | `128` | `hpqBIOSInt4` | Verified on hardware |
| Get BIOS Fan Step Table | `0x00020008` | `0x2F` (47) | `4` | `hpqBIOSInt128` | Verified on hardware |
| Get BIOS Undervolt State | `0x00020008` | `0x30` (48) | `4` | `hpqBIOSInt4` | Observed in IL only |
| Set Backlight Idle Control | `0x00020008` | `0x31` (49) | `4` | `hpqBIOSInt4` | Verified on hardware |
| Desktop Set Fan Level | `0x00020008` | `0x32` (50) | `128` | `hpqBIOSInt4` | Verified in IL / implemented |
| Get / Set EasterEgg Mode | `0x00020008` | `0x33` / `0x34` | `0` / `4` | `hpqBIOSInt4` | Observed in IL only |
| Get Thermal Throttling | `0x00020008` | `0x35` (53) | `4` | `hpqBIOSInt128` | Verified on hardware |
| Get LoadLine | `0x00020008` | `0x36` (54) | `4` | `hpqBIOSInt128` | Verified in IL / implemented |
| Set Power Limits (2-Byte) / IccMax / LoadLine | `0x00020008` | `0x37` (55) | `128` | `hpqBIOSInt4` | Verified in IL / implemented |
| Legacy RGB Support Probe | `0x00020009` | `0x01` (1) | `0` | `hpqBIOSInt128` | Verified in IL / implemented |
| Get 4-Zone / 1-Zone RGB Colors | `0x00020009` | `0x02` (2) | `4` | `hpqBIOSInt128` | Verified on hardware |
| Set 4-Zone / 1-Zone RGB Colors | `0x00020009` | `0x03` (3) | `128` | `hpqBIOSInt4` | Verified on hardware |
| Get Keyboard Backlight / Brightness | `0x00020009` | `0x04` (4) | `4` | `hpqBIOSInt128` | Verified on hardware |
| Set Keyboard Backlight / Brightness | `0x00020009` | `0x05` (5) | `4` | `hpqBIOSInt4` | Verified on hardware |
| Get / Set Hardware LED Animation | `0x00020009` | `0x06` / `0x07` | `128` | `hpqBIOSInt128` / `4` | Observed in IL only (chassis/desktop) |
| USB Type-C Charging Scenario | `0x0002000B` | `0x01` (1) | `4` | `hpqBIOSInt128` | Verified on hardware |

---

## 3. Capability Discovery: System Design Data (`0x20008 / 0x28`)

Call this first on startup to adapt automatically to any OMEN or Victus model without hardcoding product names.

- **Input**: `Size = 4`, `hpqBData = {0, 0, 0, 0}`
- **Output**: `hpqBIOSInt128` (`128` bytes; require at least 8 bytes)

### Byte Layout

| Offset | Field | Decoding |
| --- | --- | --- |
| `0..1` | Shipping AC Adapter Wattage | `uint16` little-endian (`buf[0] \| (buf[1] << 8)`), in Watts (e.g., `230`, `280`, `330`) |
| `2` | Platform flags (raw) | Base thermal / TDP spec byte |
| `3` | Thermal Policy Version | `0` = **V0 (Legacy)**, `>= 1` = **V1 (Modern)** (see forced-V0 quirk below) |
| `4` | Feature Capability Bitmask | See bit table below |
| `5` | Default PL4 (1-byte) | Intel 1-byte default PL4 limit in Watts (0 on AMD) |
| `6` | BIOS OC Capability | Bit `0` (`0x01`) = `IsBiosDefinedOcSupport` (AMD PBO / BIOS-defined OC) |
| `7` | Supported GPU MUX Bitmask | See GPU support mask table below |
| `8` | Default Concurrent TDP | Baseline TPP watts (`DefaultConcurrentTdp`, e.g., `45` W on 8E35) |
| `9` | CPU Load-Line Calibration | Low nibble (`& 0x0F`) = supported levels; high nibble (`>> 4`) = default level |
| `10` | BIOS Thermal Sensor Bitmask | Bit 0=IR, Bit 1=Board, Bit 2=PCH, Bit 3=VR, Bit 4=NB Ambient (if Bit 0=0 and Bit 1=1, sensor 1 replaces IR on 2026+ laptops) |
| `11` | Hardware Hotkey Bitmask | Bit `0` (`0x01`) = `Fn+P`, Bit `1` (`0x02`) = `Fn+F1` |

### Byte 4 Bitmask (Feature Capabilities)

| Bit | Mask | Meaning |
| --- | --- | --- |
| `0` | `0x01` | Software fan control supported (`0x20008 / 0x2E` and `0x2F`) |
| `1` | `0x02` | Extreme / Unleashed thermal profile supported (`0x04` / `L8`) |
| `2` | `0x04` | Extreme / Unleashed mode unlocked |
| `3` | `0x08` | Desktop BIOS owns fan control (`IsDTBiosControl`) |
| `4` | `0x10` | Extended 2-byte power limit protocol (`0x20008 / 0x37`) supported instead of 1-byte (`0x29`) |

### Forced-V0 Board ID Quirk

HP's official `HP.Omen.Core.Model.Device.dll` explicitly overrides `ThermalPolicyVersion` to **V0** regardless of `buf[3]` for six 2020 OMEN/Victus motherboard IDs (`Win32_BaseBoard.Product`, case-insensitive):

```text
8607, 8746, 8747, 8748, 8749, 874A
```

### Byte 7 Bitmask (Supported GPU MUX Modes)

Matched against HP's `GPUModeOnAI` enum:

| Bit | Mask | Mode |
| --- | --- | --- |
| `0` | `0x01` | `UMA` / Eco (integrated GPU only, dGPU powered off) |
| `1` | `0x02` | `Nvidia_Hybrid` (iGPU drives panel, dGPU renders offscreen) |
| `2` | `0x04` | `Nvidia_Discrete` (dGPU drives internal panel directly via MUX) |
| `3` | `0x08` | `Nvidia_Optimus` / Advanced Optimus (DDS) |
| `4` | `0x10` | `AMD_Hybrid` (observed in `GPUModeOnAI` enum) |
| `5` | `0x20` | `AMD_SmartAccess` (observed in `GPUModeOnAI` enum) |

If `0x20008 / 0x28` fails or returns `buf[7] == 0`, probe legacy GPU MUX support by calling `0x00000001 / 0x52` (Get GPU Mode); if that succeeds, assume `Hybrid | Discrete` (`0x06`).

---

## 4. Thermal & Performance Profiles (`0x20008 / 0x1A`)

Sets the EC/BIOS thermal power envelope and whether the BIOS or software owns fan speeds.

- **Input**: `Size = 4`, `hpqBData = {0xFF, policy_byte, fan_control_by_bios, 0x00}`
  - `byte[0]`: Always `0xFF` (HP internal mask / default selector)
  - `byte[1]`: `policy_byte` (depends on `ThermalPolicyVersion`, see table below)
  - `byte[2]`: `1` = BIOS automatic fan curve, `0` = software fan control
  - `byte[3]`: Always `0x00`
- **Output**: `hpqBIOSInt4`

### Policy Byte Table

| Profile | V0 (Legacy 2018-2020) | V1 (Modern 2021-2026+) | HP Internal Label |
| --- | --- | --- | --- |
| Balanced / Default | `0x00` | `0x30` | `L2` |
| Eco | `0x00` | `0x30` | `L2` (+ Windows Best Power Efficiency) |
| Performance | `0x01` | `0x31` | `L7` |
| Cool | `0x02` | `0x50` | `L4` |
| Quiet | `0x03` | `0x50` | `L4` |
| Unleashed / Extreme | `0x04` | `0x04` | `L8` (requires `SystemDesignData[4] & 0x02`) |

### Important Implementation Notes

- **No `GetThermalPolicy` command exists**: HP BIOS WMI is write-only for thermal profiles. Even OMEN Gaming Hub persists the last chosen profile in its own local config/registry and re-applies it on startup or after sleep resume (`PBT_APMRESUMEAUTOMATIC`).
- **Eco vs Balanced**: On V1 laptops, BIOS uses `0x30` for both Balanced and Eco. Eco lowers power draw further by pairing `0x30` with Windows Power Mode Overlay **Best Power Efficiency** (`powrprof.dll`; see [system-apis.md](./system-apis.md)).
- **Resetting custom CPU power limits**: Sending `0x20008 / 0x1A` causes the EC/BIOS to reload the stock PL1/PL2/PL4/IccMax power tables for that thermal profile.

---

## 5. Fans, Fan Tables, Max Fan & CleanCreek

### 5.1 Fan Count, Protection Flags & EC Watchdog Heartbeat (`0x20008 / 0x10`)

- **Input**: `Size = 4`, `{0, 0, 0, 0}`
- **Output**: `hpqBIOSInt4`
- **Layout**:
  - `data[0]`: Number of fans (`1`, `2`, or `3`)
  - `data[1]`: Protection flags: bit 0 (`0x01`) = OCP (Over-Current Protection active), bit 1 (`0x02`) = OTP (Over-Temperature Protection active)
- **30-Second EC Watchdog Heartbeat**: HP's `PowerControlBase.RunHeartbeatLoop` invokes `0x20008 / 0x10` every **30 seconds** (and immediately after sleep resume) to keep the Embedded Controller watchdog alive so active thermal/power/fan overrides do not revert to BIOS defaults while running in the background.

### 5.2 Fan Roles & Modern CleanCreek Bitmask (`0x20008 / 0x2C`)

- **Input**: `Size = 4`, `{0, 0, 0, 0}`
- **Output**: `hpqBIOSInt128`
- **Layout**:
  - `data[0..3]`: Packed 4-bit nibbles identifying up to 7 fans (low nibble first, then high nibble; `data[3]` high nibble unused):
    - `0` = Unsupported / empty
    - `1` = CPU
    - `2` = GPU
    - `3` = Exhaust
    - `4` = Pump
    - `5` = Intake
    - `6` = VRM
  - `data[8..9]`: 14-bit bitmask of fans capable of **Modern CleanCreek** reverse spin:
    ```c
    uint16_t cc_mask = data[8] | ((data[9] & 0x3F) << 8);
    // Bit i (1 << i) == 1 means Fan i supports reverse-fan dust cleaning.
    ```

### 5.3 BIOS Fan Step Table (`0x20008 / 0x2F`)

Returns the exact factory-calibrated RPM step table and acoustic dB ratings for every fan on the laptop. Use this table instead of guessing maximum RPMs.

- **Input**: `Size = 4`, `{0, 0, 0, 0}`
- **Output**: `hpqBIOSInt128`
- **Layout**:
  - `data[0]`: `num_fans` (`1..6`)
  - `data[1]`: Reserved / header byte (skip)
  - Starting at `offset = 2`, repeating tuples of length `num_fans + 1` bytes until an all-zero tuple is reached:
    - `tuple[0 .. num_fans - 1]`: Fan speeds in **100-RPM units** (e.g., `22` = `2200 RPM`, `55` = `5500 RPM`)
    - `tuple[num_fans]`: Estimated acoustic noise in dB

To convert a target CPU fan speed (`cpu_level` in 100-RPM units, or `0` for silent idle) into multi-fan BIOS levels, match HP's `SwFanControlTable.GetSameLevelFans`: find the highest table row with `row[0] <= cpu_level`, set `fan0 = cpu_level`, `fan1 = (row[1] == 0) ? 0 : cpu_level + (row[1] - row[0])`, and use `row[i]` directly for `fan2+` on 3-fan notebooks. For a `0..100%` manual slider, linearly interpolate `cpu_level` across `MinFan0Level..MaxFan0Level` before applying `GetSameLevelFans`.

### 5.4 Live Fan Speeds (`0x20008 / 0x2D`)

- **Input**: `Size = 4`, `{0, 0, 0, 0}`
- **Output**: `hpqBIOSInt128`
- **Layout**: `data[i] * 100` = current RPM of Fan `i`, terminated by the first `0x00` byte (note: if a fan is truly stopped at `0 RPM` in passive/idle mode, check against `fan_count` from `0x10` or `fan_table.num_fans` if you need to distinguish zero RPM from end-of-array).

### 5.5 Get / Set Max Fan (`0x20008 / 0x26` and `0x27`)

- **Get (`0x26`)**: Input `Size = 4` `{0,0,0,0}`, Output `hpqBIOSInt4`, `data[0] != 0` means Max Fan is ON.
- **Set (`0x27`)**: Input `Size = 4` `{on ? 1 : 0, 0, 0, 0}`, Output `hpqBIOSInt4`.
- **Quirk**: Always call `SetMaxFan(false)` before writing manual speeds via `0x20008 / 0x2E`; otherwise the EC keeps fans pinned at 100%.

### 5.6 Manual Fan Speed Control (`0x20008 / 0x2E`)

- **Input**: `Size = 128`, `hpqBData[0..fan_count-1]` = target speeds in **100-RPM units** (e.g., `{32, 30, 0, ...}` = 3200 RPM / 3000 RPM), remaining bytes `0x00`.
- **Output**: `hpqBIOSInt4`
- **Required handshake before `0x20008 / 0x2E`**: Always disable Max Fan (`0x20008 / 0x27 = 0`) and send `0x20008 / 0x1A` with `fan_control_by_bios = 0` (`byte[2] = 0`) before writing manual/curve fan speeds to `0x2E`. Leaving `fan_control_by_bios = 1` causes the BIOS EC fan loop to fight or override software fan writes.
- **EC Watchdog (~120 seconds)**: HP's Embedded Controller automatically reverts manual fan speeds back to BIOS Auto if it does not receive a `0x20008 / 0x2E` refresh within roughly 120 seconds. Re-send the active manual levels every **25-30 seconds** while manual or custom-curve control is active.
- **Returning to BIOS Auto**:
  1. Call `SetMaxFan(false)` (`0x20008 / 0x27`, `{0,0,0,0}`).
  2. Call `SetFanLevels({0, 0})` (`0x20008 / 0x2E`, all zeros).
  3. Call `SetThermalProfile(active_profile, ver, fan_control_by_bios=1)` (`0x20008 / 0x1A`).

### 5.7 Modern CleanCreek Reverse-Fan Dust Cleaning (`0x20008 / 0x2E` Bit 7)

Verified from `HP.Omen.Background.PerformanceControl.AdaptivePowerControlV1.ProcessCleanCreek` and `RestoreFanSpeedForCleanCreek`:

- **Pre-conditions (safety guard enforced in software)**:
  - AC adapter connected (`on_ac_power == true`).
  - `CPU < 75 C`, `GPU < 65 C`, `Chassis IR < 55 C`.
  - `cc_mask != 0` from `0x20008 / 0x2C`.
- **Start reverse spin** (duration: **15 seconds**, polling safety every 1 second):
  1. Call `SetMaxFan(false)`.
  2. Build `128`-byte buffer for `0x20008 / 0x2E` where for each fan `i` in `0..fan_count-1`:
     - If `(cc_mask & (1 << i)) != 0`: `buf[i] = 0x80 | speed_100rpm` (bit 7 = reverse direction; safe speed `15..45`, default `30` = 3000 RPM).
     - Else: `buf[i] = 0xFF` (leave non-reversing fan untouched).
- **Stop reverse spin & restore normal cooling**:
  1. Build `128`-byte buffer for `0x20008 / 0x2E` where for each fan `i`:
     - If `(cc_mask & (1 << i)) != 0`: `buf[i] = 0x7F` (clears reverse-spin flag).
     - Else: `buf[i] = 0xFF`.
  2. Call `SetFanAuto(active_profile, ver)` (`SetMaxFan(false)`, `SetFanLevels({0,0})`, `SetThermalProfile(..., fan_control_by_bios=1)`).
- **Watchdog & Crash Recovery Warning**: `0x20008 / 0x2E` does **not** have a dedicated 15-second hardware stop timer; HP's own app relies on a software timer calling `0x7F` + Auto restore. Always persist a dirty flag (e.g., `[CleanCreek] Active=1`) before starting, clear it after stopping, hook `WM_ENDSESSION` / `Ctrl+C`, and automatically run the stop sequence on the next startup if the flag is still set.

### 5.8 Legacy CleanCreek (`0x00000001 / 0x2C` and `0x00000002 / 0x2C`)

Older OMEN models expose firmware-timed reverse fan cleaning under BIOS Config `0x2C`:

- **Support check**: Call `0x00000001 / 0x2C`, `Size = 0`, `hpqBIOSInt4`. Supported if `(data[0] & 0x20) != 0`.
- **Immediate trigger**: Read 4 bytes via `0x00000001 / 0x2C`, modify `byte[3] = (data[3] | 0x02) & 0x7F`, and write 4 bytes back via `0x00000002 / 0x2C` (`hpqBIOSInt4`).

### 5.9 Desktop 7-Slot Per-Fan Control (`0x20008 / 0x32`)

On HP OMEN desktops (`Win32_SystemEnclosure` desktop chassis or `DESKTOP` / `25L`..`45L` model) where `SystemDesignData[4] & 0x08` (`dt_bios_fan_control`) is `0`:

- **Read live fan slots (`0x20008 / 0x2D`)**: `out[0..6]` returns the 7 fan slots mapped to the 7 nibbles from `0x20008 / 0x2C` (`GetFanType`: `0`=Unsupported, `1`=CPU, `2`=GPU, `3`=Exhaust, `4`=Pump, `5`=Intake, `6`=VRM).
- **Write per-fan duties (`0x20008 / 0x32`)**:
  - **Input**: `Size = 128`, `buf[0..6]` set to target duty `0..100` (%), or `0xFF` to leave that fan slot untouched; `buf[7..127] = 0`.
  - **Output**: `hpqBIOSInt4`.

---

## 6. CPU Power Limits, Core Current Limit & Load-Line Calibration (`PL1`, `PL2`, `PL4`, `IccMax`, `LLC`)

Check `SystemDesignData[4] & 0x10` (`two_byte_power_limit_supported`) to choose between the 1-byte (`0x29`) and extended 2-byte (`0x37`) commands.

### 6.1 Read Current Power Data (`0x20008 / 0x2A`)

- **Input**: `Size = 0`, empty buffer
- **Output**: `hpqBIOSInt128`
- **Layout**:
  - `data[6]`: Current `PL4` limit (Watts)
  - `data[7]`: Current concurrent CPU+GPU TDP budget (Watts)

### 6.2 Set Power Limits: 1-Byte Protocol (`0x20008 / 0x29`)

Verified from `PowerControlBase.SetPowerLimit` and `SetPL4`:

- **Input**: `Size = 4`, `hpqBData = {pl2_watts, pl1_watts, pl4_watts, concurrent_tdp}`
  - **Warning on byte order**: `byte[0]` is **PL2** (short burst) and `byte[1]` is **PL1** (sustained), not PL1 then PL2!
  - **Intel vs AMD quirk**: On Intel platforms, HP forces `byte[0] = 0xFF` (skip PL2 in 1-byte `0x29`). On AMD platforms, `pl2_watts == 0` defaults to `pl1_watts`.
  - Set any field to `0xFF` (`255`) to leave that parameter unchanged.
  - Maximum value per byte is `254` W (`0xFE`).
- **Output**: `hpqBIOSInt4`

Examples:
- Set PL1=65W, PL2=95W only: `{95, 65, 0xFF, 0xFF}`
- Set PL4=140W only: `{0xFF, 0xFF, 140, 0xFF}`
- Set Concurrent TDP (TPP)=72W only (verified from `PowerControlBase.SetConcurrentTdp`): `{0xFF, 0xFF, 0xFF, 72}`

### 6.3 Set Power Limits: 2-Byte Extended Protocol (`0x20008 / 0x37`)

Required on high-wattage laptops where `SystemDesignData[4] & 0x10` is set or values exceed `254 W`. Verified from `PowerControlBase.SetTwoBytePowerLimit` and `SetPL4`:

- **Input**: `Size = 128`, zero-initialized except:
  - `buf[0] = 0x20`, `buf[1] = 0x00` (subcommand header for power limits)
  - `buf[2..3]`: `PL4` Watts (`uint16` LE, or `0xFFFF` to skip)
  - `buf[6..7]`: `PL2` Watts (`uint16` LE, or `0xFFFF` to skip)
  - `buf[10..11]`: `PL1` Watts (`uint16` LE, or `0xFFFF` to skip)
- **Output**: `hpqBIOSInt4`

### 6.4 Set CPU `IccMax` Core Current Limit (`0x20008 / 0x37`)

Verified from `PerformanceControlHelper.SetIccMaxByWmi`:

- **Input**: `Size = 128`, zero-initialized except:
  - `buf[0] = 0x00`, `buf[1] = 0x0F` (subcommand header for `IccMax`)
  - `buf[2..3]`: Current limit in Amps (`uint16` LE, clamped to `60..240 A`)
- **Output**: `hpqBIOSInt4`

### 6.5 CPU Load-Line Calibration (`0x20008 / 0x36` & `0x37`)

Gated by `SystemDesignData[9]` (`load_line_levels = byte[9] & 0x0F`, `default_load_line = (byte[9] >> 4) & 0x0F`; supported when both are `> 0`). Verified from `PerformanceControlHelper.GetLoadLine` and `SetLoadLine`:

- **Get (`0x20008 / 0x36`)**:
  - **Input**: `Size = 4`, `{0x00, 0x0D, 0x00, 0x00}`
  - **Output**: `hpqBIOSInt128`, `data[2]` = current Load-Line level (`1..load_line_levels`)
- **Set (`0x20008 / 0x37`)**:
  - **Input**: `Size = 128`, `{0x00, 0x0D, level, 0x00, ...}`
  - **Output**: `hpqBIOSInt4`

### 6.6 BIOS Memory XMP Certification & Speeds (`0x20008 / 0x18`)

Verified from `DeviceLibSingletonModel.CheckMemoryOCByWMI` and `GetXMPMemorySpeedData`:

- **Input**: `Size = 4`, `{0x00, 0x00, 0x00, 0x00}` (1-byte `{0x00}` padded to the minimum 4-byte bucket per [wmi-transport.md](./wmi-transport.md))
- **Output**: `hpqBIOSInt128`:
  - `data[0]`: Active XMP mode index
  - `data[2]`: `1` = HP-certified XMP memory module detected
  - `data[3..127]`: Pairs of big-endian `uint16` values (`(data[i] << 8) | data[i + 1]`) listing supported XMP frequencies in MHz (e.g., `0x15 0xE0` = `5600 MHz`; `0x0000` terminates/skips)

### Safety Clamping Recommendation

Always sanitize limits before sending:
- `PL1`: `15 .. min(200, max_psu_watts - 30)` (or `160` if PSU wattage unknown)
- `PL2`: `max(25, PL1) .. min(240, max_psu_watts)` (or `200` if unknown)
- `PL4`: `max(60, PL2) .. (two_byte ? 300 : 254)`
- `IccMax`: `60 .. 240` A

---

## 7. GPU MUX Switcher & GPU Power Budget

### 7.1 Read / Write BIOS GPU MUX Mode (`0x00000001 / 0x52` & `0x00000002 / 0x52`)

- **Get (`0x01 / 0x52`)**: Input `Size = 0`, Output `hpqBIOSInt4`.
- **Set (`0x02 / 0x52`)**: Input `Size = 4` `{mode_byte, 0, 0, 0}`, Output `hpqBIOSInt4`.

`mode_byte` encoding:
- Bits `0..6` (`raw & 0x7F`):
  - `0` = **Hybrid** (iGPU drives display, dGPU offloads)
  - `1` = **Discrete** (dGPU wired directly to internal panel)
  - `2` = **Optimus / DDS** (NVIDIA Advanced Optimus dynamic display switch)
  - `3` = **UMA / Eco** (dGPU disabled in BIOS)
- Bit `7` (`0x80`): `no_reboot_flag` (used by V2 Advanced Optimus / DDS flows; traditional Hybrid / Discrete switches require a full system reboot to take effect).

Always validate requested modes against `SystemDesignData[7]` unless the user explicitly overrides.

### 7.2 Get / Set GPU Power (`0x20008 / 0x21` and `0x22`)

Controls Custom TGP (`cTGP`), NVIDIA Dynamic Boost (`PPAB`), D-state power throttle, and GPS flag.

- **Get (`0x21`)**: Input `Size = 4` `{0,0,0,0}`, Output `hpqBIOSInt4`.
- **Set (`0x22`)**: Input `Size = 4` `{ctgp, ppab, dstate, gps}`, Output `hpqBIOSInt4`.

| Byte | Field | Values |
| --- | --- | --- |
| `0` | `cTGP` | `0` = Base TGP, `1` = Custom higher TGP enabled |
| `1` | `PPAB` | `0` = Dynamic Boost off, `1` = NVIDIA Dynamic Boost enabled |
| `2` | `dState` | `1` (D1, highest performance) .. `5` (D5, lowest GPU power) |
| `3` | `gps` | GPU temperature target byte (`87` / `0x57` = 87 C, verified from HP `GpuData.GPS_MAX` and `SetTgpPpabAsync`; always pass `0x57`, not `0`) |

Standard per-profile settings (verified from `AdaptivePowerControlV1.UpdateTgpPpab`):
- **Eco / Cool / Quiet**: `{0, 0, 1, 87}` (base TGP, no Dynamic Boost)
- **Balanced**: `{0, 1, 1, 87}` (base TGP + NVIDIA Dynamic Boost)
- **Performance / Unleashed**: `{1, 1, 1, 87}` (custom high TGP + NVIDIA Dynamic Boost, followed by `SetConcurrentTdp` via `0x20008 / 0x29` byte[3])

---

## 8. BIOS Thermal Sensors & Power Diagnostics

### 8.1 BIOS Temperature Sensors (`0x20008 / 0x23`)

- **Input**: `Size = 4`, `{sensor_id, 0, 0, 0}`
- **Output**: `hpqBIOSInt4`, `data[0]` = temperature in degrees Celsius (treat `0` or `>= 130` as absent/invalid).

| `sensor_id` | Sensor | Notes |
| --- | --- | --- |
| `0` | IR / Skin / Chassis | Commonly present on OMEN 16/17; reflects surface/chassis heat, **not** CPU die temperature |
| `1` | Board / Ambient | Optional depending on motherboard |
| `2` | PCH / Chipset | Optional |
| `3` | VRM | Optional |
| `4` | Notebook Ambient | Optional |

Note: HP's `0x20008 / 0x23` does **not** expose CPU package die temperature. For driverless CPU temperature, use ACPI thermal zones via `pdh.dll` (see [system-apis.md](./system-apis.md)).

### 8.2 Thermal Throttling Status (`0x20008 / 0x35`)

- **Input**: `Size = 4`, `{0, 4, 0, 0}`
- **Output**: `hpqBIOSInt128`, **`data[2] == 1`** (not `data[0]`) indicates active BIOS thermal throttling (verified from `PowerControlBase.GetIsThermalThrottling`).
- Subcommand `{0, 0, 0, 0}` returns BIOS WMI OC / undervolting capability in `data[2] != 0` (`OmenHsaClient.GetIsSupportOcControl`).

### 8.3 Smart AC Adapter Status & Wattage (`0x00000001 / 0x0F`)

- **Input**: `Size = 0`, empty buffer
- **Output**: `hpqBIOSInt4`
- **Decoding** (verified from `PerformanceControlHelper.GetAdapterStatus` / `IsLowWattage`):
  - `data[0]`: `SmartAdapterStatus` (`0` = NotSupported, `1` = MeetsRequirement, `2` = BelowRequirement, `3` = BatteryPower, `4` = NotFunctioning, `5` = ConnectedTypeC)
  - `data[1]`: Bit 7 (`0x80`) = barrel charger supported
  - `data[2]`: USB-C design wattage (`data[2] * 5` Watts)
  - `data[3]`: Connected AC adapter wattage (`data[3] * 5` Watts when `data[3] != 0xFF`, e.g., `46 * 5 = 230 W`)

### 8.4 USB Type-C Power Delivery Scenario (`0x0002000B / 0x01`)

- **Input**: `Size = 4`, `{0, 0, 0, 0}`
- **Output**: `hpqBIOSInt128`
- **Decoding (`data[0]`)**:
  - `0` = OK / Normal
  - `1` = USB-C Adapter OK (charges in sleep/off)
  - `7` = Adapter Rejected (power mismatch)
  - `9` = Incompatible USB-C cable
  - `10` = Non-HP USB-C adapter
  - `13` = Port Over-Voltage

---

## 9. Additional Commands Observed in OMEN Hub IL (Not Implemented in BadOmen)

These commands were identified while auditing OMEN Gaming Hub `1101.2612.3.0` assemblies (`HP.Omen.Core.Model.Device.dll`, `HP.Omen.AutoOverclockingModule.dll`, `HP.Omen.Core.Common.dll`) and are documented here for completeness. They have **not** been hardware-tested by BadOmen:

| Command | Type | Observed Calling Method | Purpose |
| --- | --- | --- | --- |
| `0x00000001` | `0x10` | `GetBornOnDateAsync` | Read factory manufacturing ("born-on") date (`hpqBIOSInt128`) |
| `0x00020008` | `0x01` | `IsKingstonFuryLightingSupport` / `BiosLightBarWmiCmd_GetPlatformSupport` | Query chassis / lightbar / Kingston Fury RAM lighting support (`Size=0`, `hpqBIOSInt4`) |
| `0x00020008` | `0x30` | `AutoUnderVoltageControlViewModel.GetBIOSState` | Query BIOS undervolt capability/lock state (`Size=4`, `hpqBIOSInt4`, returns 4 status bytes) |
| `0x00020008` | `0x33` / `0x34` | `EasterEggHelper.GetEasterEggModeWMI` / `SetEasterEggModeWMI` | Query/toggle HP firmware easter-egg mode (`Size=0`/`4`, `hpqBIOSInt4`) |
| `0x00020009` | `0x06` / `0x07` | `OmenHsaClient.BiosWmiCmd_GetLedAnimation` / `SetLedAnimation` | Hardware-driven blinking/breathing/color-cycle chassis lighting on desktop/Noctali platforms |
