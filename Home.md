OpenOSC Panel lets you use a ZOYI ZT703S, ZT702S or ZT706S from your web browser. You get the multimeter, oscilloscope, signal generator and a Bode plotter with an impedance analyzer on your computer screen, over a USB cable, or over Wi-Fi or Bluetooth with the Wireless Module. There is nothing to install, and your measurements stay on your computer.

The device has to run the [OpenOSC](https://github.com/bve/OpenOSC) firmware. The stock ZOYI firmware can't be controlled over USB.

Hantek 2C42, 2C72, 2D42 and 2D72 scopes work too, with their own open firmware. See [[Hantek Scopes]].

![OpenOSC Panel](https://raw.githubusercontent.com/Fyfar/openosc-panel/main/images/hero.jpg)

**[Open the app](https://fyfar.github.io/openosc-panel/)**

> [!CAUTION]
> The USB port is not isolated. The probe ground is connected to your computer's ground, so never measure mains, or anything that floats above ground, while the cable is plugged in.

## Where to start

If you're new, read [[Getting Started]] first, then [[The Interface]]. Each instrument has its own page: [[Multimeter]], [[Oscilloscope]], [[Generator]] and [[Bode Plot]].

## Before you use it

- The scope and the multimeter can't run at the same time. The panel switches the device between them for you, which takes about a second, and reconnects by itself when you switch with the device's MODE key. The generator keeps running through the switch.
- The panel never changes the device's firmware, and blocks the commands that would. See [[The Interface]].
- Only one browser tab can talk to the device.
- A reload brings back your multimeter recording, your colour theme and how you had the views set up. Your last Bode sweep and its references come back too. Scope captures don't, so export them before you close the tab. See [what a reload keeps](The-Interface#what-a-reload-keeps).
- The panel can only go as fast as the device answers, and Wi-Fi is slower than USB. If something feels slow, [[Why Is It Slow]] explains what to expect and what helps.
- The ZT703S is tested. The one-channel ZT702S works with its [OpenOSC port](https://github.com/bve/OpenOSC-ZT702S), see [[Limitations]]. A ZT706S owner reported it working with the panel; more reports from ZT706S and ZT702S owners are very welcome.

## More help

- [[Troubleshooting]] covers connection problems and readings that look wrong.
- [[Limitations]] lists what the panel can't do yet.
- [[Firmware Compatibility]] says which OpenOSC version you need for which feature.
- [[Hantek Scopes]] covers the Hantek 2C and 2D models.

Found a bug? [Open an issue](https://github.com/Fyfar/openosc-panel/issues/new/choose) and include your device model, the OpenOSC version and the panel version.

## Support

OpenOSC Panel is free and will stay free. If it saved you some time at the bench, or you just want to say thanks, you can chip in. It's entirely optional and unlocks nothing.

| Method | How |
|---|---|
| PayPal | Send to `github@fyfar.uk` |
| Card, Apple Pay, Google Pay | [Monobank jar](https://send.monobank.ua/jar/3AkjJ2Sdzm). Any Visa or Mastercard from any bank works. The jar is in Ukrainian hryvnia and your bank converts it: 200 UAH is about $5, 400 UAH about $10, 600 UAH about $15 |
| USDT | `TJRxeLnhz9HVtbNYGnABvd7nodz2A7381f` on the TRON network (TRC-20 only; other networks will lose the funds) |

Money isn't the only way to help. A bug report with your meter model and firmware version, a test on a ZT706S, or telling other owners about the panel helps just as much.
