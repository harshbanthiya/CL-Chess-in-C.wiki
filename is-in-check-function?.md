```C
int        is_in_check(int current_side);
```
This code is a function in a chess program that checks if a side is being attacked by the opponent. It takes as input the current side that may be under attack, the positions of pieces on the board, and their color.

The function first finds the position of the king of the current side by searching through the board for a piece with the value KING and color matching the current side.

Then, it checks for attacking knights by looking at all possible squares a knight can move to and seeing if they are occupied by an opponent's knight.

After that, it checks for attacking pieces along horizontal and vertical lines by checking squares in each of the four directions (up, down, left, right) starting from the king's position. It checks each square until it reaches the edge of the board or an occupied square, and returns 1 if it finds an opponent's queen, rook, or king.

Finally, it checks for attacking pieces along diagonal lines in the same way as horizontal and vertical lines. It checks each square until it reaches the edge of the board or an occupied square, and returns 1 if it finds an opponent's queen, bishop, king, or pawn.
