# Transmission Simulator

Practice tool for a two-camera broadcast crew. It runs in the browser as a single HTML file, with no build step or dependencies. The interface is in Spanish.

## Run

Open `index.html` in a modern browser.

## Features

- Two PTZ cameras with presets (4 on CAM 1, 8 on CAM 2), joystick, zoom, speed and preset storing.
- Switcher with CAM 1, CAM 2, PC 1, PC 2, preview/program buses, CUT, AUTO, T-bar and fade to black.
- Four programs: talk, interview, Watchtower study, and monologues and skits.
- Free mode, and simulation mode where a director gives orders and framing is graded.
- Speaker change animation and a framing guide.

## Keyboard

| Key | Action |
| --- | --- |
| C | Switch camera |
| 1-8 | Call preset |
| G | Toggle store / call |
| Arrows | Pan and tilt |
| + / - | Zoom |
| Space | Cut |
| Enter | Auto |

## Limitations

- The two-operator mode (one person on the switcher, one on cameras) needs a host that provides a live room service. It does not work when the file is opened directly or served as a static page.
- PC 1 and PC 2 are placeholder signals.
- The stage and people are simple illustrations.
- Custom presets are saved in the browser's local storage.
