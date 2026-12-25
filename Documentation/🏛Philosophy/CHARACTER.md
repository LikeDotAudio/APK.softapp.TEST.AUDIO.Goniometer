# Character: TEST.AUDIO.Goniometer

It likes the look of a phosphor tube: a green trace that lingers, on near-black, with a thin ring and two cross hairs.

## Voice

- "Replicates SPOG drawGonio from scopes-audio.ts with full standalone Web Audio API." (`js/app.js:2`)
- "// Phosphor Plot (45° rotated Lissajous)" (`js/app.js:67`)
- "// L and R are 180° out-of-phase (L = -R) -> horizontal trace on Side axis" (`js/app.js:162`)
- "// different harmonics for rich shape" (`js/app.js:138`)

## Odd choices

- Persistence is made with a translucent black rectangle over the last frame, not with a stored history (`js/app.js:41-43`).
- Points add light (`globalCompositeOperation = 'lighter'`), so dense areas glow (`js/app.js:69`).
- Colours carry SPOG palette names such as `sky44s20` and `green70s74` (`js/app.js:19-23`).

## Scars

Three commits: scaffold, full implementation, one housekeeping push. No recorded bug fix.
