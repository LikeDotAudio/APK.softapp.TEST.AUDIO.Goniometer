# Manual: Stereo Audio Goniometer

This manual uses ASD-STE100 Simplified Technical English.

## Purpose

The page plots the left channel against the right channel on a circle.
The vertical axis is Mid (L+R). The horizontal axis is Side.
It also shows a correlation number from -1 to +1.

## Before you start

- Use a current browser with Web Audio.
- For **Mic In**, use `localhost` or HTTPS and permit the microphone.

WARNING: The trace goes the opposite way to the labels. A signal in the left channel only draws toward the **R** label.

## Start

1. Open `/APK:Softapps/TEST/TEST.AUDIO.Goniometer/index.html`, or serve the folder.
2. Click the page. The 440 Hz mono source starts.

Before the first click, the page draws a simulated mono sine and shows +1.00.

## The screen

![The goniometer with the Stereo source](../%F0%9F%93%B8Shots/goniometer.png)

The picture shows the real page in headless Chrome with **Stereo 90° Phase** selected. The reading is +0.99, not zero (see Limits).

| Part | Function |
|---|---|
| **│ Mono In-Phase** | 440 Hz sine, same signal on L and R |
| **◯ Stereo 90° Phase** | 330 Hz sine on L and 330 Hz triangle on R |
| **─ Anti-Phase** | 440 Hz sine, R inverted |
| **🎤 Mic In**, **📁 Load Audio** | Your own signal |
| **PERSISTENCE** | How quickly old points fade, 0.05 to 0.5 |
| **↺** | Clears the plot |
| **×** | Does nothing |
| CORRELATION, WIDTH | Calculated from the newest samples |

## Operate

1. Select a source.
2. Read the shape. A vertical line shows mono. A horizontal line shows inverted phase.
3. Read CORRELATION. A value below -0.2 shows `Phase Inverted` in the WIDTH field.
4. Increase **PERSISTENCE** to make old points fade faster.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| The trace is a diagonal line with a microphone | A mono source drives only the left channel | Use a stereo source |
| The text says `Mono Compatible` for an inverted signal | The words are fixed text in the page | Read the number and the WIDTH field |
| Stereo source reads near +1 | The two test signals have no phase shift | Load a stereo file to see width |
| No reaction | No click yet | Click the page |

## Limits

- The samples are 8-bit, so quiet signals look coarse.
- The **Stereo 90°** button does not make a 90° shift.
- `Mono Compatible` and `Centered` do not change with the signal.
- The page sends no sound to the loudspeakers.
