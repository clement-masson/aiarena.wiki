When instantiating a Game of checkers, you can give a gameConfig dictionary.
This dictionary can contain:
- a 'config' dictionary
- a 'rules' dictionary

## The Config dictionary
It can contain:
  + `nRows` : int : the dimension of the board (which is supposed to be a square). It must be a multiple of 2 bigger than (or equal to) 4.
  + `nPieces` : int : the number of pieces a player starts a game with.

The default configuration (if none given) is:

`defaultConfig = { 'nRows': 8, 'nPieces': 12 }`


## The rules dictionary
There are 4 different rules you you can set, which are listed below.
This makes it possible to play with either [International rules](https://en.wikipedia.org/wiki/International_draughts), [English Draughts rules](https://en.wikipedia.org/wiki/English_draughts) (checkers) or some custom rules of yours.

The tunable rules are the following : 
* `rules['menCaptureBackward']` : `bool`: if `True` then men can capture by jumping an opponent piece both forward or backward (as in International rules). Else, only forward (as in checkers).
* `rules['kingsCanFly']` : `bool`: if `True` then the kings (actually queens) can move and capture several cells away. See the figures below.
* `rules['menMustStop']` : `bool`: if `True` then : if a man arrives on the last line after having captured some oponent piece(s), then it has to stop there even if it is in position allowing for further captures.
* `rules['noCaptureMax']` : `int`: the number of move without capture before the game is declared a Draw.

About the Queen movements: 

![Queens moves](http://www.ffjd.fr/lib/diagramme-fleche.php?position=B:D28&fleche=F:28,22,17,11,06/F:28,23,19,14,10,05/F:28,32,37,41,46/F:28,33,39,44,50)  ![Queen capture](http://www.ffjd.fr/lib/diagramme-fleche.php?position=B:D46/N:23&fleche=F:46,19,14,10,05)  ![Queen rafle](http://www.ffjd.fr/lib/diagramme-fleche.php?position=B:D41,49/N:19,09,12,38,10&fleche=F:41,14,03,21,43)

Images from [http://www.ffjd.fr](http://www.ffjd.fr/Web/index.php?page=reglesdujeu)