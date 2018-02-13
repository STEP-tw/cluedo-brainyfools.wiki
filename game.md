## Properties
`players` _is an object consists all player details_

`Path` _is a model which holds rooms and its endpoints_

`turn` _indicates the current player's index_

`numberOfPlayers` _consists of number of players playing in game_

`Suspicion` _is a model which holds Combination, suspector, canceller and cancellation card_

`currentSuspicion` _holds the current suspicion that has been raised_

`CardHandler` _is a model which holds all types of cards_

`gameStatus` _indicates the status of the game_

`murderCombination` _holds the winning Combination (which is murder combination)_

`currentDiceValue` _holds the dice value that rolled currently_

`currentAccusation` _holds the current accusation that has been raised_



## Methods

`addPlayer` _will add new player to the game_

`havePlayersJoined` _is used to check whether all the given number of players are joined or not_

`start` _will generate a murder combination and distribute remaining cards to players_

`getGameStatus` _gives the current game status_

`rollDice` _generates random number ranging from 1-6_

`validatePosition` _validates the given position valid or not_

`changePlayerPosition` _updates the position of the Player_

`suspect` _will create suspicion with suspector and Combination_

`cancelSuspicion` _will check the given card is included in suspicion combination or not_

`canSuspect` _verifies that the given combination is valid or not_

`getSuspicion` _gives the current suspicion combination_

`getCanceller` _gives the canceller of the suspicion_

`canAccuse` _checks whether player can accuse or not and also verifies accusation combination_

`accuse` _will change the game status or deactivates player_

`changeGameStatus` _will change the game status_

`deactivatePlayer` _will deactivates player_

`changeTurn` _changes the current player and also clears currentSuspicion_

`getNextPlayer` _gives next player that has to play_
