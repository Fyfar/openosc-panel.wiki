This page lists what the panel can't do, so you can tell a known gap from a bug. The panel is still growing, and items disappear from here as they get done.

## In general

- Over USB you need a desktop browser that can talk to serial devices: Chrome, Edge, Opera or Firefox 151+. Safari and iPhones/iPads can't. Android hasn't been tested. Over Wi-Fi any browser works.
- Wi-Fi is slower and less precise than USB (see [[Why Is It Slow]]), and the module takes one wireless client at a time.
- Bluetooth needs OpenOSC 0.23.20 or newer on the Wireless Module. On iPhone and iPad it works only in the Bluefy browser (Safari has no Bluetooth). Older module firmware answers only the first connection after pairing. Like Wi-Fi, it is slower than USB.
- One device per tab, and one tab per device.
- The scope and the multimeter never run at the same time.
- The USB port isn't isolated from the probes.
- A reload keeps your colour theme, one multimeter recording and some view settings ([which ones](The-Interface#what-a-reload-keeps)), your last Bode sweep and its references. Scope captures, reference traces and the Test batch are lost.
- The downloaded single-file version doesn't update itself.
- The panel opens on phones, but the layout is made for bigger screens.
- Files can only list and download. Deleting, renaming and uploading are left out on purpose.
- The panel never uploads firmware or restarts the device into Recovery, and the console blocks those commands.

## Oscilloscope

- Only a stopped capture can be zoomed. When zoomed in to a few samples, the gaps at the very edges of the screen are drawn with Spline or Linear where the meter draws Sinc.
- One MATH trace at a time. Two reference traces at most, and they don't survive a reload.
- XY mode has no cursors, persistence, frame history or zoom. Its only reading is the value at the pointer.
- The curve tracer sweeps one direction only with the bare generator (ZT703S about 0–2.6 V), and its current is only as good as the CH1/CH2 match: about ±30 µA of noise with R = 98 Ω, and a few % on parts much larger than R unless both channels are calibrated.
- Bandwidth limit, channel invert and the device's display settings can't be changed from the panel.
- Measurement markers show for one readout at a time, in Y-T only. Frequency, period, duty, AC RMS, edge count, phase and delay have none.
- Pulse, Runt and Rise/fall triggers can miss a rare event among many normal ones.
- The decoder table only shows what the device decoded, up to 512 events. Setting up the protocol from the panel needs OpenOSC 0.22.12 or newer. There's no decoder lane drawn over the trace.
- The decoder log can't catch everything: the meter doesn't capture while it decodes. A quiet line is covered almost fully and a busy one much less, least of all with a source of CH1 − CH2. It hasn't been tested on a real PROFIBUS line.
- On firmware older than 0.21.9, very short glitches can disappear from the trace.
- HD mean and Auto (*Acquisition → Samples*) update only a few times a second over Wi-Fi. Auto can switch between Peak and HD mean a little apart from the meter's own screen.
- Scope calibration: at 50 mV/div and below the meter often reports the input *unstable* when the run is started from the panel.

## FFT

- One channel at a time, updated about twice a second.
- No protection against aliasing: signals faster than half the sample rate show up at the wrong frequency.
- No averaging or peak hold. THD counts harmonics 2 to 10.

## Bode

- Sine only, up to 223 kHz on the ZT703S and 10 MHz on the ZT706S.
- No DC gain, because the inputs are AC coupled during a sweep.
- Slow below 10 Hz: about 20 seconds per point at 1 Hz.
- No averaging. Two references per workspace.
- From OpenOSC 0.23.30, a point whose CH2 is too weak for the meter to measure (about −50 dB and below) is skipped instead of plotted.
- Impedance: no through or open correction and no parallel model. Low ESR, high Q and low D read as limits, not values. Above about 100 kΩ the scope input loads the part.
- Not yet checked far below −40 dB, below 1 Hz, or on circuits other than RC filters.

## Multimeter

- The high-voltage warning can't see through Relative: with REL set on a live 230 V the display shows 0 V and nothing warns.
- On a fixed lower voltage range, `OL` only means "above this range", so it doesn't trigger the high-voltage warning.
- On firmware older than 0.22.12, the extra thermocouple types (B, E, J, N, R, S, T) use the junction temperature you type, not the meter's. That value isn't saved across a reload.
- The current loop's percentage and scaled value are shown, not recorded: logging and CSV stay in amps.
- The dB rel reference isn't kept across a reload.
- Test (Pass/Fail) works for resistance, diode and capacitance only.
- After a restore, the Charge total also counts readings that were taken with Hold or Relative on.

## Generator

- On the ZT706S, switching shapes doesn't lower the amplitude for you. Too high an amplitude turns red and the device refuses it.
- The real output frequency can differ slightly from the one shown.
- Arbitrary waveforms are set in raw codes, not volts. Filled pictures need about 100 kS/s or slower.

## ZT702S

The ZT702S / XE-702S has one input and a square-only generator, so these stay on screen, greyed out, with a tooltip saying why: CH2, MATH, XY, interleave, the I²C, SPI and MDIO decoders, decoder sources other than CH1, the phase and delay readouts, every generator shape but Square, the Arbitrary workspace, and the Bode tab. The generator puts out a fixed logic level of about 3 V, from 0.1 Hz to 5 MHz. Memory depth goes up to 32K. Loading a two-channel CSV as a reference fills R1 only. The port's equivalent-time mode can only be set on the meter.

## ZT706S

A ZT706S owner reported the panel working on their meter. It's tested less than the ZT703S, so if something doesn't work on yours, [please report it](https://github.com/Fyfar/openosc-panel/issues/new/choose).
