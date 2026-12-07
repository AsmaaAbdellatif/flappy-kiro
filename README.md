# Flappy Kiro

Flappy Kiro is a browser-based, Flappy Bird-style game with a ghost character. It was built with Kiro during an AWS workshop to show spec-driven, AI-assisted development.

![Flappy Kiro UI](img/example-ui.png)

## Features

- Single-file HTML5 canvas game, with no build step or dependencies
- Ghost character that falls with gravity and flaps upward
- Endless green pipes with random gaps
- Drifting cloud background
- Score and high score in the bottom bar (the high score is saved in the browser's local storage)
- Game over and restart flow

## Controls

| Input | Action |
|-------|--------|
| Space or mouse click | Start the game and flap |
| Space or mouse click after a crash | Restart |

## Run locally

Requires Python 3 (or any static file server).

```bash
cd app
python3 -m http.server 8081
```

Then open <http://localhost:8081/>.

## Project structure

- `app/index.html` - the game
- `app/assets/` - sprites and audio
- `img/` - screenshots

## License

See [LICENCE.md](LICENCE.md).
