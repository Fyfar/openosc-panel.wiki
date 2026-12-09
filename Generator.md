The generator works in both device modes, so opening this tab never interrupts anything. It keeps running while you use other tabs, and a green GEN badge in the header shows its shape and frequency.

## Shape and frequency

Pick Sine, Square, Triangle, Half sine, Positive sine or Ramp.

Type the frequency the way you'd say it: `10k`, `2.5 MHz`, `500 mHz` or `1e3`. Lowercase `m` means milli and uppercase `M` means mega. The value applies when you press Enter or click elsewhere. You don't need to click the field first: start typing a number anywhere in the view and it goes into the frequency field.

A frequency above what the shape allows is lowered to the limit. If the panel can't read what you typed, or it's below the lowest frequency, a note appears under the field.

Square waves also have a duty cycle. **Output** turns the signal on and off. **Restore output at power-on** makes the device start with the output already on.

## Limits

| Shape | ZT703S | ZT706S |
|---|---|---|
| Sine | 223 kHz (344 kHz on firmware before 0.21.8) | 10 MHz, less at high amplitude |
| Square | 1 MHz | 2 MHz |
| Triangle | 100 kHz | 2 MHz |
| Half sine | 129 kHz | 2 MHz |
| Positive sine | 223 kHz (294 kHz before 0.21.8) | 2 MHz |
| Ramp | 100 kHz | 200 kHz |
| Lowest frequency | 1 mHz | 1 Hz |
| Duty cycle | 0 to 100 % in 0.5 % steps | 1 to 100 % in 0.1 % steps |

The ZT702S plays a square wave only, from 0.1 Hz to 5 MHz with a duty cycle of 0 to 100 % in 0.5 % steps, at a fixed logic level of about 3 V. The other shapes are greyed out.

## Output level on the ZT703S

The ZT703S sets its level with presets called Dedicated, Low and High. You can also pick Custom and set the low and high levels with the two sliders. Each slider stops at the other one, because the device refuses a low level above the high level. Square waves can use Factory or PWM drive.

The ZT703S has no calibrated output voltage, so measure the level with the scope. For a sine, take the RMS reading and multiply it by 2.83. Vpp tends to read high because it includes noise peaks.

The sine on the ZT703S sits on top of about 1.3 V DC. Use AC coupling on the scope if you only want the wave.

## Amplitude on the ZT706S

Set the amplitude from 0 to 5 V in 0.1 V steps. The maximum depends on shape and frequency. For a sine, 10 MHz works up to 3 V, but at 5 V the limit is about 1 MHz.

Each change takes about half a second, sometimes several seconds, because the ZT706S's generator module has to confirm it.

When you switch shapes, the panel doesn't lower the amplitude for you. If it's too high for the new shape, it turns red and the device refuses it.

## Preview

The preview draws one period of the output on a 0 to 5 V scale.

## Good to know

The generator isn't a precise frequency source. The real output can differ a little from what you set: 150 000 Hz comes out as about 150 038 Hz, for example, and the panel still shows 150 000. Measure it with the scope when the exact frequency matters.

When the output is off, the ZT703S generator socket still puts out a 1 kHz square wave of about 3 V. Disconnect it from anything sensitive.
