# Getting Started

This page walks you through your first game. It uses the address parameter `?seed=42`, so you get the same stacks as in the screenshots below. If your system or browser asks for reduced motion, use `?seed=42&noreducedmotion` instead; otherwise the stacks differ from the first clear on (see [Command Line](Command-Line#address-parameter-seed)).

1. Start the game server as described in [Installation](Installation#start-the-game):

   ```sh
   bun run dev
   ```

2. Open `http://localhost:5173/?seed=42` in your browser. The title screen shows the name **HEXEN**, three sample stacks, four short rules and the blinking text **TAP TO START**.

   ![Title screen with the HEXEN logo, the rules DRAG STACKS ONTO THE BOARD, SAME COLORS ON TOP MERGE, 10 OF ONE COLOR CLEAR, DO NOT FILL THE BOARD and TAP TO START](images/title-screen.png)

3. Click (or tap) anywhere on the game. A new game starts. You see:
   - **SCORE 0** in the top left corner and **BEST** with your best score in the top right corner,
   - the hint **NEXT CELL AT 10** under the score,
   - the board: 7 empty grey cells in the middle and 12 dark blue locked cells around them, each showing the score that unlocks it,
   - the tray under the board with three stacks,
   - the buttons **HAMMER 2**, **SND ON** and **SWAP 2** at the bottom.

   ![A new game: empty board with locked cells showing their unlock scores, three stacks in the tray and the HAMMER 2, SND ON and SWAP 2 buttons](images/new-game.png)

4. Press the mouse button on the left stack in the tray, move it over the middle cell of the board and release the button. While you move the stack, the cell it will land on turns light grey. The stack now stands on the board.

   ![A stack being dragged from the tray, the target cell under it is highlighted light grey](images/drag-stack.png)

5. Place the middle tray stack on a cell next to it. Its top piece is red like the stack you just placed, so the red pieces hop onto one stack: this is a **merge** (see [Rules](Rules#merging)).
6. Keep placing stacks. When all three tray stacks are used, the tray is filled with three new stacks.
7. When a stack has 10 or more pieces of one color on top, they disappear one by one and you score points. At 10 points the first locked cell opens and the banner **NEW CELL UNLOCKED** appears.

   ![The banner NEW CELL UNLOCKED at score 12, one outer cell is now grey and open](images/cell-unlocked.png)

8. The game is over when every open cell holds a stack and you have no hammer left. The **GAME OVER** box appears; clicks are ignored for a moment (under one second) until the blinking text **TAP TO PLAY AGAIN** appears. Then click anywhere to play again.

Next: [Basic Usage](Basic-Usage) explains both ways to place stacks, and [Rules](Rules) explains scoring in detail.
