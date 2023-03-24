```C
int search(int alpha, int beta, int depth, MOVE *bestmove);
// alpha = -10000 (lower bound)
// beta = + 10000 (upper bound)
// depth is to control how deeply or how many moves ahead do you have search for
```
I have chose to implement a basic minmax search algorithm with alpha-beta pruning to find the best move at a given depth in the game tree. The inputs to the function are alpha and beta, which are the lower and upper bounds of the current node's minmax value, depth, which is the remaining depth of the search, and a pointer to a MOVE variable that will store the best move found by the search.

The function starts by initializing some variables, including a buffer for all possible moves from the current position. It counts the number of moves that are generated from the current position using the generate_all_moves function, and loops through each move. For each move, it attempts to make the move on the board using the "Make_move" function, and checks if the move is legal. If the move is illegal, it takes back the move and continues with the next move.

If the move is legal, it recursively calls the "Search" function with the new position, reduced depth, and new alpha and beta values that are updated according to the current node's value. If the depth has not yet reached 0, it will continue to search deeper in the game tree by calling the "Search" function again with a reduced depth. Otherwise, if it has reached a leaf node, it will evaluate the position using the "Eval" function and return the value.

After the recursive call returns, the function takes back the move using the "TakeBack" function, and updates the alpha value if the new value is higher than the current alpha value. If the new value is greater than or equal to the beta value, it means that the opponent would not allow this move to happen, so the function immediately returns beta.

If there are no legal moves, it checks whether the current side is in check. If it is in check, it returns a value representing checkmate, and if it is not in check, it returns a value representing stalemate. Finally, if there are legal moves, it returns the alpha value, which represents the best score found so far.