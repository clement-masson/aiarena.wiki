# Connect4

## GameState
In addition to the common https://github.com/clement-masson/aiarena/wiki/GameState-Interface[GameState Interface], the Checkers' GameState class has the specific attributes : 

* noCaptureCounter : the number of move since the last capture. It is used to declare a draw when it goes over some threshold (usually 25).

## Cell numbering

The cells attribute of the GameState class is a list of cells of size HEIGHT x WIDTH.

The position i in the list correspond to a position on the board. 

Below is an EXAMPLE in the case HEIGHT = WIDTH = 8. 

  ,----------------,    ,----------------,
0 |   *   *   *   *|    |   0   1   2   3|
1 | *   *   *   *  |    | 4   5   6   7  |
2 |   *   *   *   *|    |   8   9  10  11|
3 |                |    |12  13  14  15  |
4 |                |    |  16  17  18  19|
5 | o   o   o   o  |    |20  21  22  23  |
6 |   o   o   o   o|    |  24  25  26  27|
7 | o   o   o   o  |    |28  29  30  31  |
  '----------------'    '----------------'
    0 1 2 3 4 5 6 7


You can access the cell of row i and column j with the GameState.getCell(i,j) method.

## Cell Class

The cell instances of the Chess module have two attributes :

* cell.type : the content of the cell. See the list bellow to know the possible values of "type".
* cell.isWhite : if the cell is not empty, this tells whether the piece in this cell is white or black.

## Cell types
* checkers.cell.NONE
* checkers.cell.MAN
* checkers.cell.KING

## Example

```
>>> import aiarena
>>> g = aiarena.checkers.GameState()
>>> c = g.cells[0]
>>> c.isWhite
False
>>> c.type == aiarena.checkers.cell.MAN
True
>>> c = g.getCell(7,6)
>>> c.isWhite
True
>>> c.type == aiarena.checkers.cell.MAN
True
```