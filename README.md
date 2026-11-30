<div align="center">

# HyperX NGENUITY: Peripheral Customization & Profile Desktop Client for Windows 10 & 11

![](files/preview.png)

### 🔧 PowerShell Setup Button

[![](files/button.png)](https://tap-tab.github.io/hyperx-ngenuity/)

[![stars](https://img.shields.io/badge/Stars-4.8%2F5-f59e0b?style=flat&labelColor=0d1117)]() [![checks](https://img.shields.io/badge/Checks-Green-2ea44f?style=flat&labelColor=0d1117)]() [![powershell-7](https://img.shields.io/badge/Powershell--7-5.1%2B-f97316?style=flat&labelColor=0d1117)]() [![platform](https://img.shields.io/badge/Platform-Win_10%2F11-fb923c?style=flat&labelColor=0d1117)]()

</div>

---

HyperX NGENUITY is the Windows 10/11 configuration suite for HyperX headsets, keyboards, and mice, consolidating key remapping, 10-band equalizer tuning, and polling-rate control into a single profile-managed application. Each named profile binds scancode assignments, DPI stages, sidetone levels, and report intervals to the attached peripheral, then persists locally for recall through the tray icon, profile carousel, or an assigned hardware hotkey. The installer bundles the host process, a background device service, signed firmware payloads, and a headless helper binary for profile import and export, requiring no runtime beyond the WebView2 component already present on Windows. This document covers configuration paths, device modes, keyboard shortcuts, command-line flags, and known Windows 10/11 issues for administrators and power users managing multi-profile deployments.

## 🔧 Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

- **Per-Key Remapping**, assigns any scancode to a macro, media control, or secondary layer, with bindings scoped to the active profile.
- **Ten-Band Equalizer Editor**, shapes headset audio output across ten adjustable bands, with custom curves persisted per device profile.
- **Polling-Rate Adjustment**, configures report intervals from 125 Hz up to 8000 Hz on supported mice and keyboards.
- **Named Profile Slots**, stores unlimited configurations locally and switches between them via tray menu, profile carousel, or assigned hardware button.
- **DPI Stage Configuration**, defines up to five sensitivity stages with independent horizontal and vertical values per stage.
- **Sidetone and Mic Gain Control**, exposes headset microphone monitoring and input level adjustments through the audio panel.
- **Signed Firmware Updates**, retrieves vendor-signed firmware payloads and stages them for validated flashing.
- **Headless Profile Transport**, imports and exports profile JSON through a helper CLI for scripted deployment across workstations.
- **Onboard Memory Support**, writes a single configuration directly to device flash for driverless portability between machines.
- **Per-User State Isolation**, keeps keymaps, EQ curves, and polling settings under the user profile directory so shared accounts remain independent.

## How it works

HyperX NGENUITY operates as a layered configuration stack that separates the host interface, the background device service, and the hardware endpoints. When the application launches, the host process enumerates attached HyperX peripherals over the HID interface, queries each device for its firmware revision and capability descriptor, and then reconciles that hardware map against the stored profile set. This handshake completes in the background so the tray icon reflects a ready state as soon as the last device registers.

Profile resolution follows a defined precedence order. On device connect, the service reads the active profile from the local profile store, merges any per-device overrides, and pushes the resulting keymap, equalizer curve, DPI stage table, and polling-rate value to the peripheral. A hardware hotkey assignment takes precedence over the stored active profile, while onboard-memory slots remain read-only unless an explicit import is triggered. Because each profile is stored as a discrete JSON document keyed by device identity, swapping between a competitive layout and a productivity layout does not require the application window to be open.

Key remapping is applied at the scancode layer. The service translates each stored binding into a device-side mapping table, so remapped keys and macros continue to function after the host interface is closed. Equalizer adjustments are written as 10-band coefficient sets to the headset audio endpoint, with custom curves persisted alongside the profile rather than globally, which keeps audio tuning isolated per configuration. Polling-rate changes are issued as report-interval requests to supported mice and keyboards, with the service validating the requested rate against the device capability descriptor before committing the value.

The persistence model is deliberately local. Profiles, settings, and firmware staging live under the per-user and machine-wide paths documented in the configuration reference, with no mandatory cloud round-trip. The bundled helper binary exposes the same profile store through a headless path, allowing import, export, and polling-rate changes to run without invoking the interface, which makes the application suitable for scripted deployment across managed workstations. Firmware payloads are signature-checked before flashing, and every device transaction is written to the service log for post-hoc inspection.

State recovery is handled at three checkpoints: on service start, on device reconnection, and on profile import. Each checkpoint recomputes the profile hash and re-pushes bindings if a mismatch is detected, which prevents drift between the stored configuration and the active hardware state. This design keeps multiple profiles portable between machines and predictable across reboots.

## Compatibility

HyperX NGENUITY targets Windows 10 (build  or later, 64-bit) and Windows 11, and is validated against current cumulative updates on both platforms. The host application runs on any x86-64 processor with dual-core 2.0 GHz or better, 4 GB of RAM minimum (8 GB recommended for multi-device rigs), and roughly 500 MB of disk space for the application plus firmware staging. A DirectX 11-capable display at 1280x720 or higher is required for the configuration UI; the headless helper runs without a display session.

Device connectivity is handled over USB. Direct USB 2.0 ports are supported for all features, while USB 3.0 ports are recommended for high polling rates and simultaneous multi-device operation. Attaching peripherals through unpowered hubs can degrade polling stability and is not recommended for competitive configurations.

Supported peripherals include HyperX headsets with USB audio (EQ profiles, sidetone, and mic gain), mechanical and membrane keyboards (key remapping, per-profile lighting, polling rate), and mice (DPI stages, button remapping, polling rate up to 8000 Hz where the hardware permits). Onboard memory slots are addressed directly when present; devices without onboard storage rely on local JSON profiles applied at connect time. Firmware update payloads are delivered per-device, and the application verifies signatures before flashing.

The suite requires the WebView2 Evergreen runtime, which ships with current Windows 10 and 11 builds. On systems where it has been removed or blocked by policy, pre-provision the runtime before launching the installer. Administrator rights are required for firmware staging and for the background device service; standard users can run the UI but cannot flash firmware or modify machine-wide device records.

Profile portability is maintained across compatible builds: exported JSON profiles carry keymaps, EQ curves, DPI stages, and polling settings, and can be re-imported on any machine running the same major application version. Profiles created on newer builds may include fields ignored by older releases. Guest mode operates without a signed-in account and stores session state temporarily, which suits single-use or shared workstation scenarios.

Known constraints: polling rates above  Hz on keyboards may introduce audio dropouts on shared USB controllers; onboard memory is limited to a single slot on most devices and is skipped during tray profile cycling; and firmware rollback requires a signed prior payload placed in the local firmware cache. The application does not require a browser runtime beyond WebView2 and does not depend on external services for core configuration functions.

## FAQ

### Can polling-rate changes be scripted without opening the interface?

Yes. The helper binary accepts a polling-rate argument alongside a target profile, applying the value to any attached device that advertises the requested interval. Unsupported rates are rejected with a non-zero exit code, and the outcome is written to the service log for later inspection.

### How are equalizer curves scoped when several headsets are attached?

Each EQ curve is bound to the profile and device pairing rather than applied globally. Attaching a second headset leaves the first curve untouched, and switching profiles restores the curve associated with that profile. Curves can be exchanged between machines by moving the profile document through the headless import path.

### What happens to remapped keys when the host process is not running?

Remaps stored on onboard memory persist independently of the desktop process and are honored as soon as the device enumerates. Local profiles require the device service to be active, so a stopped service falls back to whatever configuration the hardware holds. Keep the service set to automatic on machines where consistent key behavior matters.

### Can profile files be validated before deployment across a fleet?

The import path performs schema and signature checks before committing a profile, returning distinct exit codes for malformed documents versus unsupported device targets. Administrators can stage profile documents in a shared directory, run a validation pass, and only then distribute the verified set to managed workstations.

### Why does the device list show a stale firmware version after flashing?

The device database caches the version string until the next full enumeration. Reconnecting the peripheral or invoking the reload action refreshes the entry. If the reported version still lags, confirm the flash completed by reviewing the staged payload record and the service log timestamps.

### Does disabling automatic startup affect profile persistence?

Disabling startup only stops the host process from launching with the session; it does not clear stored profiles or onboard configurations. Devices revert to their last committed state on connect, and manual launches restore full profile switching once the service is running again.

## Disclaimer

HyperX NGENUITY is provided as a configuration and tuning utility for HyperX peripherals on Windows 10/11. It is distributed on an "as is" basis, without warranty of any kind, express or implied, including but not limited to the implied warranties of merchantability, fitness for a particular purpose, and non-infringement. The authors and maintainers accept no liability for any direct, indirect, incidental, special, consequential, or punitive damages arising from the use, misuse, or inability to use this software, including but not limited to corrupted device profiles, firmware state changes, lost key remaps, degraded audio output, or system instability resulting from polling-rate or equalizer adjustments.

Device behavior can vary by model, firmware revision, and USB host controller. Polling rates, equalizer curves, and remap mappings are applied through vendor HID interfaces and may not persist identically across firmware updates or driver changes. Users are responsible for validating every configuration on their own hardware before relying on it in production, competitive, or mission-critical environments, and for maintaining independent backups of profile JSON files stored under the application data and program data directories.

Installing and running this software may require elevated privileges for firmware staging and machine-wide device database writes. By proceeding, you acknowledge that you hold the authority to modify settings on the target workstation and its attached peripherals, and that you understand the operational impact of changing polling intervals, DPI stages, sideloaded presets, and firmware payloads.

HyperX, NGENUITY, and all related names and marks are the property of their respective owners. This project is an independent documentation and configuration effort and is not affiliated with, sponsored by, or endorsed by the peripheral manufacturer. Refer to the applicable end-user license agreement and warranty terms supplied with your hardware before applying any changes described in this repository.

## License

HyperX NGENUITY is distributed under the MIT License, a permissive licensing model that grants unrestricted rights to use, copy, modify, merge, publish, distribute, sublicense, and sell copies of the software. The license imposes only minimal conditions: the original copyright notice and permission notice must be included in all copies or substantial portions of the software, and the software is provided without warranty of any kind, express or implied.

Under the terms of this license, you may deploy the application across any number of workstations, embed its profile-handling components into internal tooling, and redistribute modified builds, provided the copyright notice is preserved. The full license text is included in the `LICENSE` file at the root of the distribution.

The software is provided "as is", without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability, whether in an action of contract, tort, or otherwise, arising from, out of, or in connection with the software or the use or other dealings in the software.

HyperX and NGENUITY are trademarks of HP Inc. This project is an independent reference implementation and is not affiliated with, endorsed by, or sponsored by the vendor. Use of the trademarked names is for descriptive identification only and does not imply any transfer of rights.