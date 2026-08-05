# Enterprise Auto-Destruct Sequence Simulator

A single-page, self-contained web simulator recreating the auto-destruct
sequence from *Star Trek III: The Search for Spock* — the scene where the
last officer aboard the Enterprise enters three command authorization
codes before the ship self-destructs rather than falling into enemy hands.

## Running it

No build step or dependencies required. Just open `index.html` in a
browser:

```
open index.html        # macOS
xdg-open index.html    # Linux
```

Or serve it locally:

```
python3 -m http.server 8000
```

then visit `http://localhost:8000`.

## Features

- Three-stage command code authorization (`1-1A`, `1-1A-2B`, `1-1A-2B-3C`)
- LCARS-inspired retro Starfleet UI
- Computer voice readout via the browser's Speech Synthesis API (toggleable)
- Live countdown clock with red-alert lighting effects and klaxon ticks
- Abort option to cancel the sequence before detonation
- Canvas-based explosion effect on detonation
- Configurable countdown length (30s / 60s / 5 min)

This is a fan-made, non-commercial project for entertainment purposes.
Star Trek is a trademark of Paramount / CBS Studios.
