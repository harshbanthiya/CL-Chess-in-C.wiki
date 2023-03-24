Welcome to the CL-Chess-in-C wiki!

### Assumptions:

* Humans are always the White side 
* No Castling or en passant for now 
* Globals for the board, which include the pieces and the colors 
* A struct to hold move information like type of piece, from and destination. 
* Game history only upto 6000 moves. 
* Types of moves like normal/promotion and value of each piece. 

### Usage:

* Compile the program and see a recurring prompt to enter either your move or exit/quit.
* 'D' to print the board on screen. 
* 'b1c3' - example of how to make a move - meaning take the piece at b1 and put it on c3 


## PSEUDO CODE - We will need 
* CRUD Operations for the BOARD 
* GENERATE all moves from a current position 
* THINKING 
  1. SEARCH using MINMAX ALGORITHM WITH ALPHA BETA PRUNING on all generated moves
  2. EVALUATE based on value of chess pieces
  3. CHECK if selected best move is a move under check if yes recursive call search again or return the move
* GENERAL UTILITY FUNCTIONS 
 1. To make the moves
 2. To take back moves if something is wrong

### THE main infinite loop 

```C while (true) 
   if (computers_turn)
   {
     Move bestMove = ComputerThink(max_depth);
     MakeMove(bestMove);
     continue;
   }
   print (prompt)
   if (scanf(input) == exit || quit || EOF) 
     quit_program and exit
   if (scanf(input) == 'D')
     print_board()
   // else presume the user has typed the move string 
   parse_the_input for (from, dest) values
   // Generate all moves and update the moves buffer based on the move (by either side - computer or human)
   movecount = generate_all_moves(side, movebuffer);
   // Once all the moves are updated in the buffer, loop through them all 
   if move is legal - make move 
   else move is illegal - print illegal move
}

```



