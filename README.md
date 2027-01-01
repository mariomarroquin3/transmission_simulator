# Transmission Simulator

Practice tool for a two-camera broadcast crew. It runs in the browser as a single HTML file, with no build step or dependencies. The interface is in Spanish.

## Run

Open https://mariomarroquin3.github.io/transmission_simulator/ or open `index.html` in a modern browser.

## Two operators

The start menu offers **Solo** or **En equipo** (team). For a team:

1. Everyone opens the page and chooses **En equipo**.
2. One selects **Switcher** and another **Cámaras**.
3. All type the same six-character room code and press **Entrar**. The page address includes the code and can be shared.

Live state is relayed through Supabase Realtime and is not stored. Anyone who knows a room code can join that room. The page loads `supabase-js` from jsDelivr only when connecting.

## Features

- Two PTZ cameras with presets (4 on CAM 1, 8 on CAM 2), joystick, zoom rocker, number keys with Enter, speed and preset storing.
- Switcher with CAM 1, CAM 2, PC 1, PC 2, preview/program buses, CUT, AUTO, T-bar and fade to black.
- Four programs: talk, interview, Watchtower study, and monologues and skits.
- Free mode, and simulation mode where a director gives orders and framing is graded.
- Speaker change animation and a framing guide.
- Transitions mode: a ten-step run through talk, skit, interview and Watchtower study, with participants walking in while the speaker stays on the platform.

## Keyboard

| Key | Action |
| --- | --- |
| C | Switch camera |
| 1-8 | Prepare a preset call |
| Enter | Run the prepared call |
| G | Toggle store / call |
| Arrows | Pan and tilt |
| + / - | Zoom |
| Space | Cut |
| A | Auto |

## Limitations

- The two-operator mode needs an internet connection.
- PC 1 and PC 2 are placeholder signals.
- The stage and people are simple illustrations.
- Custom presets are saved in the browser's local storage.
