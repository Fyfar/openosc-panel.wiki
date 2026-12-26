The oscilloscope view shows both channels on a large 10 × 8 division grid, with the device's measurements and their statistics, a spectrum (FFT), reference traces, an XY mode and exports.

On the one-channel ZT702S, CH2 and everything that needs it (XY, MATH, phase and delay) are greyed out. See [[Limitations]].

It has two workspaces: **Trace**, the scope itself, and **Decoder**, the protocol decoder (see [Decoder](#decoder)). Everything else on this page is about Trace.

## Toolbar

| Button | What it does |
|---|---|
| Y-T / XY | Switches the plot between voltage over time and one signal against another. See [XY mode](#xy-mode). |
| Run / Stop | Starts or freezes the capture. |
| Single | Waits for one trigger, captures, then stops. |
| Force | Triggers right away. It only shows while the scope is waiting for a trigger. |
| Auto | Runs the device's Auto Setup. |
| Cursors | Off, Time, Level or Both. Drag the lines on the plot to read time and voltage differences. |
| FFT | Opens the spectrum under the trace. |
| Dots / Lines | Only in XY: draws each point alone, or joins them. |
| Export | **CSV** saves the whole capture, not only what's on screen. **PulseView (.sr)** saves it as a sigrok session for PulseView and sigrok-cli. **PNG** saves a picture of the trace with its settings, main readings and cursor values. Long captures make big files. |
| MATH | Opens the MATH menu. See [MATH](#math). |
| History | **Persistence** keeps old traces fading on screen, **Clear frame history** forgets the stored frames, and **References** stores a trace as R1 or R2. See [Frame history and persistence](#frame-history-and-persistence) and [References](#references). |

## Keyboard shortcuts

You can run the scope from the keyboard and keep both hands near the probes:

| Key | What it does |
|---|---|
| Space | Run / Stop |
| S | Single |
| ← / → | Time per division down / up |
| ↓ / ↑ | Volts per division down / up, on the chosen channel |
| 1 / 2 | Chooses CH1 or CH2 for the arrow keys |
| , / . | Stopped: an older / newer frame from the history |
| Home / End | Stopped: the oldest frame kept / back to the last one |

The keyboard icon in the toolbar lists them too. The keys do nothing while you type in a field, while a dialog is open, or when you hold Ctrl, Alt, Shift or Cmd. A focused slider keeps its own arrow keys.

## Settings

The panel on the right has CH1, CH2, Horizontal, Trigger and Acquisition sections. Each section folds down to one line showing its current values.

- **Channels:** on or off, volts per division, DC or AC coupling, probe ratio and offset. Set the probe ratio to match the switch on your probe, or every voltage will be off by that factor.
- **Horizontal:** time per division (10 ns to 20 s), position, and Roll mode for slow time bases.
- **Acquisition:** memory depth, how many points the panel fetches per frame, and the current sample rate. On CH1 alone, interleave can double the sample rate. If you turn it on and it doesn't take effect, the panel says why.
- **Samples** (in Acquisition, OpenOSC 0.23.28 or newer), the same setting as on the meter: **Peak** draws the lowest and highest sample of each point, so no glitch is lost. **HD mean** draws their average, a clean, thin trace of a noisy signal. **Auto** picks between them as the meter does. The channel label shows HD, aHD or aPk when it isn't Peak. HD mean is best over USB; over Wi-Fi it updates a few times a second.

With both channels on, each one gets half the memory and about half the sample rate.

## Scope calibration

⋮ → **Scope calibration** (OpenOSC 0.23.28 or newer) runs the meter's own calibration from the panel. For **gain**, pick a channel and volts per division, enter the reference voltage you'll put on the probe tip (a cell only offers *Calibrate* when it fits that range), then follow the steps: ground the tip, apply the reference, review and save. **Hardware zero** does both channels at once with the tip grounded. Each cell shows the error before and after, and what the meter has stored (*factory* for a range never calibrated). The live view pauses while the dialog is open.

Calibrating the ranges you use makes Bode and impedance more accurate, and the curve tracer's current too.

## Trigger

You can trigger on an **Edge**, a **Pulse** of a certain width, a **Runt** (a pulse that doesn't reach full height), or a **Rise/fall** time. The last three need OpenOSC 0.21.19 or newer. A **Video** trigger set on the meter shows in the panel but can only be changed on the meter; picking another type leaves it.

- **Sweep:** Auto shows something even without a trigger, Normal shows only triggered captures, and Single captures once.
- **Level:** Edge and Pulse have one level. Runt and Rise/fall have a high and a low level, and the one that decides is marked "(trigger)".
- **Time limits:** type them the way you'd say them, like `50us`, `1.5 ms` or `200n`. The note under the field shows the finest step at the current sample rate. The scope counts whole samples inside one capture, so a time shorter than one sample or longer than the capture can never match. The panel refuses those and tells you which way to change the time per division.
- **Trigger 50 %** puts the level in the middle of the signal and the trigger point in the middle of the screen. **Center trigger** only moves the trigger point.

Pulse, Runt and Rise/fall can miss a rare bad pulse among many good ones, because the scope needs a moment to get ready again after each check. To see only the pulses that match, use Normal or Single rather than Auto.

## Measurements

Below the trace is a table of readouts, one row per readout with its **Current**, **Min**, **Max**, **Mean**, **σ** and **n** (how many records it counted). By default it shows the device's own set: frequency, amplitude, Vpp and duty for each channel. Rows of a channel that is off are hidden.

**Measure** opens the readouts as tiles with their live values. Pick CH1, CH2 or MATH in the tabs, then tap up to 8: frequency, period, Vpp, amplitude, top, base, max, min, mean, RMS, AC RMS, duty cycle, edge count, rise time, the +Width and −Width of pulses, and CH2's phase and delay against CH1. MATH has Vpp, mean and RMS. Your choice is remembered. On OpenOSC 0.21.9 and newer the device itself measures most of them, so they match its screen.

- **Markers:** tap a readout's row to show on the trace where it was measured: a dashed line for a level, the 10 % and 90 % points for rise time, the edges for a width. Tap again to hide them. Rows that have markers show a small crosshair.
- **Statistics** count each new record once. A stopped scope is measured once. They start over when you press **Reset**, change a scope setting (Run, Stop and Single excepted), or switch between Y-T and XY.
- Readings the device couldn't make are left out, and so are level readings while the signal clips. **n** then shows `kept/all`.
- **+Width** is the time from a rising to a falling edge at 50 %, **−Width** the other way round. With several pulses on screen you get their mean. A pulse cut off by the edge of the screen isn't counted. Widths come from the trace on screen (up to 1024 points), so a width spanning fewer than 10 points is marked **≈**; use a faster time base for a precise value.
- **Rise time** is 10 to 90 %. An edge cut off by the screen edge reads `—`.
- **FC** is the device's hardware frequency counter. It counts trigger crossings, so it's only right while the trigger level is inside the signal. It shows the current value only, without statistics, and keeps measuring the live input while the scope is stopped.
- **CLIP** means the signal goes beyond the screen's range. Vpp, max, min, top and RMS then read too low. Increase the volts per division.

## FFT

The FFT shows the spectrum of one channel. It uses every sample on screen, not just the points you see drawn, so it's more detailed than the trace.

- Choose a window (Hann suits most signals), a scale (dBV, dBu, dBFS or linear) and the span.
- The panel reads off the strongest peak's frequency and level. Turn on the A and B markers and drag them to measure differences between two points.
- The finest frequency step is 1 divided by the time on screen. For finer steps, use a slower time base.
- Amber notes tell you when a reading can't be trusted, for example when there are too few periods on screen.
- The spectrum updates about twice a second, and the trace runs a bit slower while the FFT is open.

The scope has no filter against aliasing. A signal faster than half the sample rate shows up at a wrong frequency, and the panel can't tell. To check a peak, change the time base: a real peak stays where it is, and an aliased one moves.

## Frame history and persistence

**Frame history:** the panel keeps the last 100 frames it fetched. While the scope is stopped, the buttons at the bottom left of the plot (or `,` `.` Home End) step back through them. Readouts, MATH, references and the PNG follow the frame shown; statistics, the frequency counter, FFT and the CSV stay on the last capture. Run, Single, Roll and XY go back to live. The history survives volts per division, time base and trigger changes, and clears when a channel is switched on or off, the MATH operation changes, or with **Clear frame history**. These are the frames the panel received, not every capture the device made.

**Persistence** (History → Persistence: 0.25 s to 10 s, or ∞) keeps earlier traces on screen, fading like on the device, brighter where the trace passes more often. It is the panel's own, so the device's setting isn't changed. It clears on any setting change, is off in Roll and hidden in XY.

## MATH

The **MATH** menu adds one trace the panel works out from the samples (OpenOSC 0.21.9 or newer). A greyed-out operation says why.

- **Two channels:** add, subtract, multiply or divide. Where CH2 is too close to 0 V, a division goes to the edge of the plot and stays out of the readouts.
- **One channel** (CH1 or CH2): the **integral**, starting at the left edge of the screen, the **derivative**, or a **moving average** over 2 to 1024 samples.
- **Coupling AC** takes the average on screen out of the result.
- **÷ R** turns CH1 − CH2 into a current. See [Curve tracer](#curve-tracer).

## References

The **References** menu (in History) holds two stored traces: **R1** on CH1's scale and **R2** on CH2's.

- **Freeze CH1 as R1** (or CH2 as R2) copies the trace on screen.
- **Load CSV…** takes back a scope CSV exported from this panel: CH1 goes to R1, CH2 to R2. Other files are refused, and the slots stay as they were.
- Each slot clears on its own.

References are drawn under the live traces, dimmed and dashed in the channel's colour. They follow the volts per division, time base and position, so you can zoom into them. The channel labels and the PNG name them, and XY hides them. They last across reconnects, but not a reload, and are never sent to the device.

## Decoder

The **Decoder** workspace shows the device's protocol decoder. It reads no trace while it's open; Run/Stop, Single, the channels, Horizontal and Trigger are at hand.

On OpenOSC 0.22.12 or newer you set the decoder up in the panel. The protocols are grouped:

| Group | Protocols |
|---|---|
| Serial and buses | UART, I²C, SPI, RS-232, RS-485/422, 1-Wire* |
| Automotive and industrial | LIN, CAN and CAN FD, DMX512, Modbus RTU*, SDI-12*** |
| Drones and RC | MAVLink**, SBUS**, CRSF**, DShot** |
| Chips and debug | MDIO*, SMBus***, SWD***, cJTAG***, I³C*** |
| LEDs, IR and time signals | WS2812*, IR (NEC*, RC-5 and RC-6**), DCF77*** |

\* OpenOSC 0.23.7 or newer, \*\* 0.23.20, \*\*\* 0.24. If the meter lacks a protocol, the panel tells you to update.

Opening the workspace changes nothing on the device. Picking a protocol switches the decoder on and shows its settings, checked against what the device accepts. **Off** switches it off. Leaving the workspace switches the decoder off too.

On older firmware, set it up on the device under *Analyze → Decoder*. The panel then shows its results.

**Events** lists each decoded event with its start time, the time since the previous event (Δt), kind, ID (when the protocol has one), hex and ASCII value, flags and the protocol's own details. Long hex values wrap 16 bytes a line. For WS2812 each LED shows its number and its colour as a swatch and `#RRGGBB`; the filter finds `led 12` or a colour. SBUS, CRSF, Modbus, DShot, DCF77, IR and SWD events show what they mean, like `addr 1 fn 03 Read Holding Registers`, with the raw hex in the tooltip. The device decodes up to 512 events per capture.

- Type in the **filter** field to show only events that contain that text in any column but the start time. Case doesn't matter. **Flagged only** shows just the events with errors or flags. The title says how many events are shown.
- **Table / Text** appears when events carry text. Text joins the events shown into plain lines, like a serial terminal. One click selects it all.
- **CSV** saves the device's own result, every event, whatever the filter shows.

No signal at hand? The generator can play [test signals](Generator#decoder-test-signals) for UART, SBUS and IR.

### Decoder log

The log saves decoded events for as long as you leave it running, for faults that show up a few times a day. It needs desktop Chrome or Edge.

1. Set the decoder up and check that events look right.
2. Press **Start log** and pick a folder. The panel writes one pcapng file per hour, the format Wireshark uses. Times are the PC's, so you can line the log up with a network capture from the same PC. Wireshark shows the events as raw bytes.
3. Keep the tab open and in front, and turn off PC sleep. USB works best. Press **Stop** before you close the tab, because the current hour is only written then.

The meter can't capture while it decodes, so some traffic is missed. The gaps are marked in the file, and the panel shows how much of the time was covered. A busy line is covered less than a quiet one. Two channels (CH1 − CH2) are covered much less than one.

For UART, RS-232 and RS-485 you can turn on **PROFIBUS telegrams**: the log then joins the bytes into telegrams and flags a wrong checksum or end byte. This hasn't been tested on a real PROFIBUS line yet.

## XY mode

XY plots CH2 (up and down) against CH1 (left and right) instead of against time. Use it for Lissajous figures, the curve of a component, or vector art drawn by anything with two analog outputs.

![A clock face drawn in XY mode by an ESP32's two DAC outputs on CH1 and CH2](https://raw.githubusercontent.com/wiki/Fyfar/openosc-panel/images/xy-clock.png)

This clock is an ESP32 driving its two DACs into CH1 and CH2.

- **Turn it on** with **Y-T / XY** in the toolbar. Both channels must be on, and you need OpenOSC 0.21.9 or newer. Turning a channel off goes back to Y-T.
- **Axes:** X and Y each show CH1, CH2 or MATH (CH1 on X and CH2 on Y by default). MATH can't be picked while it's off or slower than 100 ms per division; if it becomes unavailable, the axes go back to CH1 and CH2.
- **Size and position:** the volts per division and offset of the signal on each axis set its size and position. The grid divisions are square in XY, so a circle stays round.
- **Off-centre picture:** a signal that only goes from 0 to 3.3 V, like an ESP32 DAC, sits in one corner. Set each channel's offset to about −1.65 V (DC coupling) to centre it.
- **Time per division** doesn't stretch anything any more. It decides how much time goes into one picture. For vector art, show about one full redraw; for a Lissajous figure, a few periods. With many more periods than that, the figure turns into scribble.
- **Dots or Lines:** Dots draw each point alone, like the beam of an analog scope. Lines join the points, which also draws a line across every jump from one stroke to the next.
- When you switch to XY, the panel sets the sweep to Auto and limits the time base to 100 ms per division, as the device does in its own XY mode.
- Cursors, FFT and references are hidden in XY and come back as you left them in Y-T. The measurements stay.
- Each picture uses 8192 points per channel, taken at the same moments on both channels. It updates a little slower than the normal trace.
- **Reading a point:** hover over the curve (tap it on a touch screen) to read X and Y there, and V ÷ I when one axis is a current. The value is the nearest point averaged with its neighbours in time, which steadies a noisy trace.

The panel draws XY itself. The device's own screen stays in Y-T.

### Curve tracer

The curve tracer plots a component's current against its voltage: a diode's knee, an LED's forward voltage, a resistor's straight line.

**Wiring:** generator output → CH1 → resistor R → CH2 → the part → ground. The scope's ground, both probes' grounds and the generator share one ground.

1. In XY press **Curve trace**. It turns MATH on as **CH1 − CH2 ÷ R** (the current through R, in amperes), sets X to CH2 (the part's voltage) and Y to MATH, puts both channels on DC at the same volts per division, and sets the generator to a 20 Hz triangle over its full range. It never turns the generator output on: if the output is off, a note says so with an **Output on** button.
2. Type the resistor's measured value in MATH's **÷ R** field. The panel remembers it. MATH ÷ R works in Y-T too.
3. Hover the curve to read voltage, current and V ÷ I.

**Limits:**
- The bare generator sweeps one direction only: about 0–2.6 V on the ZT703S, 0 to the set amplitude on the ZT706S. Blue and white LEDs (about 2.7 V and up) need a buffer or amplifier before R. A buffer is otherwise optional and needs no setting.
- Pick R near the part's resistance. The current is the small difference between two large readings, so a small drop across R magnifies any difference between CH1 and CH2.
- Run the meter's Scope **Zero** and **DC Gain** calibration for both channels at the volts per division in use. On the bench, the Zero calibration alone took a 2.2 kΩ reading from 8 % low to 2 % low.
- Read V ÷ I toward the top of the sweep. Near 0 V the current is tiny and the reading jumps.
- Check the scope's input rating and set the probe ratio when an amplifier drives larger voltages.

## What you see on screen

The trace shows the 10 divisions on screen with up to 1024 points per channel (fewer over Wi-Fi and Bluetooth while running). Short glitches stay visible (on OpenOSC 0.21.9 and newer). A stopped capture can be zoomed and panned with the mouse wheel and a drag (cursors off); the CSV contains all of it.

When samples sit more than a pixel apart (fast time bases, or zoomed in), the panel draws the curve between them as the meter does: **Sinc** by default, or **Spline** or **Linear** under *Acquisition → Interpolation*. The Acquisition summary shows the mode when it isn't Sinc. It only changes the picture: measurements, cursors, FFT and exports use the samples themselves. Sinc rings a little at sharp edges, as on the meter.

On OpenOSC 0.23.7 or newer the panel follows the device's *Swap CH1/CH2* display setting, so CH1 is the same channel on both screens. Reconnect after changing it. On older firmware the panel's CH1 and CH2 are the physical inputs.

On the ZT703S, the scope's top sample rate halves while the generator is running, except for a square wave on PWM drive.

The frame counter on the device's screen shows how often the device redraws, not how fast the panel gets data. Use the panel's status bar for that. See [[Why Is It Slow]].
