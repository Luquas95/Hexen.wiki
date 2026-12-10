# Command Line

The game is played with the pointer (see [Basic Usage](Basic-Usage)). This page lists the commands you run in the `Hexen` folder, the address parameters, the engine keys and the browser console helpers.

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

The second command prints `Local:   http://localhost:4173/`. The built game first shows the BLIT386 engine logo for a moment and then the title screen. The development server (`bun run dev`) skips the logo.

## Address parameter `?seed=`

Add `?seed=` with a whole number to the address to get the same stacks every time:

```
http://localhost:5173/?seed=42
```

The screenshots in this wiki use `?seed=42`. The value is read as a number and must be a whole number:

| Address ends with | Result |
|---|---|
| no `?seed=` | random stacks |
| `?seed=42` | always the same stacks for 42 |
| `?seed=` (empty value) | the same as `?seed=0` |
| `?seed=1e1` | the same as `?seed=10` (number notation is accepted) |
| `?seed=abc` or `?seed=1.5` | not a whole number: random stacks |

The browser console shows the warning `[BT] Ignoring ?seed=…: it must be a whole number.` for every value that is not written as plain digits, also for `?seed=` and `?seed=1e1`. The warning comes from the engine; the game itself still uses `0` and `10` for these two, as the table says. With plain digits the console shows `[BT] Seeded BT.random from ?seed=42`.

The same seed gives the same game only if you make the same moves and the reduced motion setting is the same: the flying specks (see [Settings](Settings#reduced-motion)) use random numbers too, so with reduced motion on, the stacks differ from the first clear on. Add `&noreducedmotion` (for example `?seed=42&noreducedmotion`) to get the stacks of the screenshots whatever your system setting is.

## Engine address parameters

The game engine BLIT386 reads these parameters from the address. They have no value; just add the name:

| Address ends with | Result |
|---|---|
| `?nosplash` | The built game starts without the BLIT386 logo. |
| `?splash` | The development server (`bun run dev`) also shows the BLIT386 logo. |
| `?reducedmotion` | Reduced motion on: no flying specks (see [Settings](Settings#reduced-motion)). |
| `?noreducedmotion` | Reduced motion off, even if the system asks for reduced motion. |
| `?backend=software` | Draws with the software renderer instead of WebGPU. Useful if the game looks wrong or does not start in your browser. `BT.testState().backend` then returns `software`. |

Without `?backend=software` the engine uses WebGPU when the browser supports it and falls back to the software renderer otherwise.

Combine several parameters with `&`, for example `http://localhost:4173/?nosplash&seed=42`.

## Engine keys

The game engine BLIT386 adds these keys for developers. None of them changes the game.

| Key | Works with | Result |
|---|---|---|
| `` ` `` (backquote, the key left of `1`) | `bun run dev` and the built game | Shows or hides the performance overlay at the top: renderer (`webgpu` or `software`), screen size `180x320`, frames per second and frame time. Press it again to hide it. |
| `F9` | `bun run dev` only | Copies the current screen as a picture to the clipboard. The console prints `[BT] Frame copied to clipboard`. |
| `Shift` + `F9` | `bun run dev` only | Saves the current screen as a PNG file named `blit386-capture-<date>-<time>.png` into your downloads. |

The small `~` icon in the bottom left corner works as a button: click or tap it to show or hide the same overlay (also on a touch screen without a keyboard). On the title screen this click also starts a new game.

## Browser console

Both helpers work only with the development server (`bun run dev`). In the built game (`bun run build`, `bun run preview`) the console reports `ReferenceError: BT is not defined`.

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
