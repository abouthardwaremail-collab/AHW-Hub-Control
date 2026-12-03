# AHW Hub Control

**Windows x64 utility for the RSHTECH RSH-ST10C-6 powered 10-port USB hub.** Developed by [AboutHardware](https://ahw.id.lv).

[Українська](docs/README.uk.md) · [Latviešu](docs/README.lv.md) · English · [Русский](docs/README.ru.md)

## R11 · 3 December 2026

**Public-test candidate** — individual port control, device monitoring, downstream USB topology and optional Windows startup/shutdown profiles.

| Feature | Description |
| --- | --- |
| Power control | ON, OFF, five-second power cycle |
| Monitoring | Independent USB2/USB3 PPPS readback and data connection |
| Device details | Local names, aliases, VID/PID, downstream devices and raw status |
| Automation | Keep / ON / OFF startup and shutdown profiles |
| Privacy | Local configuration, embedded USB IDs, no application telemetry |

## Download and setup

Package: **AHW_HubControl_R11_Windows_x64.zip**. Check [Releases](https://github.com/abouthardwaremail-collab/AHW-Hub-Control/releases) or the [repository files](https://github.com/abouthardwaremail-collab/AHW-Hub-Control/tree/main) for availability. See [R11 notes and SHA-256](docs/R11.md) for verification.

1. Extract the complete package locally.
2. Obtain the original vhfilter.exe from [VirtualHere](https://www.virtualhere.com/node/4352), subject to its own terms. Place it beside AHW_HubControl_R11.exe. The helper is not bundled.
3. Run as administrator. Do not reinstall an existing working filter. Otherwise use Install filter and reboot if required. USB driver changes can disrupt USB devices; have alternative input and a restore point.
4. Connect and power the supported hub. Enable the desired touch switches. Detect hub retries detection.
5. Map external ports once: **P01 = bottom, P10 = top**. Use an empty port or a harmless tester, not active storage or essential input devices. Mapping is saved locally.

Existing R10 users can close R10 and launch R11 with their existing helper and settings. Do not republish profiles merely for the display fix.

## Important limitations

- PPPS ON means controller permission, **not measured 5 V**. Touch OFF can override software ON. Actual voltage, current and touch state are not measured.
- On the tested unit, upstream disconnect restored physical touch-switch settings; R11 does not fix that behavior.
- Nine physical ports responded in earlier tests. P09 (second from top) did not respond despite a successful helper response. Exclude it from automation unless verified on your unit.
- Internal cascade links H1:3 and H2:4 are excluded. External hubs are not direct control targets. Turning off an external port disconnects its attached downstream devices.
- Private VirtualHere readback requires exact matching helper/driver hashes. Failed reads yield Unknown. Other models/revisions are not validated.
- Publish profiles activates the Windows service and may immediately apply the startup profile. Disable profiles stops it. Closing the GUI does not stop published automation. Sleep, hibernation and unexpected power loss are not covered.
- R11 is unsigned. 127 distinct simulation tests passed and the Windows x64 build succeeded; actual R11 Windows GUI/service/electrical tests remain outstanding.

## Documentation and feedback

- [R11 release notes, checksums and build instructions](docs/R11.md)
- [Third-party notices](docs/THIRD_PARTY.md)
- [Report an issue](https://github.com/abouthardwaremail-collab/AHW-Hub-Control/issues/new/choose) — include the hub model, Windows version, port number and observed behavior, removing personal identifiers from logs.

Project license: [MIT](LICENSE) for AboutHardware application code. Third-party components retain their own terms. This is an independent project, not endorsed by RSHTECH, Realtek or VirtualHere.

[Website](https://ahw.id.lv) · [YouTube](https://www.youtube.com/@AboutHardware)
