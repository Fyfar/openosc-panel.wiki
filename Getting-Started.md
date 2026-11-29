## What you need

- A ZOYI ZT703S or ZT706S.
- OpenOSC firmware 0.21.4 or newer. Version 0.21.9 or newer is recommended because the scope runs about three times faster on it. See [[Firmware Compatibility]].
- Chrome, Edge, Opera or Firefox 151 or newer, on a desktop or laptop. Safari and iPhones/iPads can't connect to serial devices. Android hasn't been tested.
- A USB cable that carries data. Some cables only charge.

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

## Stay safe

The USB port on these devices is not isolated. Through the cable, the probe ground and the multimeter's COM socket are connected to your computer's ground. If you measure mains or a circuit that isn't referenced to earth while the cable is in, current can flow through your computer. That can destroy it and hurt you. For floating circuits, run the laptop on battery or use an isolated USB hub.

The multimeter view shows a red warning above 60 V DC or 30 V AC, and reminds you to move the red lead after you leave a current range. These are reminders only. They don't protect anything.

## Still on the stock firmware?

The panel can't talk to it. You can either keep the stock firmware and use [Multimeter·Live](https://github.com/Fyfar/multimeter-live), which reads the multimeter only, or install OpenOSC by following its [installation guide](https://github.com/bve/OpenOSC/wiki/Installation). Flashing firmware is at your own risk.
