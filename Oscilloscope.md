The oscilloscope view shows both channels on a large 10 × 8 division grid, with the device's measurements, a spectrum (FFT), the protocol decoder and exports.

## Toolbar

| Button | What it does |
|---|---|
| Run / Stop | Starts or freezes the capture. |
| Single | Waits for one trigger, captures, then stops. |
| Force | Triggers right away. It only shows while the scope is waiting for a trigger. |
| Auto | Runs the device's Auto Setup. |
| Cursors | Off, Time, Level or Both. Drag the lines on the plot to read time and voltage differences. |
| FFT | Opens the spectrum under the trace. |
| Decode | Shows the device's protocol decoder results as a table. |
| CSV | Saves the whole capture, not only what's on screen. Long captures make big files. |
| PNG | Saves a picture of the trace with its settings and main readings. |

## Settings

The panel on the right has CH1, CH2, Horizontal, Trigger and Acquisition sections. Each section folds down to one line showing its current values.

- **Channels:** on or off, volts per division, DC or AC coupling, probe ratio and offset. Set the probe ratio to match the switch on your probe, or every voltage will be off by that factor.
- **Horizontal:** time per division (10 ns to 20 s), position, and Roll mode for slow time bases.
- **Acquisition:** memory depth, how many points the panel fetches per frame, and the current sample rate. On CH1 alone, interleave can double the sample rate. If you turn it on and it doesn't take effect, the panel says why.

With both channels on, each one gets half the memory and about half the sample rate.

## Trigger

You can trigger on an **Edge**, a **Pulse** of a certain width, a **Runt** (a pulse that doesn't reach full height), or a **Rise/fall** time. The last three need OpenOSC 0.21.19 or newer.

- **Sweep:** Auto shows something even without a trigger, Normal shows only triggered captures, and Single captures once.
- **Level:** Edge and Pulse have one level. Runt and Rise/fall have a high and a low level, and the one that decides is marked "(trigger)".
- **Time limits:** type them the way you'd say them, like `50us`, `1.5 ms` or `200n`. The note under the field shows the finest step at the current sample rate.
- **Trigger 50 %** puts the level in the middle of the signal and the trigger point in the middle of the screen. **Center trigger** only moves the trigger point.

Pulse, Runt and Rise/fall can miss a rare bad pulse among many good ones, because the scope needs a moment to get ready again after each check. To see only the pulses that match, use Normal or Single rather than Auto.

## Measurements

Below the trace you get frequency, period, Vpp, amplitude, top, base, max, min, mean, RMS, AC RMS, duty cycle, edge count and rise time. On OpenOSC 0.21.9 and newer the device itself measures them, so they match its screen.

- **FC** is the device's hardware frequency counter. It counts trigger crossings, so it's only right while the trigger level is inside the signal.
- **CLIP** means the signal goes beyond the screen's range. Vpp, max, min, top and RMS then read too low. Increase the volts per division.

## FFT

The FFT shows the spectrum of one channel. It uses every sample on screen, not just the points you see drawn, so it's more detailed than the trace.

- Choose a window (Hann suits most signals), a scale (dBV, dBFS or linear) and the span.
- The panel reads off the strongest peak's frequency and level. Turn on the A and B markers and drag them to measure differences between two points.
- The finest frequency step is 1 divided by the time on screen. For finer steps, use a slower time base.
- Amber notes tell you when a reading can't be trusted, for example when there are too few periods on screen.
- The spectrum updates about twice a second, and the trace runs a bit slower while the FFT is open.

The scope has no filter against aliasing. A signal faster than half the sample rate shows up at a wrong frequency, and the panel can't tell. To check a peak, change the time base: a real peak stays where it is, and an aliased one moves.

## Decode

Set up the decoder on the device first, under *Analyze → Decoder*. It supports UART, RS-232, RS-485, DMX512, I2C, SPI, LIN and CAN. Then press **Decode** in the panel. The table lists each decoded event with its time, type, hex and ASCII value, and any errors. The device decodes up to 512 events per capture.

## What you see on screen

The trace shows the 10 divisions on screen with up to 1024 points per channel. Short glitches stay visible (on OpenOSC 0.21.9 and newer). You can't zoom into the rest of the capture in the panel, but the CSV contains all of it.

The CH1 and CH2 in the panel are the physical inputs. The device's *Swap CH1/CH2* display setting only changes the labels on its own screen.

On the ZT703S, the scope's top sample rate halves while the generator is running, except for a square wave on PWM drive.

The frame counter on the device's screen shows how often the device redraws, not how fast the panel gets data. Use the panel's status bar for that. See [[Why Is It Slow]].
