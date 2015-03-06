index.js
* main doc comments (@public: toString, getPin, getFile, getRank, getColor; @args: color).
* centralizes all pieces.
* exports all pieces.

Piece.js
* initializes name, position, color, pin of function Piece().
* contains public methods to access private variables.
* exports Piece.

bishop.js
* constructor: name and color.

empty.js
* constructor: name (none) and color (none).

king.js
* constructor: name and color.
* check whether king has already been castled (isMoved), and whether it is checked (isChecked).

knight.js
* constructor: name and color.

pawn.js
* constructor: name and color.
* check if first move.

queen.js
* constructor: name and color.

rook.js
* constructor: name and color.
* check whether rook has already been castled (isMoved).