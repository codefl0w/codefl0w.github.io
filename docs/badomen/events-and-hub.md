---
sidebar_position: 5
title: "Hotkeys & Hub Control"
description: "ACPI BIOS hotkey events (hpqBEvnt) and reversible official OMEN Gaming Hub disabling."
---
# BIOS Hardware Events (`hpqBEvnt`) & Official OMEN Hub Control

HP OMEN and Victus laptops deliver dedicated hardware hotkey presses (the OMEN diamond key, `Fn+P`, and `Fn+F4`) as ACPI-WMI event notifications rather than standard Win32 keyboard scan codes.

Reference implementation: [src/wmi_bios.cpp](https://github.com/codefl0w/BadOmen/blob/main/src/wmi_bios.cpp), [src/hub_control.h](https://github.com/codefl0w/BadOmen/blob/main/src/hub_control.h), [src/hub_control.cpp](https://github.com/codefl0w/BadOmen/blob/main/src/hub_control.cpp), [src/config.cpp](https://github.com/codefl0w/BadOmen/blob/main/src/config.cpp).

---

## 1. Subscribing to `hpqBEvnt` Events

- **Namespace**: `ROOT\WMI`
- **Event Class**: `hpqBEvnt`
- **WQL Query**: `SELECT * FROM hpqBEvnt`
- **COM Method**: `IWbemServices::ExecNotificationQuery(L"WQL", L"SELECT * FROM hpqBEvnt", WBEM_FLAG_FORWARD_ONLY | WBEM_FLAG_RETURN_IMMEDIATELY, nullptr, &event_enum)`
- **Privilege**: Administrator required (same `root\wmi` ACL as `hpqBIntM`).

### Architecture Tip: Dedicated Blocking Thread

Run `event_enum->Next(timeout_ms, 1, &obj, &returned)` on a **separate** `HpWmiBios` connection and thread from your command worker:

- Use a blocking timeout such as `500 ms` so the thread sleeps at `0%` CPU while staying responsive to shutdown signals.
- Never share a single `IWbemServices*` across two threads without marshaling (`COINIT_MULTITHREADED` with one dedicated connection per worker thread avoids all COM apartment contention).

### Event Payload Properties

Each returned `hpqBEvnt` instance exposes two `uint32` properties: `EventID` and `EventData`.

| Physical Hotkey | `EventID` | `EventData` | Notes |
| --- | --- | --- | --- |
| **OMEN Key** | `29` (`0x1D`) | `8613` (`0x21A5`) | Verified in `HP.Omen.Background.OmenKey.dll` (`Entry.WmiEvent`) and on live hardware. Official Hub responds by launching the `omencommandcenter:` URI. |
| **Fn + P** (Performance Switcher) | `27` (`0x1B`) | `7` (`0x07`) | Triggers the quick thermal profile overlay (`Eco` / `Balanced` / `Performance` / `Unleashed`). |
| **Fn + F4** (Keyboard Backlight) | `13` (`0x0D`) | `0` = OFF, `1` = ON | Fires when firmware toggles keyboard backlight; refresh your cached backlight UI state on receipt. |

---

## 2. How Official OMEN Gaming Hub Interferes With Hotkeys

If HP OMEN Gaming Hub is installed and running in the background, pressing the **OMEN Key** or **Fn+P** wakes HP's listeners (`OmenCommandCenterBackground.exe`, `HPOmenCap`, and scheduled overlay tasks), launching the official Hub or overlay simultaneously with your app.

### Official OMEN Gaming Hub & HP Companion Background Components

1. **UWP Package Families** (matched by prefix):
   - `AD2F1837.OMEN*` (e.g., `AD2F1837.OMENCommandCenter_v10z8vjag6ke6`, `AD2F1837.OMENLightStudio_*`)
   - `AD2F1837.myHP*`
2. **Windows Services** (9 user-mode HP OMEN, HSA, and analytics services; kernel drivers such as `WmiAcpi`/`OMENLighting`/`HPCustomCapDriver`, audio services, and HP printer services are never touched):
   - `HPOmenCap`
   - `HpTouchpointAnalyticsService`
   - `HPAppHelperCap`
   - `HPSysInfoCap`
   - `HPNetworkCap`
   - `HPDiagsCap`
   - `HPAudioAnalytics`
   - `HPSupportSolutionsFrameworkService`
   - `HPCommRecovery`
3. **Scheduled Tasks** (5 prefixes, ignoring leading `\`):
   - `OmenInstallMonitor*`
   - `OmenOverlay*`
   - `KeyboardRemap*`
   - `HPAppHelper*`
   - `HPSupportAssistant*`
4. **UWP StartupTask & BackgroundAccessApplications Registry Keys** (`HKCU`):
   - `HKCU\Software\Classes\Local Settings\Software\Microsoft\Windows\CurrentVersion\AppModel\SystemAppData\<pkg>\OmenBackground` (`State = 1`, `DisabledByUser`) prevents Windows from auto-launching the UWP startup task at logon.
   - `HKCU\Software\Microsoft\Windows\CurrentVersion\BackgroundAccessApplications\<pkg>` (`Disabled = 1`, `DisabledByUser = 1`) blocks `BrokerInfrastructure` from respawning UWP background tasks on logon or unlock without uninstalling Store packages.
5. **Background Processes** (28 HP OMEN, Light Studio, Optimizer, AutoOC, and HSA executables):
   - OMEN Hub / Overlays / Hotkeys: `OmenCommandCenterBackground.exe`, `OmenBGMonitor.exe`, `OmenInstallMonitor.exe`, `OverlayHelper.exe`, `OMENOverlay.exe`, `OMENOverlayLauncher.exe`, `OMENKeyboardRemapLauncher.exe`, `OMENKeyboardRemapper.exe`, `OmenCommandCenter.exe`, `HP.Omen.OmenCommandCenter.exe`, `HP.Omen.Application.Background.Tasks.Container.exe`, `OMENGearSwitch.exe`, `OMENGearSwitchLauncher.exe`, `OMENLCDDisplayHelper.exe`, `omenmqtt.exe`
   - Companion Modules: `OmenAutoOC.exe`, `OmenAutoOcHelper.exe`, `OmenAutoOcUI.exe`, `SystemOptimizer.exe`, `OmenLightStudio.exe`, `LightStudioBackground.exe`
   - HP HSA / Analytics Service EXEs: `OmenCap.exe`, `AppHelperCap.exe`, `SysInfoCap.exe`, `NetworkCap.exe`, `DiagsCap.exe`, `BridgeCommunication.exe`, `TouchpointAnalyticsClientService.exe`

---

## 3. Cleanly Reversible Disable & Restore Procedure

Both disabling and restoring require Administrator privileges and modify **zero** installed HP files. All original service start types, scheduled task names, and registry values are saved once in `%APPDATA%\BadOmen\config.ini` under `[OfficialHubBackup]` so repeated boot enforcement never overwrites the pre-disable backup.

### Disabling Official Hub (With Backup)

1. **Services first** (prevents SCM failure-recovery actions from respawning killed service EXEs):
   - Open Service Control Manager (`OpenSCManagerW`) and inspect all 9 target HP services.
   - For each installed, non-disabled service, record its original `dwStartType` once, set `SERVICE_DISABLED` via `ChangeServiceConfigW`, and issue `SERVICE_CONTROL_STOP` in parallel, waiting briefly in a shared poll loop for services to stop.
2. **UWP StartupTask & Background Access**:
   - Back up original `OmenBackground\State` and `BackgroundAccessApplications\<pkg>` (`Disabled` / `DisabledByUser`) values once, then set `State = 1` and `Disabled = 1`, `DisabledByUser = 1`.
3. **Scheduled Tasks (Native Task Scheduler 2.0 COM)**:
   - Enumerate tasks via `ITaskService` (`taskschd.h`) instead of parsing localized `schtasks.exe` text output, so enabled/disabled state (`IRegisteredTask::get_Enabled`) is 100% locale-independent and spawns zero subprocesses.
   - Disable each enabled task matching the 5 prefixes via `put_Enabled(VARIANT_FALSE)` and append its path to the saved backup list.
4. **Terminate Remaining Processes**:
   - Enumerate processes with `CreateToolhelp32Snapshot(TH32CS_SNAPPROCESS, 0)` and terminate any matching the 28 HP/OMEN executable names.
5. **Idempotent Boot Enforcement**:
   - When the user keeps Hub mute enabled, startup enforcement (`EnforceOfficialOmenHubDisabled`) re-applies steps 1-4 if Windows Update or Microsoft Store resurrects a service, task, or UWP permission, without overwriting saved backups.

### Restoring Official Hub

1. Restore every backed-up HP service's original `dwStartType` via `ChangeServiceConfigW` and call `StartServiceW` for services restored to `SERVICE_AUTO_START`.
2. Re-enable every backed-up scheduled task via `ITaskService` (`put_Enabled(VARIANT_TRUE)`), and trigger non-`CustomEvent` logon helper tasks (`IRegisteredTask::Run`).
3. Restore the backed-up `OmenBackground\State` and `BackgroundAccessApplications\<pkg>` registry values (deleting values that did not exist before disable).

---

## 4. Zero-UAC Elevated Logon Autostart (Task Scheduler)

Because `root\wmi` requires Administrator rights, standard `HKCU\...\Run` autostart entries either launch non-elevated or trigger a UAC prompt at every login.

BadOmen registers the `BadOmenTray` logon task directly through **Task Scheduler 2.0 COM (`ITaskService`)** with:

- **Action**: `"<exe_path>" --tray --boot` (starts silently in tray, restores saved keyboard lighting on boot, and enforces official Hub mute if enabled)
- **Trigger**: `TASK_TRIGGER_LOGON` (current user)
- **Principal**: `TASK_RUNLEVEL_HIGHEST`
- **Laptop-safe task settings**:
  - `DisallowStartIfOnBatteries = VARIANT_FALSE` (allows boot autostart on battery)
  - `StopIfGoingOnBatteries = VARIANT_FALSE` (prevents Windows from killing the tray app when unplugging AC)
  - `ExecutionTimeLimit = "PT0S"` (prevents Windows' default 72-hour task termination)
  - `MultipleInstances = TASK_INSTANCES_IGNORE_NEW`

Note: Creating a task with `schtasks.exe /Create /SC ONLOGON /RL HIGHEST` leaves battery-stop and 72-hour execution limits enabled by default on laptops, so native `ITaskService` COM registration is strongly recommended over `schtasks.exe`.
