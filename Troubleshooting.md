## The device isn't in the list

Check these in order:

1. The device runs OpenOSC. The stock firmware doesn't show up.
2. USB is on under *Settings → Files & USB*, and the performance profile is 200/100.
3. The cable carries data. Try another one; many only charge.
4. No other program or tab is using the device. Close serial terminals, the Arduino IDE and other panel tabs.
5. On Linux, your user is in the `dialout` group (log out and back in after adding it).
6. The device isn't in Recovery mode (where it shows up as a USB drive). Restart it normally.

## "Web Serial is unavailable in this browser"

Your browser can't talk to serial devices. Use Chrome, Edge, Opera or Firefox 151 or newer on a desktop or laptop, or connect over Wi-Fi, which works in any browser.

## Wi-Fi doesn't connect

1. **Wi-Fi SCPI** is on under *Settings → Wireless Module* on the meter, and the module is on your network.
2. The meter and the module both run OpenOSC 0.22.19 or newer.
3. No USB session is open, and no other wireless client is connected. The module takes one at a time.
4. If `http://openosc.local/panel/` doesn't open, use the module's IP address instead (`http://192.168.x.x/panel/`).

In Chrome on a network with IPv6, the first connect to `openosc.local` can take about 5 seconds, because the module doesn't answer Chrome's IPv6 lookup. Opening the module by its IP address connects at once.

## Bluetooth doesn't work

Bluetooth needs Chrome or Edge (on iPhone and iPad, the free Bluefy browser; Safari has no Bluetooth), and OpenOSC 0.23.20 or newer on the meter and the Wireless Module. With older module firmware the first connection after pairing works, but a reconnect gets no replies, and a computer that forgot the pairing is refused. Update both, or use USB or Wi-Fi.

## The panel warns about the firmware

Your firmware is older than 0.21.4, or the panel couldn't read its version. You can still connect, but some features may not work. Updating is the better fix; see [[Firmware Compatibility]].

## The connection keeps dropping

Pressing MODE on the device drops USB for a moment, and the panel reconnects by itself, usually within a second or two. If it gives up after 5 seconds with "Device disconnected", the device didn't come back: check the cable and that USB is still on. A loose cable or the computer going to sleep drops the connection too.

Over Wi-Fi, a short drop comes back by itself. If the module doesn't answer for about 17 seconds, the panel closes the link and reconnects. Frequent drops usually mean a weak signal: check the level in the status bar (OpenOSC 0.23.7 or newer), move closer, or raise the Wi-Fi TX power on the meter.

Over Bluetooth, the panel waits up to 30 seconds for the meter to come back.

After you click **Disconnect**, the panel stays disconnected on purpose. Click **Connect device** to continue.

If the panel hangs while connecting after a reload, unplug the device and plug it back in.

## The buttons on the device don't work

The panel has the device in Remote mode. Click **Remote** in the header to switch back to Local, or hold MENU on the device.

## A setting jumps back, or a red message appears

The device refused the value. The message says why. Typical reasons:

- the frequency is too high for the chosen wave shape (see the [limits](Generator#limits))
- CH1 interleave is set to On while CH2 is also on
- the trigger level is off the screen
- on a ZT706S, the amplitude is too high for the shape

## The console says a command is blocked

The panel refuses firmware upload and Recovery commands (`MMEM:UPL…`, `SYST:REC…`), so nobody can damage the device's firmware by accident. That's intended. See [The Interface](The-Interface#firmware-commands-are-blocked).

## A download in Files fails

"In use on the device" means the device has that file open, usually because its Waveforms menu is showing. Close the menu and try again.

## A reading looks wrong

| What you see | Why, and what to do |
|---|---|
| FC frequency is way off | The counter counts trigger crossings. Move the trigger level into the signal. |
| Vpp jumps on a clean sine | Vpp includes noise peaks. Use RMS × 2.83 for a sine's level. |
| CLIP is showing | The signal goes off screen and readings come out low. Increase the volts per division. |
| Voltages are ten times off | The probe ratio in the panel doesn't match the switch on the probe. |
| An FFT peak at an odd frequency | Possibly aliasing. Change the time base: a real peak stays, an aliased one moves. |
| CH1 and CH2 look swapped | The panel reads the device's *Swap CH1/CH2* setting when it connects (OpenOSC 0.23.7 or newer). If you changed it since, reconnect. |
| The generator frequency measures slightly off | Normal. The generator rounds to the nearest frequency it can make. |
| Temperature won't switch on | Type K needs a junction temperature. Enter it in **Manual junction °C**. |
| The decoder table is empty | The decoded channel may be off or AC coupled; the Decoder workspace says so and has the switch at hand. Otherwise check that the protocol's settings match the signal. |

## The scope feels slow

See [[Why Is It Slow]]. The quick wins are newer firmware (0.21.9 or later), fewer points per channel, one channel, the FFT closed, and Roll mode for slow signals.

## Multimeter recording problems

If **Restore** doesn't appear after a crash, connect the meter and open the multimeter view. The offer only shows there, and only in the first tab you open.

If **Start logging** is greyed out, a note below it says why. Usually the recording holds a different function (switch back, or press **Clear data**), it's full (export the CSV, then clear), or a saved recording is waiting for you to choose **Restore** or **Discard**.

## Still stuck?

[Open an issue](https://github.com/Fyfar/openosc-panel/issues/new/choose). Include the device model, the OpenOSC version from the header and the panel version from the status bar. A screenshot of the panel and of the device screen helps a lot.
