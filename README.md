# Reaction Timer

A sprint start reaction timer that runs in your phone's browser. Tap the screen. The starter calls "On your marks… Set…" and fires the gun after a random hold. Explode off the line with the phone in your hand, and the screen shows your reaction time. If you go early, the whole screen turns red.

Built by ojaskothari.

**Live:** https://ojaskothari.github.io/off-the-blocks/

## How it works

- After "Set", the app learns what holding still looks like. Small movements are ignored. Only a hard, explosive movement (about 1g) counts as a start.
- Once a hard movement is detected, the app traces it back to the moment it began, so ignoring small movements doesn't make your times slower.
- Moving before the gun, or within 0.100 s after it, is a false start.
- The gun is timed on the audio clock, with speaker delay included, so it lines up with the sensor readings.

## Tips

- Turn silent mode off and use the phone speaker, not Bluetooth earbuds.
- Phone sensors report about 60 times a second, so each time is accurate to roughly ±8–16 ms.
