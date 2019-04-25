## Installing Pytest

In your virtual environment run: 

`pip install --upgrade pytest`

## Writing your first test
Setup your enviroment with the following file structure

```
-Project folder 
  -lib
     --hello_world.py
  -test
     --hello_world_test.py
```
All your tests must be suffixed by _test for pytest to find them.
```
# Import the module to use pytest functions
import pytest 

# Add your package folder to the system path so it can find your modules
import sys
sys.path.insert(0,'/path/to/production/code') << You don't do this for the repo file, because the path is different for each computer. See below. 

# Import the module you want to test 
import hello_world as hw

# Your test, all testing methods need to start with test_
def test_assertion():

# The assertion, in this case that hello() is equal to "hello world!"
    assert hw.hello() == "hello world!"

```

Now run `pytest` and you should see a failing test beacuase `hello()` does not exist. 
```
def hello():
  return "hello world!"
```

Run `pytest` again and your test should pass!

## Changing the variable path
In order to get the absolute path on everyone's computer, you need to use an absolute path: 
In test/connect4_test.py :

```
import os
sys.path.insert(0, os.path.abspath("lib"))
```

## Mocking Input and Print Statements

In this example we will mock input and output so we can test a command line interface based app. This simple app will ask for a name and output the 'Hello name'. We do this as you do not want tests to have to wait for a user input as this would be repetitive and mistake laden for larger apps.

Production code 
```
def greet():
    x = input("What is your name")
    print("Hello {}".format(x))


if __name__ == '__main__':
    greet()
```

Test Code 
```
import pytest
import os
import sys

sys.path.insert(0, os.path.abspath('lib'))

import hello as hello
def test_greet():

    def mock_input(s):
        return "Steve"

    hello.input = mock_input
    output = []

    hello.print = lambda s : output.append(s)
    hello.greet()
    assert output == ["Hello Steve"]

```
In this example we mock out the input function with our own function. In this case it returns "Steve". We also mock out print. By default, pytest captures the print statments and only displays them in a failing test. We want to test what is printed out though. We mock out print and have the string added to an array. We can then test the array to see if the string is there. 

But how do we mock input when it is called multiple times? 

```
def mock_input(s):
  inputs = ["First input", "Second input"]
  return inputs.pop(0)

hello.input = mock_input
```

Input is also able to print a string. `input("What is your name")` would wait on the user to reply below the question "What is your name". We can mock this as well.

```
output = []
def mock_input(s):
  output.append(s)
  inputs = ["First input", "Second input"]
  return inputs.pop(0)

hello.input = mock_input
```
## Install test coverage
```
pip install pytest-coverage
```
then run ```pytest``` with ```pytest --cov lib```

