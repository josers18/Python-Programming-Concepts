![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=flat-square&logo=python&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)
![Topics](https://img.shields.io/badge/Topics-10-blueviolet?style=flat-square)

A comprehensive reference for Python error handling — try/except, raising exceptions, custom exceptions, and best practices.

---

## Table of Contents

1. [Why Error Handling Matters](#1-why-error-handling-matters)
2. [try / except / else / finally](#2-try--except--else--finally)
3. [Exception Hierarchy](#3-exception-hierarchy)
4. [Raising Exceptions](#4-raising-exceptions)
5. [Creating Custom Exceptions](#5-creating-custom-exceptions)
6. [The with Statement and Context Managers](#6-the-with-statement-and-context-managers)
7. [Logging Exceptions](#7-logging-exceptions)
8. [Exception Chaining](#8-exception-chaining)
9. [Common Patterns](#9-common-patterns)
10. [Quick Reference Cheat Sheet](#10-quick-reference-cheat-sheet)

---

## 1. Why Error Handling Matters

Errors in Python fall into three categories:

- **Syntax errors** — caught by the interpreter before execution begins. The program will not run at all. Example: missing a colon after a `def` or `if` statement.
- **Runtime errors** — occur while the program is running. These are raised as exceptions and will crash the program if unhandled. Example: dividing by zero or accessing a key that does not exist in a dictionary.
- **Logical errors** — the program runs without raising any exception, but produces incorrect results. These are the hardest to detect and require careful testing.

Error handling in Python focuses on runtime errors. By anticipating and handling exceptions, you prevent unexpected crashes, give users meaningful feedback, and allow programs to recover gracefully or fail in a controlled, predictable way.

---

## 2. try / except / else / finally

Python provides four blocks for structured exception handling:

- **try** — the code that might raise an exception goes here.
- **except** — runs only if an exception was raised in the `try` block.
- **else** — runs only if no exception was raised in the `try` block.
- **finally** — always runs, whether or not an exception occurred. Used for cleanup.

The following example demonstrates all four blocks together.

```python
def read_number_from_file(filepath):
    try:
        with open(filepath, "r") as f:
            value = int(f.read().strip())
    except FileNotFoundError:
        print(f"File not found: {filepath}")
        return None
    except ValueError:
        print("File contents could not be converted to an integer.")
        return None
    else:
        print(f"Successfully read value: {value}")
        return value
    finally:
        print("Finished attempting to read file.")
```

### Catching Multiple Exception Types in One Except

When different exceptions should be handled the same way, group them in a tuple.

```python
try:
    result = int(input("Enter a number: "))
    print(10 / result)
except (ValueError, ZeroDivisionError):
    print("Please enter a non-zero integer.")
```

### Catching Multiple Exception Types Separately

When different exceptions require different responses, use separate `except` clauses.

```python
try:
    data = {"key": "value"}
    print(data["missing_key"])
    print(int(data["key"]))
except KeyError:
    print("That key does not exist in the dictionary.")
except ValueError:
    print("The value could not be converted to an integer.")
```

### Capturing the Exception Message

Use `as e` to bind the exception to a variable and access its message or attributes.

```python
try:
    result = 10 / 0
except ZeroDivisionError as e:
    print(f"An error occurred: {e}")
```

> **When to use:** Use `try/except` whenever you call code that may fail due to external factors — file I/O, network requests, user input, or third-party libraries. Use `else` to keep the success path visually separate from error handling. Use `finally` whenever resources need to be released regardless of outcome (though `with` statements are usually preferred for this).

---

## 3. Exception Hierarchy

All Python exceptions inherit from `BaseException`. Understanding this hierarchy helps you catch exceptions at the right level of specificity. Catching a parent class catches all its subclasses.

```
BaseException
+-- Exception
  +-- ArithmeticError
    +-- FloatingPointError
    +-- OverflowError
    +-- ZeroDivisionError
  +-- AttributeError
  +-- ImportError
  +-- LookupError
    +-- IndexError
    +-- KeyError
  +-- NameError
  +-- OSError
    +-- FileNotFoundError
    +-- PermissionError
  +-- TypeError
  +-- ValueError
    +-- UnicodeError
  +-- RuntimeError
  +-- StopIteration
+-- SystemExit
+-- KeyboardInterrupt
```

`SystemExit` and `KeyboardInterrupt` inherit from `BaseException` but not `Exception`. This means `except Exception` will not catch them, which is the correct behavior — you generally do not want to silently swallow a program exit or a user interrupt.

---

## 4. Raising Exceptions

You can raise exceptions explicitly using the `raise` statement to signal that something has gone wrong.

### Raising a Standard Exception

Pass a descriptive message to help callers understand what went wrong.

```python
def set_age(age):
    if age < 0:
        raise ValueError(f"Age cannot be negative, got: {age}")
    return age
```

### Raising from Another Exception

Use `raise ... from` to chain exceptions, preserving the original cause while providing additional context. This is useful when converting a low-level exception into a higher-level one.

```python
def load_config(filepath):
    try:
        with open(filepath, "r") as f:
            return f.read()
    except FileNotFoundError as original_error:
        raise RuntimeError(f"Configuration file is missing: {filepath}") from original_error
```

### Re-raising an Exception

A bare `raise` inside an `except` block re-raises the current exception without modification. Use this when you want to log or inspect an exception but still let it propagate.

```python
import logging

def process_data(data):
    try:
        result = int(data)
    except ValueError:
        logging.warning("Invalid data received, re-raising.")
        raise
    return result
```

> **When to use:** Raise exceptions when a function receives invalid input, encounters a state it cannot recover from, or detects a violation of a contract. Use `raise ... from` when translating exceptions across abstraction layers so the full context is preserved in the traceback.

---

## 5. Creating Custom Exceptions

Custom exception classes allow you to represent domain-specific errors clearly. They also let callers catch your exceptions without accidentally catching unrelated ones.

### Basic Custom Exception

Inherit from `Exception` or an appropriate subclass.

```python
class InsufficientFundsError(Exception):
    pass
```

Raise and catch it the same way as any built-in exception.

```python
def withdraw(balance, amount):
    if amount > balance:
        raise InsufficientFundsError("Withdrawal amount exceeds available balance.")
    return balance - amount

try:
    withdraw(100, 250)
except InsufficientFundsError as e:
    print(f"Transaction failed: {e}")
```

### Custom Exception with Additional Attributes

Add an `__init__` method to store extra information alongside the error message.

```python
class InsufficientFundsError(Exception):
    def __init__(self, balance, amount):
        self.balance = balance
        self.amount = amount
        self.shortfall = amount - balance
        super().__init__(
            f"Cannot withdraw {amount}. Balance is {balance}. Shortfall: {self.shortfall}."
        )
```

Callers can then access the structured data on the exception.

```python
try:
    raise InsufficientFundsError(balance=100, amount=250)
except InsufficientFundsError as e:
    print(e)
    print(f"You are short by: {e.shortfall}")
```

### Exception Hierarchy with Custom Exceptions

Group related custom exceptions under a shared base class. This lets callers catch either the broad category or a specific variant.

```python
class AppError(Exception):
    """Base class for all application-level exceptions."""
    pass

class DatabaseError(AppError):
    """Raised when a database operation fails."""
    pass

class RecordNotFoundError(DatabaseError):
    """Raised when a requested record does not exist."""
    def __init__(self, record_id):
        self.record_id = record_id
        super().__init__(f"No record found with ID: {record_id}")

class ConnectionTimeoutError(DatabaseError):
    """Raised when the database connection times out."""
    pass
```

You can now catch at any level of specificity.

```python
try:
    raise RecordNotFoundError(record_id=42)
except RecordNotFoundError as e:
    print(f"Specific handler: {e}")
except DatabaseError:
    print("A general database error occurred.")
except AppError:
    print("A general application error occurred.")
```

> **When to use:** Create custom exceptions whenever built-in exceptions are too generic to communicate the specific failure. Define a base application exception class so users of your library or module can catch all your exceptions with a single `except` clause if needed.

---

## 6. The with Statement and Context Managers

The `with` statement ensures that cleanup code runs automatically, even if an exception occurs inside the block. It is the preferred way to manage resources such as files, network connections, and database cursors.

### File Reading with with

When a `with` block exits — whether normally or due to an exception — the file is closed automatically.

```python
def read_file(filepath):
    try:
        with open(filepath, "r") as f:
            contents = f.read()
        return contents
    except FileNotFoundError:
        print(f"File not found: {filepath}")
        return None
```

Without `with`, you would need a `try/finally` block to guarantee the file is closed.

```python
f = None
try:
    f = open("data.txt", "r")
    contents = f.read()
finally:
    if f:
        f.close()
```

The `with` statement is cleaner and less error-prone.

### Implementing a Context Manager

Any class can be used as a context manager by implementing `__enter__` and `__exit__`. The `__exit__` method receives exception information and can suppress or allow the exception to propagate.

```python
class ManagedResource:
    def __enter__(self):
        print("Resource acquired.")
        return self

    def __exit__(self, exc_type, exc_value, traceback):
        print("Resource released.")
        # Return True to suppress the exception, False (or None) to re-raise it
        return False

with ManagedResource() as resource:
    print("Using resource.")
    # Even if an exception is raised here, __exit__ is guaranteed to run
```

---

## 7. Logging Exceptions

Printing errors to the console is suitable during development, but production code should use the `logging` module. Logging provides structured output, configurable severity levels, and the ability to capture full tracebacks.

### Basic Setup and logging.exception()

`logging.exception()` logs at the ERROR level and automatically appends the full traceback of the current exception.

```python
import logging

logging.basicConfig(level=logging.DEBUG, format="%(asctime)s %(levelname)s %(message)s")

def divide(a, b):
    try:
        return a / b
    except ZeroDivisionError:
        logging.exception("Division by zero attempted.")
        return None
```

### logging.error() vs logging.exception()

`logging.error()` logs the message at ERROR level but does not include the traceback. Use it when the exception context is not needed or is already captured elsewhere.

```python
import logging

def load_user(user_id):
    try:
        # Simulate a failed lookup
        raise KeyError(f"User {user_id} not found")
    except KeyError:
        # Logs message only, no traceback
        logging.error("User lookup failed for ID %s", user_id)

        # Logs message AND full traceback
        logging.exception("User lookup failed for ID %s", user_id)
```

> **When to use:** Use `logging.exception()` inside `except` blocks in production code where the full traceback is valuable for diagnosing issues. Use `logging.error()` when you have already extracted the relevant information and a traceback would add noise.

---

## 8. Exception Chaining

Python automatically chains exceptions when one is raised while another is being handled. You can also control chaining explicitly.

### Implicit Chaining

When an exception is raised inside an `except` block, Python automatically links the new exception to the original one.

```python
try:
    int("not a number")
except ValueError as e:
    raise RuntimeError("Failed to parse configuration.") from e
```

The traceback will show both exceptions and the relationship between them.

### Explicit Chaining with from

Use `raise ... from original` to make the causal relationship explicit when converting a low-level exception into a higher-level one.

```python
def connect_to_database(host):
    try:
        raise ConnectionError(f"Could not connect to {host}")
    except ConnectionError as original:
        raise RuntimeError("Database initialization failed.") from original
```

### Suppressing the Chain

Use `raise ... from None` to raise a new exception without attaching the original. Do this when the original exception is an implementation detail that should not be exposed to callers.

```python
def get_user(user_id, data_store):
    try:
        return data_store[user_id]
    except KeyError:
        raise ValueError(f"Invalid user ID: {user_id}") from None
```

The traceback will show only the `ValueError`, not the underlying `KeyError`.

---

## 9. Common Patterns

### Guard Clauses

Validate inputs and raise exceptions early, before any logic runs. This keeps the main body of a function clean and avoids deeply nested conditions.

```python
def process_order(order_id, quantity, price):
    if not isinstance(order_id, int) or order_id <= 0:
        raise ValueError(f"order_id must be a positive integer, got: {order_id}")
    if quantity <= 0:
        raise ValueError(f"quantity must be greater than zero, got: {quantity}")
    if price < 0:
        raise ValueError(f"price cannot be negative, got: {price}")

    # Main logic runs only after all guards have passed
    total = quantity * price
    return {"order_id": order_id, "total": total}
```

### EAFP vs LBYL

Python favors EAFP (Easier to Ask Forgiveness than Permission): attempt the operation and handle exceptions if they occur. The alternative, LBYL (Look Before You Leap), checks conditions before acting.

LBYL style — checks before acting:

```python
import os

def read_config(filepath):
    if os.path.exists(filepath):
        with open(filepath, "r") as f:
            return f.read()
    else:
        return None
```

EAFP style — attempts and handles failure:

```python
def read_config(filepath):
    try:
        with open(filepath, "r") as f:
            return f.read()
    except FileNotFoundError:
        return None
```

EAFP is generally preferred in Python because it avoids race conditions (the file could be deleted between the check and the open), is often more readable, and aligns with Python's design philosophy.

### Catch Specific Exceptions

Always catch the most specific exception type you can. Broad catches hide bugs and make debugging difficult.

Avoid this pattern:

```python
# Do not do this — catches everything, including bugs you should fix
try:
    result = some_function()
except:
    pass
```

Prefer this:

```python
try:
    result = some_function()
except ValueError as e:
    print(f"Invalid value: {e}")
except OSError as e:
    print(f"I/O error: {e}")
```

### Do Not Use Bare except

A bare `except:` clause catches everything, including `SystemExit` and `KeyboardInterrupt`. Use `except Exception:` at minimum, which leaves those signals intact.

```python
# Acceptable as a last resort — at least it does not catch SystemExit
try:
    risky_operation()
except Exception as e:
    logging.exception("Unexpected error in risky_operation.")
    raise
```

Even `except Exception` should be used sparingly and only at the top level of an application or in a framework boundary.

---

## 10. Quick Reference Cheat Sheet

| Construct | What It Does | When to Use |
|---|---|---|
| `try/except` | Catches exceptions raised in the `try` block | Whenever code may raise an exception you want to handle |
| `try/except/else` | `else` runs only if no exception occurred | Separate success logic from error-handling logic |
| `try/except/finally` | `finally` always runs, exception or not | Guarantee cleanup when `with` is not available |
| `try/except/else/finally` | Full structured handling | Complex operations requiring both success branching and guaranteed cleanup |
| `raise ExceptionType("msg")` | Raises an exception explicitly | Signal invalid input, violated preconditions, or unrecoverable state |
| `raise NewException("msg") from original` | Raises a new exception chained to the original | Translate low-level exceptions into higher-level ones while preserving context |
| `raise` (bare) | Re-raises the current exception | Log or inspect an exception, then let it propagate unchanged |
| Custom exception class | Domain-specific exception with a meaningful name | Make error types explicit and allow precise catching by callers |
| `logging.exception("msg")` | Logs at ERROR level with full traceback | Record exceptions in production where tracebacks aid diagnosis |
| `with` statement | Runs `__exit__` automatically on block exit | Manage resources (files, connections) that require guaranteed cleanup |
