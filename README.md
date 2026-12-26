# Standing wave simulator

An interactive page that shows how a wave on a string and its reflection add up to a standing wave.

It is one HTML file with no build step, written for anyone learning or teaching waves.

## What it does

- Draws the incident wave, the reflected wave and their sum. You can show or hide each one.
- Lets you set tension, mass per length, drive frequency and string length, by slider or by typing a value.
- Switches the reflecting end between fixed (a wall) and free (a ring on a rod).
- Shows wave speed, wavelength and node spacing, and marks the nodes on the string.
- Tells you when the string will next be flat and when it will next reach full swing.
- Lets you pause, replay, change the playback speed or jump to a time.
- Explains each formula in a short derivation.

## Run it

Download `Standing wave simulator.html` and open it in a browser. Or, from a clone:

```bash
open "Standing wave simulator.html"       # macOS
xdg-open "Standing wave simulator.html"   # Linux
```

**Try this first:** set tension to 1 N, mass per length to 20 g/m and frequency to 20 Hz. The nodes are then about 0.18 m apart, so several fit on the string. At the starting values the wavelength is much longer than the string, and you see only the node at the wall.

## The physics

| Quantity | Formula |
|---|---|
| Wave speed | v = √(T/μ) |
| Wavelength | λ = v/f |
| Node spacing | λ/2 |
| Fixed end | y = 2A sin(kd) cos(ωt) |
| Free end | y = 2A cos(kd) sin(ωt) |

Here d is the distance from the reflecting end, k = 2π/λ and ω = 2πf.

## How it is built

Plain HTML, CSS and JavaScript, drawn on a canvas. It follows your system's light or dark setting. The only outside file is an icon font from a CDN, so offline you lose a few button icons and nothing else.

## Limits

- It models one reflection from the right end. The wave does not reflect again at the left end, so the page does not show resonance or harmonics of a string fixed at both ends.
- There is no damping, and the reflection is perfect.
- The opening animation, where the wave travels in and back, runs for a fixed time. It does not show the real wave speed.
