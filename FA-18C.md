# F/A-18C Hornet

Two CDU pages — the Up-Front Control (UFC) and the IFEI (engine/fuel display) — switchable with the page keys. The AGP32 receives gear position, gear warning, flap position, and clock/timer data. The PAP3 and the FCU show the flight data and the autothrottle. The RMP32 shows and tunes both radios.

## Supported devices

| Device | What it shows |
|--------|---------------|
| CDU (MCDU / PFP3N / PFP7 / PFP4) | UFC scratchpad/options page, IFEI page, Master Caution LED |
| AGP32 | Gear position lights + warning, flap lights, UTC clock, ET, chrono |
| FCU / EFIS, PAP3 | Speed, heading, altitude, vertical speed, autothrottle; altimeter setting on the EFIS |
| RMP32 | Preset channel and frequency, or active and standby frequency, of COMM 1 or COMM 2 |

## CDU display

The Hornet uses two pages on the CDU:

- **UFC page** (default) — the up-front controller fields.
- **IFEI page** — engine, fuel, and clock readout. Its colour follows the cockpit lighting
  mode (DAY / NITE / NVG).

Switch pages with the configured keys (defaults: **NextPage** → IFEI, **PrevPage** → UFC).
The page keys are configurable in the options. **Green instead of yellow on UFC and IFEI pages**
replaces the yellow of the UFC title and of the IFEI's NITE / NVG text.

### LED mapping

| CDU LED | DCS indicator |
|---------|---------------|
| FAIL | Master Caution |

## Brightness / lighting

No dedicated brightness control for the CDU; the IFEI colour tracks the cockpit DAY/NITE/NVG switch.

## AGP32

### Gear and warning lights

| AGP32 LED | Meaning |
|-----------|---------|
| Gear 1 (left) green | Left main gear down-and-locked |
| Gear 2 (nose) green | Nose gear down-and-locked |
| Gear 3 (right) green | Right main gear down-and-locked |
| UNLK triangles (all three) + red arrow | Gear handle warning light |

### Flap lights

The F/A-18C has no auto-brake, so the two lower AutoBrk DECEL LEDs are repurposed for flap
position:

| AGP32 LED (A320 label) | F/A-18C meaning |
|------------------------|-----------------|
| AutoBrk LO DECEL | Half flaps |
| AutoBrk MED DECEL | Full flaps |

### Clock displays

Clock and timer data comes from the IFEI:

| AGP32 display | Content |
|---------------|---------|
| Clock (HH:MM:SS) | UTC time |
| ET (MM:SS) | Timer minutes and seconds |
| CHR (HH:MM) | Timer hours and minutes — shown only when timer hours are non-zero |

## RMP32 radio panel

**VHF1** shows COMM 1 and **VHF2** COMM 2; the triangle above the key shows which one the panel is on. The panel starts on COMM 1. What it does depends on the radio's channel knob:

| Channel knob | Left display | Right display | Rings | SWAP |
|--------------|--------------|---------------|-------|------|
| **1** to **20** | Channel (`CH   5`) | Its frequency | Change the channel, one per detent | Nothing |
| **M** (manual) | Active frequency | Standby frequency | Tune the standby: upper ring by 1 MHz, lower ring by 25 kHz | Exchanges the active and standby frequencies |
| **G**, **C**, **S** | Frequency | Blank | Nothing | Nothing |

The **knob push** turns the channel knob to **M**, then back to the last preset channel.

The rings go round from 20 to 1, skipping the G, M, C and S positions the cockpit knob has in between.

The standby frequency is kept by the bridge, one for each radio, and starts on the active frequency. Tuning covers 30.000–87.975, 108.000–173.975 and 225.000–399.975 MHz, the frequencies the UFC accepts.

Both displays are blank, and the rings, SWAP and the knob push do nothing, while the radio is off (volume at zero).

The displays follow the UFC brightness knob (**BRT**).

## PAP3 and FCU

| Window | Shows |
|---|---|
| Speed | Indicated airspeed, from the standby indicator |
| Heading | The aircraft's magnetic heading: DCS-BIOS has no selected one |
| Altitude | The standby altimeter's. It can differ from the HUD's by about 100 ft |
| V/S | Vertical speed, up to 6,000 ft/min |
| EFIS altimeter setting | The standby altimeter's |

The course windows stay blank. C/O on the PAP3, or SPD/MACH on the FCU, switches the speed between knots and Mach. The key only changes the display: nothing is sent to DCS.

**A/T ARM** on the PAP3 and **A/THR** on the FCU light while the HUD shows ATC, the automatic throttle. The autopilot modes stay dark: DCS-BIOS only has them as the UFC's option cues.

The other keys and knobs of both panels do nothing in the bridge: bind them in DCS. A LED you bind yourself in [LED mapping](LED-Mapping) replaces the built-in one.

## Notes

- Page-switch keys can be remapped in the Options panel.
