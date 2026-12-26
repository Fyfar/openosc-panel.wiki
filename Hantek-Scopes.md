The panel also works with the Hantek 2C42, 2C72, 2D42 and 2D72 handheld scopes, as long as they run [hantek2xx2-fw](https://github.com/anarsoul/hantek2xx2-fw). That's an open firmware by anarsoul, separate from both OpenOSC and this panel. Hantek's stock firmware doesn't work.

It has been tested on a real 2C72 by the firmware's author. The 2D72 was checked with the firmware's simulator only. If you have one of the others, [tell us how it runs](https://github.com/Fyfar/openosc-panel/issues/new/choose).

> [!CAUTION]
> Flashing is at your own risk. Back up the scope's whole flash first and keep the file: you need it to go back to the stock firmware.

## Set it up

1. Install a recent build of the firmware by following its [flashing guide](https://github.com/anarsoul/hantek2xx2-fw/blob/main/FLASHING.md). Builds from before 22 December 2026 may not work with the panel.
2. Open the [live app](https://fyfar.github.io/openosc-panel/) in Chrome, Edge, Opera or Firefox 151+ on a desktop.
3. Under USB on the connect screen, turn on **Show all serial ports (other firmware)**. These scopes have no USB ID of their own, so the normal list leaves them out.
4. Click **Connect device** and pick the scope's port.

## What works

| | 2C42, 2C72 | 2D42, 2D72 |
|---|---|---|
| Oscilloscope, FFT, MATH, XY, CSV and PNG export | Yes | Yes |
| Multimeter with logging, statistics and Test | Yes | Yes |
| Generator | Square test signal only, fixed level, always on | Sine, square and ramp, with level and DC offset |
| Bode and impedance | No, they need a sine | Yes |

The scope's own steps are used: 5 ns to 500 s per division, 10 mV to 10 V per division, GND coupling, and a trigger on both edges.

## What doesn't

- The protocol decoder, arbitrary waveforms, scope calibration, Files, and the Samples setting (HD mean) are off. Greyed-out controls say why in their tooltip.
- Edge is the only trigger type.
- The multimeter's digits are rounded to three, because the scope doesn't tell the panel its range. The CSV keeps the full value.

## Try it without a scope

The firmware comes with a [simulator](https://github.com/anarsoul/hantek2xx2-fw/blob/main/SIMULATOR.md) that runs on your computer. Start it, pick **Wi-Fi** on the connect screen and type its address, `ws://127.0.0.1:5025`, in the *Other address* field.

## Where to report a problem

If the scope itself misbehaves with the panel disconnected, report it to [hantek2xx2-fw](https://github.com/anarsoul/hantek2xx2-fw/issues). If it only happens with the panel, [report it here](https://github.com/Fyfar/openosc-panel/issues/new/choose).
