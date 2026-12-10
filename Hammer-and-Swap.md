# Hammer and Swap

The two helper buttons at the bottom of the screen show how many uses you have left: `HAMMER 2` and `SWAP 2` at the start of a game.

| Helper | At start | You earn one more | Most you can hold |
|---|---|---|---|
| Hammer | 2 | every 150 points (at 150, 300, 450 …) | 9 |
| Swap | 2 | every 100 points (at 100, 200, 300 …) | 9 |

When you earn one, the banner `+1 HAMMER` or `+1 SWAP` appears. Only one banner is shown at a time: if several things happen after the same move, you see only the last one in this order: `NEW CELL UNLOCKED`, `+1 HAMMER`, `+1 SWAP`, `NEW COLOR!`. For example, at 300 points you get a hammer and a swap but see only `+1 SWAP`; check the numbers on the buttons. A button is dimmed while the board settles, when its count is 0, and on the **GAME OVER** screen (there both `HAMMER` and `SWAP` are dimmed whatever their count).

## Hammer

The hammer removes one whole stack from the board.

1. Tap `HAMMER`. The button turns yellow, the banner `TAP A STACK TO SMASH` appears and the stacks on the board bob up and down.

   ![Hammer mode: the HAMMER button is yellow and the banner says TAP A STACK TO SMASH](images/hammer-mode.png)

2. Tap a stack on the board. It breaks apart with a flash, the cell becomes empty and the hammer count goes down by one. The board then settles again, so neighbors can merge.

To cancel without using the hammer, do one of these:

- Tap `HAMMER` again.
- Tap anywhere above the buttons where there is no stack on the board: an empty or locked cell, the tray, or the space around them.
- Use `SWAP` (when you have a swap left): the swap happens, and the hammer stays unused.

If you have no hammer, or there is no stack on the board, tapping `HAMMER` only plays the "deny" sound.

## Swap

Tap `SWAP` to replace the whole tray with three new stacks. This also refills slots you have already used. The swap count goes down by one. With `SWAP 0` the button only plays the "deny" sound.
