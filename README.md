# Clock Beat

A single-file, zero-dependency **TR-808 drum loop sequencer** built with vanilla HTML, CSS, SVG, and the Web Audio API. No build step, no external samples, and works completely offline in any modern browser.

## Features

- **Dual Sequencer Views:** Switch smoothly between the circular **Clock** face (single sweeping hand) and the classic horizontal **Linear** 16-step grid without stopping playback.
- **Full 16-Voice TR-808 Kit:** Synthesized live in the browser — Kick (`BD`), Snare (`SD`), Clap (`CP`), Low/Mid/High Toms (`LT/MT/HT`), Low/Mid/High Congas (`LC/MC/HC`), Rimshot (`RS`), Clave (`CL`), Cowbell (`CB`), Shaker (`MA`), Closed Hat (`CH` with smooth open-hat choke), Open Hat (`OH`), and Crash Cymbal (`CY`).
- **Dynamic Ring & Pad Sizing:** Toggle only the voices you want shown on the clock face; pads and touch targets continuously rescale from large pads (1–4 rings) down to compact non-overlapping rings (all 16).
- **Drag-to-Paint:** Click or touch and drag across pads in either **Clock** or **Linear** mode to paint accents, ghost notes, or clear steps.
- **Multi-Bar Loops (1, 2, or 4 Bars):** Edit individual bars (`B1–B4`), duplicate bars with **Copy →**, and toggle **Follow** to auto-track playback.
- **Built-in Breakbeat Presets:** Amen Break, Amen + Shaker, Progressive Break, Funky Break, Electro, and Classic 808 (with bar 2 & 4 variations).
- **Editable ADSR Envelopes:** Per-voice Attack, Decay, Sustain (Level), and Release controlled by either sliders or directly dragging points on the curve graph.
- **Mixer & Workflow:** Per-voice **Volume**, **Solo (`S`)**, **Mute (`M`)**, **BPM** box + **Tap Tempo**, **Swing**, **Undo (`Ctrl/Cmd+Z`)**, and **Save/Recall** custom beats via `localStorage`.
- **MIDI Export:** Download a Standard MIDI file (`.mid`, Format 0, 480 PPQ) with exact BPM, swing, accent/ghost velocities, and Solo/Mute filtering. Voices map chromatically starting at **808 Kick = C3 (MIDI 60)** up to **Crash Cymbal = D#4 (MIDI 75)**.

## Keyboard Shortcuts

- `Space` — Play / Stop
- `Ctrl/Cmd + Z` — Undo last edit

## Deploy on GitHub Pages

1. Create a new GitHub repository and upload `index.html` and `README.md`.
2. Go to **Settings → Pages**.
3. Set the source to your `main` branch and `/ (root)` folder, then click **Save**.
