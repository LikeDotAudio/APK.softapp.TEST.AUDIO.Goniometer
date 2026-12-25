# Architecture: Stereo Audio Goniometer

One static page, Canvas 2D, no build, no server part.

## Audio graph

`source → (ChannelMerger) → masterGain 0.35 → ChannelSplitter(2) → two analysers` (`js/app.js:93-112`). No connection to the output device.

## Frame loop

`loop()` reads both analysers, calls `drawGonio`, computes correlation and sets the width words and colour (`js/app.js:268-301`). `resize()` sizes the canvas and fills the background (`js/app.js:257-266`).
