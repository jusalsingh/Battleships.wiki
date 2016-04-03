DeploymentController.vb- This file helps the player set up the ships on the board by responding a list of commands.

DiscoveryController.vb- This file enables the user to attack the ships and draw the attack sequence. it also allows the user to enter the game menu which can also pause the game. 

EndingGameController.vb- This file takes the player through the end sequence of the game where the player is either declared the winner or the loser.

GameController.vb- This file controls the game by using different modules and putting them together to run the game. I also looks for the user's inputs and keep track of the current state of the game.

GameLogic.vb- This is the file from where the game starts the game from.

GameResources.vb- This file includes the resources used in the game such as font types, sound tracks and images.

GameState.vb- This file defines the different which indicates what part of the game the user is at.

HighScoreController.vb- Keeps track of the scores of the player by ranking from the highest to the lowest score. It also keeps a recored of the name of the player.

MenuController.vb- Draws the menu and looks after users' interaction with the menu.

UtilityFunctions.vb- Includes method which reacts to the mouse.

AIHardPlayer.vb- Sets the AI player difficulty to hard in the game.

AIMediumPlayer.vb- Sets the AI player difficulty to medium in the game.

AIOption.vb- Defines the AI difficulty options as easy, medium and hard.

AIPlayer.vb- Defines AI player's characteristics such as to deploy ships and attack the human player's ships.

AttackResult.vb- Determines the result of an attack such as whether the attack was a hit or miss.

BattleShipsGame.vb- Deploys the two players to the game and allows them take turns in attacking each other and look if one of the two players have lost.

Direction.vb- Defines which way the ship is pointing towards.

ISeaGrid.vb- Shows the grids where the player sees any previous attacks previously made and the grids which had a successful attack. 

Player.vb- Defines the player's characteristics such as the ships deployed and the number of ships destroyed.

ResultOfAttack.vb- The different attack results such as the attack being a hit, miss, ship destroyed, shot already and game over to signal all opponents ships destroyed.

SeaGrid.vb- The grid upon which the ships are deployed has information of the ships killed and remaining ships.

SeaGridAdapter.vb- Changes the grid upon which the ship is placed into sea water and signal if there's been a hit.

Ship.vb- Defines the type of ship with reference to its name, location, size, the number of hits taken and if its still deployed.

ShipName.vb- Defines the different types of ships and the number of grids it takes up.

Tile.vb-Defines tile's characteristics as having a location and knows if it has been shot.

TileView.vb- Defines the different ways the tile can be viewed as for example masking a ship or previously been attacked but missing to hit the ship.