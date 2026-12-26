The panel checks the firmware version when it connects and turns on only the features that version supports. You can see your version in the header, for example `OpenOSC 0.21.19`.

| OpenOSC version | What you get |
|---|---|
| older than 0.21.4 | Not supported. The panel asks before connecting, and parts of it may not work. |
| 0.21.4 | The minimum. Everything works, but the scope is slower and its readings are calculated in the browser. |
| 0.21.8 | On the ZT703S, fixes the generator output that could stop on its own. The sine limit becomes 223 kHz. |
| 0.21.9 | Recommended. The scope is about three times faster, short glitches stay visible, and readings come from the device itself. Adds the Files window and XY mode. |
| 0.21.19 | Adds the Pulse, Runt and Rise/fall triggers. |
| 0.22.12 | A faster scope. The decoder is set up from the panel. The meter converts every thermocouple type itself. Adds ×20 and ×200 probes and arbitrary waveforms (ZT703S and ZT706S). |
| 0.22.19 | Wi-Fi, with the Wireless Module on the same version or newer. |
| 0.23.7 | Five more decoder protocols (1-Wire, Modbus RTU, WS2812, IR, MDIO), the Wi-Fi signal level in the status bar, and the multimeter's voltage warning follows the meter's own settings. |
| 0.23.19 | Logging and Test sounds also play on the Wireless Module's buzzer. |
| 0.23.20 | Bluetooth, with the Wireless Module on the same version or newer: reconnects keep working and a forgotten pairing can be redone. Adds the MAVLink, SBUS, CRSF and DShot decoders, and RC-5 and RC-6 for IR. |
| 0.23.28 | Scope calibration from the panel (⋮ → Scope calibration), and the scope's Peak / HD mean / Auto samples. |
| 0.23.30 | The meter measures each Bode and impedance point itself, from every sample: faster sweeps, and as precise over Wi-Fi and Bluetooth as over USB. Adds the multimeter's 4-20 mA current loop. |
| 0.24 | The DCF77, SDI-12, SMBus, SWD, cJTAG and I³C decoders. |

The panel has been tested on a ZT703S with versions 0.21.4 to 0.21.19, and on 0.22 and 0.23 releases. A ZT706S owner reported it working. The ZT702S runs its own [port of OpenOSC](https://github.com/bve/OpenOSC-ZT702S/releases), 0.23.19-702s or newer, tested on an XE-702S.

OpenOSC ships new versions often. Use the one marked **Latest** on its releases page.

## How to update

Download the firmware from the [OpenOSC releases page](https://github.com/bve/OpenOSC/releases) and follow the [installation guide](https://github.com/bve/OpenOSC/wiki/Installation). The panel doesn't install firmware or restart the device into Recovery, and it blocks the console commands that would (see [The Interface](The-Interface#firmware-commands-are-blocked)). Flashing firmware is at your own risk.

## Device settings that matter

- *Settings → Files & USB* must be on, or the device won't show up.
- The performance profile must be 200/100. Faster profiles switch USB off.
- *Display → Swap CH1/CH2*: on OpenOSC 0.23.7 or newer the panel follows it, so CH1 is the same channel on both screens. It reads the setting when it connects, so reconnect after changing it. On older firmware the panel shows the physical inputs.
- For Wi-Fi, turn on *Settings → Wireless Module → Wi-Fi SCPI*.
- On firmware older than 0.22.12, the protocol decoder is set up on the device, under *Analyze → Decoder*. The panel shows the results.

## Is it the firmware or the panel?

If the device misbehaves with the panel disconnected, report it to [OpenOSC](https://github.com/bve/OpenOSC/issues). If it only happens with the panel, [report it here](https://github.com/Fyfar/openosc-panel/issues/new/choose).
