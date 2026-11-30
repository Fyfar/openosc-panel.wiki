This page lists what the panel can't do, so you can tell a known gap from a bug. The panel is still growing, and items disappear from here as they get done.

## In general

- You need a desktop browser that can talk to serial devices: Chrome, Edge, Opera or Firefox 151+. Safari and iPhones/iPads can't. Android hasn't been tested.
- One device per tab, and one tab per device.
- The scope and the multimeter never run at the same time.
- The USB port isn't isolated from the probes.
- A reload keeps your colour theme, one multimeter recording and some view settings ([which ones](The-Interface#what-a-reload-keeps)). Scope captures, Bode results and the thermocouple junction temperature are lost.
- The downloaded single-file version doesn't update itself.
- The command console only shows on wide windows, and the layout isn't designed for phones.
- Files can only list and download. Deleting, renaming and uploading are left out on purpose.
- The panel never uploads firmware or restarts the device into Recovery, and the console blocks those commands.

## Oscilloscope

- You can't zoom into the part of a capture that's off screen. The CSV export has all of it.
- There's no maths channel, reference waveform or persistence display.
- XY mode has no cursors, persistence or zoom, and no readings taken from the picture itself.
- Bandwidth limit, channel invert and the device's display settings can't be changed from the panel.
- Pulse, Runt and Rise/fall triggers can miss a rare event among many normal ones.
- The decoder table only shows what the device decoded. You set up the protocol on the device, and there's no filter or export for the table yet.
- On firmware older than 0.21.9, very short glitches can disappear from the trace.

## FFT

- One channel at a time, updated about twice a second.
- No protection against aliasing: signals faster than half the sample rate show up at the wrong frequency.
- No THD, harmonic list, averaging or peak hold.

## Bode

- Sine only, up to 223 kHz on the ZT703S and 10 MHz on the ZT706S.
- No DC gain, because the inputs are AC coupled during a sweep.
- Slow below 10 Hz: about 20 seconds per point at 1 Hz.
- No averaging and no calibration file.
- Not yet checked far below −40 dB, below 1 Hz, or on circuits other than RC filters.

## Multimeter

- The high-voltage warning can't see through Relative: with REL set on a live 230 V the display shows 0 V and nothing warns.
- On a fixed lower voltage range, `OL` only means "above this range", so it doesn't trigger the high-voltage warning.
- The extra thermocouple types (B, E, J, N, R, S, T) use the junction temperature you type, not the meter's sensor. That value isn't saved across a reload.
- After a restore, the Charge total also counts readings that were taken with Hold or Relative on.

## Generator

- On the ZT706S, switching shapes doesn't lower the amplitude for you. Too high an amplitude turns red and the device refuses it.
- The real output frequency can differ slightly from the one shown.

## ZT706S

Nobody has tried the panel on a real ZT706S yet. It's built to the firmware's specifications and should work, but expect rough edges. If you own one, [please report](https://github.com/Fyfar/openosc-panel/issues/new/choose) what works and what doesn't.
