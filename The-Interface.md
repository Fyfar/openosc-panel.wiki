## The header

The tabs on the left switch between Multimeter, Oscilloscope, Generator and Bode.

Next to them, small badges tell you what's running in the background:

| Badge | Meaning |
|---|---|
| REC (red) | The multimeter is recording. Click it to go back to the multimeter. |
| ARM (amber) | The multimeter is waiting for its start condition. |
| GEN (green) | The generator output is on. It shows the shape and frequency; click it to open the generator. |

On the right side of the header:

| Item | What it does |
|---|---|
| Not isolated | A reminder that USB ground is probe ground. |
| Connected | The model and firmware version. If it says "Re-enumerating…", the device is switching modes. |
| Local / Remote | Remote locks the buttons on the device while you work from the computer. Click again to unlock, or hold MENU on the device. |
| Camera | Takes a picture of the device's own screen, which you can save as PNG. |
| Terminal | A console for typing firmware commands directly. Meant for advanced users; the [OpenOSC wiki](https://github.com/bve/OpenOSC/wiki/SCPI-Reference) lists the commands. It only shows on wide windows. |
| Palette | Colour theme. There are two dark and two light ones, and your choice is remembered. |
| ⋮ | Device info, Reboot to Recovery (the device restarts as a USB drive, for copying files or firmware) and Disconnect. |

## The status bar

The left end of the bar at the bottom shows how fast the panel is updating. The right end shows the panel version; please include it when you report a bug.

## Switching instruments

The device runs either as a scope or as a multimeter, never both. When you pick a tab that needs the other mode, the device disconnects from USB and comes back about a second later. A "Switching instrument profile…" message covers the screen meanwhile.

- The Oscilloscope and Bode tabs use scope mode, and the Multimeter tab uses meter mode. The Generator tab works in either, so it never switches.
- The generator keeps running through a switch.
- A multimeter recording stops when you open the Oscilloscope or Bode tab. It keeps going in the Generator tab.

Switch with the panel's tabs, not the MODE key on the device. The MODE key drops the connection and you'd have to reconnect.

## Changes go both ways

When you change a setting in the panel, the device follows. When you change it with the device's buttons, the panel catches up within a second or two.

Some settings come in fixed steps on the device, such as volts per division, time per division and probe ratio. The panel only offers those steps, because the device refuses values in between.

If the device refuses something, a red message appears at the bottom of the screen saying why. Close it with ×.
