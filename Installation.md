## Requirements

- DCS World
- DCS-BIOS [v0.11.6](https://github.com/DCS-Skunkworks/dcs-bios/releases/tag/v0.11.6) or later
  - **F-14B:** a [nightly build](https://github.com/DCS-Skunkworks/dcs-bios/releases/tag/latest) dated after 2026-08-22 is recommended — the latest F-14B
    changes landed after v0.11.6 was cut.
- .NET 8.0 runtime

At least one of these devices:
- Winctrl CDU hardware (MCDU / PFP3N / PFP7 / PFP4)
- Winctrl FCU and EFIS (tested with Left EFIS)
- Winctrl PAP3 (or PAP3Mag)
- Winctrl AGP32 Metal

## DCS-BIOS Setup

1. **Download** DCS-BIOS [v0.11.6](https://github.com/DCS-Skunkworks/dcs-bios/releases/tag/v0.11.6) or later:
   - https://github.com/DCS-Skunkworks/dcs-bios/releases
   - **Flying the F-14B?** Take a [nightly build](https://github.com/DCS-Skunkworks/dcs-bios/releases/tag/latest) dated after 2026-08-22 instead.

2. **Extract** the DCS-BIOS folder to your DCS saved games Scripts directory:
   ```
   %USERPROFILE%\Saved Games\DCS\Scripts\DCS-BIOS\
   ```
   > If you've relocated your Saved Games folder (right-click it > Properties > Location), extract there instead — the app finds it automatically either way.

3. **Configure Export.lua** in your Scripts folder:
   ```lua
   dofile(lfs.writedir() .. [[Scripts\DCS-BIOS\BIOS.lua]])
   ```
   > ⚠️ If you already have an Export.lua file, add the line above instead of overwriting it.

## Application Setup

1. **Download** from the [releases page](https://github.com/landre-cerp/WctrlDcsBiosBridge/releases) and extract to your preferred folder

the app is the .zip file you can find under the Assets of the release.

<img width="713" height="494" alt="image" src="https://github.com/user-attachments/assets/28038278-6d89-49f3-af16-3e5f44865cff" />

2. You can now plug/ unplug you devices while the app is started
3. **Run** `WctrlDcsBiosBridge.exe`
You should see a windows trust warning ( if you don't accpet the app won't launch ) 
On first launch, the app looks for DCS-BIOS under your real Saved Games folder — even if you've relocated it to another drive — and fills in the JSON path automatically. In that case you won't see a Configuration pop-up at all.
4. If it can't find it automatically, the Configuration pop-up opens so you can select the **DCS-BIOS JSON folder** manually — typically at:
   ```
   Saved Games/DCS/Scripts/DCS-BIOS/doc/json
   ```

<img width="467" height="446" alt="image" src="https://github.com/user-attachments/assets/1838d411-7f7a-4b04-b12c-3b119f3113c1" />

once done, click Save

Use the configuration tab to tune it to you needs. 
- choose a theme using the icon  [ dark / Light / System / Dcs ] 
- decide whether you want auto-start, auto-minimize etc.. 
- choose specific Aircraft options 

<img width="458" height="254" alt="image" src="https://github.com/user-attachments/assets/38a4b005-0883-45e1-99a8-f8f7883fcc5a" />
