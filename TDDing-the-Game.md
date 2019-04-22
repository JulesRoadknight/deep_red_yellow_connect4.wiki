## TDD Connect4 game

1. Separate unit tests from feature tests.
<br>```connect4_test.py``` for the unit tests
<br>Feature tests are in ```test/features```
3. Start with feature tests. Work inwards from the feature tests to the unit tests. 
4. The simplest feature test is this scenario: player1 wins after 7 moves.
<br>```test_simplest_player1_win():```
5. Mock in the input method.
<br>```def mock_input(s):```
5. The next simplest scenario is: player2 wins with the fewest amount of moves
<br>```test_simplest_player2_win():```
6. Continue to build the complexity of games until the game is fully developed and maintains 100% test coverage

etc...


## TDDing the interface

