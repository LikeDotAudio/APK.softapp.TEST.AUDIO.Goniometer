# Contracts: TEST.AUDIO.Goniometer

## Launcher manifest (`display.json`)

| Field | Value |
|---|---|
| `name` | `Stereo Audio Goniometer & Lissajous Phase Scope` |
| `group` / `subGroup` | `Test & Measurement` / `Audio Scopes` |
| `app` | `APK:Softapps/TEST/TEST.AUDIO.Goniometer/index.html` |
| `topic` | `APK.audio/Test/Goniometer` |
| `autostart` | `false` |

WEB.OsApi in the monorepo reads it (`PODS/POD.THIN/WEB.OsApi/SRC/osapi/apps.py:83`, `:118`). The `topic` is a declaration only: the code holds no MQTT client.

## Browser inputs

| Input | Signal | Where |
|---|---|---|
| Mono | 440 Hz sine to L and R | `js/app.js:114-129` |
| Stereo | 330 Hz sine L, 330 Hz triangle R, no phase offset | `js/app.js:131-156` |
| Anti-phase | 440 Hz sine, R = -L | `js/app.js:158-177` |
| Microphone / file | `getUserMedia`, `createMediaElementSource` | `js/app.js:181-211` |

## Plot and measure contract

| Rule | Value | Where |
|---|---|---|
| Mapping | `x = cx + (l - r)k`, `y = cy - (l + r)k`, `k = radius/√2` | `js/app.js:72-78` |
| Labels | `M` top, `L` upper left, `R` upper right (the mapping puts L-only at upper right) | `js/app.js:62-65` |
| Persistence | fill alpha, 0.05..0.5, default 0.20 | `js/app.js:32`, `index.html:180` |
| Correlation | `Σlr / √(Σl² Σr²)`, clamped; 1.0 when near silence | `js/app.js:243-254` |
| Width words | >0.8 `0% (Mono)`, >0.2 `50% (Stereo)`, ≥-0.2 `100% (Wide)`, else `Phase Inverted` | `js/app.js:276-289` |
| Buffers | 8-bit time domain, 512 samples per channel | `js/app.js:240-241` |

## Files and commands

`npm test` runs `test/smoke.test.mjs`: manifest fields and file presence only.

## What is not here

No HTTP route, port, environment variable, storage key, `postMessage`, MQTT traffic, shared contract from `/contracts`, or `describe()` call of the softapp SDK.
