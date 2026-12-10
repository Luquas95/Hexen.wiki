# Rules

## The board

The board is a hexagon of 19 cells. At the start the 7 inner cells are open and the 12 cells of the outer ring are locked. A locked cell is dark blue and shows the score that unlocks it.

| Unlock order | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Score | 10 | 20 | 30 | 45 | 60 | 80 | 100 | 125 | 150 | 180 | 215 | 250 |

The hint `NEXT CELL AT N` under the score shows the next threshold. When your score reaches it, the cell opens with a sparkle and the banner `NEW CELL UNLOCKED` appears, unless a later banner of the same move replaces it (for example `+1 SWAP` at 100 points; see [Hammer and Swap](Hammer-and-Swap)).

![The banner NEW CELL UNLOCKED after the score passed 10](images/cell-unlocked.png)

## Stacks

A stack is a pile of colored pieces. Only the run of same-colored pieces on top matters for merging and clearing. Tray stacks have 2 to 6 pieces in 1 to 3 color runs.

## Merging

After you place a stack, every group of touching stacks that show the same color on top gathers that color on one stack of the group:

- The pieces gather on the "purest" stack of the group (the one with the fewest color runs); on a tie, on the stack with the most pieces of that color on top.
- The stacks farthest from it hop first, neighbor to neighbor, so no piece of that color is left behind.
- A merge can uncover a new top color, which can start the next merge. This is a chain.

## Clearing and score

When the top run of a stack reaches **10 pieces of one color**, the run disappears piece by piece.

- Each cleared piece is worth 1 point.
- Several clears caused by the same move score more: the second clear counts every piece twice, the third three times, and so on.
- A popup over the stack shows the points, for example `+10`, or `+20 X2` for the second clear of a chain.

## New colors

The game starts with 3 piece colors (red, green, blue). More colors join as the score grows, and the banner `NEW COLOR!` appears:

| Score | Colors in play | New color |
|---|---|---|
| 0 | 3 | red, green, blue |
| 60 | 4 | yellow |
| 160 | 5 | pink |
| 320 | 6 | white |
| 520 | 7 | orange |

## End of the game

When every open cell holds a stack:

- If you still have a hammer, the banner `BOARD FULL - USE HAMMER` appears. Use the hammer to free a cell (see [Hammer and Swap](Hammer-and-Swap)).
- If you have no hammer left, the game is over. The **GAME OVER** box shows your score and your best score. When the score is above 0 and at least your best score (a new best, or the same as your best), `BEST` is shown in yellow; otherwise it is shown in lavender.

![The banner BOARD FULL - USE HAMMER on a full board, with HAMMER 4 still available](images/board-full.png)

![The GAME OVER box with SCORE 364 and BEST 364, the HAMMER button shows 0](images/game-over.png)

After a short pause the box shows `TAP TO PLAY AGAIN`; tap anywhere to start a new game.
