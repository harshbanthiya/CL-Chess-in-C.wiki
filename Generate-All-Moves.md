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
  First check if there is an empty square one rank (or row) ahead of current pawn. 
  Second check if pawn is sitting at its starting rank and there are two empty squares to move ahead. 
  Third  check if opponents piece is sitting diagonally left or right, generate a capture move. 