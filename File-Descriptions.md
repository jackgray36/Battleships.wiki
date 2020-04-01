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
|DeploymentController.vb|Handles user input for the deployment phase|Visual Basic Source File|
|DiscoveryController.vb|Handles input during the discovery phase|Visual Basic Source File|
|EndingGameController.vb|The EndingGameController is responsible for managing the interactions at the end of game|Visual Basic Source File|
|GameController.vb|The GameController is responsible for controlling the game and display state of game|Visual Basic Source File|
|GameLogic.vb|Opens the game and controls the game loop|Visual Basic Source File|
|GameResources.vb|Loads game resources|Visual Basic Source File|
|GameState.vb|The GameStates represent the state of the Battleships game play.|Visual Basic Source File|
|HighScoreController.vb|Controls displaying and updating high scores|Visual Basic Source File|
|MenuController.vb|Controls input at menu|Visual Basic Source File|
|UtilityFunctions.vb| This includes a number of utility methods for drawing and interacting with the mouse|Visual Basic Source File|
## Model
|File Name|File Description|File Type| 
|----|----|----|
|AIHardPlayer.vb|Controls a Hard AI|Visual Basic Source File|
|AIMediumPlayer.vb|Controls a Medium AI|Visual Basic Source File|
|AIOption.vb|Controls the option for AI choice|Visual Basic Source File|
|AIPlayer.vb|Controls a default AI|Visual Basic Source File|
|AttackResult.vb|Controls the attack result of a player or enemy|Visual Basic Source File|
|BattleShipsGame.vb|Controls a major function of the game loop|Visual Basic Source File|
|Direction.vb|Direction the ship can be orientated|Visual Basic Source File|
|ISeaGrid.vb|Allows both players to see enemies grids|Visual Basic Source File|
|Player.vb|Player can attack and check if ships are destroyed|Visual Basic Source File|
|ResultOfAttack.vb|Player hit, player missed etc|Visual Basic Source File|
|SeaGrid.vb|Placement of ships on the grid and creation|Visual Basic Source File|
|SeaGridAdapater.vb|Changes from ship view to sea tile view|Visual Basic Source File|
|Ship.vb|Details about the ship itself|Visual Basic Source File|
|ShipName.vb|Ship type|Visual Basic Source File|
|Tile.vb|Tile knows its location on the grid|Visual Basic Source File|
|TileView|Tile function (is there a ship on it, or is it water)|Visual Basic Source File|