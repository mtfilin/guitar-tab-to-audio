# TabWave — Guitar Tab Image to Playable Audio

A self-contained, browser-based web app that scans images of 6-string guitar tablature, maps detected string lines and fret numbers into an editable tab grid, and synthesizes realistic plucked guitar audio using the Web Audio API.

## Features

- **Tab Image Scanner** — Upload (or paste with `Ctrl+V`/`Cmd+V`) PNG, JPG, or WebP screenshots and photos of guitar tabs. Uses Canvas horizontal projection to detect the 6 string lines, with contrast threshold and dark-theme invert controls.
- **Hybrid OCR + Offline CV** — Uses Tesseract.js in the browser to extract fret numbers along each string line, falling back to offline pixel-density note detection when OCR is unavailable.
- **Interactive Tab Editor** — Click any cell to add or edit fret numbers (`0–24`) and techniques (`x`, `h`, `p`, `/`, `b`, `~`), jump between steps, add/trim beats, or import standard ASCII tabs via **Paste Text**.
- **Realistic Guitar Audio** — Pure Web Audio API Karplus-Strong plucked string synthesis with four tone presets (**Acoustic Steel**, **Nylon Classical**, **Clean Electric**, and **Overdrive**), multiple tunings (`Standard`, `Drop D`, `Half-Step Down`, `Open G`), tempo slider, loop toggle, and metronome click.
- **Live Fretboard Visualizer** — Highlights active frets during playback; click any fret to audition its note.
- **Audio & MIDI Export** — Render and download `.wav` audio offline or export a `.mid` file.

## Getting Started

Open `index.html` directly in any modern browser—no build step, backend server, or package installation required.

To play immediately, use one of the built-in samples (**Blues Riff**, **Acoustic Pick**, or **Power Chords**), press **Play** (or `Space`), or drop in your own guitar tab image.
