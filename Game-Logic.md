## Introduction

This wiki page will look to explain how the connect 4 is played and won followed by the implementation of these in our codebase.

## The game rules
### The board 

Is a 6 high, 7 long. 

---------------
|  |  |  |  |  |  |  |
---------------
|  |  |  |  |  |  |  |
---------------
|  |  |  |  |  |  |  |
---------------
|  |  |  |  |  |  |  |
---------------
|  |  |  |  |  |  |  |
---------------
|  |  |  |  |  |  |  |
---------------

### Playing the game
Players take turns. A player drops a counter in a column. The counter falls to the bottom most open space in the column. The next player then takes their turn. To win the game you must get 4 of your tokens in a line. The line can be horizontal, vertical or diagonal. The game is drawn when all slots are taken up. 

## Implementation

The game logic was built using feature test to drive development. We have 3 classes. Connect4 is the class that handles user interaction with the game. Board handles the current board state. Moves handles move history and working out who won from them. 

The start method below starts, runs, and displays the winner. 

```
    def start(self):
        player = 2
        not_over = True
        turn = 1
        while not_over and turn <= 42 :
            if player == 1 :
                player = 2
            else:
                player = 1
            player_choice = int(input("Make your move"))
            self.move(player, player_choice - 1)
            self.show_board()
            not_over = not self.gameover()
            turn += 1
        if not_over == True:
            print("It's a Draw!")
        else:
            print(f'Player {player} wins')
``` 

It keeps track of the turn count. If there are more turns then the 42 spaces on the board the game is a draw and the result is displayed. During each loop the outcome of a move is checked with the gameover method.

```
def gameover(self):
        return self.game_board.moves.check_win()
```

The gameover() method runs the check_win() method on an instance of the move class that is initialized when an instance of the board class is initialized. 

```
def check_win(self):
        if len(self.player1) > 3 :
            return self.check_vertical() or self.check_horizontal() or self.check_diagonal()
        return False
```

Check_win checks if more then 3 moves have been made by player 1. It is not possible to win the game without making at least 3 moves so this speeds up the process. This is important as the game will be run lots when building the AI. The faster it runs the faster our AI can learn. Each of the methods check a possible way of winning. 

```
    def check_diagonal(self):

        if self.player == 1:
            last_move = self.player1[0]
            moves_to_check = self.player1
        else:
            last_move = self.player2[0]
            moves_to_check = self.player2

        if moves_to_check.count([last_move[0]-1, last_move[1]-1]) == 1 and moves_to_check.count([last_move[0]-2,last_move[1]-2]) == 1 and moves_to_check.count([last_move[0]-3, last_move[1]-3]) == 1:
            return True
        if moves_to_check.count([last_move[0]-1, last_move[1]-1]) == 1 and moves_to_check.count([last_move[0]-2,last_move[1]-2]) == 1 and moves_to_check.count([last_move[0]+1, last_move[1]+1]) == 1:
            return True
        if moves_to_check.count([last_move[0]-1, last_move[1]-1]) == 1 and moves_to_check.count([last_move[0]+2,last_move[1]+2]) == 1 and moves_to_check.count([last_move[0]+1, last_move[1]+1]) == 1:
            return True
        if moves_to_check.count([last_move[0]+3, last_move[1]+3]) == 1 and moves_to_check.count([last_move[0]+2,last_move[1]+2]) == 1 and moves_to_check.count([last_move[0]+1, last_move[1]+1]) == 1:
            return True
        if moves_to_check.count([last_move[0]+1, last_move[1]-1]) == 1 and moves_to_check.count([last_move[0]+2,last_move[1]-2]) == 1 and moves_to_check.count([last_move[0]+3, last_move[1]-3]) == 1:
            return True
        if moves_to_check.count([last_move[0]+1, last_move[1]-1]) == 1 and moves_to_check.count([last_move[0]+2,last_move[1]-2]) == 1 and moves_to_check.count([last_move[0]-1, last_move[1]+1]) == 1:
            return True
        if moves_to_check.count([last_move[0]+1, last_move[1]-1]) == 1 and moves_to_check.count([last_move[0]-2,last_move[1]+2]) == 1 and moves_to_check.count([last_move[0]-1, last_move[1]+1]) == 1:
            return True
        if moves_to_check.count([last_move[0]-3, last_move[1]+3]) == 1 and moves_to_check.count([last_move[0]-2,last_move[1]+2]) == 1 and moves_to_check.count([last_move[0]-1, last_move[1]+1]) == 1:
            return True
        return False
```

The check diagonal works by taking the last move and checking around it to see if it has made four in a row. It does by looking through the players move history and checking if it contains move that would make up a diagonal line. If it does it returns true, else false. If any of the check methods return true then check_win returns true as they are in an 'or' statement. The game ends when check_win returns true. 
