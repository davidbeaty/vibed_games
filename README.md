# Vibed Games

A collection of browser games built with static HTML, CSS and JavaScript.

**Play:** https://davidbeaty.github.io/vibed_games/

## Games

- [Space Trader](SpaceTrader/index.html)

## Running locally

Open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000/.

## Adding a game

1. Create a folder containing its own `index.html`.
2. Use relative paths, and match file name case exactly.
3. Prefix `localStorage` keys with the game name.
4. Add a link to the game in the root `index.html` and in this file.

## Licence

[MIT](LICENSE)
