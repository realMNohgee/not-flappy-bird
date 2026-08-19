# Not Flappy Bird ✈️

![License](https://img.shields.io/badge/license-MIT-blue.svg)

**Flappy Bird, but you're piloting a plane through a city — and the pipes are skyscrapers.**

A single-file HTML5 canvas game in vanilla JavaScript. The "NOT A BIRD EDITION": fly a tiny plane between hanging and rising skyscrapers, and keep your best run saved locally.

## How to play

| Key | Action |
|---|---|
| Space / ↑ | Flap |
| Click / Tap | Flap |

- **Goal:** fly through as many skyscraper gaps as you can.
- Each gap you pass scores **1 point**; your best score is saved locally.
- The farther you get, the faster the buildings come.
- Hit a building and it's **BUILDING DOWN** — game over.

## Tech stack

- Single-file **HTML5 `<canvas>`** + **vanilla JavaScript**.
- Procedurally drawn skyscrapers (lit windows, antennas, spires) — no image assets.
- No build step, no dependencies — just open `index.html`.

## Run locally

```bash
git clone git@github.com:realMNohgee/not-flappy-bird.git
cd not-flappy-bird
open index.html
```

## License

MIT — see [LICENSE](LICENSE).
