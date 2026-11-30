# mallwhore

An input buffer for Geometry Dash (Windows) with a flat, cheat-style menu.

It holds back an early click or release for a few frames until the moment that keeps you alive,
using a hidden copy of your player to look ahead (orbs, pads, portals, every gamemode).

## Keys

F3 menu | F6 cycle stage | F8 copy the log | F9 on-screen console | F10 path view | F11 forget this level

Every key can be changed in the mod settings. Esc closes the menu.

## The menu (F3)

- **Log** - what the buffer did, newest at the bottom. Copy it, show it on screen, open all settings.
- **Stage** - how long an early click can be held back (Off, 0.5f ... 32f, Custom, Max), the main options,
  and the length of the Custom stage.
- **Modes** - turn buffering on or off for each gamemode, normal and mini (16 switches). A mode that is off
  gets your clicks raw.
- **Tools** - Show Path, Training Hints, Death Heatmap, Ding On Save, Performance Mode and more, presets
  (Safe / Balanced / Aggressive), Run Check, Statistics, Forget Level.

The left side has a dark / light switch and color swatches for the accent and the background. The **+**
opens the settings window, where any color can be typed as a hex code or set with the sliders.
The default look is navy blue.

## Notes

- Practice and testing tool. Do not use it for verified or leaderboard runs.
- Windows only. Works with Click Between Frames (sync on by default).
