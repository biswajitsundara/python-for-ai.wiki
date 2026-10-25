A function is a reusable block of code that performs a specific task. You define it once and call it as many times as you need.

## 1. Basic Function
```python
def greet(name):
    return f"Hello, {name}!"

print(greet("Ada"))  # Hello, Ada!
```
* A function definition starts with the `def` keyword.
* After def comes the function name (here, `greet`), followed by parentheses and a colon.
* `name` is a parameter - a placeholder for the value passed in when the function is called.
* return sends a value back to the caller.
* If a function has no return statement, it returns None.
* The function body must be `indented` (4 spaces is the convention).
```text
def greet():
    # function body (indented)
    print("Hello!")

# this line is outside the function (not indented)
greet()
```

## 2. Parameters and Arguments
```python
def describe(name, age):
    print(f"{name} is {age}")

describe("Sam", 30)            # positional
describe(age=30, name="Sam")   # keyword
```

## 3. Default values
```python
def power(base, exponent=2):
    return base ** exponent

print(power(5))     # 25
print(power(5, 3))  # 125
```

## 4. *args and **kwargs collect extra arguments
```python
def show(*args, **kwargs):
    print(args)    # tuple of positional args
    print(kwargs)  # dict of keyword args

show(1, 2, x=10, y=20)
# (1, 2)
# {'x': 10, 'y': 20}
```

## 5. Returning Multiple Values
Python returns a tuple, which you can unpack
```python
def min_max(nums):
    return min(nums), max(nums)

lo, hi = min_max([3, 1, 4, 1, 5])
print(lo, hi)  # Output: 1 5
```

## 6. Scope
- Variables created inside a function are local to it. 
- Python looks up names in this order: Local, Enclosing, Global, Built-in.
```python
x = "global"

def outer():
    x = "enclosing"
    def inner():
        nonlocal x      # modify the enclosing variable
        x = "changed"
    inner()
    return x
```
## 7. Functions Are First-Class Objects
You can pass functions around like any other value
```python
def apply(func, value):
    return func(value)

apply(str.upper, "hello")  # "HELLO"
print(apply(str.upper, "hello"))  # "HELLO"
```

## 8. Lambda Functions
A lambda is a small anonymous function written as a single expression.
```python
square = lambda x: x * x
print(square(5))  # 25

print(sorted(["bb", "a", "ccc"], key=lambda s: len(s)))  # ['a', 'bb', 'ccc']

add = lambda a, b: a + b
print(add(2, 3))  # 5
```
* Syntax: `lambda parameters: expression`
* A lambda body must be a single expression, not a statement. It can’t contain return, assignments, loops, or multiple lines of logic.
* It can take any number of parameters, including none: lambda: 42.
* It has no name of its own (it is “anonymous”). Assigning it to a variable like square doesn’t give it a real name; it still shows up as <lambda> in tracebacks.
* The value of the expression is returned automatically, so no return keyword is needed.
* Lambdas are best used for short, throwaway functions passed to other functions, such as sorted(), map(), or filter(). For anything more complex, or anything you’ll reuse, use a regular def.


## 9. Docstrings and Type Hints
Type hints aren’t enforced at runtime, but they help editors and tools like mypy.
```python
def area(width: float, height: float) -> float:
    """Return the area of a rectangle."""
    return width * height
```


## 10. Common Pitfall: Mutable Default Arguments
Default values are evaluated once, when the function is defined, so mutable defaults are shared across calls
```python
def add_item(item, items=[]):   # bug!
    items.append(item)
    return items

# add_item(1)  # [1]
# add_item(2)  # [1, 2]  <- surprise


print(add_item(1))  # [1]
print(add_item(2))  # [1,2]
```
The fix should be
```python
def add_item(item, items=None):
    if items is None:
        items = []
    items.append(item)
    return items
```

## 11. Higher-Order Functions
A higher-order function is a function that does at least one of these:

* Takes one or more functions as arguments
* Returns a function as its result

This works because functions in Python are first-class objects: they can be assigned to variables, passed around, and returned like any other value.

### 11.1 Functions That Take Functions
```python
def apply(func, value):
    return func(value)

print(apply(str.upper, "hello"))   # HELLO
print(apply(len, "hello"))         # 5
print(apply(lambda x: x * 2, 4))   # 8
```

### 11.2 Functions That Return Functions
```python
def make_multiplier(n):
    def multiplier(x):
        return x * n
    return multiplier

double = make_multiplier(2)
triple = make_multiplier(3)

print(double(5))  # 10
print(triple(5))  # 15
```
The inner function “remembers” n from the enclosing scope. This is called a closure.

### 11.3 Simple Example
```python
def math_operation(a,b, operation):
    return operation(a,b)

def add(a,b):
    return a + b

def subtract(a,b):
    return a - b

result1 = math_operation(4, 3, add)
result2 = math_operation(4, 3, subtract)
print(result1)  # Output: 7
print(result2)  # Output: 1
```
There are built in higher order functions like map, filter etc

## 12. Best Practices
* Give functions a single, clear purpose and a descriptive name
* Keep them short enough to understand at a glance
* Prefer returning values over printing or modifying global state
* Add docstrings for anything non-obvious