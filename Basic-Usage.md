# Basic Usage

Hexen is played only with the pointer: a mouse, a touch screen or a pen. The game has no keyboard controls (the engine keys for developers are listed in [Command Line](Command-Line#engine-keys)).

![A game in progress: stacks on the board, two stacks left in the tray, HAMMER 2, SND ON and SWAP 2 buttons](images/mid-game.png)

## The screen

| Area | What it shows |
|---|---|
| Top left | `SCORE` – points in this game |
| Top right | `BEST` – your best score so far (see [Settings](Settings#best-score)) |
| Under the score | `NEXT CELL AT N` – the score that opens the next locked cell, or a banner such as `NEW CELL UNLOCKED` |
| Middle | The board: grey cells are open, dark blue cells with a number are locked |
| Under the board | The tray with up to three stacks to place |
| Bottom | The buttons `HAMMER`, `SND ON` / `SND OFF` and `SWAP` (see [Hammer and Swap](Hammer-and-Swap) and [Settings](Settings)) |

## Place a stack by dragging

1. Press the pointer on a stack in the tray.
2. Move the pointer over the board. The stack follows the pointer, and the empty cell it will land on is highlighted light grey. On a touch screen the stack floats a little above your finger so the finger does not hide it.
3. Release over a highlighted cell. The stack lands there and the board settles (merges and clears play out).

If you release where no empty cell is highlighted, you hear a short low "deny" sound and the stack goes back to the tray.

## Place a stack by tapping

1. Tap (click without moving) a stack in the tray. It lifts up, bounces slightly and a lavender cell appears under it: the stack is selected.
2. Tap an empty open cell on the board. The stack is placed there.

- Tapping anywhere above the buttons at the bottom that is not an empty open cell or a tray stack cancels the selection, also the space above the board and the score line.
- Tapping another tray stack selects that one instead. Tapping the selected stack again keeps it selected.
- Of the buttons at the bottom, `HAMMER` cancels the selection when it turns on hammer mode, and `SWAP` cancels it when a swap is used (not with `SWAP 0`, which only plays the "deny" sound). The sound button `SND ON` / `SND OFF` never cancels it; the stack stays selected.

## While the board settles

After every placement the board settles: matching pieces hop between stacks and full runs clear. During this time the board ignores taps and drags, and the `HAMMER` and `SWAP` buttons are dimmed. The `SND ON` / `SND OFF` button keeps working.

When all three tray stacks are placed, the tray is filled with three new stacks.

## Start, end and restart

- On the title screen, tap anywhere to start a game.
- The game ends when no open cell is empty and you have no hammer left. See [Rules](Rules#end-of-the-game).
- On the **GAME OVER** box, wait until **TAP TO PLAY AGAIN** appears (under one second), then tap anywhere to start a new game.
- To leave a game in progress, reload the page; this goes back to the title screen. Your best score is kept.
