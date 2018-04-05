## What works the way it should?
1. When the target is hit or missed, it shows the correct images and sound effects.
2. All the buttons on the page work the way they should be, such as the Surrender button to quit the game.
3. When user hit or missed the target, the description is displayed correctly indicating hit or missed target. 

## What works the way it should not?
When running the old VB.Net code, there are some major bugs that occurred in the process.
1. The rotation of the battleship only works horizontally, but not vertically, as battleship selected is deleted upon clicking of either rotation buttons, and user is required to place the battleship selected. 
2. User is unable to place the battleship in the correct position as where the mouse is pointing at, though the battleship is placed 3 blocks below the mouse position.
3. User is having a hard time to click on the Play button, as the area of the Play button and other buttons are more likely to be considered as in the grid area to place the battleships.
4. There is no Easy or Medium mode of AI difficulty in the program.
5. During the game with AI, the shots count do not work properly as the count continues to increment by 1 when the same block is clicked for several times.
6. When the AI hits user’s battleships, the description states that “AI hit the enemy’s ship”, instead of “AI hit your ship”.
7. The high score of game when the game completes is not recorded properly, as it does not appear in the High Score page.