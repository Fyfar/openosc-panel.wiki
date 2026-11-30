The panel checks the firmware version when it connects and turns on only the features that version supports. You can see your version in the header, for example `OpenOSC 0.21.19`.

| OpenOSC version | What you get |
|---|---|
| older than 0.21.4 | Not supported. The panel asks before connecting, and parts of it may not work. |
| 0.21.4 | The minimum. Everything works, but the scope is slower and its readings are calculated in the browser. |
| 0.21.8 | On the ZT703S, fixes the generator output that could stop on its own. The sine limit becomes 223 kHz. |
| 0.21.9 | Recommended. The scope is about three times faster, short glitches stay visible, and readings come from the device itself. Adds the Files window and XY mode. |
| 0.21.19 | Adds the Pulse, Runt and Rise/fall triggers. |

The panel has been tested on a ZT703S with versions 0.21.4 to 0.21.19. It hasn't been tried on a real ZT706S yet.

The 0.22 versions are pre-releases and haven't been tested with the panel. A few readings may look slightly different from the device's screen on them. Stick to the latest stable release.

## How to update

Download the firmware from the [OpenOSC releases page](https://github.com/bve/OpenOSC/releases) and follow the [installation guide](https://github.com/bve/OpenOSC/wiki/Installation). The panel doesn't install firmware or restart the device into Recovery, and it blocks the console commands that would (see [The Interface](The-Interface#firmware-commands-are-blocked)). Flashing firmware is at your own risk.

## Device settings that matter

- *Settings → Files & USB* must be on, or the device won't show up.
- The performance profile must be 200/100. Faster profiles switch USB off.
- *Display → Swap CH1/CH2* only changes the device's own screen. The panel always shows the physical inputs.
- The protocol decoder is set up on the device, under *Analyze → Decoder*. The panel shows the results.

## Is it the firmware or the panel?

If the device misbehaves with the panel disconnected, report it to [OpenOSC](https://github.com/bve/OpenOSC/issues). If it only happens with the panel, [report it here](https://github.com/Fyfar/openosc-panel/issues/new/choose).
