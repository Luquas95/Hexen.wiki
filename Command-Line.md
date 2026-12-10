# Command Line

Hexen has no keyboard shortcuts in the game; it is played with the pointer (see [Basic Usage](Basic-Usage)). This page lists the commands you run in the `Hexen` folder, the address parameter and the browser console helpers.

## Commands

| Command | What it does |
|---|---|
| `bun install` | Installs the dependencies (`blit386`, `@blit386/kit`, `vite`). Run it after cloning and after `git pull`. |
| `bun run dev` | Starts the development server and prints the address, by default `http://localhost:5173/`. Edits to the code appear in the running game without restarting it. Stop with `Ctrl+C`. |
| `bun run build` | Builds the finished game into the `dist/` folder (`dist/index.html` and `dist/assets/`). |
| `bun run preview` | Serves the built `dist/` folder, by default at `http://localhost:4173/`. Run `bun run build` first. |
| `bun test` | Runs the rule tests in `tests/logic.test.js`. A passing run ends with `0 fail`. |

Example:

```sh
bun run build
bun run preview
```

The second command prints `Local:   http://localhost:4173/`.

## Address parameter `?seed=`

Add `?seed=` with a whole number to the address to get the same stacks every time:

```
http://localhost:5173/?seed=42
```

The screenshots in this wiki use `?seed=42`. Without the parameter, or with a value that is not a whole number, the stacks are random.

## Browser console

Open the browser's developer tools on the game page and use the console:

| Expression | What it returns |
|---|---|
| `BT.testState()` | The game as plain data: an object with `ticks`, `backend` and `state`. `state` has `mode` (`title`, `play` or `over`), `score`, `best`, `numColors`, `hammers`, `swaps`, `busy`, `hammerMode`, `selected`, `muted`, `banner`, `tray`, `cells` and `buttons`. |
| `window.hexen` | The running game object. Only available with `bun run dev`, not in the built game. |

Example:

```js
BT.testState().state.score
```

returns the current score, for example `0` right after the game starts.
