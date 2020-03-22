# Chess

## GameState
The Chess' GameState class does not have specific attributes or methods in addition to the common [[GameState Interface|GameState-Interface]]

## Cell numbering

The cells attribute of the Chess GameState class is a list of cells of size 64.
The position i in the list correspond to a position on the board, which is given by the diagram below : 

 ,----------------,    ,------------------------,
8|♜ ♞ ♝ ♛ ♚ ♝ ♞ ♜ |    | 56 57 58 59 60 61 62 63|
7|♟ ♟ ♟ ♟ ♟ ♟ ♟ ♟ |    | 48 49 50 51 52 53 54 55|
6|                |    | 40 41 42 43 44 45 46 47|
5|                |    | 32 33 34 35 36 37 38 39|
4|                |    | 24 25 26 27 28 29 30 31|
3|                |    | 16 17 18 19 20 21 22 23|
2|♟ ♟ ♟ ♟ ♟ ♟ ♟ ♟ |    |  8  9 10 11 12 13 14 15|
1|♜ ♞ ♝ ♛ ♚ ♝ ♞ ♜ |    |  0  1  2  3  4  5  6  7|
 '----------------'    '------------------------'

## Cell Class

The Cell class of the Chess module defines two methods :

* cell.type() : returns the content of the cell. See the list bellow to know the possible values returned by "type".
* cell.isWhite() : if the cell is not empty, this methods tell whether the piece in this cell is white or black.

## Cell types
* Cell.NONE
* Cell.PAWN
* Cell.ROOK
* Cell.KNIGHT
* Cell.BISHOP
* Cell.QUEEN
* Cell.KING

## Example

```

```