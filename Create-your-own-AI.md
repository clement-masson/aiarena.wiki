# How can I create my own AI ?

It's a good idea to implement your AI as a class. This way you will be able to instantiate two different instances with their own internal state and make them fight against each other.

You should carefully read the doc about [[GameState|GameState]], [[BoardState|BoardState]] and [[Cell|Cell]] to be aware of the methods they provide.

To be a valid AI the simulator can use, the AI you code must provide some methods listed below.

# Constraints
- a play method. This method will be the one called by the Game instance everytime it is your AI's turn. Through the arguments of the method, the game will give your AI the current state of the game and a deadline before which your AI must return a response. The signature of play is the following: 
`GameState play(self, GameState gS, Deadline dl)`
  + Inputs:
    * gS is the current game state
    * dl is a [[Deadline | Deadline ]] instance allowing your AI to access how much time is remaining before the end of its turn.
  + Output:
    The method must return a instance of GameState corresponding to the state in which your AI wants to go. It must be one of the reachable state (given the checkers rules) from the current state
- an overloading of the `__str__` special method: this one should return a string specifying the name of your AI. This name will be the one used in the logs and in the pdn summary of the game.

# Always playing as White

Coding an AI should not take into consideration the color of the player being played by the AI. For this reason, as a default behaviour, the Game instance running the game "inverts" the gameState before presenting it to the black AI for it to choose a move. This way, the AI controlling the black player receives a gameState instance in which its pawns are the white ones, as if it was playing the White player (and `gameState.isWhiteTurn` is always True for the gameState they receive as argument of `play`). _**Thanks to this trick, you can code your AI considering that you are controlling the white pieces - as if you were the white player.**_
_**If you want to deactivate this default behaviour, your AI instance should have an attribute called `alwaysSeeAsWhite` set to `False`.**_  In this case, you can look at the `isWhiteTurn` attribute of the gameState your AI receives through `play` to know what color you are. **This is not recommended**.

# Skeleton
Therefore, below is the most basic skeleton of an AI called 'myAI' put in a file 'myAI.py'

    import IN104_simulateur as simu 
    Cell = simu.Cell #it is not used here but you will likely need it for your AI
    
    class myAI:
      def __init__(self):
        self.alwaysSeeAsWhite = True
      
      def play(self, gameState, deadline):
        pass
      
      def __str__(self):
        return 'myAI'

Then you play against this AI as described in the [[home|Home#how-do-i-use-it-]] page.
Of course this AI would not work as such since the play method should return a GameState (here the simulator would raise an InvalidMove error).

Your AI constructor (`__init__`) could take arguments such as a name or parameters influencing the actual behaviour, such that you can instantiate two AIs with different parameters.