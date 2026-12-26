[![Release][release-shield]][release-url]
![License](https://img.shields.io/github/license/landre-cerp/WctrlDcsBiosBridge)
[![Discord][discord-shield]][discord-invite-url]
![Build Status][build-shield]
[![Pre-Release][pre-release-shield]][pre-release-url]


This application bridges DCS World with some of the WinCtrl hardware, enabling real-time data exchange between the simulator and the physical device.

**Data Flow:** DCS ↔ DCS-BIOS ↔ This App ↔ WinCtrl CDUs (and FCU)
|<img width="1024" height="201" alt="image" src="https://github.com/user-attachments/assets/c60b2630-2136-4332-b6d3-b37ece2b8f16" />

## 🚀 Quick Start

Follow these steps to get your hardware connected:

1.  **Install DCS-BIOS** (See the [Installation](Installation) guide for detailed instructions).
2.  **Download the Bridge** from the [releases page][release-url] and extract it to your preferred folder.
3.  **Connect your hardware** (WinCtrl CDU). You can plug and unplug devices at any time — the app picks them up while it is running.
4.  **Configure DCS-BIOS** (the JSON folder is auto-detected in most cases; point it manually only if it isn't found).
5.  **Run the application**.
6.  **Launch DCS** and load your aircraft. The bridge will automatically detect the module and start the connection.

> Flying the **C-130J**? Its CNI-MU display needs an extra step — see [DCS export script (Lua)](Export-Script).

---

## ✈️ Supported Aircraft

Each aircraft page describes the specific devices, CDU displays, LEDs, and front-panel outputs supported.

| Aircraft | CDU Support | FCU / EFIS | PAP3 | AGP32 | RMP32 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [[A-10C]] | Full CDU pages, CMSP overlay, LEDs | Heading/Speed/Alt/VS/Baro, autopilot mode | Same, without Baro | Gear + Clock | Three radios, ILS |
| [[AH-64D]] | PLT + CPG EUFD/KU pages | — | — | — | Five radios |
| [[C-130J]] | CNI-MU pages ¹, master caution, EXEC | Selected Heading/Speed/Alt ¹, VS, Baro ¹, mode lamps | Same, with the course, without Baro | Gear | — |
| [[CH-47F]] | Pilot or co-pilot CDU pages, master caution | — | — | — | — |
| [[F-14B]] | RIO CAP + Radio/IFF pages | Heading/Speed/Alt/VS/Baro, autopilot | Same, with the course, without Baro | Gear + Clock | Both radios |
| [F-14B(U)](F-14BU) | CDNU ², plus the F-14B's RIO CAP and Radio/IFF pages | As the F-14B | As the F-14B | Gear + Clock | Both radios |
| [[F-15E]] | UFC display lines | — | — | — | — |
| [[F-16C]] | DED / NAV / RWR pages | Heading/Speed/Alt/VS/Baro, autopilot | Same, with the course, without Baro | Gear | Both radios, ILS |
| [[FA-18C\|FA-18C]] | UFC + IFEI pages | Heading/Speed/Alt/VS/Baro, autothrottle | Same, without Baro | Gear + Flaps + Clock | Both radios |
| [[M-2000C]] | PCN + caution panel | Heading/Speed/Alt/VS, autopilot | Same | Gear + Clock | Both radios |
| [[OH-58D]] | Engine/MPD/CMWS/RFI | — | — | UTC clock | — |
| [[UH-1H]] | Radio panel | — | — | — | Radios, NAV, ADF |

¹ DCS-BIOS carries neither the C-130J's CNI-MU **display** nor all its **selected values**, so they come from the [Lua export script](Export-Script). The lamps — the gear lights, the master caution, EXEC, the PAP3 and FCU legends, every LED you bind — come off DCS-BIOS like any other aircraft's.
² The CDNU needs **DCS-BIOS v0.11.8 or later**; see [[Installation]]. The rest of the aircraft works from v0.11.7.

Everything else runs on DCS-BIOS alone. The export script is also able to pre-fill live wind and field elevation on the [[A-10C]] takeoff performance page, where it is a convenience rather than a requirement.

> **Note on Front Panels:** The bridge adapts dynamically. The **A-10C** drives the full set (flight data, gear LEDs, the chrono/UTC/ET clock on the AGP32, and the radios on the RMP32). The **F-14B**, **F-14B(U)** and **M-2000C** drive the PAP3 and the FCU, the AGP32 gear lights and clock, and the RMP32 radio panel. The **F/A-18C** drives the PAP3 and the FCU, the AGP32 and the RMP32, with the flap lights on the AGP32. The **F-16C** drives the PAP3 and the FCU, the AGP32 gear lights and the RMP32 radio panel. The **C-130J** drives the PAP3, the FCU and the AGP32 gear lights. The **OH-58D** drives the AGP32 UTC clock. The **UH-1H** and the **AH-64D** drive the RMP32 radio panel.

> **Knots or Mach:** C/O on the PAP3, or SPD/MACH on the FCU, switches the speed between knots and Mach. The key only changes the display: nothing is sent to DCS.

## 💡 LEDs

Every LED on a front panel or CDU can follow any DCS-BIOS indicator of the aircraft you fly. The FCU/EFIS and PAP3 legends (AP1, CMD A, …) light **only** this way, except on the [[A-10C]], [[C-130J]], [[F-14B]], [F-14B(U)](F-14BU), [[F-16C]], [[FA-18C]] and [[M-2000C]], which light some of them out of the box. See [LED mapping](LED-Mapping).

## 🕹️ Usage

### Automatic Aircraft Detection
You don't need to manually select your aircraft. While the bridge is running, the CDU shows a **"Waiting for DCS… / Aircraft detection"** screen.

- **Supported Aircraft:** The bridge starts automatically as soon as the module is loaded.
- **Unsupported Modules:** Shown in red as **"Not supported"**. The bridge continues to wait.
- **Switching Aircraft:** If you switch or exit the aircraft, the bridge resets and returns to the waiting screen automatically — **no restart needed.**

*The only manual choice left is the **seat**, on the dual-seat aircraft ([[AH-64D]], [[CH-47F]], [[C-130J]]) and only when **two or more CDUs** are connected. With a single CDU there is nothing to pick: the AH-64D and CH-47F follow you from one seat to the other, and the C-130J shows the pilot's CNI-MU.*

### Controls
- **CDU Keys:** Map these in your DCS settings.
- **Seat selection (2+ CDUs):** When prompted, press the line-select key next to **PILOT** or **COPILOT** — the other CDU takes the seat you did not pick.

## 🛠️ Troubleshooting
See [[Troubleshooting]] for common issues, brightness problems, logs, and known limitations.

## 🤝 Contributing
See [[Contributing]] for guidelines on adding aircraft support, coding conventions, and how to submit a pull request.

## 💻 Development
Written in C# targeting .NET 10. Uses:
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
