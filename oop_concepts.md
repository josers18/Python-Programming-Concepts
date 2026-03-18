![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=flat-square&logo=python&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)
![Topics](https://img.shields.io/badge/Topics-14-blueviolet?style=flat-square)

A comprehensive reference for Python object-oriented programming — classes, inheritance, dunder methods, properties, iterators, abstract base classes, and design patterns.

---

## Table of Contents

1. [OOP Fundamentals](#1-oop-fundamentals)
2. [Defining Classes and the __init__ Constructor](#2-defining-classes-and-the-__init__-constructor)
3. [Class-Level vs Instance Attributes](#3-class-level-vs-instance-attributes)
4. [Encapsulation and Name Mangling](#4-encapsulation-and-name-mangling)
5. [Inheritance](#5-inheritance)
6. [Multiple Inheritance](#6-multiple-inheritance)
7. [Polymorphism](#7-polymorphism)
8. [Operator Overloading](#8-operator-overloading)
9. [Dunder / Magic Methods](#9-dunder--magic-methods)
10. [Properties and Descriptors](#10-properties-and-descriptors)
11. [Iterators](#11-iterators)
12. [Abstract Base Classes](#12-abstract-base-classes)
13. [Interfaces in Python](#13-interfaces-in-python)
14. [Factory Methods and Class Methods](#14-factory-methods-and-class-methods)
15. [Type Hints](#15-type-hints)
16. [Quick Reference Cheat Sheet](#16-quick-reference-cheat-sheet)

---

## 1. OOP Fundamentals

Object-Oriented Programming (OOP) is a paradigm that organizes code around **objects** — self-contained units that combine data (state) and behavior (methods). A **class** is the blueprint, and an **object** is an instance created from that blueprint.

Python supports four core OOP pillars:

- **Encapsulation** — bundling data and the methods that operate on it inside a class, and restricting direct access to internal state.
- **Inheritance** — a class can acquire attributes and methods from a parent class, enabling code reuse and hierarchy.
- **Polymorphism** — different classes can expose the same interface (method names), each with their own implementation.
- **Abstraction** — hiding complex implementation details and exposing only what is necessary.

To inspect all attributes and methods available on any object, use `dir(object)`. This returns a list of all names in the object's scope, including inherited ones.

```python
class Dog:
    def bark(self):
        return "Woof!"

d = Dog()
print(dir(d))  # lists all attributes and methods, including inherited ones
```

> **When to use:** Apply OOP when your program models real-world entities, when code reuse through inheritance is beneficial, or when you need to manage complex state across multiple related components.

---

## 2. Defining Classes and the `__init__` Constructor

A class is defined with the `class` keyword followed by the class name and a colon. By convention, class names use `PascalCase`. The `__init__` method is the constructor — it is called automatically when a new instance is created and is used to set the initial state of the object.

Every instance method, including `__init__`, receives `self` as its first parameter. `self` refers to the specific instance being created or operated on. It is not a keyword — it is a convention — but you must always include it as the first parameter of instance methods. Python passes the instance automatically when you call a method on an object.

```python
class Customer:
    def __init__(self, acc_id, name, balance=0.0):
        self.acc_id = acc_id
        self.name = name
        self.balance = balance

    def deposit(self, amount):
        self.balance += amount

    def withdraw(self, amount):
        if amount > self.balance:
            raise ValueError("Insufficient funds")
        self.balance -= amount

c = Customer(acc_id=1, name="Alice", balance=100.0)
c.deposit(50)
print(c.balance)  # 150.0
```

---

## 3. Class-Level vs Instance Attributes

**Instance attributes** are defined inside `__init__` (or other methods) using `self.attribute_name`. They are unique to each instance — changing one instance's attribute does not affect another. **Class attributes** are defined directly inside the class body, outside of any method. They are shared by all instances of the class.

When you access an attribute on an instance, Python first looks at the instance's own namespace, then falls back to the class namespace. This means an instance can shadow a class attribute by creating its own attribute with the same name.

```python
class Employee:
    company = "Acme Corp"      # class attribute — shared by all instances
    employee_count = 0

    def __init__(self, name, department):
        self.name = name               # instance attribute
        self.department = department   # instance attribute
        Employee.employee_count += 1   # modifying class attribute via class name

e1 = Employee("Alice", "Engineering")
e2 = Employee("Bob", "Marketing")

print(Employee.company)        # Acme Corp
print(e1.company)              # Acme Corp  (falls back to class attribute)
print(Employee.employee_count) # 2

e1.company = "New Corp"        # creates an instance attribute that shadows the class one
print(e1.company)              # New Corp
print(e2.company)              # Acme Corp  (unaffected)
```

---

## 4. Encapsulation and Name Mangling

Encapsulation restricts direct access to an object's internal data. Python uses naming conventions to signal the intended visibility of attributes:

- **Public** (`name`) — accessible from anywhere; no restriction.
- **Protected** (`_name`) — a single leading underscore signals "internal use"; accessible but treated as private by convention.
- **Private** (`__name`) — a double leading underscore triggers **name mangling**. Python renames the attribute to `_ClassName__name`, making it harder (but not impossible) to access from outside the class.

Name mangling is a mechanism, not true access control. It is designed to avoid accidental name collisions in subclasses, not to enforce security.

```python
class BankAccount:
    def __init__(self, owner, balance):
        self.owner = owner          # public
        self._branch = "Main"       # protected by convention
        self.__balance = balance    # private — name-mangled to _BankAccount__balance

    def get_balance(self):
        return self.__balance

    def _internal_audit(self):
        # intended for internal / subclass use only
        return f"Audit: {self.__balance}"

account = BankAccount("Alice", 500)
print(account.owner)                    # Alice
print(account._branch)                  # Main  (accessible but discouraged)
print(account.get_balance())            # 500
# print(account.__balance)             # AttributeError
print(account._BankAccount__balance)   # 500  (name mangling — accessible but bad practice)
```

> **When to use:** Use protected (`_`) for attributes that subclasses may need but external code should not touch. Use private (`__`) when you want to prevent attribute name collisions in complex inheritance hierarchies.

---

## 5. Inheritance

Inheritance allows a child class (subclass) to inherit all attributes and methods from a parent class (superclass). The child class can extend the parent by adding new attributes/methods, and it can override parent methods to change behavior.

Use `super()` to call the parent class's `__init__` (or any method) from within the child class. This ensures the parent is properly initialized before the child adds its own state.

`isinstance(obj, ClassName)` returns `True` if `obj` is an instance of `ClassName` or any of its subclasses. `issubclass(Child, Parent)` returns `True` if `Child` inherits from `Parent`.

```python
class Animal:
    def __init__(self, name, species):
        self.name = name
        self.species = species

    def speak(self):
        return f"{self.name} makes a sound."

    def describe(self):
        return f"{self.name} is a {self.species}."


class Dog(Animal):
    def __init__(self, name, breed):
        super().__init__(name, species="Canis lupus familiaris")
        self.breed = breed

    def speak(self):  # overrides parent method
        return f"{self.name} barks: Woof!"

    def fetch(self, item):
        return f"{self.name} fetches the {item}!"


d = Dog("Rex", "Labrador")
print(d.speak())       # Rex barks: Woof!
print(d.describe())    # Rex is a Canis lupus familiaris.  (inherited from Animal)
print(d.fetch("ball")) # Rex fetches the ball!

print(isinstance(d, Dog))     # True
print(isinstance(d, Animal))  # True
print(issubclass(Dog, Animal)) # True
```

> **When to use:** Use inheritance when a "is-a" relationship exists between classes (a Dog is an Animal). Prefer composition over inheritance when the relationship is "has-a" (a Car has an Engine).

---

## 6. Multiple Inheritance

Python supports multiple inheritance — a class can inherit from more than one parent class simultaneously. The child class gains access to all attributes and methods from all specified parent classes.

When the same method name exists in multiple parent classes, Python determines which one to use via the **Method Resolution Order (MRO)**. The MRO is computed using the C3 linearization algorithm and can be inspected with `ClassName.__mro__` or `ClassName.mro()`. Python searches classes in MRO order from left to right.

```python
class Class1:
    def greet(self):
        return "Hello from Class1"

    def work(self):
        return "Class1 working"


class Class2:
    def greet(self):
        return "Hello from Class2"

    def manage(self):
        return "Class2 managing"


class Intern(Class1, Class2):
    pass


intern = Intern()
print(intern.greet())   # Hello from Class1  (Class1 comes first in MRO)
print(intern.work())    # Class1 working
print(intern.manage())  # Class2 managing

print(Intern.__mro__)
# (<class 'Intern'>, <class 'Class1'>, <class 'Class2'>, <class 'object'>)
```

A practical example using `super()` and cooperative multiple inheritance:

```python
class Tablet:
    def __init__(self, brand, apps):
        self.brand = brand
        self.apps = apps

    def browse_internet(self):
        return f"{self.brand} is browsing the internet."

    def uninstall_app(self, app):
        if app in self.apps:
            self.apps.remove(app)
        return f"{app} uninstalled from {self.brand}."


class PhoneCapability:
    def __init__(self, phone_number):
        self.phone_number = phone_number

    def send_text(self, message, recipient):
        return f"Sending '{message}' to {recipient} from {self.phone_number}."


class Smartphone(Tablet, PhoneCapability):
    def __init__(self, brand, apps, phone_number):
        Tablet.__init__(self, brand, apps)
        PhoneCapability.__init__(self, phone_number)


personal_phone = Smartphone("Macrosung", ["Weather", "Camera"], "801-932-7629")
print(personal_phone.browse_internet())
print(personal_phone.uninstall_app("Weather"))
print(personal_phone.send_text("Time for a new mission!", "Chuck"))
```

> **When to use:** Use multiple inheritance sparingly. It is well-suited for **mixin** patterns — small, focused classes that add a single piece of behavior to another class. Avoid deep or complex multiple inheritance hierarchies as they become difficult to reason about.

---

## 7. Polymorphism

Polymorphism means "many forms." In Python, different classes can define methods with the same name, and code that calls that method works correctly regardless of which class the object belongs to. The method behaves differently depending on the object's type — each class provides its own implementation.

Python's polymorphism is dynamic: the correct method is selected at runtime based on the actual type of the object, not the declared type.

```python
import math

class Shape:
    def area(self):
        raise NotImplementedError("Subclasses must implement area()")

    def describe(self):
        return f"I am a {type(self).__name__} with area {self.area():.2f}"


class Circle(Shape):
    def __init__(self, radius):
        self.radius = radius

    def area(self):
        return math.pi * self.radius ** 2


class Rectangle(Shape):
    def __init__(self, width, height):
        self.width = width
        self.height = height

    def area(self):
        return self.width * self.height


class Triangle(Shape):
    def __init__(self, base, height):
        self.base = base
        self.height = height

    def area(self):
        return 0.5 * self.base * self.height


shapes = [Circle(5), Rectangle(4, 6), Triangle(3, 8)]

for shape in shapes:
    print(shape.describe())
# I am a Circle with area 78.54
# I am a Rectangle with area 24.00
# I am a Triangle with area 12.00
```

**Duck typing** is Python's informal approach to polymorphism: if an object has the method or attribute being called, it works — regardless of its class. The name comes from "if it walks like a duck and quacks like a duck, it's a duck."

```python
class Duck:
    def sound(self):
        return "Quack"

class Dog:
    def sound(self):
        return "Woof"

class Person:
    def sound(self):
        return "Hello"

def make_sound(entity):
    # works on any object with a .sound() method — no type check required
    print(entity.sound())

for obj in [Duck(), Dog(), Person()]:
    make_sound(obj)
```

---

## 8. Operator Overloading

Python lets you define how built-in operators (`+`, `-`, `*`, `==`, `len()`, etc.) behave for your custom classes by implementing special dunder methods. This is called **operator overloading**.

The table below lists the most commonly overloaded operators and their corresponding dunder methods:

| Operator | Method |
|---|---|
| `+` | `__add__` |
| `-` | `__sub__` |
| `*` | `__mul__` |
| `==` | `__eq__` |
| `!=` | `__ne__` |
| `<` | `__lt__` |
| `>` | `__gt__` |
| `<=` | `__le__` |
| `>=` | `__ge__` |
| `len()` | `__len__` |
| `in` | `__contains__` |
| `str()` | `__str__` |
| `repr()` | `__repr__` |

The following example shows a `Team` class that supports `+` to merge teams, `len()` to count members, and `in` to check membership:

```python
class Team:
    def __init__(self, name, members):
        self.name = name
        self.members = members

    def __add__(self, other):
        combined_members = self.members + other.members
        combined_name = f"{self.name} & {other.name}"
        return Team(combined_members, combined_name)

    def __len__(self):
        return len(self.members)

    def __contains__(self, member):
        return member in self.members

    def __str__(self):
        return f"Team '{self.name}': {self.members}"


team_a = Team("Alpha", ["Alice", "Bob"])
team_b = Team("Beta", ["Carol", "Dave"])

combined = team_a + team_b
print(combined)           # Team 'Alpha & Beta': ['Alice', 'Bob', 'Carol', 'Dave']
print(len(team_a))        # 2
print("Alice" in team_a)  # True
print("Dave" in team_a)   # False
```

---

## 9. Dunder / Magic Methods

Dunder methods (short for "double underscore") are special methods that Python calls implicitly in response to specific operations. They let your objects integrate naturally with Python's built-in syntax and functions.

`__str__` defines the human-readable string representation of an object, returned when you call `str(obj)` or `print(obj)`. `__repr__` defines the developer-facing representation, returned by `repr(obj)` and shown in the interactive interpreter. A good `__repr__` should ideally be a string that could recreate the object.

The comparison dunders (`__eq__`, `__ne__`, `__lt__`, `__gt__`, `__le__`, `__ge__`) let your objects respond to `==`, `!=`, `<`, `>`, `<=`, and `>=`. If you implement `__eq__`, Python also recommends implementing `__hash__` if the object is to be used in sets or as dictionary keys.

The following example shows a complete `Customer` class with `__str__`, `__repr__`, and all comparison methods based on account balance:

```python
class Customer:
    def __init__(self, acc_id, name, balance=0.0):
        self.acc_id = acc_id
        self.name = name
        self.balance = balance

    def deposit(self, amount):
        self.balance += amount

    def withdraw(self, amount):
        if amount > self.balance:
            raise ValueError("Insufficient funds")
        self.balance -= amount

    def __str__(self):
        return f"Customer(id={self.acc_id}, name={self.name}, balance={self.balance:.2f})"

    def __repr__(self):
        return f"Customer(acc_id={self.acc_id!r}, name={self.name!r}, balance={self.balance!r})"

    def __eq__(self, other):
        if not isinstance(other, Customer):
            return NotImplemented
        return self.acc_id == other.acc_id

    def __ne__(self, other):
        result = self.__eq__(other)
        if result is NotImplemented:
            return result
        return not result

    def __lt__(self, other):
        return self.balance < other.balance

    def __gt__(self, other):
        return self.balance > other.balance

    def __le__(self, other):
        return self.balance <= other.balance

    def __ge__(self, other):
        return self.balance >= other.balance

    def __hash__(self):
        return hash(self.acc_id)


c1 = Customer(acc_id=1, name="Alice", balance=500.0)
c2 = Customer(acc_id=2, name="Bob", balance=300.0)

print(str(c1))    # Customer(id=1, name=Alice, balance=500.00)
print(repr(c1))   # Customer(acc_id=1, name='Alice', balance=500.0)
print(c1 == c2)   # False
print(c1 > c2)    # True
print(c2 < c1)    # True

customers = [c2, c1]
print(sorted(customers))  # sorted by balance ascending
```

---

## 10. Properties and Descriptors

The `@property` decorator turns a method into a "managed attribute" — code that accesses `obj.attribute` triggers the getter method behind the scenes. This lets you add validation or computation to attribute access without changing the external interface of the class. Properties are implemented using Python's **descriptor protocol**, which defines `__get__`, `__set__`, and `__delete__` on an object.

Use `@property` to define the getter. Use `@property_name.setter` to define what happens when code assigns to the attribute. Use `@property_name.deleter` to define what happens when code uses `del obj.attribute`.

The example below shows a `Person` class that stores a Social Security Number privately and exposes it through a property that masks all but the last four digits. The setter validates the format before storing. The deleter raises an error because SSNs should not be deleted.

```python
class Person:
    def __init__(self, name, ssn):
        self.name = name
        self.ssn = ssn  # triggers the setter on initialization

    @property
    def ssn(self):
        # getter — returns a masked version of the SSN
        return "XXX-XX-" + self._ssn[-4:]

    @ssn.setter
    def ssn(self, new_ssn):
        # setter — validates format before storing
        if not isinstance(new_ssn, str) or len(new_ssn) != 11:
            raise ValueError("SSN must be a string in the format XXX-XX-XXXX")
        self._ssn = new_ssn

    @ssn.deleter
    def ssn(self):
        raise AttributeError("Cannot delete ssn")


p = Person("Alice", "123-45-6789")
print(p.ssn)        # XXX-XX-6789

p.ssn = "987-65-4321"
print(p.ssn)        # XXX-XX-4321

try:
    del p.ssn
except AttributeError as e:
    print(e)        # Cannot delete ssn
```

A second common use of properties is computed attributes — values derived from other attributes without storing them separately:

```python
class Rectangle:
    def __init__(self, width, height):
        self.width = width
        self.height = height

    @property
    def area(self):
        return self.width * self.height

    @property
    def perimeter(self):
        return 2 * (self.width + self.height)


r = Rectangle(4, 6)
print(r.area)      # 24  — accessed like an attribute, computed on demand
print(r.perimeter) # 20
```

---

## 11. Iterators

An **iterator** is any object that implements the **iterator protocol**: two methods, `__iter__` and `__next__`. An **iterable** is any object that implements `__iter__` and returns an iterator. Lists, tuples, strings, and dictionaries are all iterables but are not themselves iterators.

The iterator protocol works as follows: `__iter__` is called once to get the iterator object — for a class that is its own iterator, this simply returns `self`. `__next__` is called repeatedly to get successive values. When there are no more values to return, `__next__` must raise `StopIteration` to signal that iteration is complete. Python's `for` loops, `list()`, `sum()`, and other constructs all rely on this protocol internally.

The example below shows a `CoinFlips` class that acts as its own iterator, generating a specified number of random coin flip results:

```python
import random


class CoinFlips:
    def __init__(self, number_of_flips):
        self.number_of_flips = number_of_flips
        self.counter = 0

    def __iter__(self):
        return self  # this object is its own iterator

    def __next__(self):
        if self.counter < self.number_of_flips:
            self.counter += 1
            return random.choice(["H", "T"])
        else:
            raise StopIteration


flips = CoinFlips(5)
for result in flips:
    print(result)  # prints H or T, 5 times

# Iterators are exhausted after one pass — re-instantiate to iterate again
results = list(CoinFlips(10))
print(results)
```

A counter-based iterator that yields a range of values demonstrates the pattern with more control over state:

```python
class CountUp:
    def __init__(self, start, stop, step=1):
        self.current = start
        self.stop = stop
        self.step = step

    def __iter__(self):
        return self

    def __next__(self):
        if self.current >= self.stop:
            raise StopIteration
        value = self.current
        self.current += self.step
        return value


for n in CountUp(0, 10, 2):
    print(n)  # 0, 2, 4, 6, 8
```

> **When to use:** Implement the iterator protocol when you need to traverse a custom data structure, generate a potentially large (or infinite) sequence lazily, or represent a stream of data where you do not want to load everything into memory at once.

---

## 12. Abstract Base Classes

An **Abstract Base Class (ABC)** is a class that is meant to be inherited — never instantiated directly. It defines a contract: any subclass must implement the abstract methods declared in the ABC. If a subclass does not implement all abstract methods, Python raises a `TypeError` when you try to instantiate it.

Abstract classes are created by inheriting from `ABC` (from the `abc` module) and decorating abstract methods with `@abstractmethod`. An abstract class may also contain concrete methods with actual implementations that subclasses inherit.

```python
from abc import ABC, abstractmethod
import math


class Shape(ABC):
    """Abstract base class — intended to be inherited, never instantiated directly."""

    @abstractmethod
    def area(self) -> float:
        """Return the area of the shape."""
        pass

    @abstractmethod
    def perimeter(self) -> float:
        """Return the perimeter of the shape."""
        pass

    def describe(self) -> str:
        # concrete method — available to all subclasses
        return (
            f"{type(self).__name__}: "
            f"area={self.area():.2f}, perimeter={self.perimeter():.2f}"
        )


class Circle(Shape):
    def __init__(self, radius: float):
        self.radius = radius

    def area(self) -> float:
        return math.pi * self.radius ** 2

    def perimeter(self) -> float:
        return 2 * math.pi * self.radius


class Rectangle(Shape):
    def __init__(self, width: float, height: float):
        self.width = width
        self.height = height

    def area(self) -> float:
        return self.width * self.height

    def perimeter(self) -> float:
        return 2 * (self.width + self.height)


shapes = [Circle(5), Rectangle(4, 6)]
for s in shapes:
    print(s.describe())
# Circle: area=78.54, perimeter=31.42
# Rectangle: area=24.00, perimeter=20.00

try:
    s = Shape()  # raises TypeError
except TypeError as e:
    print(e)     # Can't instantiate abstract class Shape with abstract methods area, perimeter
```

> **When to use:** Use ABCs when you want to enforce that all subclasses implement a specific set of methods. They are ideal for defining shared interfaces across a family of related classes — for example, all storage backends must implement `read()` and `write()`.

---

## 13. Interfaces in Python

Python does not have a formal `interface` keyword like Java or C#. Instead, Python achieves the same result using Abstract Base Classes where every method is abstract. An interface-style ABC defines only method signatures — no concrete implementations — and any class that inherits from it is required to implement all of them.

The following example defines a `Serializable` interface that requires any implementing class to provide `serialize` and `deserialize` methods:

```python
from abc import ABC, abstractmethod
import json


class Serializable(ABC):
    """Interface — defines a contract for serializable objects."""

    @abstractmethod
    def serialize(self) -> str:
        """Convert the object to a string representation."""
        pass

    @abstractmethod
    def deserialize(self, data: str) -> None:
        """Populate the object from a string representation."""
        pass


class UserProfile(Serializable):
    def __init__(self, username: str, email: str):
        self.username = username
        self.email = email

    def serialize(self) -> str:
        return json.dumps({"username": self.username, "email": self.email})

    def deserialize(self, data: str) -> None:
        obj = json.loads(data)
        self.username = obj["username"]
        self.email = obj["email"]


class ProductListing(Serializable):
    def __init__(self, product_id: int, name: str, price: float):
        self.product_id = product_id
        self.name = name
        self.price = price

    def serialize(self) -> str:
        return json.dumps({
            "product_id": self.product_id,
            "name": self.name,
            "price": self.price,
        })

    def deserialize(self, data: str) -> None:
        obj = json.loads(data)
        self.product_id = obj["product_id"]
        self.name = obj["name"]
        self.price = obj["price"]


user = UserProfile("alice", "alice@example.com")
serialized = user.serialize()
print(serialized)  # {"username": "alice", "email": "alice@example.com"}

new_user = UserProfile("", "")
new_user.deserialize(serialized)
print(new_user.username)  # alice
```

Multiple interface-style ABCs can be combined through multiple inheritance to compose behavior contracts:

```python
class Printable(ABC):
    @abstractmethod
    def print_info(self) -> None:
        pass


class Exportable(ABC):
    @abstractmethod
    def export(self, format: str) -> str:
        pass


class Report(Printable, Exportable):
    def __init__(self, title: str, content: str):
        self.title = title
        self.content = content

    def print_info(self) -> None:
        print(f"Report: {self.title}")
        print(self.content)

    def export(self, format: str) -> str:
        if format == "json":
            return json.dumps({"title": self.title, "content": self.content})
        return f"{self.title}\n{self.content}"


r = Report("Q1 Summary", "Revenue up 12%.")
r.print_info()
print(r.export("json"))
```

---

## 14. Factory Methods and Class Methods

A **factory method** is a method that creates and returns instances of a class, often used to provide alternative constructors. In Python, factory methods are typically implemented as `@classmethod` — a method that receives the class itself (`cls`) as its first argument rather than an instance (`self`). This allows the factory to construct and return a new instance.

`@classmethod` is bound to the class. `@staticmethod` is bound to neither the class nor an instance — it is essentially a regular function that lives in the class's namespace. Use `@staticmethod` for utility functions that are logically related to the class but do not need access to class or instance state.

```python
from __future__ import annotations
from typing import Optional
import json


class Color:
    def __init__(self, red: int, green: int, blue: int):
        self.red = red
        self.green = green
        self.blue = blue

    @classmethod
    def from_hex(cls, hex_string: str) -> "Color":
        """Factory: create a Color from a hex string like '#ff8c00'."""
        hex_string = hex_string.lstrip("#")
        r = int(hex_string[0:2], 16)
        g = int(hex_string[2:4], 16)
        b = int(hex_string[4:6], 16)
        return cls(r, g, b)

    @classmethod
    def from_dict(cls, data: dict) -> "Color":
        """Factory: create a Color from a dictionary."""
        return cls(data["red"], data["green"], data["blue"])

    @classmethod
    def from_string(cls, color_string: str) -> "Color":
        """Factory: create a Color from a comma-separated string like '255,140,0'."""
        parts = [int(x.strip()) for x in color_string.split(",")]
        return cls(parts[0], parts[1], parts[2])

    @staticmethod
    def is_valid_channel(value: int) -> bool:
        """Static utility: check if an integer is a valid RGB channel value."""
        return 0 <= value <= 255

    def to_hex(self) -> str:
        return f"#{self.red:02x}{self.green:02x}{self.blue:02x}"

    def __repr__(self) -> str:
        return f"Color(red={self.red}, green={self.green}, blue={self.blue})"


c1 = Color(255, 140, 0)
c2 = Color.from_hex("#ff8c00")
c3 = Color.from_dict({"red": 255, "green": 140, "blue": 0})
c4 = Color.from_string("255, 140, 0")

print(c1)           # Color(red=255, green=140, blue=0)
print(c2.to_hex())  # #ff8c00
print(c3)           # Color(red=255, green=140, blue=0)
print(c4)           # Color(red=255, green=140, blue=0)

print(Color.is_valid_channel(200))  # True
print(Color.is_valid_channel(300))  # False
```

A second example showing factory methods used to build domain objects from different data sources:

```python
class DatabaseRecord:
    def __init__(self, record_id: int, payload: dict):
        self.record_id = record_id
        self.payload = payload

    @classmethod
    def from_json(cls, json_string: str) -> "DatabaseRecord":
        data = json.loads(json_string)
        return cls(data["id"], data["payload"])

    @classmethod
    def from_csv_row(cls, row: str) -> "DatabaseRecord":
        # expects format: "id,key1=value1,key2=value2"
        parts = row.split(",")
        record_id = int(parts[0])
        payload = dict(item.split("=") for item in parts[1:])
        return cls(record_id, payload)

    @staticmethod
    def validate_id(record_id: int) -> bool:
        return isinstance(record_id, int) and record_id > 0

    def __repr__(self) -> str:
        return f"DatabaseRecord(id={self.record_id}, payload={self.payload})"


r1 = DatabaseRecord.from_json('{"id": 42, "payload": {"name": "Alice"}}')
r2 = DatabaseRecord.from_csv_row("7,name=Bob,role=admin")

print(r1)  # DatabaseRecord(id=42, payload={'name': 'Alice'})
print(r2)  # DatabaseRecord(id=7, payload={'name': 'Bob', 'role': 'admin'})
print(DatabaseRecord.validate_id(42))  # True
```

---

## 15. Type Hints

Type hints are optional annotations that indicate the expected types of function parameters, return values, and variables. They were introduced in Python 3.5 (PEP 484). They are **not enforced at runtime** — Python's interpreter ignores them. Their value lies in enabling static analysis tools like `mypy`, `pyright`, and IDE integrations to catch type errors before runtime.

For collection types and more complex annotations, use the `typing` module. As of Python 3.9+, you can use the built-in collection types directly (`list[str]` instead of `List[str]`). The `Optional[X]` type is equivalent to `Union[X, None]` and indicates a value may be `X` or `None`.

```python
from typing import Optional, List, Dict, Union, Tuple


# Basic function annotations
def greet(name: str) -> str:
    return f"Hello, {name}!"


def add(a: int, b: int) -> int:
    return a + b


def divide(a: float, b: float) -> Optional[float]:
    if b == 0:
        return None
    return a / b


# Collections
def get_names(records: List[Dict[str, str]]) -> List[str]:
    return [r["name"] for r in records]


def count_words(text: str) -> Dict[str, int]:
    counts: Dict[str, int] = {}
    for word in text.split():
        counts[word] = counts.get(word, 0) + 1
    return counts


# Union — accepts multiple types
def stringify(value: Union[int, float, str]) -> str:
    return str(value)


# Class with type hints
class Point:
    x: float
    y: float

    def __init__(self, x: float, y: float) -> None:
        self.x = x
        self.y = y

    def distance_to(self, other: "Point") -> float:
        return ((self.x - other.x) ** 2 + (self.y - other.y) ** 2) ** 0.5

    def as_tuple(self) -> Tuple[float, float]:
        return (self.x, self.y)

    def __repr__(self) -> str:
        return f"Point({self.x}, {self.y})"


p1 = Point(0.0, 0.0)
p2 = Point(3.0, 4.0)
print(p1.distance_to(p2))  # 5.0
print(p2.as_tuple())       # (3.0, 4.0)
```

For Python 3.9+ you can use the built-in generic types without importing from `typing`:

```python
# Python 3.9+ syntax — no import from typing needed for basic generics
def process(items: list[str]) -> dict[str, int]:
    return {item: len(item) for item in items}


def lookup(table: dict[str, list[int]], key: str) -> list[int] | None:
    return table.get(key)
```

To enforce type hints statically, run `mypy` from the command line: `mypy your_script.py`. It will report any type mismatches found by static analysis.

---

## 16. Quick Reference Cheat Sheet

| Concept | Syntax | Description |
|---|---|---|
| Define a class | `class MyClass:` | Blueprint for creating objects |
| Constructor | `def __init__(self, ...):` | Called automatically when an instance is created |
| Instance attribute | `self.name = value` | Unique to each instance; set in `__init__` |
| Class attribute | `attr = value` (inside class, outside method) | Shared by all instances |
| Create an instance | `obj = MyClass(args)` | Instantiates the class |
| Instance method | `def method(self):` | Operates on the instance via `self` |
| Class method | `@classmethod` / `def method(cls):` | Operates on the class; used as factory methods |
| Static method | `@staticmethod` / `def method():` | No access to instance or class; utility function |
| Property getter | `@property` / `def attr(self):` | Getter — accessed like an attribute |
| Property setter | `@attr.setter` / `def attr(self, value):` | Called on assignment |
| Property deleter | `@attr.deleter` / `def attr(self):` | Called on `del obj.attr` |
| Single inheritance | `class Child(Parent):` | Child inherits from one parent |
| Multiple inheritance | `class C(A, B):` | C inherits from both A and B |
| Call parent method | `super().method()` | Delegates to the parent class |
| Check instance type | `isinstance(obj, Class)` | True if obj is an instance of Class or subclass |
| Check class hierarchy | `issubclass(Child, Parent)` | True if Child inherits from Parent |
| MRO inspection | `ClassName.__mro__` | Method Resolution Order for inheritance |
| String representation | `def __str__(self):` | Human-readable; used by `print()` |
| Developer repr | `def __repr__(self):` | Unambiguous; shown in interpreter |
| Equality | `def __eq__(self, other):` | Defines `==` behavior |
| Comparison | `__lt__`, `__gt__`, `__le__`, `__ge__` | Defines `<`, `>`, `<=`, `>=` |
| Operator overload | `def __add__(self, other):` | Defines `+` behavior |
| Container length | `def __len__(self):` | Defines `len(obj)` behavior |
| Membership test | `def __contains__(self, item):` | Defines `in` operator |
| Iterator protocol | `__iter__` + `__next__` | Makes objects iterable |
| Stop iteration | `raise StopIteration` | Signals that iteration is complete |
| Abstract class | `class MyABC(ABC):` | Cannot be instantiated directly |
| Abstract method | `@abstractmethod` | Must be implemented by all subclasses |
| Protected attribute | `_name` | Convention: internal use; accessible but discouraged externally |
| Private attribute | `__name` | Name-mangled to `_ClassName__name` |
| Type hint — parameter | `def f(x: int) -> str:` | Documents expected input/output types |
| Optional type | `Optional[str]` | Value is `str` or `None` |
| Union type | `Union[int, str]` | Value is `int` or `str` |
| List type hint | `list[str]` or `List[str]` | List of strings |
| Dict type hint | `dict[str, int]` or `Dict[str, int]` | Dict mapping strings to ints |
| Inspect attributes | `dir(obj)` | Lists all attributes and methods on an object |
