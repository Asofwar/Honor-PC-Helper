# Honor PC Helper for HONOR MagicBook

[Русский](README.ru.md) | [中文](README.zh.md)

[![Build 1.18.1](https://img.shields.io/badge/build-1.18.1-2667c3)](RELEASE_NOTES.md)
[Asofwar releases](https://github.com/Asofwar/Honor-PC-Helper/releases) · [Build from source](#build-from-source)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20x64-blue)](#requirements)

**Honor PC Helper** manages charging, keyboard lighting, performance profiles and the display. Left-click its Windows tray icon to open the control center. Right-click for the quick menu. The panel follows the Windows theme and supports English, Russian and Simplified Chinese.

This is a fork of [Wintego’s project](https://github.com/Wintego/Honor-PC-Helper). The portable app ships as one executable and uses the HONOR WMI interface. Hardware support depends on the laptop and its BIOS.

![Honor PC Helper showing a CPU temperature graph](Assets/ControlCenter-en.png)

*The screenshot uses simulated readings. A dash in the actual app means that a value is unavailable.*

## Control center

- **Overview** tracks the charge level, CPU and battery temperatures, two fans and battery power. Positive watts indicate charging and negative watts indicate discharging. This reading cannot measure total wall power. Choose a reading to see its last five minutes. History stays in memory while the window is open.
- **Battery** shows design and full charge capacity, wear and cycle count when reported by Windows. Choose a start threshold of 0–95% and a stop threshold of 40–100%, at least five percentage points apart. For example, try 60–80%. Custom limits require firmware readback. If the controller rejects a request, the app attempts to restore the old limits.
- **Charge to 100%** temporarily lifts an existing limit on AC power. Choose **Restore** to end it early. The app restores the previous range when you unplug or after 24 hours. If the app is closed it checks again at next launch. Consider enabling **Start with Windows** before a trip.
- **Profiles** can be selected manually, by power source or during scheduled night hours. Enable sensors in Overview before using automatic profiles. Automation is off by default. Gaming requires AC and at least 20% charge. Profiles leave HUNTER to PC Manager.
- **Devices** controls keyboard backlight, timeout and supported refresh rates. Temporary warmth works on a single compatible display. Normal exit restores the previous gamma ramp if another app has not changed it. Windows Night light is available directly. Active or passive cooling appears only if the Windows power scheme exposes the setting. There is no direct fan RPM control.
- **Shortcuts** assigns functions to F7, F8 and F12 on compatible firmware. F10 and F11 become global Windows hotkeys only when assigned. You can select a custom screenshot app.
- **Settings** includes startup, notifications and JSON transfer for profiles, key mappings, keyboard schedule, refresh rates and preferred thresholds. Import asks for confirmation. Startup, executable paths, live readings and temporary full charging stay local. Apply charge limits manually after import.

| Profile | Mode | Keyboard light | Target refresh |
| --- | --- | --- | --- |
| Work | Smart | Low | 120 Hz |
| Gaming | Performance | High | 120 Hz |
| Battery | Smart | Off | 60 Hz |
| Night | Smart | Low | 60 Hz |

The app selects the nearest supported refresh rate. Multiple displays or full-screen protection can prevent a switch. Night hours can cross midnight.

## Tray menu

| Menu item | Options | Effect |
| --- | --- | --- |
| **Charge limit** | No limit 0–100%, Home 40–70%, Office 70–90%, Travel 95–100%, custom range, one full charge | The controller retains both thresholds across reboots |
| **Keyboard → Backlight** | Off, Weak, Strong | Sets the backlight level. Changes made from the keyboard are reflected in the menu |
| **Keyboard → Timeout** | Never, 15 s, 30 s, 1 min (default), 5 min | Idle timeout after which the firmware turns the backlight off |
| **Keyboard → Schedule** | On/off, turn-on hour, turn-off hour, level | Turns the backlight on and off at whole hours. Changing the level by hand suspends the schedule until the next boundary |
| **Touchpad → Vibration strength** | Low, Medium, High | Haptic feedback of the force pad. Shown only on models that have one |
| **Touchpad → Edge gestures** | Brightness (left edge), Volume (right edge) | Enables or disables the vertical one-finger edge swipes |
| **Refresh rate** | On/off checkbox, On battery: 60/120 Hz, On AC power: 60/120 Hz, Skip in full screen | Switches the panel refresh rate when the charger is plugged or unplugged. Off by default, and only acts while a single display is connected: with an external monitor or a wireless display the rate is left as it is. Full-screen games and video keep their rate |
| **Graphics (experimental)** | Both (default), Integrated only, By power source | Turns the discrete NVIDIA card off after 30 seconds of idle time. By power source means integrated only on battery and both cards on AC power. The card stays on while any display runs on it (an external monitor wired to NVIDIA) and in HUNTER mode, and it is turned back on when the app exits. Shown only on models whose firmware supports switching the card on the fly. Not yet tested on real hardware with a discrete GPU |
| **Update to …** | — | Appears while a newer release exists. Downloads and installs it; the app restarts |
| **Performance mode** | On/off checkbox | Same switch as **Fn+P**. Requires AC power and at least 20% charge; turned off on sleep and when the charger is unplugged. The tray icon is filled while it is on. On models with HUNTER mode (MagicBook Pro 16 HUNTER) the item is greyed out while HUNTER is on: that mode is switched only in PC Manager |
| **Drivers** | — | Opens the driver and BIOS window, see [Drivers](#drivers) |
| **Start with Windows** | On/off checkbox | Adds or removes an `HKCU\…\Run` entry |

Hover over the tray icon to see available readings. Hovering and keeping the panel visible refresh readings about every five seconds. Minimizing the panel pauses its timer. Missing samples leave gaps on the graph.

## Function keys

**F7** mutes and unmutes the default recording device — the same mute Windows sound settings show — and sets the LED in the key to match. The LED follows a mute made anywhere else, such as from the volume mixer, and is restored at startup and after wake.

By default **F8** asks the built-in camera driver to switch its state. The notification confirms that a request was sent. Some cameras ignore it. Check your video preview or use a physical shutter before relying on it for privacy. Windows may ask for elevation the first time.

**F12** opens the screen snip overlay, the same as Win+Shift+S. Windows itself cannot assign anything to this key: it sends a firmware event and a scan code with no virtual key behind it.

**Fn+P** switches performance mode — the same switch as the tray menu item.

Backlight level, haptics and edge gestures are reapplied after resume (including modern standby) and after the touchpad reconnects. The charge limit is checked after resume as well, and the chosen range is written back when the EC has dropped it. The refresh rate is checked after resume too: the driver brings back the firmware default. So is the discrete graphics card, in case the firmware turned it on during sleep.

Interface language follows the Windows display language: English, Russian, Simplified Chinese.

## Requirements

- Windows 10 or 11, x64
- A HONOR laptop that exposes the HONOR BIOS WMI interface (`OemWMIMethod` in `root\WMI`) — the MagicBook family ships with it
- No .NET runtime: the release build is self-contained
- HONOR PC Manager does **not** have to be installed or running

The upstream author tested the original version on a MagicBook Pro 14 2026 (`ZQC-P`, BIOS 1.10). This fork’s UI tests use simulated readings. See the [hardware checklist](tests/README.md) to validate your own model.

## Install and run

For the [Windows x64 installer](https://github.com/Asofwar/Honor-PC-Helper/releases/tag/installer-1.18.1), exit Honor PC Helper from the tray, run the MSI and open the desktop shortcut. Version 1.18.1 can be installed over 1.18.0. Preview builds use manual installation. For portable use, follow the steps below.

1. Download `HonorPCHelper.exe` from [this fork’s releases](https://github.com/Asofwar/Honor-PC-Helper/releases) if the desired version is available. Before publication, [build it from source](#build-from-source).
2. Run it — no installation, no dependencies. The icon appears in the system tray.
3. Left-click the tray icon or run `HonorPCHelper.exe --panel`. Right-click for the quick menu. Closing the panel leaves the app in the tray.

### Administrator rights

Clicking **Enable sensors** or changing a hardware setting for the first time can prompt for elevation. The **Honor PC Helper Privileged Hardware** scheduled task runs this executable with elevated rights for an individual command. Keep it in a permanent directory writable only by trusted users. Background sensor checks use an existing task.

The left-edge brightness gesture additionally needs a one-time permission on the ACPI-WMI data block `abbc0f5b-8ea1-11d1-a000-c90629100000` (`HKLM\SYSTEM\CurrentControlSet\Control\WMI\Security`). The privileged task grants it to your account on first use; until then brightness falls back to `WmiSetBrightness`, which changes brightness in 3% steps without the Windows OSD.

## Drivers

**Drivers and BIOS** reads installed versions on opening, refresh and successful driver import. Long lists scroll. The serial number is queried only when you click **Show**. HONOR receives the device model, OS version and component versions during compatibility checks. Closing the window cancels pending network requests.

- The machine is matched against HONOR's catalogs by BIOS `DeviceTypeEx`/`CVersion`, board and product identifiers, CPU model and memory size.
- Packages come from HONOR's update platform (`update.platform.hihonorcloud.com`) and, as a fallback, from the official support catalogs (`selfservice-ap/eu/cn.honor.com`). Links that answer 404/410 are dropped.
- Red highlights available updates, green indicates checked versions that are current, and grey means unverified. The app can still show results from one service when another is unavailable.
- Clicking a version downloads the package, verifies it and asks where to save it: SHA-256 when the server publishes one, Authenticode signature on every `.exe`, and an Honor/Huawei publisher when the file did not come from an official HONOR host. Archives are unpacked with path-traversal protection.
- **The installer is never started for you.** You get a verified file and decide whether to run it.
- **Driver export and import.** The buttons in the list header save every third-party driver in the system to a single zip (`pnputil /export-driver`) and put them back from such an archive or from a single `.inf` (`pnputil /add-driver … /subdirs /install`). Both run in a child process elevated once per operation through UAC; after an import the list is rebuilt, and a required restart is reported separately.

The header counts driver and BIOS updates from HONOR. The Honor PC Helper row checks GitHub separately. If GitHub is unreachable or no stable release is available, this row shows the installed version in grey. You can still use the driver list and refresh it while GitHub responds.

## Updating the app

Updates come from [Asofwar’s GitHub releases](https://github.com/Asofwar/Honor-PC-Helper/releases). Checks run two minutes after startup, every six hours thereafter and during a driver scan. Only stable tags like `v1.18.0` with an `HonorPCHelper.exe` asset and GitHub’s SHA-256 digest are eligible. Choose the tray update item or the version link in the driver list to start installation.

The update is downloaded, then checked against the release asset size, the `sha256` digest published by GitHub, the PE header and the version resource. The running exe is renamed aside, the new build takes its place and starts as the ordinary user process — no administrator prompt, unless the exe lives in a write-protected folder such as `Program Files`. If anything fails, the previous build is put back. Leftovers are removed at the next start.

## Where it keeps things

| What | Where |
| --- | --- |
| Settings and cached state | `HKCU\Software\HonorPCHelper` |
| Autostart entry | `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` → `HonorPCHelper` |
| Camera state | `HKLM\SOFTWARE\HONOR\ASvidDMFT\Settings\CameraStatus` |
| Log (1 MB, rotated to `.1`) | `%LocalAppData%\HonorPCHelper\HonorPCHelper.log` |
| Staging folders | `%LocalAppData%\HonorPCHelper\DriverUpdates` after each transfer and `…\AppUpdates` after updating or on next launch |
| Flag "the app turned the NVIDIA card off" | `%LocalAppData%\HonorPCHelper\dgpu-restore.flag` |
| Privileged task | Task Scheduler → `Honor PC Helper Privileged Hardware` |

The firmware retains charge thresholds and the backlight timeout. The Windows profile stores preferences and any pending restore after a one-time full charge.

## Command line

Without arguments the app runs as a tray icon.

| Argument | Purpose |
| --- | --- |
| `--panel` | Opens the control center, activating the existing instance if running |
| `--set-battery-mode <Disabled\|Home\|Office\|Travel\|60-80>` | Applies a preset or numeric range and registers the task when elevated |
| `--set-keyboard-backlight <Off\|Low\|High>` | Same, for the backlight level |
| `--set-keyboard-backlight-timeout <seconds>` | Same, for the idle timeout (0 = never) |
| `--set-power-unlock <true\|false>` | Same, for performance mode |
| `--set-camera-off <true\|false>` | Same, for the camera switch |
| `--apply-…` | The same settings, applied silently by the privileged task |
| `--install-privileged-tasks` | Creates the privileged task without changing anything |
| `--uninstall-privileged-tasks` | Removes it (run from an elevated prompt) |
| `--export-drivers <archive.zip>` | Exports the driver store into an archive (requires administrator rights) |
| `--import-drivers <archive.zip\|folder\|file.inf>` | Adds the drivers to the store and installs them on the devices |
| `--restart-after <pid>` | Used by the updater: waits for the old process, then starts the tray |

Exit codes: `0` success, `1` failure, `2` the argument value was not understood.

## Troubleshooting

**Some menu items are missing.** Those features are not exposed by your BIOS or your touchpad.

**A setting does not apply.** Look at `%LocalAppData%\HonorPCHelper\HonorPCHelper.log`; every rejected BIOS command is logged with its error code. If the privileged task was deleted or the exe was moved, the next change re-registers it with one UAC prompt.

**Graphics is missing from the menu.** Enable sensors and check firmware support for hot switching. The NVIDIA card stays on if the performance state is unknown, a display uses it, or HUNTER is active. Redact personal information before sharing logs.

**Fn+P is not reflected in the menu.** The app listens to `OemWMIEvent`; if the WMI event subscription could not start, the reason is in the log.

**F7, F8 or F12 does nothing.** They ride on the same `OemWMIEvent` subscription as Fn+P, so check the log for that first. The event codes are `0x287` (microphone), `0x288` (camera) and `0x28E` (screenshot) on a MagicBook Pro 14; if yours sends something else, open an issue with the codes your machine reports.

**The camera still shows video after F8.** The driver may ignore `CameraStatus`. Stop video in your app or use Windows privacy settings to deny camera access.

**The brightness edge swipe changes brightness but shows no OSD.** The ACPI-WMI permission has not been granted yet — change any hardware setting once so the privileged task exists, then swipe again.

**The driver check reports nothing.** The app ignores the system proxy, but a firewall can still block `hihonorcloud.com` and `honor.com`.

## Uninstall

1. Untick **Start with Windows**, then **Exit**.
2. From an elevated prompt: `HonorPCHelper.exe --uninstall-privileged-tasks`.
3. Delete `HKCU\Software\HonorPCHelper`, `%LocalAppData%\HonorPCHelper` and the exe.

End any one-time charge and choose the desired permanent range before removing the app. Choose **No limit** to allow charging to 100%.

## Build from source

Install the [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) and run this command in PowerShell from the repository root.

```powershell
.\build.ps1
```

The script runs tests and builds the self-contained `dist\HonorPCHelper.exe` with a companion `dist\HonorPCHelper.exe.sha256`. To verify it, run `Get-FileHash .\dist\HonorPCHelper.exe -Algorithm SHA256`. Windows builds also run the UI checks.

## Original project

This fork is based on [Honor PC Helper by Wintego](https://github.com/Wintego/Honor-PC-Helper). The link below supports the original author.

[![Support me on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/wintego)

---

Not affiliated with, endorsed by or supported by HONOR. HONOR and MagicBook are trademarks of their respective owners.
