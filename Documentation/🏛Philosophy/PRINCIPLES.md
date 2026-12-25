# Principles: Stereo Audio Goniometer & Lissajous Phase Scope

- **Drawn from samples.** After the audio graph exists, plot and correlation come from the analysers (`js/app.js:269-275`). Exception: before the first click a simulated sine is drawn with the same look (`js/app.js:290-297`).
- **Autonomous.** One page, one script, no dependency.
- **Same drawing as SPOG.** `drawGonio` is carried over from the SPOG scopes (`js/app.js:34`).
- **Teaching sources.** Three buttons make the three cases a user must recognise: mono, wide, inverted (`index.html:169-171`). The "wide" case is not yet wide in the code.
