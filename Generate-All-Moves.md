## Pseudo Code to Generate all moves in a given situation 

```C
int generate_all_moves(current_side, movesbuffer)  // returns total move counts and updated the moves buffer depending on the side white / black
```

* Lets scan the whole board
```C
for (i = 0 ; i < 64; i++)
```
* Maybe a Switch statement to write relevant logic 
```C
switch(board[i])
{
  case: PAWN
  case: ROOK
  case: QUEEN ...
}
```
* Cases for PAWN (depending on color perform these operations with different rank and color offset)
  1. First check if there is an empty square one rank (or row) ahead of current pawn. 
  2. Second check if pawn is sitting at its starting rank and there are two empty squares to move ahead. 
  3. Third  check if opponents piece is sitting diagonally left or right, generate a capture move. 
* Cases for BISHOP 
  1. First loop checks from square one diagonal up and left, and moves left until it reaches the top left of the board or if it finds opponents piece in the way. 
  2. Second loop checks from square one diagonal up and right, and moves right until it reaches the top right of the board or if it finds opponents piece in the way.
  3. The next two loops will perform the same checks as the above two but it will do the same in the downwards direction 
* Case for ROOK 
  1. First loop to go to the left edge of the board from ROOK's current position
  2. Second loop to go to the right edge of the board from ROOK's current position
  3. Third loop to go to the top edge of the board from ROOK's current position
  4. Fourth loop to go to the bottom edge of the board from ROOK's current position
* Case for KNIGHT 
  1. Knight is a special L move and always has to check 8 boxes around its position and rest of the logic is similar to the ones from top
* Case for KING 
  1. Easy just check one square on each side 
* Case for QUEEN
  No special implementation needed, queen just equals the behaviour of rook + bishop