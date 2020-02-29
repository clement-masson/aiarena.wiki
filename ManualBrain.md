# Description
This basic brain is the one you should instantiate and give to the [[Game|Game]] constructor if you want a player be a human.

At the construction of the ManualBrain instance, a prompt will ask you to enter a name for the player.

At every turn of the corresponding player, it will prompt the available moves and ask you to enter one of these.

# Use
    #To launch a game of checkers between two (human) players with the default config:
    import aiarena
    brain1 = aiarena.ManualBrain()
    brain2 = aiarena.ManualBrain()
    timeLimit = 10 # each player will have 10 seconds to play
    game = aiarena.Game(aiarena.checkers, brain1, timeLimit, brain2, timeLimit)
    game.runGame()
    print(game.pgn) # display the game summary