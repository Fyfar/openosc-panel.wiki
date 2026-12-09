The Bode tab measures how a circuit responds across frequency: a filter, an amplifier or a network. The panel steps the generator from one frequency to the next and measures gain and phase at each point. The device's own Bode function can't be driven over USB, so the panel runs the sweep itself.

The ZT702S has no Bode: it has no sine and no CH2, so the tab is greyed out.

## Wiring

```
generator ──┬── circuit input ── circuit ── circuit output ── CH2
            └── CH1
```

Gain is CH2 divided by CH1, and phase is the difference between them. CH1 measures what really goes into the circuit, so the generator level doesn't have to be exact. Connect the grounds of the generator, the circuit and both probes together.

## Running a sweep

Choose the start frequency, the stop frequency and how many points to measure per decade. The highest frequency the device allows is marked "(max)" in the list. The estimated time shows before you start.

**Custom** lets you type any start and stop frequency and a total number of points (25 to 200) instead. Use it for a narrow span around a resonance, where you need many points close together. Going back to **Presets** widens the range to the nearest list values.

When the sweep starts, the panel sets up the scope and generator itself, so it doesn't matter what you left them on. When it ends, your previous scope and generator settings come back.

During the sweep, each channel's volts per division adapts to the signal, so small signals in a filter's stopband still get measured properly. Each point is plotted at the frequency actually measured on CH1.

While the sweep runs, the instrument tabs and ⋮ → **Files** are greyed out. The sweep needs the device to itself until it has restored your settings.

A lost reply is retried instead of ending the sweep. After a short Wi-Fi drop the sweep waits for the panel to reconnect to the same meter, then carries on. If Wi-Fi stays down too long, the sweep ends and the generator is left on; turn it off in the Generator tab.

**Stop sweep** finishes the current point first, then restores the device. Points at 10 Hz or below take a while, and a line under the progress bar shows how long the current one has been running.

## Reading the results

The chart shows gain in dB and phase in degrees against frequency. Move the mouse over it to see a point's values, or drag across it to zoom in.

Under the chart you'll find:

- the peak (or the notch, for a band-stop circuit)
- the −3 dB corner frequencies and the bandwidth
- gain margin and phase margin
- the roll-off over the last decade, in dB per decade

The −3 dB points are measured from the flat part of the response when the sweep includes one, and from the peak otherwise. The label tells you which. Gain and phase margins assume you're measuring an open-loop gain.

Turn on **Cursors A B** to place two lines on the chart. Drag them (they snap to measured points) to read the frequency, gain and phase at each one, and the difference B − A in hertz, dB and degrees.

**Export CSV** saves frequency, gain and phase for every point. Do this before you reload, because results aren't kept. The frequency range and points per decade are remembered.

## How accurate is it?

On a ZT703S without calibration, the gain is within about 0.2 dB and the phase within 0.5° when both channels use the same volts per division. When they use different ranges, which is usual for a filter, the gain can be off by up to 0.5 dB.

You can make it much better by running the device's own gain calibration (*Scope calibration → Gain*) for the ranges you use. After that it measured within 0.1 dB down to −40 dB.

Keep in mind:

- The inputs are AC coupled during a sweep, so DC gain can't be measured.
- Readings far below −40 dB, below 1 Hz, and circuits other than simple RC filters haven't been checked yet.
- A very narrow peak can fall between two points. Use more points per decade if you suspect one.

## Limits

The sweep uses a sine only. The top frequency is 223 kHz on the ZT703S (344 kHz on firmware before 0.21.8), and up to 10 MHz on the ZT706S depending on amplitude.

Low frequencies take a long time, about 20 seconds per point at 1 Hz. See [[Why Is It Slow]].
