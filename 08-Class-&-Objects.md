A class is a user-defined blueprint for creating objects. It bundles `data` (attributes) and `behavior` (methods) into a single unit.

* Python is an object-oriented language.
* Almost everything in Python is an object: integers, strings, functions, even classes themselves.

```python
# 1. Primitives are objects
x = 1
print(type(x))            # <class 'int'>

# 2. Functions are objects
def my_function():
    return True

print(type(my_function))  # <class 'function'>

# 3. Classes are objects too (instances of `type`)
print(type(int))          # <class 'type'>

```

## Basic Class
* `__init__()` is the initializer. It runs right after the object is created and sets up its initial state. (The actual constructor is __new__, which you rarely override.)
* `self` refers to the current instance, similar to this in Java/TypeScript. Unlike this, it is `explicit`: you must declare it as the first parameter of every instance method.
* Python passes `self` automatically when you call a method. Omitting it from the definition raises a `TypeError` at call time.

```python
class Person:

    def __init__(self, name, age):
        self.name = name    # Instance attribute
        self.age = age      # Instance attribute

    def greet(self):        # Instance method
        return f"Hello, my name is {self.name} and I am {self.age} years old."

    def birthday(self):
        print("I don't celebrate")


person1 = Person("Alice", 30)

print(person1.greet())  # Hello, my name is Alice and I am 30 years old.
print(person1.age)      # 30
print(type(person1))    # <class '__main__.Person'>
person1.birthday()
```