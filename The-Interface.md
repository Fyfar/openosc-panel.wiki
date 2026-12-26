## The header

The tabs on the left switch between Multimeter, Oscilloscope, Generator and Bode.

Next to them, small badges tell you what's running in the background:

| Badge | Meaning |
|---|---|
| REC (red) | The multimeter is recording. Click it to go back to the multimeter. |
| ARM (amber) | The multimeter is waiting for its start condition. |
| GEN (green) | The generator output is on. It shows the shape and frequency; click it to open the generator. |

Under the tabs, the Multimeter and the Oscilloscope have a second row of **workspaces**. See [below](#workspaces).

On the right side of the header (in a narrow window some of these shrink to icons, and the model and firmware move to the status bar):

| Item | What it does |
|---|---|
| Not isolated | A reminder that USB ground is probe ground. |
| Connected | The model and firmware version. If it says "Re-enumerating…", the device is switching modes or the panel is reconnecting to it. |
| Local / Remote | Remote locks the buttons on the device while you work from the computer. Click again to unlock, or hold MENU on the device. |
| Camera | Takes a picture of the device's own screen, which you can save as PNG. |
| Terminal | The SCPI console, for typing firmware commands yourself. See [below](#the-scpi-console). |
| Palette | Colour theme and the multimeter's font. See [below](#colour-themes). |
| Globe | The language: English, German, Spanish, French, Italian, Russian, Ukrainian or Simplified Chinese. It starts in your browser's language. |
| ⋮ | **Device info & diagnostics** (sends a few status queries to the console), **Files** (see [below](#files-on-the-device)) and **Disconnect**. |

## Workspaces

A workspace is another way to use the same instrument. Switching between them only changes the screen; the device stays in the same mode.

| Instrument | Workspaces |
|---|---|
| Multimeter | **Live** (the reading, recording and chart) and **Test** (Pass/Fail checks of parts, see [Multimeter](Multimeter#test-passfail)) |
| Oscilloscope | **Trace** (the scope) and **Decoder** (the protocol decoder, see [Oscilloscope](Oscilloscope#decoder)) |
| Generator | **Waveform** (the standard shapes) and **Arbitrary** (your own waveforms, see [Generator](Generator#arbitrary-waveforms)) |
| Bode | **Sweep** (gain and phase) and **Impedance** (one part, see [Bode Plot](Bode-Plot#impedance)) |

The panel remembers which workspace you had open.

## The status bar

The left end of the bar at the bottom shows how fast the panel is updating. The right end shows the panel version; please include it when you report a bug.

Over Wi-Fi with OpenOSC 0.23.7 or newer, the bar also shows the module's signal level, for example `−73 dBm (Fair)`. An amber warning appears above it when the signal drops to −81 dBm or weaker, or when the module takes more than a second to answer. Move closer, or raise the Wi-Fi TX power on the meter. You can hide the warning until the next time the signal gets weak.

## Switching instruments

The device runs either as a scope or as a multimeter, never both. When you pick a tab that needs the other mode, the device disconnects from USB and comes back about a second later. A "Switching instrument profile…" message covers the screen meanwhile.

- The Oscilloscope and Bode tabs use scope mode, and the Multimeter tab uses meter mode. The Generator tab works in either, so it never switches.
- The generator keeps running through a switch.
- A multimeter recording stops when you open the Oscilloscope or Bode tab. It keeps going in the Generator tab.

You can also switch with the MODE key on the device. The device then drops off USB for a moment, and the panel shows "Device re-enumerated, reconnecting…" while it waits up to 5 seconds for it to come back. It reconnects without asking you to pick the port again and opens the view that fits the new mode. The Generator tab stays where it is.

- The panel only reconnects to the same device (same serial number). If you have a second meter plugged in, it's left alone.
- If the device doesn't come back within 5 seconds (cable pulled, device switched off), the panel shows the connect screen and a "Device disconnected" message.
- If the device comes back on firmware older than the panel supports, you get the same firmware question as when you connect.

While a Bode sweep runs or the Files window is open, the tabs are greyed out. Both need the device to themselves until they finish.
- **Disconnect is final.** After you click Disconnect, the panel never reconnects on its own, even if the device reappears a moment later. Click **Connect device** when you want it back.

## Changes go both ways

When you change a setting in the panel, the device follows. When you change it with the device's buttons, the panel catches up within a second or two.

Some settings come in fixed steps on the device, such as volts per division, time per division and probe ratio. The panel only offers those steps, because the device refuses values in between.

If the device refuses something, a red message appears at the bottom of the screen saying why. Close it with ×.

The panel also checks typed values against what the device can actually do. A junction temperature of 500 °C, a trigger value the meter can't read in that function, or a trigger time shorter than one sample is refused with a short note saying why, and the old value stays.

## Files on the device

⋮ → **Files** lists what the device has saved in its folders: **SCREENSHOTS**, **LOGS**, **CAPTURES**, **DECODE** and **FRA**. Pick a folder tab to see each file with its size, and click **Download** to save it on your computer. Compressed files (`.gz`, such as scope captures) are unpacked as they download, so you get a plain `.csv`. **Refresh** reads the folder again.

- It needs OpenOSC 0.21.9 or newer. On older firmware the menu item is greyed out and says so.
- The live view pauses while the Files window is open, and carries on when you close it.
- Files can't open during a Bode sweep. The menu item stays greyed out until the sweep has ended and put your settings back.
- If a download fails with "in use on the device", the device itself is using that file (for example its Waveforms menu is open). Close that menu and try again.
- Files is read-only on purpose: there's no delete, rename or upload. Delete files on the device itself.

## The SCPI console

The terminal button in the header opens a console where you can type the firmware's text commands (SCPI) yourself, for example `*IDN?` or `SYST:ERR?`. Queries (with `?`) show the device's answer; for other commands an error appears only if the device reports one. The [OpenOSC SCPI reference](https://github.com/bve/OpenOSC/wiki/SCPI-Reference) lists every command.

It's meant for advanced users. A command typed there goes straight to the device, so it can change settings the panel then picks up.

### Firmware commands are blocked

The panel never touches the device's firmware. It refuses every command that uploads firmware or restarts the device into Recovery (where firmware gets installed): everything under `MMEMory:UPLoad` and `SYSTem:RECovery`. This applies to the console, and to anything else that drives the panel, such as a script or an AI agent working in the browser. A wrong command there could leave the device unable to start.

The check follows the same rules as the device, so a block can't be dodged by spelling: short or long form (`SYST:REC`, `SYSTem:RECovery`), any letter case, a leading colon, or a command chained after `;` (`SYST:MODE?;REC`). A blocked line isn't sent at all, not even its other commands, and the console shows that firmware commands are disabled in this panel.

To update the firmware, use the device and the [OpenOSC installation guide](https://github.com/bve/OpenOSC/wiki/Installation).

## Colour themes

The palette button picks the colour theme for the whole panel, charts included: **Dark** and **Carbon** are dark, **Datasheet** and **Front Panel** are light. The menu stays open so you can compare them. Your choice is remembered, and the connect screen has the same button.

**System** is the default. It follows your computer's dark or light setting (Dark or Datasheet) and changes along with it, for example when your OS switches to dark mode in the evening. Pick any other theme to keep that one.

The same menu sets the font of the multimeter's digits: **Mono** bold, or **Sans**, which is lighter and closer to the meter's own screen.

## What a reload keeps

The browser remembers how you set up the views:

- the colour theme, the multimeter's font and the language
- the open workspace
- the link you connected with last
- the scope's cursor mode, trace interpolation, which sidebar sections are open and which readouts you picked
- the FFT window, scale and span
- the Bode range and points, and the Impedance series R
- your last Bode sweep and the Bode references
- the scope's persistence time
- the MATH input, points, coupling and resistor
- the Test workspace's reference and tolerance for each function
- the multimeter chart's time window and a fixed Y range

Device settings such as volts per division or the generator frequency are never saved in the browser. The device keeps them, and the panel reads them when it connects. The multimeter recording has its own crash protection (see [Multimeter](Multimeter#if-the-browser-crashes)). Scope captures, reference traces and the Test batch are gone after a reload.
