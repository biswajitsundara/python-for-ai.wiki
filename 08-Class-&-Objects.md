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

## 1. Basic Class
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

## 2. Class Level Variable (static)
- Python has no `static` keyword. 
- A class attribute, defined in the class body, is `shared` across all instances.

```python
class Employee:
    company = "Tech Corp"   # Class attribute (shared)

    def __init__(self, name):
        self.name = name    # Instance attribute (per object)


e1, e2 = Employee("Alice"), Employee("Bob")

Employee.company = "New Corp"   # Change via the class
print(e1.company)               # New Corp
print(e2.company)               # New Corp

e1.company = "Solo Corp"        # Assigning via an instance...
print(e1.company)               # Solo Corp  (creates an instance attribute that shadows the class one)
print(e2.company)               # New Corp   (unaffected)
```
## 3. Class Method
- A class method receives the class itself (cls) as its first argument instead of an instance (self). 
- It can read and modify class-level state and works correctly with inheritance.
- Defined with the `@classmethod` decorator.
- Callable on the class or on an instance: `Employee.from_string(...)` or `emp.from_string(...)`.
- `cls` is the class the method was called on, so subclasses get their own type automatically.
- Two dominant use cases: alternative constructors and managing class-level state.
```python
class Employee:
    company = "Tech Corp"   # Class attribute
    count = 0               # Class-level counter

    def __init__(self, name, role):
        self.name = name
        self.role = role
        Employee.count += 1

    @classmethod
    def from_string(cls, emp_str):
        """Alternative constructor: build an Employee from 'name-role'."""
        name, role = emp_str.split("-")
        return cls(name, role)

    @classmethod
    def set_company(cls, new_name):
        cls.company = new_name

    @classmethod
    def get_count(cls):
        return cls.count


e1 = Employee("Alice", "Engineer")
e2 = Employee.from_string("Bob-Manager")   # Alternative constructor

print(e2.name, e2.role)       # Bob Manager
print(Employee.get_count())   # 2

Employee.set_company("New Corp")
print(e1.company)             # New Corp
print(e2.company)             # New Corp
```

## 4. Static Method
* A `static` method belongs to the class’s namespace but receives neither the instance (self) nor the class (cls). 
* It behaves like a plain function that lives inside the class for organizational purposes.
* Defined with the `@staticmethod` decorator.
* Callable on the class or on an instance: `Employee.get_company()` or `emp.get_company()`.
* Cannot read or modify instance or class state implicitly. Use it for utility logic related to the class.
* If the method needs class state, use `@classmethod` instead.
```python
class Employee:

    @staticmethod
    def get_company():
        return "Company: Tech Corp"

    @staticmethod
    def get_department(dept_id):
        departments = {1: "Engineering", 2: "Finance"}
        return f"Department: {departments.get(dept_id, 'Unknown')}"


print(Employee.get_company())       # Company: Tech Corp
print(Employee.get_department(1))   # Department: Engineering
print(Employee.get_department(9))   # Department: Unknown
```

