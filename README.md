# HaShem — Interactive Hebrew Names of God

A single-page web app that displays sacred Hebrew names of God (HaShem) in giant animated typography. Pick a name from a searchable list, randomize it, scatter its letters, rotate it vertically, or flip the theme — all in a full-screen presentation suitable for meditation, prayer, and study.

![HaShem screenshot](screenshot.png)

**Live version:** <https://radius.center/hashem/hashem.html>

## Features

- **118 Hebrew divine names and phrases** — choose from a searchable dropdown (powered by the Chosen jQuery plugin)
- **Giant animated display** — the selected name fills the screen with a flickering flame animation that you can toggle on and off
- **Randomizer** — show a random name with a shuffle animation
- **Adjustable text size** — use the `+` / `−` buttons, hold and drag on the name, or scroll the mouse wheel
- **Orientation toggle** — display the name horizontally or vertically (right-to-left writing mode)
- **Dice scatter** — explode the letters apart and reassemble them
- **Day / night theme** — invert the colors with the sun/moon button
- **Remembers your choices** — the selected name and theme are saved in `localStorage`
- **Mobile friendly** — enlarged tap targets and a grid-based control bar on small screens, and the displayed name automatically shrinks to fit the viewport when it would otherwise overflow
- **Zero build step** — plain static HTML, CSS, and JavaScript

## Controls

The toolbar across the top contains (left to right):

| Icon | Action |
| --- | --- |
| ▲ | Show / hide the control bar |
| Flame | Toggle the fire animation |
| Circular arrows | Display a random name |
| Vertical arrows | Switch between horizontal and vertical text |
| Die | Scatter the letters and reassemble them |
| − / + | Decrease / increase the display size |
| Sun / moon | Invert the color theme |

You can also type a name directly into the search field of the dropdown.

## Running locally

No installation or build is required. Either:

1. Open `hashem.html` (or `index.html`, which redirects to it) directly in a browser, or
2. Serve the folder with any static file server and browse to it:

   ```bash
   python -m http.server 8000
   # then visit http://localhost:8000/hashem.html
   ```

## Files

| File | Purpose |
| --- | --- |
| `hashem.html` | The application (all logic and styling hooks) |
| `index.html` | Entry point that redirects to `hashem.html` |
| `DEMO.html` | Full-viewport iframe wrapper for embedding the live site |
| `chosen*.css` / `chosen*.js` | Chosen plugin (v1.4.2), customized for this app |
| `*.png` | Icon assets in black and white variants |

## Built with

- HTML5, CSS3, and vanilla JavaScript
- [jQuery 1.6.4](https://ajax.googleapis.com/ajax/libs/jquery/1.6.4/jquery.min.js) (loaded from Google CDN)
- [Chosen 1.4.2](https://github.com/harvesthq/chosen) by Harvest, bundled and customized
- System Hebrew fonts (FrankRuehl, Narkisim, David, Aharoni) with Verdana/serif fallbacks

## License

MIT — see [LICENSE](LICENSE).

## Author

Daniel Neiderhiser — <https://radius.center/hashem/>
