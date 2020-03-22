# How can I create my own AI ?

To be used by a Game instance, your AI should be a class implementing:
- a play method. This method will be the one called by the Game instance everytime it is your AI's turn. Through the arguments of the method, the game will give your AI the current state of the game and a deadline before which your AI must return a response. The signature of play is the following: 
`Move play(self, gameState, time)`
  + Inputs:
    * gameState is the current game state
    * time is the time (in seconds) given to your AI to return a response.
  + Output:
    The method must return a instance of Move. It has to be a valid move, otherwise the game is lost.
- the `__str__` special method: this one should return a string specifying the name of your AI. This name will be the one used in the logs and in the pgn summary of the game.

# Always playing as White

Coding an AI should not take into consideration the color of the player being played by the AI. For this reason, as a default behaviour, the Game instance running the game "inverts" the gameState before presenting it to the black AI for it to choose a move. This way, the AI controlling the black player receives a gameState instance in which its pieces are the white ones, as if it was playing the White player (and `gameState.isWhiteTurn` is always True for the gameState they receive as argument of `play`). _**Thanks to this trick, you can code your AI considering that you are controlling the white pieces - as if you were the white player.**_
_**If you want to deactivate this default behaviour, your AI instance should have an attribute called `alwaysSeeAsWhite` set to `False`.**_. **This is not recommended**.

# Skeleton
Therefore, below is the most basic skeleton of an AI called 'myAI' put in a file 'myAI.py'

    import aiarena 
    
    class myAI:
      def __init__(self, *args, **kwargs):
        pass
      
      def play(self, gameState, time):
        pass
      
      def __str__(self):
        return 'myAI'

Then you play against this AI as described in the [[home|Home#how-do-i-use-it-]] page.
Of course this AI would not work as such since the play method should return a Move (here the Game instance would raise an InvalidMove error).

You should carefully read the doc about [[GameState|GameState-Interface]] and Cell class of the game to be aware of the methods they provide.