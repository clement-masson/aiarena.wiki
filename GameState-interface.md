All available games in the package implement a GameState class whose instances hold the state of a game at a given time.
Each game type of game has of course its own features but all have some attributes and methods in common.
In very game type, by convention, the first player to play is called the "white" player.

## Creation
All game types allow creating a starting position state by calling the GameState constructor : 

```
import aiarena
my_gamestate = aiarena.checkers.GameState()
my_gamestate = aiarena.chess.GameState()
my_gamestate = aiarena.connect4.GameState()
my_gamestate = aiarena.abalone.GameState()
```

In addition, each game may accept other arguments. For instance, see [[Checkers-Options|Checkers-Options]]

## Member variables
Each kind of game (chess, checkers, ...) has specific attributes. Nonetheless, all share some common attributes

* `gameState.cells` : list of Cell objects (game specific) : state of the board
* `gameState.isWhiteTurn` : boolean : True if it is the White player's turn 

If not mentioned otherwise, white players always start a game.

## Member functions
Here are the methods that are available in the GameState class of all game kinds.

* `gameState.findPossibleMoves()` : returns all the authorized moves in the current game state
* `gameState.doMove(move, inplace=False)` : applies the given move to the current game state. If `inplace` is set to `True`, the move is applied to gameState directly. If `inplace` = `False`, it creates a copy of gameState and applies the move to it.
* `gameState.findNextStates()` : returns all reachable states for the next player. This is basically a shortcut for finding the possible moves and applying each move to the current state.
* `gameState.copy()` : returns a deep copy of the state
* `gameState.getCell(i, j)` : returns the content of the cell whose coordinates are (i,j)
* `gameState.checkTermination()` : returns 0 if the game is not finished, 1 if player 1 (white) wins, 2 if player 2 wins, 3 if the game state is a draw.
* `gameState.display()` : print a visual representation of the game state.


## Use case example
    import aiarena 

    # creates an initial Chess game state
    gS = aiarena.chess.GameState()  

    # find the possible reachable states from this one
    possible_moves = gS.findPossibleMoves()

    # Get the content of the board for the first possible move.
    boardstate = gS.findNextStates()[0].cells

    # Display the second possible state
    gS.findNextStates()[1].display()

