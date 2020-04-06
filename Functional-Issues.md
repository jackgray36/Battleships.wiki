## List of things which work as intended
* Players take turns marking coordinates on their grid. When hitting a ship they are rewarded with an additional turn.
* Scores are saved and loaded correctly
* The game correctly reports which ship has been destroyed
* Menus all work as intended (excluding the issue with AI difficulty mentioned below)

## List of current functional issues 

* The in-game mouse is not calibrated properly with the user's mouse when placing ships - Meaning when you click on a tile to change a ship's position, it changes it on an offset. 
* The shots counter keeps increasing even if you don't actually shoot (IE when you target an already targetted spot).
* The game presents three options for AI difficulty (easy, medium, and hard), however, the code doesn't yet fully support this. All selections will generate a hard AI player.
* Incorrect coordinates are reported when triggering an error for placing a ship on an occupied space
* Highscore name entry field isn't wide enough to display all three letters at once