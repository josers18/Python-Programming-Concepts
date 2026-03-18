# Error Handling in Python

```Python
try
except

raise TypeError("error text")
```

# OOP in Python

- Object = Data + functionality
- Data = email or phone
- functionality = place order, cancel order

- State = objects Data
- Behavior = objects functionality

Classes  = blueprints for objects, possible states and behaviors that objects can have

can see all available by calling dir on the Object

dir(list), dir(object)


# The __init__ constructor
```Python
def __init__(self, name):
    self.name = name
```

Encapsulation = bundling of data and methods
Inheritance = Extending functionality of existing code
Polymorphism = Creating a unified interface
Class Level Attributes = defined inside the class, doesnt use self, will be global for all methods



# Object equality

objects are not inherently the same even if they have the same values.. they are allocated to different chunks of memory, so they are not considered equal.. but lists for example are compared by their data.. same with other structures such as sets.. to do it for classes we can define a special method called the __eq__() method.. whenever 2 objects of the same class are compared.

It takes 2 arguments, self, other.. There are also:

== __eq__(self, other)
!= __ne__(self, other)
>= __ge__(self, other)
<= __le__(self, other)
> __gt__(self, other)
< __lt__(self, other)

```Python
class Customer:
    def __init__(self, acc_id, name):
        self.acc_id, self.name = idacc_id name
    
    def __eq__(self, other):
    # Returns True if the objects have the same attributes
    # and are of the same type
    return (self.acc_id == other.acc_id) and (self.name == other.name)and (type(self) == type(other))

```

printing objects with custom classes...

```Python
__str__()
__repr__()

def __repr__(self):
    return f"Customer('{self.name}', {self.balance})"

def __str__(self):
    cust_str = f"""
    Customer:
    name: {self.name}
    balance: {self.balance}
    """
    return cust_str
```

# Exceptions

try except finally

```Python
try:
    place the code we want to check here
except TypeError:
    Do this if an error is caught
except Something else:

finally:
    Something else that will always execute regardless

# we can raise them manually if something is not met
if length <=0:
    raise ValueError("Invalid Length!")
return [1]*length
```

In python exceptions are classes

BaseException
+-- Exception
  +-- ArithmeticError
    +-- FloatingPointError
    +-- OverflowError
    +-- ZeroDivisionError
  +-- TypeError
  +-- ValueError
    +-- UnicodeError
      +-- UnicodeDecodeError
      +-- UnicodeEncodeError
      +-- UnicodeTranslateError
  +-- RuntimeError
...
+-- SystemExit
....



car issue

video of damage from outside, have to remove front bumper ... avg 3k dolares - 180 dolares para dearmar
