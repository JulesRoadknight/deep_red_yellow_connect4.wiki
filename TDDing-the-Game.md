## How to TDD the game

1. Separate unit tests from feature tests.
```connect4_test.py``` for the unit tests
Feature tests are in ```test/features```
3. Start with feature tests. Work inwards from the feature tests to the unit tests. 
4. The simplest feature test is this scenario: player1 wins after 7 moves.
```test_simplest_player1_win():```
5. Mock in the input method.
```def mock_input(s):```
5. The next simplest scenario is: player2 wins with the fewest amount of moves
``` test_simplest_player2_win():```


