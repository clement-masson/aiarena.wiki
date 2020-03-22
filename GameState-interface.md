All available games in the package implement a GameState class whose instances hold the state of a game at a given time.
Each game type of game has of course its own features but all have some attributes and methods in common :



## Member variables
* `gameState.isWhiteTurn` : boolean : True if it is the White player's turn 
* `gameState.cells` : list of [[cells|Cell]] : list of the content of all cells on the board

## Member functions
* `gameState.findPossibleMoves()` : returns all the authorized moves in the current game state
* `gameState.doMove(move, inplace=False)` : applies the given move to the current game state. If `inplace` is set to `True`, the move is applied to gameState directly. If `inplace` = `False`, it creates a copy of gameState and applies the move to it.
* `gameState.findNextStates()` : returns all reachable states for the next player. This is basically a shortcut for finding the possible moves and applying each move to the current state.
* `gameState.copy()` : returns a deep copy of the state
* `gameState.getCell(i, j)` : returns the content of the cell whose coordinates are (i,j)
* `gameState.display()` : print a visual representation of the game state.


## Use case example
    import aiarena 

    # creates an initial Chess game state
    gS = aiarena.chess.GameState()  

    # find the possible reachable states from this one
    possible_moves = gS.findPossibleMoves()

    # Get the content of the board for the first possible move.
    boardstate = gS.findNextStates()[0].cells
