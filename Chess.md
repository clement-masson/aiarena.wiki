# Chess

## GameState
The Chess' GameState class does not have specific attributes or methods in addition to the common [[GameState Interface|GameState-Interface]]

## Cell 

The Cell class of the Chess module defines two methods :

cell.type() : returns the content of the cell. See the list bellow to know the possible values returned by "type".
cell.isWhite() : if the cell is not empty, this methods tell wheteher the piece in this cell is white or black.

## Cell types
* Cell.NONE
* Cell.PAWN
* Cell.ROOK
* Cell.KNIGHT
* Cell.BISHOP
* Cell.QUEEN
* Cell.KING

## Example