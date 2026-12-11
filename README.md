# Off the Blocks

A sprint start reaction timer that runs in your phone's browser. A starter calls "On your marks… Set…", waits a random amount of time and fires the gun. The phone's motion sensor detects when your hand moves and records your reaction time.

Built by ojaskothari.

## How it works

1. **Starter.** Spoken commands, then a random 1.7–2.7 s hold after "Set" so you can't anticipate the gun.
2. **Learning "still".** While you hold the set position, the app measures your normal shake level and sets a movement threshold above it.
3. **Detection.** The first reading above the threshold counts as the start. The app traces back to where that movement began and times from the gun to that point.
4. **False starts.** Movement before the gun, or within 0.100 s after it (the World Athletics rule), is a false start.
5. **Accurate gun time.** The gun is scheduled on the audio clock and converted to the same clock as the sensor, including speaker delay. An optional calibration step corrects for the remaining phone delay.

## Use it

- Open the GitHub Pages link on your phone. Motion sensors only work over HTTPS.
- Turn silent mode off and use the phone speaker. Bluetooth earbuds add 150–250 ms of delay.
- Put the phone flat under one hand on the track, or strap it to your wrist.
- Your reps are saved on your phone only. You can export them as a CSV file from the History screen.

## Accuracy

Phone browsers report motion about 60 times a second, so each reading is accurate to roughly ±8–16 ms. That's good enough to track progress over time, but it isn't a substitute for starting blocks with built-in sensors.
