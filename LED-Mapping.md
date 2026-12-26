# LED mapping

Every LED on a WinCtrl front panel or CDU can follow **any DCS-BIOS indicator** of the aircraft you fly.

Most aircraft already light some of them — the AGP32 gear lights, the CDU's master caution. Those are the **built-in** defaults, and you can see them: open the **LEDs** tab and each row shows the control it already follows, greyed out. Bind something of your own and it takes over that LED; clear the row and the built-in comes back.

The **FCU/EFIS and PAP3 legends** (AP1, CMD A, …) start empty on most aircraft, because nothing in an A-10C means "AP1". They light only once you say what they should follow. Some aircraft are the exception and light part of them out of the box: the [[C-130J]] [most of the PAP3](C-130J#pap3-lamps), the [[A-10C]] [its autopilot mode](A-10C#autopilot-mode), and the [F-14B and F-14B(U)](F-14B#pap3-and-fcu), [F-16C](F-16C#pap3-and-fcu) and [M-2000C](M-2000C#pap3-and-fcu) their autopilot, and the [F/A-18C](FA-18C#pap3-and-fcu) its autothrottle. The dots beside the FCU's heading and altitude are part of its display and cannot be bound.

## Binding a LED

1. Open the **LEDs** tab.
2. Pick the **aircraft** and the **panel**.
3. On the LED you want, start typing in the DCS-BIOS control box — by name (`MASTER_CAUTION`) or by description ("master caution") — and pick from the list.
4. **Restart the bridge.** Bindings are read when the aircraft's listener starts, so the aircraft currently flying is read-only and shows an *in use* badge.

The box lists the module's **indicator lamps** — 95 of the A-10C's controls, 130 of the F-16C's. Tick **Show all integer outputs** to reach everything else: switch positions, selectors, gauges. String outputs (CDU lines, counters) are never listed — there is no on/off to read from them.

A lamp is simply on or off. Bind something with more than two positions and an operator and a value appear beside it, so you can say *lit when the gear lever is ≥ 1*. The operators are `≠`, `=`, `≥` and `≤`; `≠ 0` is the default, the plain "lit whenever it is not zero".

## What wins

A binding you make replaces the built-in behaviour of **that LED, and only that LED**. Bind the AGP32's `GEAR 1 DOWN` to something else and the other gear lights keep working as before.

One built-in can drive several LEDs: a single gear-in-transit warning lights the AGP32's three red UNLK triangles and the lever's red arrow together, which is why those four rows all name the same control.

A built-in can also watch more than one control — the [[F-14B]]'s gear warning lights when any of three OFF lights does, shown as *PLT_GEAR_L_OFF_L +2*. A few are worked out in code instead: the [[M-2000C]] reads its annunciators out of a lighting register, so the row says *built-in, from PCN light register*. Either way you can bind over them.

**Disable Lighting Management** (for SimApp Pro users) only hands the panels' three backlights over to you: your bindings and the built-in defaults keep switching LEDs on and off.

## Panels and their LEDs

| Panel | LEDs |
|---|---|
| FCU / EFIS | LOC, AP1, AP2, A/THR, EXPED, APPR, and FD / LS / CSTR / WPT / VOR.D / NDB / ARPT on each side |
| PAP-3 | N1, SPEED, VNAV, LVL CHG, HDG SEL, LNAV, VOR LOC, APP, ALT HOLD, V/S, CMD A, CWS A, CMD B, CWS B, A/T ARM, FD (L), FD (R) |
| AGP-32 | the three gear DOWN and UNLK lights, GEAR DOWN (red), BRK FAN HOT / ON, the six AUTO BRK lights, TERR ON ND |
| MCDU | FM1, IND, RDY, STATUS, FM2 (the row above the screen), FAIL, MCDU, MENU, FM |
| PFP3N / PFP4 / PFP7 | CALL (DSPY on the PFP4 and PFP7), FAIL, MSG, OFST, EXEC |
| RMP-32 | SEL, and the triangle above VHF1, VHF2, VHF3, LOAD, HF1, HF2, AM, NAV, VOR, ILS, GLS, MLS, ADF |

The RMP-32 lights nothing on most aircraft until you bind it, with a few exceptions. On the **F-14B** and **F-14B(U)**, the VHF1 or VHF2 triangle shows which radio the panel is on: the pilot's ARC-159 or the RIO's ARC-182. The AM triangle is lit while the ARC-182 shown has its AM/FM switch on AM. The [[M-2000C]] does the same for its V/UHF and UHF radios, the [[FA-18C]] for COMM 1 and COMM 2, and the [[F-16C]] for COM 1 and COM 2, plus the ILS triangle while the panel shows the ILS. The [[A-10C]] lights VHF1, VHF2 or VHF3 for its ARC-210, UHF and VHF FM, the ILS triangle, the AM triangle while the ARC-210 is on AM, and the ADF triangle while the UHF or the VHF FM it shows is in ADF. On the **UH-1H**, the VHF1, VHF2 and VHF3 triangles show which radio the intercom selector points at (FM, UHF and VHF AM, in the selector's order), and the ADF or NAV triangle lights while the panel shows that radio. On the [[AH-64D]], the VHF1, VHF2, VHF3, HF1 or HF2 triangle shows which radio the panel is on: VHF, UHF, FM1, FM2 or HF. On the **A-10C**, **AH-64D**, **F-14B**, **F-14B(U)** and **UH-1H**, SEL is lit while the squelch of the radio shown is on. The UH-1H's VHF AM never lights it: DCS-BIOS has no squelch switch for that radio.

The editor lists the MCDU and the PFPs together, under **MCDU / PFP**; the lamps only a PFP carries are tagged *(PFP)*. The PDC-3 has no LEDs of its own. RDY and EXEC are not on the same hardware — RDY is an MCDU lamp, EXEC a PFP one — and a panel ignores a LED it does not carry, so binding both is how one signal reaches either panel.

Every aircraft in the list can be configured, the [[C-130J]] and the [F-14B(U)](F-14BU) included — DCS-BIOS carries controls for both, the F-14B(U)'s being the F-14's. The C-130J is the only one whose **display** still comes from the [live data export](Export-Script). Its EXEC lamp comes off DCS-BIOS (v0.11.9 or later) and drives EXEC and RDY both.

## Sharing your bindings

Bindings live in `ledmappings.json`, next to the executable and apart from `useroptions.json`, so a mapping can be shared as it stands — post the file, drop it in, restart.

Only your own bindings are stored. The built-in defaults ship with the app, so an aircraft whose defaults are fixed or extended in a later release picks them up without you touching the file.

A file written for an older release still loads: entries naming an aircraft, LED or control that no longer exists are skipped with a line in `log.txt`, and everything else is applied. **That compatibility runs one way only** — a file this release writes is refused by an older build of the app.

The file's format, field by field: [LED mapping](https://github.com/landre-cerp/WCtrlDcsBiosBridge/blob/main/docs/LED-Mapping.md#the-file) in the repo.
