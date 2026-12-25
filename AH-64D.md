# AH-64D Apache

Dual-seat support: both the **Pilot (PLT)** and **Co-Pilot Gunner (CPG)** EUFD and
keyboard unit (KU) pages are mirrored to the CDU. Both pages are always tracked via
DCS-BIOS regardless of which seat is active. The RMP32 shows and tunes the five radios.

## Supported devices

| Device | What it shows |
|--------|---------------|
| CDU (MCDU / PFP3N / PFP7 / PFP4) | PLT or CPG EUFD status/frequency block, keyboard (KU) line, status LEDs |
| RMP32 | Active and standby frequency of the VHF, UHF, FM1, FM2 or HF radio |

## CDU pages

Both the PLT and CPG pages share the same layout:

- **Top status block** — the upper EUFD status lines (caution/advisory area).
- **Frequency block** — the radio/preset rows from the lower EUFD.
- **Keyboard line** — the KU scratchpad shown under a `- Keyboard -` separator.

EUFD glyphs (cursor blocks and arrows) are translated to readable characters so each page
looks close to the in-cockpit display.

### LED mapping

| CDU LED | DCS indicator |
|---------|---------------|
| FAIL | Master Caution (pilot) |
| IND | Master Warning (pilot) |

## Single vs Multiple CDUs

### Single CDU Setup
If you only have **1 CDU connected**, there is nothing to choose. The application will:
- Start automatically as soon as the AH-64D is detected (no seat prompt)
- Follow you: the CDU switches between the PLT and CPG page as you change seat in DCS

### Multiple CDU Setup
If you have **2 or more CDUs connected**, the application will:
- Show a **"Select your seat"** screen on each CDU once the AH-64D is detected
- Assign the opposite seat to the remaining CDU(s) automatically as soon as one CDU picks a seat
- Keep each CDU fixed to its selected role (PLT or CPG) without automatic switching

No configuration is needed — the behavior is entirely automatic based on detection at startup.

## RMP32 radio panel

One key for each radio, in the EUFD's order. The triangle above the key shows which one the panel is on. The panel starts on **VHF1**.

| Key | Radio | Tuning range |
|-----|-------|--------------|
| **VHF1** | VHF AM (ARC-186) | 108.000–151.975 MHz |
| **VHF2** | UHF (ARC-164) | 225.000–399.975 MHz |
| **VHF3** | FM1 (ARC-201D) | 30.000–87.975 MHz |
| **HF1** | FM2 (ARC-201D) | 30.000–87.975 MHz |
| **HF2** | HF (ARC-220) | 2.000–29.999 MHz |

The keys pick the radio shown on the panel, not the one you transmit on: that stays on the RTS rocker.

| Control | Action |
|---------|--------|
| Upper ring | Standby frequency by 1 MHz |
| Lower ring | Standby frequency by 25 kHz, or 1 kHz on the HF |
| SWAP | Sets the radio to the standby frequency; the EUFD then puts the old one in standby |
| Knob push | Copies the active frequency into the standby |

- The displays show the EUFD's primary and standby frequencies for that radio.
- A standby tuned with the rings stays on the panel until SWAP: DCS-BIOS cannot write the EUFD's own.
- After a SWAP from a preset, the EUFD's standby may be another frequency than the one you left. The panel shows what the EUFD shows.
- The EUFD's preset list hides the standbys: the panel then keeps the last ones.
- As with a frequency typed on the KU, SWAP makes the radio **MAN**: it leaves its preset, and the datalink network that came with it.
- The **SEL** light is lit while the squelch of the radio shown is on (the asterisk on the EUFD).
- Both displays are blank while the EUFD is.
- Changing seat changes the EUFD the panel reads, and its brightness knob; the radios are the same.

The other keys (AM, NAV, VOR, ILS, GLS, MLS, ADF, LOAD) are not used on this aircraft.

## Brightness / lighting

- Each seat's display, backlight, and LED brightness follow that seat's **EUFD brightness** knob.
- Only the **active seat's** brightness knob drives the physical CDU device.
- Use the global **"Disable lighting management"** option to leave brightness to the
  aircraft / SimAppPro.

## Front panels

The RMP32 is the only front panel this aircraft drives: the FCU/EFIS, PAP3 and AGP32 panels stay
idle.
