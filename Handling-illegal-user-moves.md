If a user types an illegal number, we output a message that asks them to make a move again. 
Otherwise, the game changes the board with the user's move.

1. Changed the game.start() method in connect4.py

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
           self.move(player) .  <<< this is the changed version
           self.show_board()
           not_over = not self.gameover()
           turn += 1
       if not_over == True:
           print(“It’s a Draw!“)
       else:
           print(f’Player {player} wins’)
```

2. Changed move method in connect4.py to output the message if the move is out of bounds: 
```
def move(self, player):
       player_choice = int(input(“Make your move”))
       if player_choice > 7 or player_choice < 1:
           print(“Please enter a number from 1-7")
           self.move(player) <<< this is self referential, so needs refactoring
       else:
           self.game_board.make_move(player, player_choice-1)
```

3. Tests need to include a full range of inputs allowing the whole game to be played in order to pass the tests. 
```
def test_illegal_move_prompts_for_legal_move():
    output = []
    input_values = [1,8,2,1,2,1,2,1] <<< you need to pass it a full game (ie both players' turns)

    def mock_input(s):
        output.append(s)
        return input_values.pop(0)

    c4.input = mock_input
    c4.print = lambda s : output.append(s)

    game = c4.Connect4()
    game.start()

    assert output.count("Please enter a number from 1-7") == 1
```