# User Interface

This is a general description of each screen mentioned in the [Game Screens and Flow](https://github.com/jackgray36/Battleships/wiki/Game-screens-and-flow) section.

### Splash screen
Simple image that loads upon the game being opened. Followed by a loading screen as the game loads the required resources.

### Main menu
Gives 4 options:
#### Play
* Allows you to start a new game with an AI of the difficulty selected in settings.

#### Setup
* Allows you to choose between easy, medium, and hard AI settings.

#### Scores
* Allows you to view the highscore leaderboard.

#### Quit
* Allows you to exit the game.

### In-game
#### Deployment (setup phase)
* Here is where the player gets to set up their board by placing all their ships.
* All of the ships the player can place (as well as which is selected) and how much space they take up is shown on the left of the screen.
* The player can use the arrow buttons above (or the arrow keys) to chose the orientation for the ships they place.
* The player can use the randomiser button (or the R key) to randomise the placement of their ships.
* The player can place their selected ship by clicking on the board.
* After the player has placed all their ships, a play button appears that they can click on to start the game.

#### Discovery (main phase)
* Here the player can see a representation of their board, showing where the enemy has shot at, down in the bottom left, and a board showing where they have attacked the enemy on the right.
* Over to the left is a record of how many shots the player has taken, and how many of those were hits and misses.
* Below the main board is where the information pop-ups appear (described below).

#### Pop-ups
There are some events that will display a pop-up with information.  These include:
* Notifying you if you or the enemy have missed.
* Notifying you if you or the enemy have struck the opponent's ship.
* Notifying you which ship has been destroyed after anyone destroys a ship.
There is an additional popup that covers the main board. this occurs at the end of the game and informs the player whether they have won or lost.

#### In-game menu
When the escape key is pressed during the discovery or deployment phases, it brings up a menu with the following options:
* Resume: Allows the game to continue.
* Surrender: Ends the current game and returns to the main menu.
* Quit: Quits the program.

#### Game end
After the game ends, it transitions to the highscores screen, asking for the player to input their name if they scored a highscore, and then back to the main menu.