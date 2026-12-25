# UH-1H Huey

Radio panel support: VHF AM, UHF, VHF FM, VHF NAV, ADF and IFF are shown on the CDU, and the
Winctrl RMP32 shows and tunes the radio selected on the intercom panel, the ADF and the VHF NAV.
The Master Caution light maps to the CDU FAIL LED.

## Supported devices

| Device | What it shows |
|--------|---------------|
| CDU (MCDU / PFP3N / PFP7 / PFP4) | Radio panel (VHF AM, UHF, VHF FM, VHF NAV, ADF, IFF) |
| RMP32 | Active and standby frequency of the selected radio, ADF |

## CDU display

The page lists each radio with its frequency and status, plus the IFF transponder:

- **VHF AM** (AN/ARC-134)
- **UHF** (AN/ARC-51)
- **VHF FM** (AN/ARC-131)
- **VHF NAV** (ARN-82)
- **ADF** (ARN-83) — tuned frequency in kHz and mode (ADF, ANT, LOOP)
- **IFF** (AN/APX-72) — master setting and code, the Mode 1 and Mode 3A codes, and the
  reply / test lamps.

Each radio shows **OFF** when its power or mode switch is in the off position.

The UHF line shows the preset channel number (`CH:xx`) when the mode dial is on PRESET,
and the function label (T/R, T/R+G, ADF) next to the frequency.

## RMP32 radio panel

The RMP32 follows the **intercom mode selector** (C-1611/AIC), except while the ADF is shown:

| Selector position | Radio shown |
|-------------------|-------------|
| 1 | VHF FM (AN/ARC-131) |
| 2 | UHF (AN/ARC-51BX) |
| 3 | VHF AM (AN/ARC-134) |
| PVT, INT, 4 | nothing (both displays blank) |

The left display (**ACTIVE**) shows the radio's real frequency, read from DCS-BIOS. The right
display (**STBY**) is kept by the bridge, since the aircraft has no standby frequency: it starts
on the active frequency and each radio keeps its own.

| Control | Action |
|---------|--------|
| Upper ring | Standby frequency by 1 MHz |
| Lower ring | Standby frequency by one channel step (25 kHz VHF AM, 50 kHz UHF and FM) |
| SWAP | Sets the radio to the standby frequency and keeps the old one as the new standby |
| Knob push | Copies the active frequency into the standby |

Tuning stops at the ends of each band: 116.000–149.975 MHz (VHF AM), 225.00–399.95 MHz (UHF)
and 30.00–75.95 MHz (FM). A radio that is off blanks the displays. SWAP on the UHF turns its
three frequency knobs, together and the shorter way round, which takes up to two seconds.

**UHF on PRESET.** Both displays show channels (`CH  7`): either ring steps the standby channel
by one (1 to 20), SWAP turns the preset selector to it and keeps the old channel as the new
standby, and the knob push copies the active channel into the standby.

**While knobs are turning** (UHF or NAV), SWAP is ignored until the radio reaches the new
frequency. A knob push then SWAP stops the knobs where they are.

**ADF key.** Shows the ADF: the frequency in kHz on the left and the mode (ADF, ANT or LOOP) on
the right. The upper ring turns the ADF tuning knob and the lower ring steps the three-position
band switch, stopping at the first and last band.

**NAV key.** Shows the VHF NAV (ARN-82), which tunes like a communication radio: active on the
left, the bridge's standby on the right, upper ring 1 MHz, lower ring 50 kHz, knob push copies
the active into the standby. SWAP turns its two knobs together (up to two seconds); a NAV
switched off blanks the displays.

The ADF and the NAV are shown one at a time, in place of the selected radio, and stay shown while
the intercom selector moves. **ADF** and **NAV** each toggle their own and switch from the
other; pressing the lit one again, or one of the **VHF1 / VHF2 / VHF3** keys, brings back the
radio the selector points at.

The triangle above VHF1, VHF2 and VHF3 shows the selected radio in the selector's order (FM, UHF,
VHF AM), and the one above ADF or NAV lights while that radio is shown. The other keys (HF, AM,
VOR, ILS, GLS, MLS, LOAD) are not used on this aircraft.

## LEDs

| LED | Cockpit source |
|-----|----------------|
| CDU FAIL | Master Caution light |
| RMP32 VHF1 / VHF2 / VHF3 | Intercom selector (FM / UHF / VHF AM) |
| RMP32 NAV | The RMP32 is showing the VHF NAV |
| RMP32 ADF | The RMP32 is showing the ADF |
| RMP32 SEL | The squelch of the UHF or FM shown is on (UHF: squelch switch on ON; FM: CARR or TONE). Never lit for the VHF AM: DCS-BIOS has no squelch switch for it |

## Brightness / lighting

There is no CDU in the real UH-1H cockpit, so the display brightness does not follow any
cockpit control. It starts at **100%** and is adjusted entirely with the physical
**BRT** / **DIM** keys on the CDU hardware (5% steps).

Use the global **"Disable lighting management"** option to stop the bridge from setting the
brightness on load. The keys still work, and the Master Caution still lights the FAIL LED.

## Known limitations

- The **ADF** frequency is worked out from the position of its tuning dial, which is not
  linear and differs per band. The conversion comes from measurements shared by a community
  member and has not been checked against every beacon.
- The ADF cannot be set to an exact frequency from the RMP32: DCS-BIOS only offers relative steps
  for its tuning knob, which has no detents to count, so the RMP32 turns the knob.

## Front panels

No flight data (gear, speed, altitude) is published, so FCU/EFIS, PAP3, and AGP32 panels
stay idle. The RMP32 is the only front panel this aircraft drives.
