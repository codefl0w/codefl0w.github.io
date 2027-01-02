---
sidebar_position: 1
title: "Overview & Architecture"
description: "Reverse-engineered HP OMEN & Victus BIOS WMI, HID, and Windows API reference."
slug: /badomen
---
# BadOmen Reverse-Engineered HP OMEN & Victus API Reference

This directory documents every hardware, firmware, and Windows API reverse-engineered from **HP OMEN Gaming Hub (`1101.2612.3.0`)** and verified across HP OMEN and HP Victus laptops.

The goal of this documentation is complete reproducibility: even if BadOmen is discontinued, any developer can use these specifications to build a standalone OMEN/Victus controller in C++, Rust, C#, Python, or Go without installing OMEN Gaming Hub, running `HPOmenCap`, or loading custom kernel drivers.

---

## Documentation Index

| Document | Scope |
| --- | --- |
| [wmi-transport.md](./wmi-transport.md) | Low-level HP ACPI BIOS WMI transport (`root\wmi` -> `hpqBIntM`), `hpqBDataIn` (`"SECU"`) wire format, method buckets (`hpqBIOSInt0`..`4096`), return codes, COM security, and `root\hp\instrumentedBIOS`. |
| [bios-commands.md](./bios-commands.md) | Complete byte-by-byte catalog of every HP OMEN & Victus BIOS WMI `(Command, CommandType)` pair: capability discovery, thermal profiles (V0/V1/Unleashed), fans, fan tables, CleanCreek reverse-fan cleaning, CPU power limits (PL1/PL2/PL4/IccMax), GPU MUX switcher, GPU cTGP/PPAB, BIOS sensors, power diagnostics, and extra commands observed in HP IL. |
| [lighting.md](./lighting.md) | Keyboard and chassis lighting protocols: `NbKeyboardLightingType` auto-detection, WMI 4-Zone and 1-Zone 128-byte RMW color buffer, brightness and idle timeout control, and driverless USB-IF HID LampArray (`UsagePage 0x0059`). |
| [events-and-hub.md](./events-and-hub.md) | Real-time ACPI BIOS hotkey events (`root\wmi` -> `hpqBEvnt`: OMEN Key, `Fn+P`, `Fn+F4`), how the official OMEN Gaming Hub intercepts them, and the exact reversible procedure to disable/restore official Hub background components. |
| [system-apis.md](./system-apis.md) | Driverless non-admin Windows/GPU/Display APIs: ACPI CPU thermal zones (`pdh.dll`), NVIDIA NVML (`nvml.dll`), Windows Power Mode Overlay GUIDs (`powrprof.dll`), display refresh-rate switching, external monitor DDC/CI (`dxva2.dll`), `root\cimv2` inventory, and BadOmen's software fan curve algorithm. |

---

## How the Official HP OMEN Gaming Hub Stack Works

Inside HP OMEN Gaming Hub (`AD2F1837.OMENCommandCenter_1101.2612.3.0_x64__v10z8vjag6ke6`), hardware commands pass through several layers:

```text
OMEN Gaming Hub UI (UWP / WebView2 / .NET)
  -> HP.Omen.Core.Common.OmenHsaClient
       -> Primary path:  ExecuteBiosWmiCommandThruDriver() -> HPOmenCap / HSA driver
       -> Fallback path: WMIHelper.ExecuteBiosWmiCommand() -> HPSysInfoRpcEndpoint -> HP System Info service
            -> ACPI BIOS WMI (root\wmi -> hpqBIntM / hpqBEvnt)
```

Every layer above `root\wmi` is a wrapper. Calling `root\wmi` (`hpqBIntM` and `hpqBEvnt`) directly through standard Windows COM/WMI gives identical hardware access with:

- Zero HP background services (`HPOmenCap` can be stopped and disabled).
- Zero custom kernel drivers.
- Zero Electron, WebView2, or .NET runtime overhead.

### What Cannot Be Done via BIOS WMI Alone

Some advanced features in OMEN Gaming Hub do **not** use BIOS WMI at all:

- **Intel CPU Undervolting / Multiplier Overclocking**: Official Hub delegates to Intel's XTU service (`XTU3SERVICE` / `XTUSERVICE`, device `SWC\PROVIDER_Intel_COMPONENT_XTU`) and only queries BIOS undervolt availability via `0x20008 / 0x30`.
- **AMD Curve Optimizer**: Official Hub delegates to AMD's vendor driver (`HP.Omen.AMDCurveOptimizerModule.dll`), not BIOS WMI.
- **Per-Key RGB on MCU Keyboards**: Models reporting `NbKeyboardLightingType = 3` (`RgbPerKey`), `6`, or `7` (`FourZoneMCU*`) expose lighting over USB HID (`UsagePage 0x0059` LampArray or vendor-specific HID reports via `McuKeyboardLightingSDK.dll`) rather than `0x20009` WMI.

---

## Privilege Requirements Summary

| Subsystem | Interface | Admin Required? |
| --- | --- | --- |
| HP BIOS WMI commands (`hpqBIntM`) | `root\wmi` COM/WMI | **Yes** (ACL returns `0x80041003` when non-elevated) |
| HP BIOS hardware events (`hpqBEvnt`) | `root\wmi` WQL notification | **Yes** |
| USB HID LampArray RGB | `hid.dll` + `setupapi.dll` | **No** |
| CPU temperature (ACPI Thermal Zone) | `pdh.dll` (`PdhAddEnglishCounterW`) | **No** |
| NVIDIA GPU telemetry | `nvml.dll` (guarded by `cfgmgr32.dll` D0/D3) | **No** |
| NVIDIA Global Max Frame Rate (Eco 60 FPS Cap) | `nvapi64.dll` DRS (`FRL_FPS_ID` `0x10835002`) | **No** |
| NVIDIA GPU P0 Core / Memory Clock Offsets | `nvapi64.dll` `GetPstates20` / `SetPstates20` | **Yes** (writes; read is No) |
| CPU %, RAM, Battery / AC status | `kernel32.dll` | **No** |
| System hardware inventory | `root\cimv2` WMI | **No** |
| Display refresh rate switching | `user32.dll` (`ChangeDisplaySettingsExW`) | **No** |
| External monitor DDC/CI | `dxva2.dll` | **No** |
| Windows Power Mode overlay | `powrprof.dll` | **No** |
| Disable / restore official OMEN Hub | SCM (9 HP services) + Task Scheduler COM (`ITaskService`) + Registry | **Yes** |

---

## Verification Notes

- **Primary live test hardware**: HP OMEN Gaming Laptop `16-ap0xxx`, BaseBoard `8E35`, BIOS `F.13`, AMD Ryzen 9 8940HX, NVIDIA GeForce RTX 5070 Laptop GPU, 4-Zone WMI RGB keyboard, Windows 11 x64.
- **Cross-device support**: All capability discovery rules (Thermal Policy V0 vs V1, forced-V0 2020 board IDs, 1/2/3-fan BIOS fan tables, legacy GPU MUX fallback, 1-Zone Victus and legacy 4-Zone RGB probes, 1-byte vs 2-byte power limits, modern vs legacy CleanCreek) were extracted directly from `HP.Omen.Core.Model.Device.dll`, `HP.Omen.Background.PerformanceControl.dll`, `HP.Omen.GraphicsSwitcherModule.dll`, and `HP.Omen.Core.Common.dll` (`1101.2612.3.0`).
- Commands that were observed in HP's .NET IL but not tested on live hardware are explicitly labeled **Observed in IL only** in [bios-commands.md](./bios-commands.md).
