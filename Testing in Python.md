# Testing in Python

- assert statements
- decorators

- assert condition, lets to test if condition is true
- if condition is False python will raise and **AssertionError** 

```Python
import pytest

def squared(number):
    return number * number

def test_squared():
    assert squared(-2) == squared(2)

# Writing to file example
 
with open("hello world.txt", "w") as hello_file:
    hello_file.write("Hello, World!\n")


def division(a,b):
    return a / b

def test_raises():
    with pytest.raises(ZeroDivisionError):
        division(a=25,b=0)

```

***

## Running tests from the CLI

```bash
pytest slides.py
pytest tests_dir/ <- pass a whole directory
pytest tests_ex.py -k "squared" <- with keyword
```

***

## Test Markers

- test markers are tags of a test in a pytest library
  - allows for specific behavior for particular tests by tagging them
- Decorators a design pattern in python that allows a user to add new functionality to an existing object without modifying its structure

- Test markers syntax are started with `@pytest.mark` decorator

```Python
import pytest

def get_length(string):
    return len(string)
    
# The test marker syntax

@pytest.mark.skip
def test_get_length():
    assert get_length("hello") == 5
```

- Skip - any test marked with it will be skipped during a test run `@pytest.mark.skip`
- Skipif - any test marked with it will be skipped if the given condition is true `@pytest.mark.skipif`
- Xfail - when you expect a test to be failed

```Python
@pytest.mark.Skipif('2 * 2 == 5')
def test_get_length():
    assert get_length("hello") == 5
```
***

## Pytest Fixtures

- fixture is a prepared environment that can be used for test execution
- fixture setup -  a process of preparing the environment and setting up resources that are required by one of more tests

- They help to make test setup easier
- isolate the test of the environmental preparation

```Python
import pytest

#fixture decorator
@pytest.fixture

#fixture for data initialization

def data():
    return [,0,1,1,2,3,5,8,13,21]

def test_list(data):
    assert len(data) == 9
    assert 5 in data
    assert 21 in data


```

# Chain Fixture Requests

- Allows a fixture to call another fixture
- Establish dependencies between fixtures
- Keeps code modular

```Python
@pytest.fixture
def setup_date():
    return "I am a fixture"

@pytest.fixture
def process_data(setup_data):
    return setup_data.upper()

def test_process_data(process_data):
    assert process_data == "I AM A FIXTURE"

```

## autouse

- An optional boolean argument of a fixture
- can be passed to the fixture decorator
- used when we want to guarantee all tests use something

## fixture teardowns

- replace `return` by `yield`
- place teardown code after yield
- Make sure that setup code is only before yield

```Python
@pytext.fixture
def init_list():
    return []

@pytest.fixture(autouse=True)
def add_numbers_to_list(init_list):
    init_list.extend([i for i in range(10)])
    yield init_list
    init_list.clear()

def test_9(init_list):
    assert 9 in init_list

```

## Unit testing with Pytest

- unit the smalled working part that can be tested
- e.g. functions, methods, classes, modules, etc

- Unit Testing - software testing method
  - allows one to scrutinize the correctness of a unit
  
## Integration testing

- allows to veriy that an interaction behaves normally
  - API
  - DB Conn
  - File read
  
## Performance testing

- how efficiently software utilizes resources to accomplish a task

```bash
pip install pytest-benchmark
```
```Python
import time
def test_func(benchmark):
    benchmark(time.sleep, 1)
```

# Unittest framework

- unittest - built-in python framework for test automation (is is installed with python)
- unittest not only for unit tests
- Test case is an instance of testing
- Test suite - is a collection of test cases

```Python
import unittest

class TestSquared(unittest.TestCase):
    #defining the test
    def test_negative(self):
    self.assertEqual(squared(-3), 9)

.assertEqual
.assertNotEqual
.assertTrue
.assertFalse
.assertIn
.assertNotIn
.assertIsNone
.assertIsNotNone
.assertRaises
```

## CLI Interface

```Bash
python3 -m unittest test_sqneg.py
python3 -m unittest -k "TestSquared" test_script.py <-keyword test
python3 -m unittest -f test_script.py <-fail fast
python3 -m unittest -c test_script.py <-catch keyboard interrupt
python3 -v unittest test_script.py <-verbose

```

## Fixtures in unittest

```Python
import unittest

class TestLi(unittest.TestCase):
    
    def setUp(self):
        self.li = [i for i in range(100)]

    def tearDown(self):
        self.li.clear()

    def test_your_list(self):
        self.assertIn(50, self.li)
        self.assertEqual(len(self.li), 100)
        self.assertNotIn(100, self.li)

```
