# Pomodoke Timer

A Pomodoro timer for the browser that looks like a 286: one screen, amber or green.

**[Start the timer](https://cinimody.github.io/Pomodoke/)**

| Amber | Green |
|:---:|:---:|
| ![The timer in amber at 24:57, with the session goal "Write the README" and the buttons Reset and Pause](.github/assets/pomodoke-amber.png) | ![The same timer in green](.github/assets/pomodoke-green.png) |

## What it does

- **Three timers:** Pomodoke (25 minutes), short break (5) and long break (15).
- **Session goal:** type what you are working on and press Enter. The goal appears above the clock and in the browser tab, next to the time left.
- **Alarm:** five beeps when a Pomodoke ends, three when a break ends.
- **Two colours:** the button at the top right switches between amber and green.

## Run it yourself

There is nothing to install or build.

```bash
git clone https://github.com/CinimoDY/Pomodoke.git
```

Open `index.html` in a browser. To change how long the timers run, edit `durations` at the top of `script.js`.

## Thanks

To [Nateliason](https://github.com/Nateliason) for the inspiration and guidance.

## License

[MIT](LICENSE)
