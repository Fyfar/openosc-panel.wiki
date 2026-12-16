Most slowness comes from the device, not your computer. Everything travels over a basic USB or Wi-Fi connection, and the firmware answers one request at a time. Here is what to expect and what you can do about it. The figures were measured on a ZT703S.

## The scope

With fast time bases and one channel, the trace updates up to about 25 times a second.

Slow time bases are the biggest factor. At 100 ms per division the screen holds a whole second of signal, so a new picture can't arrive more than once a second, and slower settings often take about twice the time shown on screen. Roll mode lets you watch the signal come in instead of waiting for the whole screen.

The amount of data matters too. Lowering *Points / channel* in the Acquisition section gives more updates per second, and a second channel doubles what has to come over USB. With the FFT open, the trace runs roughly 10 to 25 % slower, and in XY mode about 15 % slower, because each picture has 8192 points per channel. Firmware older than OpenOSC 0.21.9 makes the scope about three times slower, and OpenOSC 0.22.12 or newer makes it faster again.

The frame counter on the device's own screen shows how often the device redraws. A still picture can read 1 or 2 fps even when everything works. The status bar at the bottom of the panel shows the real update rate.

Saving a CSV downloads the whole capture, which can take up to about a second on long captures.

## Wi-Fi

Wi-Fi is slower and less precise than USB, because of the limits of the wireless protocol. Expect roughly 70 % of USB's speed, sometimes less.

- A running trace has up to 320 points per channel instead of 1024 (512 over Bluetooth). A stopped capture and the exports still get the full detail.
- While running, the FFT analyses the middle part of the screen at full rate instead of all of it, and its notes say how much. Stopped, it reads the whole screen, as over USB.
- Bode sweeps are less accurate than over USB on firmware older than 0.23.30. From 0.23.30 they're as accurate.
- Readouts update less often.
- A weak signal causes stalls of a few seconds. With OpenOSC 0.23.7 or newer the status bar shows the signal level and warns when it's weak (see [The Interface](The-Interface#the-status-bar)). Move closer, or raise the Wi-Fi TX power on the meter.
- While the panel's tab is in the background, the scope reads more slowly to leave the link free. Readouts and statistics keep counting.

If the module doesn't answer for about 17 seconds, the panel closes the link and reconnects by itself.

USB still gives the full speed and accuracy the hardware has.

## Switching between scope and multimeter

This takes about a second. The device disconnects from USB and reconnects in its other mode, and nothing can be measured during the switch. The generator tab never needs a switch.

## The multimeter

The meter gives about three readings a second, and that is the meter's own speed. Changing the function can take several seconds while the meter settles.

A background tab keeps recording at full speed. A computer that goes to sleep stops recording.

## Bode sweeps

For each point, the panel waits for the circuit to settle and then captures the signal a few times. Low frequencies need long captures:

| Frequency | Time per point, roughly |
|---|---|
| 1 kHz and up | under a second |
| 10 Hz | a few seconds |
| 1 Hz | about 20 seconds |

From OpenOSC 0.23.30 a point from 100 Hz up takes about 0.25 s over USB: 168 points from 100 Hz to 223 kHz in about 45 seconds.

Every decade lower makes each point about ten times slower, so the lowest decade usually takes most of the sweep. The estimated time before you start is usually close. To save time, start the sweep only as low as you need, and try fewer points per decade for a first look.

## The ZT706S generator

The ZT706S's generator is a separate module, and each change waits for it to confirm: about half a second, sometimes several seconds. Frequency and amplitude changes, and each Bode point, take that long. The ZT703S generator reacts at once.

## Making it faster

- Update to the latest OpenOSC (0.22.12 or newer is the fastest).
- Use USB rather than Wi-Fi when speed matters.
- Use one channel when you can.
- Lower *Points / channel*.
- Close the FFT when you don't need it.
- Use Roll mode for slow signals.
