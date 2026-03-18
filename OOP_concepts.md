## Operator Overloading

```Python
def __add__(self, other):
return Team(self.team_members + other.team_members)

```

## Multiple Inheritance
```Python
Class Intern(Class1, Class2):

#This makes it so that all the methods from the classes 1 and 2 can be called
# Create a Smartphone class that inherits from Tablet
class Smartphone(Tablet):
  def __init__(self, brand, apps, phone_number):
    Tablet.__init__(self, brand, apps)
    self.phone_number = phone_number
  
  # Create send_text to send a message to a recipient
  def send_text(self, message, recipient):
    print(f"Sending {message} to {recipient} from {self.phone_number}")

# Create an instance of Smartphone, call methods in each class
personal_phone = Smartphone("Macrosung", ["Weather", "Camera"], "801-932-7629")    
personal_phone.browse_internet()
personal_phone.uninstall_app("Weather")
personal_phone.send_text("Time for a new mission!", "Chuck")
```

## Type Hints

Optional tool that tells you the type of object to use for a function, its a best practice when integrating code. Not enforced by interpreter

```Python



```
## Descriptors
- Descriptors are objects used to regulate the way that an attribute is retrieved, set, or deleted

```Python
@property decorator creates Descriptors

@property

def ssn(self): #this is the getter method
    return "XXX-XX-" + self._ssn[-4:]

@ssn.setter

def ssn(self, new_ssn):
    if len(new_ssn) == 11:
        self._ssn = new_ssn
        
@ssn.deleter

def ssn(self):
    raise('Cannot delete ssn')
    

```

## Customizing attribute access

## Iterators

- Classes that allow for a collection of objects or data stream to be traversed and return on item at a time
- Navigate, transform, generate

### Iterator Protocol
```Python
__iter__()
... return self
__next__()
this is where everything takes place


class CoinFlips:
    def __init__(self,number_of_flips):
        self.number_of_flips = number_of_flips
        self.counter = 0
        
    def __iter__(self):
    return self
    
    def __next__(self):
        if self.counter < self.number_of_flips:
            self.counter += 1
            return random.choice(["H","T"])
        else:
            raise StopIteration
                  

```
## Abstract Base Classes

```Python
from abc import ABC, abstractmethod

@abstractmethod

#meant to be inherited never instanciated

```

## Interfaces

- Special classes made up of only abstract methods that crate a contract with the classes that implement the interface
- Must define abstract methods

## Factory Methods

```Python

```
