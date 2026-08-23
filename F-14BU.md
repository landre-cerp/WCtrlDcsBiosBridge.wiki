# F-14B(U) Tomcat — CDNU

The **F-14B(U)** is the upgraded Tomcat variant, and DCS-BIOS carries **no module for it**. Everything it shows comes from the [Lua export script](Export-Script), which reads the CDNU straight from the cockpit and sends it over UDP.

> ⚠️ Requires the export script. Take the script and the app from the **same release** — a mismatched script is ignored and the page stays empty.
>
> Setup: [DCS export script (Lua)](Export-Script) · full steps in the [repo doc](https://github.com/landre-cerp/WCtrlDcsBiosBridge/blob/main/docs/F-14BU-Setup.md)

## Supported devices

| Device | What it shows |
|--------|---------------|
| CDU (MCDU / PFP3N / PFP7 / PFP4) | The CDNU |

## What the F-14B(U) shows

**The CDNU, and nothing else.** While this variant is loaded, no F-14 data reaches the bridge through DCS-BIOS at all: no gear lights, no clock, no RIO CAP page, no radio page.

Those remain available on the plain **[[F-14B]]**, which DCS-BIOS does support — the two variants are genuinely different setups, not two views of the same one.

## Front panels

The FCU/EFIS, PAP3 and AGP32 stay idle. LEDs cannot be bound either: [LED mapping](LED-Mapping) binds DCS-BIOS controls, and there are none for this variant.

## If the page stays empty

It reads `WAITING FOR CDNU DATA` when the socket is up but nothing is arriving. Check that the `Export.lua` line went into the DCS install you actually fly, and that DCS has been restarted since.

More symptoms and the two log files to check: [When nothing shows up](Export-Script#when-nothing-shows-up).

## Also from the same script

The export script pre-fills live wind and field elevation on the [[A-10C]] takeoff performance page. Values you type over are left alone.
