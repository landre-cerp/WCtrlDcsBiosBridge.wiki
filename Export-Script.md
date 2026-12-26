# DCS export script (Lua)

A small Lua script running inside DCS reads data the bridge cannot get any other way and sends it to the app over UDP. **One aircraft needs it** — the [[C-130J]], for its CNI-MU display and its selected values. On the [[A-10C]] it is a convenience. Every other aircraft runs on DCS-BIOS alone and needs none of this.

> ⚠️ The script and the app talk a **versioned protocol**. Take both from the **same release** — a mismatched script is ignored outright, no data reaches the app, and the page simply stays empty.

## What uses the feed

| Aircraft | What the script provides | Without it |
| --- | --- | --- |
| [[C-130J]] | The whole CNI-MU display — DCS-BIOS carries the aircraft but not that screen — and the [selected values](C-130J#pap3-and-fcu-displays) shown on the PAP3 and the FCU | The CNI-MU page stays empty and the PAP3 and the FCU show the aircraft's own speed, heading and altitude; the lamps and your own LED bindings still work |
| [[A-10C]] | Live wind and field elevation, pre-filled on the TAKEOFF performance page | The pages work; you type wind and elevation in by hand |

The A-10C only needs it as a convenience, and only if you use the performance pages (**Enable Performance Pages** under the A-10C options). Values you type over are left alone — the live feed never overwrites a manual entry.

The [F-14B(U)](F-14BU) used to need this script for its CDNU and **no longer does** — that page now comes off DCS-BIOS.

If you installed the script for it back then, **update it with the app** rather than leaving the old one in place. The version check is all-or-nothing: a script from an earlier release is ignored entirely, which costs you nothing on the F-14B(U) but leaves the C-130J's page empty and the A-10C's wind and elevation unfilled the day you fly them. `log.txt` says so in one line. Removing it works too — nothing else uses it.

## Installing it

The install steps live with the code, because the script ships as a release asset and its protocol is tied to the app version:

### 👉 [Lua export script setup](https://github.com/landre-cerp/WCtrlDcsBiosBridge/blob/main/docs/Export-Script-Setup.md)

That page covers, in order:

1. **Download** — the `wctrl-export-scripts-<version>.zip` asset, from the same release as the app
2. **Extract** — into `%USERPROFILE%\Saved Games\DCS\Scripts\wctrl-export\` (the exact path matters; renaming the folder breaks it)
3. **Chain it from `Export.lua`** — one `dofile` line **added** to the file, never replacing what is there (DCS-BIOS and SRS share it)
4. **Turn it on** — tick **Use DCS live data export** under **GENERAL**, then restart the bridge

It also covers running **DCS on another PC**: the bridge listens on UDP **31090** on every interface and the port is fixed in the app, so the script's `address` is the only value worth changing.

## When nothing shows up

| What you see | What it means |
| --- | --- |
| `LIVE EXPORT DISABLED` (C-130J) | **Use DCS live data export** is not ticked under **GENERAL** |
| `WAITING FOR CNI DATA` (C-130J) | Nothing usable is arriving — the `dofile` line went into an `Export.lua` you are not flying, DCS has not been restarted since, or the script and the app are from different releases (`log.txt` then names both protocol versions) |
| `CNI SCHEMA MISSING` (C-130J) | `Resources\c130j-cni-pages.json` did not ship next to the exe; reinstall rather than copying files around |

Two files tell you which side is at fault:

- `%USERPROFILE%\Saved Games\DCS\Logs\wctrl-export.log` — written on every DCS start. **No file at all** means DCS never loaded the script.
- `dcs.log` — Lua errors mentioning `wctrl-export`.

## Per-aircraft notes

- [C-130J CNI-MU](C-130J)
