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
```
In order to get the absolute path on everyone's computer, you need to use an absolute path: 
```
In test/connect4_test.py
```
# Changing the variable path
```
Import os
sys.path.isnert(0, os.path.abspath("lib"))
```