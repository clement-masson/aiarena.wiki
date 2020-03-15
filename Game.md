# Creating a game instance

A Game instance is created by providing the constructor with 5 (required) arguments:

1. one of the possible game module (chess, checkers, abalone, ...)
2. an [[AI instance|Create-your-own-AI]] for the starting player (player1)
3. a (positive) number representing the amount of time player1 has to choose his move
4. an [[AI instance|Create-your-own-AI]] for the second player (player2)
5. a (positive) number representing the amount of time player2 has to choose his move

There is also one optional argument: "gameConfig"
gameConfig is a dictionary whose key/values are given to the GameState constructor of the  module (the first argument given).
Its content is therefor specific to the kind of game.

Currently, Abalone, Chess and Connect4 do not accept any gameConfig options.
Visit [[the Checkers-options page|Checkers-options]] to know about gameConfig arguments of checkers.

```
import aiarena
# create or import your AI player1 and player2 here
gameObject = aiarena.Game(aiarena.checkers, player1, time1, player2, time2, gameConfig)
```

# Launching the game

Once a game has been created, with all the parameters needed, as above, one just need to call the `start()` method to actually launch the game:
```
gameObject.start()
```
An example is also given on the [[home page of the wiki | Home#how-do-i-use-it-]]

# The Game status, logs and summary

Once the game has ended (the call to `start` has terminated) -either with or without error-, you can retrieve information about the course and issue of the game in several ways through 3 attributes of the gameObject:

1. `gameObject.status` is a dictionnary containing the following fields:
  - gameObject.status['success'] : `bool` : is `False` if the game terminated because of an error (be it a error of a player or an internal error). It is `True` if it ended because of a Draw or a defeat of one of the players
  - gameObject.status['draw'] : `bool` : `True` if the game ended in a Draw. Else `False`
  - gameObject.status['winner'] : int : is 1 if the player1 won the game, 2 if player2 won, else None
  - gameObject.status['playerError'] : int : the number (1 or 2) of the player who did an error. None if there were no player error.
  - gameObject.status['errorID'] : `str` : An ID of the error. None if no error occurred or : 
    + 'TO' for `TimeOut` : if a player took too much time to give a response
    + 'IM' for `Invalid Mode` : if a player returned an unauthorized move
    + 'MAX' if the game ended because it reached the maximum number of steps specified at the game construction
    + 'Unknown' if the error is not one of these (may be an internal simulator error or an hardware eror)

2. `gameObject.log` is a string containing much information about the course of the game. It contains the display of every gameStates, the possible moves as determined by the simulator, the computing time for each player at each turn and a summary of the game if it ended with no error

3. `gameObject.pgn` is a string containing the [Portable Game Notation](https://en.wikipedia.org/wiki/Portable_Game_Notation) of the game. If the game terminated because of an error, it will not be properly set (`None`).