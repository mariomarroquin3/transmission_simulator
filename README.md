# Transmission Simulator

Practice tool for a two-camera broadcast crew. It runs in the browser as a single HTML file, with no build step or dependencies. The interface is in Spanish.

## Run

Open https://mariomarroquin3.github.io/transmission_simulator/ or open `index.html` in a modern browser.

## Two operators

1. Both people open the page.
2. One selects **Switcher** and the other **Cámaras** under **Mi puesto**.
3. Both type the same six-character room code and press **Conectar**. After connecting, the page address includes the code and can be shared.

An optional third device can select **Pantalla** in the same room. It shows preview and program, and while it is connected both operators stop seeing the images and the stage map.

Live state is relayed through Supabase Realtime and is not stored. Anyone who knows a room code can join that room. The page loads `supabase-js` from jsDelivr only when connecting.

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

- The two-operator mode needs an internet connection.
- PC 1 and PC 2 are placeholder signals.
- The stage and people are simple illustrations.
- Custom presets are saved in the browser's local storage.
