## Honor PC Helper 1.18.1

- The driver window reports HONOR driver and BIOS updates independently of the GitHub check. A slow response from GitHub no longer holds up the driver list or the refresh button.
- The Honor PC Helper row distinguishes a missing stable release from a failed request. It shows the installed version unless a verified newer build is available.
- Refreshing the list cancels the previous application check. A delayed response cannot replace newer results.

To update the Windows x64 preview, exit from the tray and run the new MSI. The installer upgrades version 1.18.0 in place.

## Honor PC Helper 1.18.0

This build combines the reliability fixes and control center changes for the Asofwar fork. It targets Windows 10 and 11 x64.

- Left-click the tray icon to open the control center or start `HonorPCHelper.exe --panel`. Right-click for the original quick menu.
- Monitor CPU and battery temperatures, fan speeds and battery power for the last five minutes. Check battery capacity, wear and cycle count when Windows reports them.
- Set custom charge thresholds on compatible controllers. One-time full charging restores the previous limits on unplug or after 24 hours. A pending restore survives an app restart.
- Choose Work, Gaming, Battery or Night. Switch automatically by power source and time, set refresh rates, configure keyboard lighting and adjust temporary screen warmth.
- Assign actions to F7, F8, F10, F11 and F12. Export and import supported preferences as JSON.
- Manual changes during wake now take priority. Driver scans refresh the installed versions and the serial number stays hidden until requested.
- App updates use stable releases from [Asofwar/Honor-PC-Helper](https://github.com/Asofwar/Honor-PC-Helper/releases). Downloads require a matching GitHub SHA-256 digest, size and file version. Failed replacement or launch attempts trigger rollback.

**Hardware support varies by model.** F8 sends a camera request that a driver may ignore. Cooling settings use the active Windows power plan when available. Direct fan RPM control is unavailable. The verification guide in `tests/README.md` covers the checks that require a real laptop.
