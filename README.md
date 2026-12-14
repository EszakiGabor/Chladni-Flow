
<p align="center">
  <img src="./gif/demo.gif" width="360" height="640" alt="Chladni Flow Demo">
</p>


# Chladni Flow


**Where sound becomes living geometry.**

Chladni Flow is a real-time, audio-reactive generative art engine inspired by Chladni patterns and mathematical vector fields. It transforms music into colourful, flowing patterns using text characters (`░ ▒ ▓ █`).

The project takes inspiration from the work of German physicist Ernst Chladni, who demonstrated how particles on a vibrating plate gather along nodal lines to reveal geometric resonance patterns.

## Features

- Real-time audio analysis using the Web Audio API and FFT.
- Chladni-inspired resonance as the continuous foundation of the visual field.
- Audio-driven activation and blending of mathematical flow rules.
- A 59 × 48 cell grid with local diffusion, directed material transport and colour transport.
- Character-based rendering with turquoise, pink and violet as the primary colours.
- Responsive 9:16 portrait layout designed for mobile screens and vertical video.
- Local audio playback, play/pause, reset and interactive impulses.
- No external libraries, backend, API calls or AI model required at runtime.

## How it works

The audio engine measures the dominant frequency, bass, midrange and treble energy, RMS amplitude, spectral flux and rhythmic impulses. These measurements control the strength and parameters of the mathematical rules.

The Chladni-inspired field remains active as the foundation. Additional rules interact with the same cell grid instead of replacing it with separate visual effects. Each cell retains state between simulation steps, while neighbouring cells exchange material and colour contributions.

The renderer translates local density into text characters and selects colours using density and dominant pigment contributions. The patterns are calculated live rather than played back from pre-rendered animations. No random rule selection is used.

### Mathematical rules

The engine integrates 13 FoldCell vector-field modules:

| Rule | Visual behaviour |
| --- | --- |
| Attractor | Chaotic mathematical patterns |
| Neural impulses | Propagating and branching impulses |
| Fluid | Organic flow |
| Fractal vortex | Multi-scale vortices |
| Gravity | Attraction and concentration |
| Interference | Overlapping wave fields |
| Kaleidoscope | Rotational and mirrored symmetry |
| Magnetic | Charge-inspired fields |
| Pulse | Radial oscillations |
| Shear | Sliding and deformation |
| Spiral | Spiral flow |
| Vortex | Rotating flow |
| Wave | Travelling waves |

Additional rules include Kármán-inspired alternating vortices, a simplified Navier–Stokes-inspired velocity step, crystallisation, fractal growth, diffusion and toroidal-inspired circulation.

These rules are artistic mathematical models and approximations, not a validated scientific simulation. The current engine operates on a two-dimensional grid, not a full three-dimensional mesh.

## Getting started

1. Download `index.html` from this repository or open the GitHub Pages deployment when available.
2. Open the file in a modern browser.
3. Select **MP3** and choose a local audio file supported by your browser.
4. Use **PLAY / PAUSE** to control playback and **RESET** to restart the simulation and track.
5. Click or tap the visual field to introduce a local impulse.

Audio is processed locally in the browser. No installation or server is required, and the downloaded HTML file can run offline.

## Technology

- HTML5 and CSS3
- Vanilla JavaScript
- Web Audio API
- FFT (2048-point analyser)
- Stateful two-dimensional cell simulation
- DOM-based character rendering

## Project structure

```text
Chladni-Flow/
├── index.html
├── README.md
├── LICENSE
└── gif/
    └── demo.gif
```

## Development status

Experimental version based on the v10 ASCII Chladni engine. Audio sensitivity and rule interactions may be refined in future releases. Built-in MP4/WebM video export is a possible future feature and is not included in the current version.

## Author

**SEZA.SYSTEM — Gábor Északi**

## License

MIT License. See the [LICENSE](LICENSE) file for details.
