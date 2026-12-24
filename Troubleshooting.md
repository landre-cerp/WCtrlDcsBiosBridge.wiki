# Troubleshooting

## Common Issues

**"PLT_CDU_LINE1" does not exist (CH-47 Chinook)**
- Wrong DCS-BIOS version. You need v0.11.7 or later.

**"Connection failed" or CDU not responding**
- Ensure your WinCtrl CDU is properly connected
- Try unplugging and reconnecting the device — the app picks it up on its own, even while the bridge is running, and drops it again when you unplug it
- Check that no other application is using the CDU (SimApp Pro in particular)

**"No data appearing on CDU"**
- Start your aircraft in DCS (data appears after aircraft systems are powered)
- Check that DCS-BIOS is working — use [Bort](https://github.com/DCS-Skunkworks/Bort) to verify
- Verify `Export.lua` is configured correctly

**Aircraft not detected / stuck on "Waiting for DCS…"**
- Make sure an aircraft is loaded in the cockpit and DCS-BIOS is exporting
- Unsupported aircraft are shown in red — the bridge keeps waiting for a supported one
- You do **not** need to restart when switching aircraft

**Start bridge is greyed out**
- No device is connected yet, or the DCS-BIOS JSON folder is not configured
- Plug a CDU in: the button enables itself as soon as one is detected — no restart needed

## Brightness Issues

- **Mismatched brightness:** Use the aircraft's brightness controls first, then adjust the MCDU
- See each aircraft page for aircraft-specific brightness notes

<img width="50%" alt="image" src="https://github.com/user-attachments/assets/1cc6f86f-8fc8-457e-a9fb-11191fcd966d" />

## Logs

All activity is logged to `log.txt` in the same folder as the executable.

Report issues on [GitHub](https://github.com/landre-cerp/WctrlDcsBiosBridge/issues) or on [Discord](https://discord.gg/Td2cGvMhVC).

## Known Limitations

- **Cursor behavior:** May appear erratic during waypoint entry (reflects DCS-BIOS data)
- **Brightness sync:** May not perfectly match aircraft state
- **F-14B(U):** the CDNU page needs DCS-BIOS v0.11.8 or later — see [[Installation]]
- **C-130J:** the CNI-MU display needs the [[Export-Script]]; its lamps do not. The EXEC lamp needs DCS-BIOS v0.11.9 or later
