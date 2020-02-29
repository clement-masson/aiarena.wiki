# Summary

1. [[Installation|Home#installation]]
2. [[What is in the simulator ?|Home#what-does-come-with-the-simulator-]]
3. [[How to use it ?|Home#how-do-i-use-it-]]

# Installation

You need python3 (python2 not tested). In the following commands, pip refers to python3 pip.

For a system-wide installation : 

`pip install git+https://github.com/clement-masson/IN104_simulateur.git@master`

**If you want a user installation or do not have permissions for a system install :** 

`pip install --user git+https://github.com/clement-masson/IN104_simulateur.git@master`

# What does come with the simulator ?

The simulator provides the core components needed to  launch a game of draughts between two AIs and let you use them to implement your own AI. The simulator also comes with all what is needed to let a human play against an AI or another human. [[Rules|Rules]] are tunable so that you can play with checkers (English draughts) rules or with International rules.

The components you'll need to use to launch games:
- the [[Game|Game]] class which can run a game
- (optionally) the [[ManualBrain|ManualBrain]] class which is needed to let a human be one of the player

The components you'll likely need to use to code your own AI are: 
- the [[BoardState|BoardState]] which encapsulate the state of the board (basically the pieces' position) of a game
- the [[GameState|GameState]] class which encapsulates a game state (the boardState plus other needed variable to entirely describe the game state)
- the [[Cell|Cell]] static class which provides some utility function about pieces (man, kings ...)

More help about how to create its own AI is available on [[the AI requisites page|Create-your-own-AI]].

# How do I use it ?

To actually launch a game, you'll just need to create a tiny python script in which you import the simulator package (and if needed, the modules providing the AIs), create a Game instance with the appropriate arguments (basically AIs instance and game parameters) and run the game.

Here is a runnable example to launch a game between a human and an AI called 'myAI' defined in the module named 'myAI.py' located in the same directory as the file containing this script:

    import IN104_simulateur as simu
    from myAI import myAI
    
    brain1 = simu.ManualBrain()
    human_time = 10 #the human will have 10 secs to play
    brain2 = myAI()
    ai_time = 1 #the AI will only have 1 sec to play
    game = simu.Game(brain1, human_time, brain2, ai_time)
    game.displayLevel = 1   # this prints the board after each move
    game.runGame()
    print(game.pdn) #print the summary of the game. 

PDN stands for [Portable Draughts Notation](https://en.wikipedia.org/wiki/Portable_Draughts_Notation)

# Create your own AI

see the dedicated wiki page : [[Create your own AI|Create-your-own-AI]]
