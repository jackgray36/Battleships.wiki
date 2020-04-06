# Gameplay
### Primary Objective
The game is a 2 player game, where each player's objective is to eliminate the opposite player's battleships. Players take in turns attempting to sink the other player's ships, and whoever manages to sink the other player's ships first wins the game.
 
### Game Loop
This is a turn based game, where each player takes turns guessing a location on the other player's grid, who responds with either "hit" or "miss" depending on whether the player hits a ship or not. When a ship is successfully sunk, the player notifies the other player which ship they have sunk. The game ends when a player successfully sinks all of the other player's ships. 

### Grid Overlay
Each player is provided with two 10x10 grids, one which displays all the player's battleship information, and another which displays the enemy's battleship information. After a tile in the grid is attacked, it changes to represent if the attack was a hit or a miss. 

### Battleships
Each player has to place 5 ships on the grid. These ships are of varying sizes. Below are the ships which the user must place and their sizes:
* Aircraft Carrier (1x5)
* Battleship (1x4)
* Destroyer (1x3)
* Submarine (1x2)
* Tug (1x1)