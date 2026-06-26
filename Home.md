[![Release][release-shield]][release-url]
![License](https://img.shields.io/github/license/landre-cerp/WctrlDcsBiosBridge)
[![Discord][discord-shield]][discord-invite-url]
![Build Status][build-shield]
[![Pre-Release][pre-release-shield]][pre-release-url]

# WctrlDcsBiosBridge

This console application bridges DCS World with some of the WinCtrl hardware, enabling real-time data exchange between the simulator and the physical device.

**Data Flow:** DCS ↔ DCS-BIOS ↔ This App ↔ WinCtrl CDUs (and FCU)

## Quick Start

1. **Install DCS-BIOS** (see [Installation](Installation) for detailed instructions)
2. **Download** from the [releases page][release-url] and extract to your preferred folder
3. **Connect** your WinCtrl CDU before starting the bridge
4. Configure the DCS-BIOS JSON folder
5. **Run** the application
6. **Launch DCS** and load your aircraft — the bridge detects it automatically and starts

## Requirements

- DCS World
- DCS-BIOS [v0.11.4](https://github.com/DCS-Skunkworks/dcs-bios/releases) or later (2026-06-20 Nightly build or later for CH-47F CDU pages)
- .NET 8.0 runtime

At least one of these devices:
- Winctrl CDU hardware (MCDU / PFP3N / PFP7 / PFP4)
- Winctrl FCU and EFIS (tested with Left EFIS)
- Winctrl PAP3 (or PAP3Mag)
- Winctrl AGP32 Metal

## Supported Aircraft

Each aircraft has its own page describing supported devices, CDU display, LEDs, brightness, and any front-panel output.

| Aircraft | CDU | FCU/EFIS | PAP3 | AGP32 |
|----------|-----|----------|------|-------|
| [[A-10C]] | Full CDU pages, CMSP overlay, LEDs | ✓ heading/speed/alt/VS/baro | ✓ | ✓ gear + clock |
| [[AH-64D]] | PLT + CPG EUFD/KU pages | — | — | — |
| [[CH-47F]] | Pilot or co-pilot CDU pages | — | — | — |
| [[F-14B]] | RIO CAP + Radio/IFF pages | — | — | ✓ gear + clock |
| [[F-15E]] | UFC display lines | — | — | — |
| [[F-16C]] | DED / NAV / RWR pages | brightness only | brightness only | ✓ gear |
| [[FA-18C\|FA-18C]] | UFC + IFEI pages | — | — | ✓ gear + flaps + clock |
| [[M-2000C]] | PCN + caution panel | — | — | ✓ gear + clock |
| [[OH-58D]] | Engine/MPD/CMWS/RFI | — | — | ✓ UTC clock |
| [[UH-1H]] | Radio panel | — | — | — |

**Front panels** (FCU/EFIS, PAP3, AGP32) render whatever the active aircraft publishes. The **A-10C** drives the full set (flight data, gear LEDs, and the chrono/UTC/ET clock on the AGP32). The **F-14B** drives the AGP32 gear lights and clock. The **OH-58D** drives the AGP32 UTC clock.

## Installation

### DCS-BIOS Setup

1. **Download** the latest DCS-BIOS release (min v0.11.0, v0.11.4 recommended):
   - https://github.com/DCS-Skunkworks/dcs-bios/releases

2. **Extract** the DCS-BIOS folder to your DCS saved games Scripts directory:
   ```
   %USERPROFILE%\Saved Games\DCS\Scripts\DCS-BIOS\
   ```

3. **Configure Export.lua** in your Scripts folder:
   ```lua
   dofile(lfs.writedir() .. [[Scripts\DCS-BIOS\BIOS.lua]])
   ```
   > ⚠️ If you already have an Export.lua file, add the line above instead of overwriting it.

### Application Setup

1. **Extract** the application files to your chosen directory
2. **Run** `WctrlDcsBiosBridge.exe` — if no `config.json` is found, it creates a default one and shows a dialog to edit it
3. Select the **DCS-BIOS JSON folder** — typically at:
   ```
   Saved Games/DCS/Scripts/DCS-BIOS/doc/json
   ```

<img width="441" height="368" alt="image" src="https://github.com/user-attachments/assets/dca3d830-970d-4741-aeb5-7358658f82f0" />

## Usage

### Automatic Aircraft Detection

You no longer pick the aircraft yourself. While the bridge is running, the CDU shows a **"Waiting for DCS… / Aircraft detection"** screen and watches DCS-BIOS for the loaded module:

- When a **supported** aircraft is loaded, the bridge starts automatically.
- An **unsupported** module is shown in red as **"Not supported"**, and the bridge keeps waiting.
- When you **switch or exit** the aircraft, the bridge resets and returns to the waiting screen — **no restart needed**.

The only manual choice left is the **seat** for the CH-47F when two or more CDUs are connected (see [[CH-47F]]).

### Controls

- **CDU Keys:** Map them in DCS.
- **Seat selection (CH-47F with 2+ CDUs):** when prompted, press the line-select key next to **PILOT** or **COPILOT**.

## Troubleshooting

### Common Issues

**"PLT_CDU_LINE1" does not exist (CH-47 Chinook)**
- Wrong DCS-BIOS version. You need v0.11.0 or later.

**"Connection failed" or CDU not responding**
- Ensure your WinCtrl CDU is properly connected
- Try unplugging and reconnecting the device
- Restart the application (it does not detect devices plugged in after start)
- Check that no other application is using the CDU

**"No data appearing on CDU"**
- Start your aircraft in DCS (data appears after aircraft systems are powered)
- Check that DCS-BIOS is working — use [Bort](https://github.com/DCS-Skunkworks/Bort) to verify
- Verify `Export.lua` is configured correctly

**Aircraft not detected / stuck on "Waiting for DCS…"**
- Make sure an aircraft is loaded in the cockpit and DCS-BIOS is exporting
- Unsupported aircraft are shown in red — the bridge keeps waiting for a supported one
- You do **not** need to restart when switching aircraft

**Start bridge is greyed out**
- You probably launched the app before plugging your devices
- Exit, plug all CDUs, then launch the app again

### Brightness Issues

- **Mismatched brightness:** Use the aircraft's brightness controls first, then adjust the MCDU
- See each aircraft page for aircraft-specific brightness notes

<img width="50%" alt="image" src="https://github.com/user-attachments/assets/1cc6f86f-8fc8-457e-a9fb-11191fcd966d" />

### Logs

All activity is logged to `log.txt` in the same folder as the executable.

Report issues on [GitHub](https://github.com/landre-cerp/WctrlDcsBiosBridge/issues) or on [Discord][discord-invite-url].

## Known Limitations

- **Cursor behavior:** May appear erratic during waypoint entry (reflects DCS-BIOS data)
- **CH-47F support:** Requires DCS-BIOS 0.11.0 or later
- **Brightness sync:** May not perfectly match aircraft state

## Contributing

See [[Contributing]] for guidelines on adding aircraft support, coding conventions, and how to submit a pull request.

## Development

Written in C# targeting .NET 8.0. Uses:
- **DCS-BIOS** for DCS communication
- **ww-devices-dotnet** for WinCtrl hardware interface
- **NLog** for logging

[release-url]: https://github.com/landre-cerp/WctrlDcsBiosBridge/releases
[release-shield]: https://img.shields.io/github/release/landre-cerp/WctrlDcsBiosBridge.svg
[discord-shield]: https://img.shields.io/discord/231115945047883778
[discord-invite-url]: https://discord.gg/Td2cGvMhVC
[build-shield]: https://img.shields.io/github/actions/workflow/status/landre-cerp/WctrlDcsBiosBridge/build-on-tag.yml
[pre-release-shield]: https://img.shields.io/github/v/release/landre-cerp/WctrlDcsBiosBridge?include_prereleases&sort=semver
[pre-release-url]: https://github.com/landre-cerp/WctrlDcsBiosBridge/releases
