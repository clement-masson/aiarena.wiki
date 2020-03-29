# Summary

1. [[Installation|Home#installation]]
2. [[What is in the package ?|Home#what-is-in-the-package-]]
3. [[How to use it ?|Home#how-do-i-use-it-]]

# Installation

You need at least python3.6. In the following commands, pip refers to python3 pip.

For a system-wide installation : 

`pip install git+https://github.com/clement-masson/aiarena.git@master`

**If you want a user installation or do not have permissions for a system install :** 

`pip install --user git+https://github.com/clement-masson/aiarena.git@master`

# What is in the package ?

The package provides a class "Game" which is used to create a game (of any available type) between two "players". These "players" can be AI, that's to say instances of classes implementing a "play" method, or  an instance of the ManualBrain class, which lets a human enter his move on the keyboard. This way, this package can be used to make AI compete or a human play against the machine.

Currently, the available games are : 
- Chess
- Checkers
- Connect4
- Abalone

Each type of game has its own:
-  [[GameState|GameState-Interface]] class which encapsulates a game state (the boardState plus other needed variable to entirely describe the game state)
- Move class which represent a possible move
- Cell class which represent the content of a cell on the board

More help about how to create its own AI is available on [[the AI requisites page|Create-your-own-AI]].

# How do I use it ?

To actually launch a game, you'll just need to create a tiny python script in which you import the package and create a Game instance with the appropriate arguments (basically AIs instances and game parameters) and run the game.

Here is a runnable example to launch a game of Chess between a human and an AI called 'myAI' defined in the module named 'myAI.py' located in the same directory as the file containing this script:

    import aiarena
    from myAI import myAI
    
    brain1 = aiarena.ManualBrain()
    human_time = 10 #the human will have 10 secs to play
    brain2 = myAI(my_AI_arguments)
    ai_time = 1 #the AI will only have 1 sec to play
    game = aiarena.Game(aiarena.chess, brain1, human_time, brain2, ai_time)
    game.displayLevel = 1   # this prints the board after each move
    game.start()
    print(game.pgn) #print the summary of the game. 

PGN stands for Portable Game Notation

# Create your own AI

see the dedicated wiki page : [[Create your own AI|Create-your-own-AI]]
