## Index Folder
|File Name|File Description|File Type| 
|----|----|----|
|bin|File Folder| File Folder|
|lib|File Folder| File Folder|
|Resources|File Folder| File Folder|
|src|File Folder| File Folder|
|tmp|File Folder| File Folder|
|.gitignore|File that relates to git safe to ignore| Text Document|
|build.sh|Shell script that builds the software| Shell Script|
|clean.sh|Shell script that cleans all files (cleans bin) | Shell Script|
|contributors|Contributors to the project|Text Document|
|out.log|Compilation output|Text Document|
|README.md|How to build the program|MD File|
|run.sh|Shell script that runs the file|Shell Script|
## Bin Folder
|File Name|File Description|File Type| 
|----|----|----|
|Debug|File Folder| File Folder|
## Debug Folder
|File Name|File Description|File Type| 
|----|----|----|
|Resources|File Folder| File Folder|
|battleships.exe|executable created by the build script|Application|
|battleships.pdb|Debug database that allows the developer insight into bugs in the program| Program Debug Database|
|jpeg.dll| Data link library tied to Jpegs | Application Extension|
|libfreetype-6.dll| Data link library | Application Extension|
|libogg-0.dll| Data link library | Application Extension|
|libpng12-0.dll| Data link library | Application Extension|
|libpng13.dll| Data link library | Application Extension|
|libtiff-3.dll| Data link library | Application Extension|
|libvorbis-0.dll| Data link library | Application Extension|
|mikmod.dll| Data link library | Application Extension|
|ogg.dll| Data link library | Application Extension|
|SDL.dll| Data link library | Application Extension|
|SDL_gfx.dll| Data link library | Application Extension|
|SDL_image.dll| Data link library | Application Extension|
|SDL_mixer.dll| Data link library | Application Extension|
|SDL_net.dll| Data link library | Application Extension|
|SDL_ttf.dll| Data link library | Application Extension|
|SGSDK.dll| Data link library | Application Extension|
|smpeg.dll| Data link library | Application Extension|
|SwinGame.dll| Data link library | Application Extension|
|zlib1.dll| Data link library | Application Extension|
## Resources Folder
|File Name|File Description|File Type| 
|----|----|----|
|highscores.txt|displays high scores|Text Document|
|SwinGame.icns|SwinGame icon image for mac computers|ICNS file|
|SwinGame.ico|SwinGame icon image for windows computers|icon|
## animations Folder
|File Name|File Description|File Type| 
|----|----|----|
|splash.txt|Contains splash and explosion animation|Text Document|
|startup.txt|Contains splash and explosion animation|Text Document|
## bundles Folder
|File Name|File Description|File Type| 
|----|----|----|
|FileDialog.txt|File loader|Text Document|
|splash.txt|resourced used by the splash screen|Text Document|
## fonts Folder
|File Name|File Description|File Type| 
|----|----|----|
|FileDialog.txt|File loader|Text Document|
|arial.ttf|font file|TrueType font file|
|cour.ttf|font file|TrueType font file|
|ffaccess.ttf|font file|TrueType font file|
|maven_pro_regular.ttf|font file|TrueType font file|
## Image Folder
All files in this folder are image assets for the game. 
## Panels Folder
|File Name|File Description|File Type| 
|----|----|----|
|FileDialog.txt|Placement of label,images etc|Text Document|
## sounds
All files in this folder are sound assets for the game
## src
|File Name|File Description|File Type| 
|----|----|----|
|DeploymentController.cs|Handles user input for the deployment phase|C# Source File|
|DiscoveryController.cs|Handles input during the discovery phase|C# Source File|
|EndingGameController.cs|The EndingGameController is responsible for managing the interactions at the end of game|C# Source File|
|GameController.cs|The GameController is responsible for controlling the game and display state of game|C# Source File|
|GameLogic.cs|Opens the game and controls the game loop|C# Source File|
|GameResources.cs|Loads game resources|C# Source File|
|GameState.cs|The GameStates represent the state of the Battleships game play.|C# Source File|
|HighScoreController.cs|Controls displaying and updating high scores|C# Source File|
|MenuController.cs|Controls input at menu|C# Source File|
|UtilityFunctions.cs| This includes a number of utility methods for drawing and interacting with the mouse|C# Source File|
## Model
|File Name|File Description|File Type| 
|----|----|----|
|AIHardPlayer.cs|Controls a Hard AI|C# Source File|
|AIMediumPlayer.cs|Controls a Medium AI|C# Source File|
|AIEasyPlayer.cs|Controls an Easy AI|C# Source File|
|AIOption.cs|Controls the option for AI choice|C# Source File|
|AIPlayer.cs|Controls a default AI|C# Source File|
|AttackResult.cs|Controls the attack result of a player or enemy|C# Source File|
|BattleShipsGame.cs|Controls a major function of the game loop|C# Source File|
|Direction.cs|Direction the ship can be orientated|C# Source File|
|ISeaGrid.cs|Allows both players to see enemies grids|C# Source File|
|Player.cs|Player can attack and check if ships are destroyed|C# Source File|
|ResultOfAttack.cs|Player hit, player missed etc|C# Source File|
|SeaGrid.cs|Placement of ships on the grid and creation|C# Source File|
|SeaGridAdapater.cs|Changes from ship view to sea tile view|C# Source File|
|Ship.cs|Details about the ship itself|C# Source File|
|ShipName.cs|Ship type|C# Source File|
|Tile.cs|Tile knows its location on the grid|C# Source File|
|TileView.cs|Tile function (is there a ship on it, or is it water)|C# Source File|
|Theme.cs|Specifies an enumeration for the themes|C# Source File|