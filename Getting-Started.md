## What you need

- A ZOYI ZT703S or ZT706S, or a ZT702S / XE-702S with the [ZT702S port of OpenOSC](https://github.com/bve/OpenOSC-ZT702S) (0.23.19-702s or newer). For a Hantek 2C or 2D scope, see [[Hantek Scopes]].
- OpenOSC firmware 0.21.4 or newer. Version 0.21.9 or newer is recommended because the scope runs about three times faster on it. See [[Firmware Compatibility]].
- For USB: Chrome, Edge, Opera or Firefox 151 or newer, on a desktop or laptop, and a USB cable that carries data (some cables only charge). Safari and iPhones/iPads can't connect to serial devices. Android hasn't been tested.
- For Wi-Fi: the OpenOSC Wireless Module, with OpenOSC 0.22.19 or newer on both the meter and the module. Any browser works, phones and tablets included.
- For Bluetooth: the Wireless Module and OpenOSC 0.23.20 or newer on both, in Chrome or Edge, or the free Bluefy browser on iPhone and iPad.

## Set up the device

On the device, turn USB on under *Settings → Files & USB*, and pick the 200/100 performance profile. The faster profiles switch USB off, and the device then never shows up on your computer.

On Linux, your user needs permission to use serial ports. Run `sudo usermod -aG dialout $USER`, then log out and back in.

## Open the panel

You can run it three ways:

1. Open the [live app](https://fyfar.github.io/openosc-panel/). You always get the latest version.
2. Install it from your browser's address bar (the install icon at the right end). It then opens in its own window and works offline after the first visit.
3. Download [`openosc-panel.html`](https://github.com/Fyfar/openosc-panel/releases/latest/download/openosc-panel.html) and double-click it in Chrome or Edge. It works without internet, even from a USB stick, but it doesn't update itself. Download it again when you want a newer version.

When a new version comes out while the panel is open, a message offers **Update** or **Later**. The panel never reloads on its own, so a recording in progress is safe.

## Connect

1. Plug in the device and switch it on.
2. Click **Connect device** and choose the device in the browser's list. The browser remembers your choice for next time.
3. If the firmware is older than 0.21.4, the panel asks whether to connect anyway. Some features may not work then.

Once connected, the header shows the model and the firmware version, for example `ZT703S · OpenOSC 0.21.19`. If the device doesn't appear in the list, see [[Troubleshooting]].

The connect screen offers USB, Wi-Fi and Bluetooth when your browser can use them. Bluetooth shows up in Chrome and Edge (on iPhone and iPad, in the free Bluefy browser) and needs OpenOSC 0.23.20 or newer on the meter and the Wireless Module. It opens on the link you used last.

After a Bluetooth **Disconnect**, the connect screen offers **Reconnect to** your meter without the browser's device list, for as long as the page stays open. If the link drops, the panel waits up to 30 seconds for the meter to come back; **Stop** ends the wait.

## Connect over Wi-Fi

1. On the meter, turn on **Wi-Fi SCPI** under *Settings → Wireless Module*, and connect the module to your network.
2. Pick **Wi-Fi** on the connect screen. From the app on GitHub Pages or the downloaded file, this opens the panel your module serves, [`http://openosc.local/panel/`](http://openosc.local/panel/). That page connects over Wi-Fi.
3. If `openosc.local` doesn't open, use the module's IP address instead, for example `http://192.168.1.50/panel/`.

The module takes one wireless client at a time, and an open USB session takes priority. A dropped connection comes back by itself. Wi-Fi is slower and less precise than USB; see [[Why Is It Slow]].

## Stay safe

The USB port on these devices is not isolated. Through the cable, the probe ground and the multimeter's COM socket are connected to your computer's ground. If you measure mains or a circuit that isn't referenced to earth while the cable is in, current can flow through your computer. That can destroy it and hurt you. For floating circuits, run the laptop on battery or use an isolated USB hub.

The multimeter view shows a red warning above 60 V DC or 30 V AC (on OpenOSC 0.23.7 or newer, at the thresholds set on the meter), and reminds you to move the red lead after you leave a current range. These are reminders only. They don't protect anything.

## Still on the stock firmware?

The panel can't talk to it. You can either keep the stock firmware and use [Multimeter·Live](https://github.com/Fyfar/multimeter-live), which reads the multimeter only, or install OpenOSC by following its [installation guide](https://github.com/bve/OpenOSC/wiki/Installation). Flashing firmware is at your own risk.
