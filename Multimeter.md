The multimeter view shows the same reading as the device, in the same format. On top of that you can record readings for up to a week, see them on a chart, get statistics and export everything as CSV.

## The reading

The meter sends about three readings a second. `OL` means overload and `----` means no reading; neither of them is counted or recorded. In AC ranges the frequency shows below the main reading.

Two kinds of warning can appear under the digits. A red one shows above 60 V DC or 30 V AC. An amber one shows for two seconds when you switch away from A or mA, to remind you to move the red lead back to the voltage socket. With Relative turned on, the red warning looks at the displayed difference, not the real voltage, so it won't warn when REL hides a high voltage.

## Function and range

The function buttons are grouped like the F1 to F4 keys on the device. V, A, mV and mA have one button each: click it again to flip between DC and AC.

Range can be automatic or fixed. Continuity, diode and type K temperature have only one range, so the range panel is hidden for them.

Hold freezes the reading, and Relative shows the difference from the current value. When you change the function, the meter itself resets range, hold and relative.

Changing the function can take a few seconds while the meter settles. That's normal.

## Temperature

For type K, the meter measures the temperature itself. It needs to know the temperature at the connector (the cold junction), so type it into **Manual junction °C**. Without it, the meter won't switch to temperature. The junction has to be between −50 and 100 °C; anything else gets a red note and the old value stays.

For types B, E, J, N, R, S and T, the panel works out the temperature from the meter's millivolt reading, using the junction temperature you type into **Junction °C**. Readings outside the range of the chosen type show as `OL`. These extra types haven't been checked against a real J or T probe yet.

The panel uses °F when the device is set to °F.

## Recording

Nothing is recorded until you press **Start logging**. A recording holds one function, up to 1.8 million readings, which is about a week. When it's full, recording stops: export the CSV, then press **Clear data** to start over.

- If you switch to another function, or between °C and °F, recording stops. You can carry on once you switch back, or clear the data and start fresh.
- Stopping and starting again adds to the same recording, with a gap where it was stopped.
- Recording continues in the Generator tab and in a background tab. It stops when you open the Oscilloscope or Bode tab, disconnect, or unplug the cable. Nothing is recorded while the computer sleeps.

### Start and stop automatically

You can let the reading itself control the recording. Set **Start when** the reading goes above or below a value, **Stop when** it goes above or below another, or both. With a start condition set, the button says **Arm**. Recording begins with the first reading past the start value and ends with the first reading past the stop value.

The value has to be something the meter can show in that function. A start at 2000 V, or a diode trigger above 3.3 V, would wait forever, so the panel refuses it with a note.

Tick **Repeat** to arm again after each stop. The next run only begins once the reading has gone back outside the start condition, so a long event doesn't start dozens of runs. All runs go into the same recording, separated by gaps.

### If the browser crashes

The panel saves the recording in your browser every five seconds. After a reload, a crash or a power cut, connect the meter and open the multimeter view. It offers **Restore** or **Discard**. Restore brings the recording back and you can keep logging; you lose at most the last five seconds.

The first time you start logging, the browser may ask whether the site can store data permanently. Firefox shows a prompt for this. Say yes, otherwise the browser may delete the recording when the disk is nearly full. The **Saved** row shows when the panel last saved, or why it couldn't.

Only one recording is kept, and only by the first tab you opened.

## Chart

The **Line** chart can show the last 10 seconds, 1 minute, 10 minutes, 1 hour, or the whole recording. Short spikes stay visible however far you zoom out. Where the reading was `OL`, blank or paused, the line breaks and a small amber mark appears at the bottom.

The **Histogram** shows how often each value came up. Values far from the rest are collected in an amber bar at each edge.

The Y axis scales itself by default. You can set a fixed range instead; an amber label then tells you when readings go off the top or the bottom. Min must be below Max, and both must be inside what the meter can read in that function. Move the mouse over the chart to see the time and value of a reading.

## Statistics

The statistics cover every recorded reading: count, average, standard deviation, minimum, maximum and peak to peak.

When you record DC current, **Charge** adds up the mAh or Ah, counted the same way the meter's own counter does. Readings more than two seconds apart, gaps, and readings taken with Hold or Relative on end the current stretch, and the total carries on from there.

## Export

**CSV** saves one row per recorded reading with its time, function, value and unit. Values are in plain units such as V, A, Ω, F or °C.
