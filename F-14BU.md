# F-14B(U) Tomcat — CDNU

The **F-14B(U)** is the upgraded Tomcat variant, and it is the **[[F-14B]] plus the CDNU**: the RIO CAP page, the Radio + IFF page, the gear lights and the clock all work exactly as they do there. DCS-BIOS' F-14 module has covered this variant since **v0.11.7**.

The **CDNU** comes off the same module, through `RIO_CDNU_LINE1..8`. **No export script needed** — the bridge used to read the CDNU from one, and no longer does.

> ⚠️ The CDNU page needs a [DCS-BIOS nightly](https://github.com/DCS-Skunkworks/dcs-bios/releases/tag/latest) dated **2026-09-11 or later**: those eight rows landed on 2026-09-08, after v0.11.7 was cut. The rest of the aircraft works on v0.11.7.
>
> Full steps in the [repo doc](https://github.com/landre-cerp/WCtrlDcsBiosBridge/blob/main/docs/F-14BU-Setup.md)

## Supported devices

| Device | What it shows |
|--------|---------------|
| CDU (MCDU / PFP3N / PFP7 / PFP4) | CDNU, RIO CAP page, Radio + IFF page |
| AGP32 | Gear position lights (left, nose, right), gear warning, UTC clock, chrono, elapsed time |

## Pages

| Page | Default key | Notes |
|------|-------------|-------|
| CDNU | **Data** — shown on load | 8 rows, mixed case, as the RIO sees them |
| RIO CAP | **PrevPage** | |
| Radio + IFF | **NextPage** | |

All three keys are remappable in the **F-14B / F-14B(U)** section of the Options panel. The RIO CAP and Radio pages are described on the **[[F-14B]]** page — they are the same pages.

## Front panels

Same as the F-14B: the AGP32 shows the gear lights and the clock, and LEDs can be bound like any other aircraft's — [LED mapping](LED-Mapping) binds against the F-14's DCS-BIOS controls, which this variant exports.

## If the CDNU page is empty

`CDNU NOT IN DCS-BIOS` means the installed module does not declare the rows — take a nightly dated 2026-09-11 or later. The rest of the aircraft keeps working meanwhile: the page is disabled, not the listener, and the log says so in one line.

`WAITING FOR CDNU DATA` means the rows are declared but nothing has arrived yet. Check the CDNU is powered in the cockpit.

## Symbols

The CDNU draws its arrows and markers on control codes, which DCS-BIOS swaps for printable stand-ins (`«` `»` `{` `}` `®` `©`) before exporting the row. The bridge turns each one back into a glyph the CDU font carries — the line-select markers, the scroll arrows, the degree sign, and the three scratchpad markers.

All five arrows are drawn by `tools/f14bu-font/build-arrows.py` rather than inherited from the A-10C font, whose heads are wide enough that a left arrow and a right one are hard to tell apart at this size.

The panel only accepts a bitmap under one of the 110 characters its glyph table names, and the horizontal double-headed arrow's own U+2194 is not one of them, so that one lives in a spare slot.
