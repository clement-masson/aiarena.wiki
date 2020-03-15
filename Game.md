# Creating a game instance

A Game instance is created by providing the constructor with 4 (required) arguments:

1. an [[AI instance|Create-your-own-AI]] for the starting player (player1)
2. a (positive) number representing the amount of time player1 has to choose his move
3. an [[AI instance|Create-your-own-AI]] for the second player (player2)
4. a (positive) number representing the amount of time player2 has to choose his move

There are also 2 facultative arguments:
- config : a configuration dictionary defining the parameters of the game.
These parameters, addressed by the dictionnary keys, are:
  + `nRows` : int : the dimension of the board (which is supposed to be a square). It must be a multiple of 2 bigger than (or equal to) 4.
  + `nPieces` : int : the number of pieces a player starts with. The initial layout of pieces on the board is as follows : assuming we watch the board from above, for the "bottom player", we start by putting a man at the bottom left corner and then put a man every two cells to the right. When we reach the end of a row, we go to the row just above, starting by the cell 2nd cell of the row if we started the one bellow from the first cell
  + `whiteStarts` : boolean : if True, the starting player (player1, represented by the AI given as 1rst argument) will be referred to as the white player. Else, it will be referred as black.

The default configuration (if none given) is:

`defaultConfig = {   'nRows': 8, 'nPieces': 12, 'whiteStarts':True, 'noCaptureMax': 25 }`

- rules : a dictionnary containing the [[rules|Rules]] of the game.

The complete signature of the Game constructor is therefor:

**gameObject = Game(IAinstance, timeLimit, IAinstance, timeLimit [, config, rules, Nlimit] )**

# Launching the game

Once a game has been created, with all the parameters needed, as above, one just need to call the `runGame()` method to actually launch the game:
```
gameObject.runGame()
```
An example is also given on the [[home page of the wiki | Home#how-do-i-use-it-]]

# The Game status, logs and summary

Once the game has ended (the call to `runGame` has terminated) -either with or without error-, you can retrieve information about the course and issue of the game in several ways through 3 attributes of the gameObject:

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

3. `gameObject.pdn` is a string containing the [Portable Draughts Notation](https://en.wikipedia.org/wiki/Portable_Draughts_Notation) of the game. If the game terminated because of an error, it will not be properly set (`None`).