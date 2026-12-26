The Bode tab measures how a circuit responds across frequency: a filter, an amplifier or a network. The panel steps the generator from one frequency to the next and measures gain and phase at each point. The device's own Bode function can't be driven over USB, so the panel runs the sweep itself.

The ZT702S has no Bode: it has no sine and no CH2, so the tab is greyed out.

It has two workspaces: **Sweep**, gain and phase of a circuit, and **Impedance**, the impedance of a single part (see [Impedance](#impedance)). They share the sweep settings, and each keeps its own result.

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

During the sweep, each channel's volts per division adapts to the signal, so small signals in a filter's stopband still get measured properly. From OpenOSC 0.23.30 the meter measures each point itself, from every sample of its capture, and the point is plotted at the frequency you asked for (the generator is within 0.01 % of it). On older firmware the panel measures it and plots it at the frequency found on CH1.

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

If the sweep starts or stops on a slope, f1 or f2 shows a dash with a hint to start lower or stop higher.

**Export** saves a CSV with frequency, gain and phase for every point, or a PNG of the chart as you see it, with the results under it.

## Comparing sweeps

The **References** menu keeps up to two sweeps, **R1** and **R2**, for each workspace. Keep the current sweep, or load a CSV the panel exported. They're drawn as thin lines under the live sweep.

**Normalise to R1** (or R2) shows the sweep minus that reference. Sweep a straight connection first and keep it as R1, then sweep your filter: the cables and probes are taken out of the result. This works in Sweep only.

References survive a reload. So does your last sweep: **Restore last sweep** in the same menu brings it back. The frequency range and points per decade are remembered too.

## How accurate is it?

On a ZT703S without calibration, the gain is within about 0.2 dB and the phase within 0.5° when both channels use the same volts per division. When they use different ranges, which is usual for a filter, the gain can be off by up to 0.5 dB.

You can make it much better by running the device's own gain calibration for the ranges you use, from the panel (⋮ → **Scope calibration**, OpenOSC 0.23.28 or newer) or on the meter (*Scope calibration → Gain*). After that it measured within 0.1 dB down to −40 dB.

Keep in mind:

- The inputs are AC coupled during a sweep, so DC gain can't be measured.
- Readings far below −40 dB, below 1 Hz, and circuits other than simple RC filters haven't been checked yet.
- A very narrow peak can fall between two points. Use more points per decade if you suspect one.

## Limits

The sweep uses a sine only. The top frequency is 223 kHz on the ZT703S (344 kHz on firmware before 0.21.8), and up to 10 MHz on the ZT706S depending on amplitude.

Low frequencies take a long time, about 20 seconds per point at 1 Hz. See [[Why Is It Slow]].

## Impedance

The **Impedance** workspace measures a capacitor, an inductor or a resistor across frequency, like a simple LCR meter that sweeps.

```
generator ──┬── R (known) ──┬── part ── ground
            └── CH1         └── CH2
```

Put a resistor you know in series with the part, CH1 before the resistor, CH2 at the part. Measure the resistor with the multimeter and type that value in **Series R** (1 Ω to 1 MΩ, remembered). A new value recalculates the result without a new sweep.

The chart shows |Z| in ohms and its phase. Under it: the series resonance (where the phase crosses 0°), |Z| there (about the ESR), and how many points are reliable.

Hover a point, or turn on **Cursors A B**, to read the series model there:

- a capacitive point: Rs (the ESR), X, C and D
- an inductive point: Rs, X, L and Q

A capacitor above its self-resonance reads as an inductor: that L is its lead inductance.

**Pick R near the |Z| you expect.** Points above 10 R, or more than 40 dB under CH1, are drawn dimmed. When R is far off, a line under the results suggests a better one, or says to split the sweep when |Z| changes too much for any single R.

**Low losses show as limits.** The two channels differ slightly in gain and phase, and that error lands mostly in Rs. Where the measured loss is smaller than that error, Rs, D and Q read as bounds, like `Rs < 13.9 Ω` or `Q > 27`. At best (R close to |X|) that's about 4 % of |X|; with R far below |Z| it grows quickly. A good film capacitor or a high-Q coil will read as a bound; a worn electrolytic shows its real ESR. The device's gain calibration (*Scope calibration → Gain*, for the ranges you use) tightens these limits and raises the |Z| ceiling below.

**Export** saves a PNG of the chart, or a CSV with every point: |Z|, phase, Rs, X, C, L, whether the point is reliable and whether its loss is above the limit. The series R is in the file name.

Keep in mind:

- The scope input (1 MΩ and about 150 pF on a ×1 probe) sits across the part: above about 100 kΩ you partly measure the probe. ×10 probes help.
- The inputs are AC coupled, so there's no DC resistance point.
- |Z| can't read much above about 59 R, however large the part's impedance is (the ceiling).
- On a ZT703S, a 5.9 mH coil read within 2 % of its value from 100 Hz to 2.4 kHz, and 3 % from an LCR meter's reading at 1 kHz.
