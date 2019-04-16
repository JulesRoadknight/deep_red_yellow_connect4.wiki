## Installing Pytest

In your virtual environment run: 

`pip install pytest`

## Writing your first test

```
# Import the module to use pytest functions
import pytest 

# Add your package folder to the system path so it can find your modules
import sys
sys.path.insert(0,'/Users/student/Projects/Python_Playground/lib')

# Import the module you want to test 
import hello_world as hw

# Your test, all testing methods need to start with test_
def test_assertion():

# The assertion, in this case that hello() is equal to "hello world!"
    assert hw.hello() == "hello world!"

```
