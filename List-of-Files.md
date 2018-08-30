* GameLogic.vb

    * Opens new graphics window

    * Loads resources

    * Handles game loop

* GameResources.vb

    * Loads fonts

    * Loads images

        * Background

        * Deployment

        * Ships

    * Loads sounds

    * Loads music

    * Handles loading screens

* GameState.vb

    * Holds enum list

        * Enums of each different screen the player can view

* HighScoreController.vb

    * Handles highscores

* MenuController.vb

    * Holds scripts for the main menu

* UtilityFunctions.vb

    * Interactions with the mouse

* DeploymentController.vb

    * Handles player placement of ships

* DiscoveryController.vb

    * Handles attacks

        * If hit or miss

* EndingGameController.vb

    * Handles end game screen

* GameController.vb

    * Starts new game

    * Handles game state

        * Which turn

        * Changes to grid

        * Attacks

    * Handles user input

* AIHardPlayer.vb

    * Hard ai

* AIMediumPlayer.vb

    * Medium difficulty AI

* AIOption.vb

    * Enum of difficulty of ai

* AIPlayer.vb

    * Easy AI

* AttackResult.vb

    * Handles the outcome of an attack

* BattleShipsGame.vb

    * Holds the rules of the game

        * Turns

        * If all ships are deployed

* Direction.vb

    * Enum of ship direction for placement

* ISeaGrid.vb

    * Handles grid events

        * If grid square was shot

* Player.vb

    * Handles both players details

        * Ships

        * Shots to hits

        * Score

* ResultOfAttack.vb

    * Enums of attack outcome

*  SeaGrid.vb

    * Handles the grid used in the game

* SeaGridAdapter.vb

    * Allows the grid to be changed

* Ship.vb

    * Handles ships and their details

        * Name

        * Location

        * Status

* ShipName.vb

    * Enums of different ship types

* Tile.vb

    * Holds knowledge of a tile

        * Empty

        * Hit

        * If is ship

* TileView.vb

    * Enums of visible states of a tile

