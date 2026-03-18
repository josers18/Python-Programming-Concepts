![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=flat-square&logo=python&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)
![Topics](https://img.shields.io/badge/Topics-12-blueviolet?style=flat-square)

A comprehensive reference for Python testing with pytest and unittest — assertions, fixtures, markers, mocking, and test organization.

---

## Table of Contents

1. [Why Testing Matters](#1-why-testing-matters)
2. [Installation](#2-installation)
3. [Assert Statements](#3-assert-statements)
4. [Writing Your First pytest Test](#4-writing-your-first-pytest-test)
5. [Running Tests from the CLI](#5-running-tests-from-the-cli)
6. [Test Markers](#6-test-markers)
7. [Pytest Fixtures](#7-pytest-fixtures)
8. [Chained Fixture Requests](#8-chained-fixture-requests)
9. [autouse Fixtures](#9-autouse-fixtures)
10. [Fixture Teardowns (yield)](#10-fixture-teardowns-yield)
11. [Unit Testing vs Integration Testing vs Performance Testing](#11-unit-testing-vs-integration-testing-vs-performance-testing)
12. [The unittest Framework](#12-the-unittest-framework)
13. [unittest CLI](#13-unittest-cli)
14. [Fixtures in unittest (setUp / tearDown)](#14-fixtures-in-unittest-setup--teardown)
15. [Mocking](#15-mocking)
16. [Quick Reference Cheat Sheet](#16-quick-reference-cheat-sheet)

---

## 1. Why Testing Matters

Automated testing is the practice of writing code that verifies other code behaves correctly. Without tests, every change to a codebase risks introducing regressions that go unnoticed until a user encounters them.

**Types of tests:**

- **Unit tests** — test the smallest testable unit in isolation (a single function or method).
- **Integration tests** — verify that multiple components interact correctly (e.g., a function that reads from a database).
- **Performance tests** — measure how efficiently software utilizes resources to accomplish a task.

**Benefits of automated testing:**

- Catch bugs early, before code reaches production.
- Enable refactoring with confidence — if tests pass, behavior is preserved.
- Serve as living documentation of how code is expected to behave.
- Support continuous integration pipelines that block broken code from being merged.

---

## 2. Installation

pytest is not part of the Python standard library and must be installed. pytest-benchmark adds support for performance benchmarking.

```bash
pip install pytest pytest-benchmark
```

---

## 3. Assert Statements

Python's built-in `assert` statement evaluates a condition and raises an `AssertionError` if the condition is `False`. It accepts an optional message that appears in the error output.

```python
# Basic assert — raises AssertionError if condition is False
assert 2 + 2 == 4

# Assert with a message — the message appears in the AssertionError
assert len("hello") == 5, "String length was not 5"

# This will raise: AssertionError: Expected positive number
value = -1
assert value > 0, "Expected positive number"
```

> **When to use:** `assert` is useful for sanity checks during development and debugging. In actual test suites, prefer pytest's assertion rewriting (plain `assert` statements inside test functions) or unittest's dedicated assertion methods — they produce far more informative failure messages.

---

## 4. Writing Your First pytest Test

pytest discovers tests by looking for files named `test_*.py` or `*_test.py`. Within those files, any function whose name starts with `test_` is treated as a test.

```python
import pytest


def squared(number):
    return number * number


def division(a, b):
    return a / b


# pytest picks this up automatically because the name starts with test_
def test_squared():
    assert squared(-2) == squared(2)
    assert squared(3) == 9


# pytest.raises() verifies that a specific exception is raised
def test_raises():
    with pytest.raises(ZeroDivisionError):
        division(a=25, b=0)
```

Save this file as `test_math.py` and run it with `pytest test_math.py`.

> **When to use:** Write a pytest test any time you want to verify that a function returns the correct value or raises the correct exception. pytest's assertion rewriting gives you detailed output showing exactly what the left and right sides of a failed assertion evaluated to.

---

## 5. Running Tests from the CLI

pytest is invoked from the command line. The most common flags are shown below.

```bash
pytest test_file.py              # run a specific file
pytest tests_dir/                # run all tests in a directory
pytest test_file.py -k "squared" # run tests matching keyword
pytest -v                        # verbose output — shows each test name
pytest -s                        # print stdout during test runs
pytest --tb=short                # shorter tracebacks on failure
```

---

## 6. Test Markers

Markers are decorators from the `pytest.mark` namespace that attach metadata or behavior to individual test functions. They allow you to skip tests, mark expected failures, or run tests with multiple inputs.

**Built-in markers:**

`@pytest.mark.skip` unconditionally skips a test. Always provide a `reason`.

```python
import pytest


def get_length(string):
    return len(string)


@pytest.mark.skip(reason="Not implemented yet")
def test_get_length():
    assert get_length("hello") == 5
```

`@pytest.mark.skipif` skips a test only when a condition is true.

```python
import sys
import pytest


@pytest.mark.skipif(sys.platform == "win32", reason="Does not run on Windows")
def test_unix_only():
    assert True


# Condition and reason are both required arguments
@pytest.mark.skipif(2 * 2 == 5, reason="Math is broken")
def test_math():
    assert 2 + 2 == 4
```

`@pytest.mark.xfail` marks a test that is expected to fail. The test still runs, but a failure is not reported as an error.

```python
@pytest.mark.xfail(reason="Known bug in division logic")
def test_known_failure():
    assert 1 / 0 == 1
```

`@pytest.mark.parametrize` runs the same test function with multiple sets of inputs. This is one of the most powerful markers in pytest.

```python
@pytest.mark.parametrize("number, expected", [
    (2, 4),
    (-3, 9),
    (0, 0),
    (5, 25),
])
def test_squared_parametrize(number, expected):
    assert squared(number) == expected
```

**Registering custom markers in `pytest.ini`:**

To avoid warnings when using custom markers, register them in a `pytest.ini` file at the project root.

```bash
# pytest.ini
[pytest]
markers =
    slow: marks tests as slow (deselect with '-m "not slow"')
    smoke: marks tests as part of the smoke test suite
```

> **When to use:** Use `skip` and `skipif` for platform-specific or environment-specific tests. Use `xfail` to document known bugs without hiding them. Use `parametrize` whenever you find yourself writing nearly identical test functions that differ only in their input values — parametrize eliminates that duplication.

---

## 7. Pytest Fixtures

A fixture is a function that provides a prepared environment or piece of data for one or more tests. Fixtures are declared with the `@pytest.fixture` decorator and injected into test functions by name as parameters.

```python
import pytest


@pytest.fixture
def data():
    return [0, 1, 1, 2, 3, 5, 8, 13, 21]


def test_list(data):
    assert len(data) == 9
    assert 5 in data
    assert 21 in data
```

**Fixture scope** controls how often a fixture is created and destroyed:

| Scope | Lifetime |
|---|---|
| `function` (default) | Created and destroyed once per test function |
| `class` | Created once per test class |
| `module` | Created once per test module (file) |
| `session` | Created once per entire test session |

```python
@pytest.fixture(scope="module")
def database_connection():
    # Expensive setup runs only once per file
    conn = {"host": "localhost", "port": 5432}
    return conn
```

> **When to use:** Use fixtures to share setup logic across multiple tests without repeating it. When setup is expensive (e.g., opening a database connection), use a broader scope like `module` or `session` to avoid recreating it for every test.

---

## 8. Chained Fixture Requests

Fixtures can depend on other fixtures by declaring them as parameters. pytest resolves the dependency chain automatically.

```python
import pytest


@pytest.fixture
def setup_data():
    return "I am a fixture"


@pytest.fixture
def process_data(setup_data):
    # setup_data is injected by pytest before process_data runs
    return setup_data.upper()


def test_process_data(process_data):
    assert process_data == "I AM A FIXTURE"
```

This pattern keeps each fixture focused on a single responsibility. `setup_data` handles raw data creation, and `process_data` handles transformation — neither test function needs to know how the other fixture works.

---

## 9. autouse Fixtures

Setting `autouse=True` on a fixture causes it to run automatically for every test in its scope, without the test function needing to declare it as a parameter.

```python
import pytest


@pytest.fixture(autouse=True)
def reset_state():
    # This runs before every test function in the module
    # Useful for resetting shared state between tests
    global app_state
    app_state = {}
    yield
    # Teardown: runs after every test
    app_state.clear()
```

A common use case is clearing a database between tests or resetting a singleton's internal state.

```python
import pytest

_cache = {}


@pytest.fixture(autouse=True)
def clear_cache():
    _cache.clear()
    yield
    _cache.clear()


def test_cache_starts_empty():
    assert _cache == {}


def test_cache_stores_values():
    _cache["key"] = "value"
    assert _cache["key"] == "value"
```

---

## 10. Fixture Teardowns (yield)

To run cleanup code after a test completes, replace `return` with `yield` in a fixture. Code before `yield` is setup; code after `yield` is teardown. pytest guarantees the teardown runs even if the test fails.

```python
import pytest


@pytest.fixture
def init_list():
    return []


@pytest.fixture(autouse=True)
def add_numbers_to_list(init_list):
    # Setup: populate the list before the test runs
    init_list.extend([i for i in range(10)])
    yield init_list
    # Teardown: clear the list after the test completes
    init_list.clear()


def test_9(init_list):
    assert 9 in init_list
```

The `yield` approach is preferred over using separate setup and teardown fixtures because the setup and teardown logic for a single resource live in one place and are easy to read together.

---

## 11. Unit Testing vs Integration Testing vs Performance Testing

### Unit Testing

A unit is the smallest working part that can be tested independently — typically a single function or method. Unit tests run in isolation and do not touch external systems like databases, file systems, or networks.

```python
def add(a, b):
    return a + b


def test_add():
    assert add(1, 2) == 3
    assert add(-1, 1) == 0
    assert add(0, 0) == 0
```

### Integration Testing

Integration testing allows you to verify that an interaction between components behaves correctly. Examples include API calls, database connections, and file reads.

```python
import json
import pytest


def load_config(filepath):
    with open(filepath, "r") as f:
        return json.load(f)


def test_load_config(tmp_path):
    config_file = tmp_path / "config.json"
    config_file.write_text('{"debug": true}')
    config = load_config(str(config_file))
    assert config["debug"] is True
```

### Performance Testing

Performance testing measures how efficiently software utilizes resources to accomplish a task. The `pytest-benchmark` plugin integrates with pytest to measure execution time.

```bash
pip install pytest-benchmark
```

```python
import time


def test_func(benchmark):
    # benchmark() calls the function repeatedly and reports timing statistics
    benchmark(time.sleep, 0.001)
```

Run with `pytest --benchmark-only` to isolate benchmark tests, or `pytest` to run them alongside regular tests.

---

## 12. The unittest Framework

`unittest` is Python's built-in testing framework — no installation required. Tests are written as methods on a class that inherits from `unittest.TestCase`. Each test method must start with `test_`.

```python
import unittest


def squared(number):
    return number * number


class TestSquared(unittest.TestCase):

    def test_negative(self):
        self.assertEqual(squared(-3), 9)

    def test_positive(self):
        self.assertEqual(squared(4), 16)

    def test_zero(self):
        self.assertEqual(squared(0), 0)


if __name__ == "__main__":
    unittest.main()
```

**unittest assertion methods:**

| Method | Checks |
|---|---|
| `assertEqual(a, b)` | a == b |
| `assertNotEqual(a, b)` | a != b |
| `assertTrue(x)` | bool(x) is True |
| `assertFalse(x)` | bool(x) is False |
| `assertIn(a, b)` | a in b |
| `assertNotIn(a, b)` | a not in b |
| `assertIsNone(x)` | x is None |
| `assertIsNotNone(x)` | x is not None |
| `assertRaises(exc, fn)` | fn raises exc |

---

## 13. unittest CLI

`unittest` ships with a command-line interface that mirrors many of pytest's options.

```bash
python3 -m unittest test_file.py
python3 -m unittest -k "TestSquared" test_file.py  # filter by keyword
python3 -m unittest -f test_file.py                # fail fast
python3 -m unittest -c test_file.py                # catch keyboard interrupt
python3 -m unittest -v test_file.py                # verbose
```

---

## 14. Fixtures in unittest (setUp / tearDown)

`unittest.TestCase` provides `setUp` and `tearDown` methods that run before and after each test method, respectively. These serve the same purpose as pytest fixtures with `function` scope.

```python
import unittest


class TestLi(unittest.TestCase):

    def setUp(self):
        # Runs before each test method
        self.li = [i for i in range(100)]

    def tearDown(self):
        # Runs after each test method, even if the test failed
        self.li.clear()

    def test_your_list(self):
        self.assertIn(50, self.li)
        self.assertEqual(len(self.li), 100)
        self.assertNotIn(100, self.li)
```

For class-level setup that runs only once per class (rather than once per test method), use `setUpClass` and `tearDownClass`. These are classmethods.

```python
import unittest


class TestDatabase(unittest.TestCase):

    @classmethod
    def setUpClass(cls):
        # Runs once before any test method in the class
        cls.connection = {"host": "localhost", "connected": True}

    @classmethod
    def tearDownClass(cls):
        # Runs once after all test methods in the class have run
        cls.connection["connected"] = False

    def test_connection_is_active(self):
        self.assertTrue(self.connection["connected"])
```

---

## 15. Mocking

Mocking replaces real objects or functions with controlled substitutes during a test. This lets you test a unit in isolation without depending on external systems like APIs, databases, or the file system.

`unittest.mock` is part of the standard library. The two most important tools are `MagicMock` and `patch`.

**`MagicMock`** creates a mock object whose attributes and return values can be configured freely.

```python
from unittest.mock import MagicMock


def process_response(api_client):
    response = api_client.get("/data")
    return response.json()


def test_process_response():
    mock_client = MagicMock()
    mock_client.get.return_value.json.return_value = {"result": 42}

    result = process_response(mock_client)

    assert result == {"result": 42}
    mock_client.get.assert_called_once_with("/data")
```

**`@patch`** temporarily replaces a named object in the module under test with a `MagicMock` for the duration of the test.

```python
from unittest.mock import patch


def fetch_weather(city):
    import urllib.request
    url = f"https://api.example.com/weather?city={city}"
    with urllib.request.urlopen(url) as response:
        return response.read()


def test_fetch_weather():
    with patch("urllib.request.urlopen") as mock_urlopen:
        mock_urlopen.return_value.__enter__.return_value.read.return_value = b'{"temp": 72}'
        result = fetch_weather("Austin")
        assert result == b'{"temp": 72}'
```

`@patch` can also be used as a decorator:

```python
from unittest.mock import patch, MagicMock
import pytest


@patch("urllib.request.urlopen")
def test_fetch_weather_decorator(mock_urlopen):
    mock_urlopen.return_value.__enter__.return_value.read.return_value = b'{"temp": 72}'
    result = fetch_weather("Austin")
    assert result == b'{"temp": 72}'
```

> **When to use:** Mock any external dependency that you do not control or that would make tests slow, flaky, or difficult to set up — HTTP APIs, databases, email services, file system paths, and system clocks are all common targets for mocking.

---

## 16. Quick Reference Cheat Sheet

### pytest CLI commands

| Command | Description |
|---|---|
| `pytest test_file.py` | Run a specific file |
| `pytest tests_dir/` | Run all tests in a directory |
| `pytest -k "keyword"` | Run tests matching a keyword |
| `pytest -v` | Verbose output |
| `pytest -s` | Print stdout during tests |
| `pytest --tb=short` | Short tracebacks on failure |
| `pytest -x` | Stop after first failure |
| `pytest --benchmark-only` | Run only benchmark tests |

### unittest assertion methods

| Method | Checks |
|---|---|
| `assertEqual(a, b)` | a == b |
| `assertNotEqual(a, b)` | a != b |
| `assertTrue(x)` | bool(x) is True |
| `assertFalse(x)` | bool(x) is False |
| `assertIn(a, b)` | a in b |
| `assertNotIn(a, b)` | a not in b |
| `assertIsNone(x)` | x is None |
| `assertIsNotNone(x)` | x is not None |
| `assertRaises(exc, fn)` | fn raises exc |
