These parameters, addressed by the dictionnary keys, are:
  + `nRows` : int : the dimension of the board (which is supposed to be a square). It must be a multiple of 2 bigger than (or equal to) 4.
  + `nPieces` : int : the number of pieces a player starts with. The initial layout of pieces on the board is as follows : assuming we watch the board from above, for the "bottom player", we start by putting a man at the bottom left corner and then put a man every two cells to the right. When we reach the end of a row, we go to the row just above, starting by the cell 2nd cell of the row if we started the one bellow from the first cell
  + `whiteStarts` : boolean : if True, the starting player (player1, represented by the AI given as 1rst argument) will be referred to as the white player. Else, it will be referred as black.

The default configuration (if none given) is:

`defaultConfig = {   'nRows': 8, 'nPieces': 12, 'whiteStarts':True, 'noCaptureMax': 25 }`

- rules : a dictionnary containing the [[rules|Rules]] of the game.

The complete signature of the Game constructor is therefor:

**gameObject = Game(IAinstance, timeLimit, IAinstance, timeLimit [, config, rules, Nlimit] )**