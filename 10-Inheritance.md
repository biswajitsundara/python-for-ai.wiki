Inheritance lets a class (the child or subclass) reuse and extend another class (the parent or base class). 
- It models an `is-a` relationship: `a Dog is an Animal`
- The child inherits all attributes and methods of the parent.
- The child can override inherited behavior or extend it with new behavior.
- Every class in Python implicitly inherits from object.


## 1. Basic Example
```python
class Animal:
    def __init__(self, name):
        self.name = name

    def speak(self):
        return f"{self.name} makes a sound"


class Dog(Animal):                       # Dog inherits from Animal
    def __init__(self, name, breed):
        super().__init__(name)           # Delegate to the parent initializer
        self.breed = breed

    def speak(self):                     # Override
        return f"{self.name} barks"


d = Dog("Rex", "Labrador")
print(d.speak())                  # Rex barks
print(d.name, d.breed)            # Rex Labrador
print(isinstance(d, Animal))      # True
print(issubclass(Dog, Animal))    # True
```

## 2. Super Method
- `super()`means for extending instead of replacing
- `super()` gives access to the parent’s implementation. Use it to add to inherited behavior rather than rewrite it.
```python
class Cat(Animal):
    def speak(self):
        return super().speak() + " (meow)"


print(Cat("Tom").speak())    # Tom makes a sound (meow)
```

## 3. The `__init__` method
Gotcha, if the child defines `__init__` and doesn’t call `super().__init__()`, the parent’s initialization never runs.
```python
class Bird(Animal):
    def __init__(self, wingspan):
        self.wingspan = wingspan         # Forgot super().__init__(name)


b = Bird(1.2)
print(b.name)    # AttributeError: 'Bird' object has no attribute 'name'
```

## 4. Multiple Inheritance
Python allows a class to inherit from several parents. 
- Attribute lookup follows the Method Resolution Order (MRO), computed with the C3 linearization algorithm. 
- It is deterministic, and each class appears once and always before its parents.

```python
class A:
    def hello(self):
        return "A"

class B(A):
    def hello(self):
        return "B > " + super().hello()

class C(A):
    def hello(self):
        return "C > " + super().hello()

class D(B, C):                           # Diamond
    def hello(self):
        return "D > " + super().hello()


print(D().hello())                       # D > B > C > A
print([c.__name__ for c in D.__mro__])   # ['D', 'B', 'C', 'A', 'object']
```
- super() does not mean “the parent class”. It means “the next class in the MRO”. 
- Notice that B’s super() call reached C, not A. 
- This is what makes cooperative multiple inheritance work, and why every class in the chain should call super().