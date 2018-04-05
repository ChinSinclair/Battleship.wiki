| File          | Location      | Description |
| ------------- |:-------------:| -----------:|
| build.sh      | battleship/build.sh | Build the game|
| run.sh        | battleship/run.sh      |   Run the game|
| clean.sh      | battleship/clean.sh| Clean the execution|
| contributors.txt | battleship/contributors.txt      |  People who contribute to the game  |
|readme.txt     | battleship/read.txt| Sample guide to run the program|
| resources     | battleship/Resources| Resources that applied to the game such as animation, sounds, images and fonts etc.|
|highscores.txt| battle/Resources/highscores.txt|Save the high scores.|
|hit.wav, lose.wav, winner.wav, watershot.wav, sink.wav, error.wav, SwinGameStart.wav, horrordrone.mp3| battle/Resources/sounds/lose.wav| Sounds that will be played in different situation in the game, such lose, win and hit something etc.|
|deploy_button_hl.png|battleship/Resources/images|Image that is used to indicate the chosen ship|
|deploy_dir_button_horiz.png, deploy_dir_button_vert.png, diploy_play-button.png, deploy_randomize_button.png|battleship/Resources/images|Button images that are used during the deployment stage of the game|
|deploy_jpg|battleship/Resources/images|The background image for deployment stage of the game|
|discover.jpg|battleship/Resources/images|The background image for gameplay stage of the game|
|explosion.png|battleship/Resources/images|Sprite icons indicating explosion when ship is hit during the game|
|loader_empty.png, loader_full.png|battleship/Resources/images|The loading bar that indicates how much of the game is being loaded|
|main_page.jpg|battleship/Resources/images|The main page of the game|
|ship_deploy_horiz_1.png, ship_deploy_horiz_2.png, ship_deploy_horiz_3.png, ship_deploy_horiz_4.png, ship_deploy_horiz_5.png|battleship/Resources/images|The horizontal ship icon in the deployment stage of the game|
|ship_deploy_vert_1.png, ship_deploy_vert_2.png, ship_deploy_vert_3.png, ship_deploy_vert_4.png, ship_deploy_vert_5.png|battleship/Resources/images|The vertical ship icon in the deployment stage of the game|
|splash.png|battleship/Resources/images|Sprite icons indicating splash when nothing is hit when targeted during the game|
|SplashBack.png|battleship/Resources/images|Buffer image background|
|SwinGameAni.jpg, SwinGameAni.png|battleship/Resources/images|SwinGame framework startup animation|
|UtilityFunctions.vb| battleship/src/UtilityFunctions.vb|This includes a number of utility methods for drawing and interacting with the Mouse.|
|DeploymentController.vb| battleship/src/DeploymentController.vb|Controls the players' actions during the deployment phase.|
|DiscoveryController.vb| battleship/src/DiscoveryController.vb| Handled the battle phase.|
|EndingGameController.vb|battleship/src/EndingGameController.vb|Responsible for managing the interactions at the end of a game.|
|GameController.vb|battleship/src/GameController.vb|Responsible for controlling the game, managing user input, and displaying the current state of the game.|
|GameLogic.vb|battleship/src/GameLogic.vb| Main function of the program.|
|GameResources.vb|battleship/src/GameResources.vb|Stores all of the Games Media Resources, such as Images, Fonts, Sounds, Music.|
|GameState.vb|battleship/src/GameState.vb|Represent the state of the Battleships game play.|
|HighScoreController.vb|battleship/src/HighScoreController.vb|Controls displaying and collecting high score data.|
|MenuController.vb|battleship/src/MenuController.vb|Handles the drawing and user interactions from the menus in the game.|
|UtilityFunctions.vb|battleship/src/UtilityFunction.vb|A number of utility methods for drawing and interacting with the Mouse.|
|AIHardPlayer.vb|battleship/src/Model/AIHardPlayer.vb|Hard level AI players.|
|AIMediumPlayer.vb|battleship/src/Model/AIMediumPlayer.vb|Medium level AI players.|
|AIOption.vb|battleship/src/Model/AiOption.vb|Levels of AI players.|
|AIPlayer.vb|battleship/src/Model/AIPlayer.vb|AI Players' functionality.|
|AttackResult.vb|battleship/src/Model/AttackResult.vb|Gives the result after a shot has been made.|
|BattleShipsGame.vb|battleship/src/Model/BattleShipsGame.vb|It will ensure the game at least have 2 players. Also, it allows players to swap turn and check if players are destoryed.|
|Direction.vb|battleship/src/Model/Direction.vb|The direction that the ship can be oriented.|
|ISeaGrid.vb|battleship/src/Model/ISeaGrid.vb|Defines the read only interface of a Grid. This allows each player to see and attack their opponents grid.|
|Player.vb|battleship/src/Model/Player.vb|Player has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if all ships are deployed and if all ships are detroyed. A Player can also attach.|
|ResultOfAttack.vb|battleship/src/Model/ResultOfAttack.vb|The result of an attack.|
|SeaGrid.vb|battleship/src/Model/SeaGrid.vb|The grid upon which the ships are deployed.|
|SeaGridAdapter.vb|battleship/src/Model/SeaGridAdapter.vb|Allows for the change in a sea grid view.|
|Ship.vb|battleship/src/Model/Ship.vb|All details about the ship.|
|ShipName.vb|battleship/src/Model/ShipName.vb|The names of all of the ships in the game.|
|Tile.vb|battleship/src/Model/Tile.vb|Tile knows its location on the grid, if it is a ship and if it has been shot before.|
|TileView.vb|battleship/src/Model/TileView.vb|The values that are visable for a given tile.|