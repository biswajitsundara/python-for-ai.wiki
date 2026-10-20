A decorator is a function that takes another function, wraps it with extra behavior, and returns the wrapped version. 
- You apply it with the `@` syntax placed above a function definition.

## 1. The core idea

Functions in Python are objects, so you can pass them around like any other value. A decorator uses that to add behavior without changing the original function’s code.

```python
def shout(func):
    def wrapper():
        result = func()
        return result.upper()
    return wrapper

@shout
def greet():
    return "hello"

print(greet())   # HELLO
```
The `@shout` line is just shorthand for: `greet = shout(greet)`

## 2. Handling arguments
Real decorators need to accept whatever arguments the wrapped function takes. Use *args, **kwargs, and functools.wraps to preserve the original function’s name and docstring:

```python
import functools, time

def timed(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        print(f"{func.__name__} took {time.time() - start:.2f}s")
        return result
    return wrapper

@timed
def add(a, b):
    return a + b

add(2, 3)   # add took 0.00s
```

## 3. Decorators with their own arguments

Add one more layer: a function that returns the decorator.

```python
def retry(times):
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(times):
                try:
                    return func(*args, **kwargs)
                except Exception:
                    if attempt == times - 1:
                        raise
        return wrapper
    return decorator

@retry(times=3)
def flaky_api_call():
    ...
```

## Built-in decorators you’ll see often
* @staticmethod and @classmethod: change how a method in a class receives its arguments.
* @property: lets a method be accessed like an attribute (obj.area instead of obj.area()).
* @functools.lru_cache: caches results of expensive calls.
* @dataclass: auto-generates __init__ and other boilerplate for a class (decorators can wrap classes too).
* @contextmanager: the one from your first question, which turns a generator function into a context manager.

## Reference
https://www.youtube.com/watch?v=3tyaO-OE0K0