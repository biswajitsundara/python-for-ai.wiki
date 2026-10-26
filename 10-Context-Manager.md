A context manager in Python is an object that sets up a resource before a block of code runs
- and automatically cleans it up afterward, even if an error occurs. 
- You use it with the `with` statement.

## Classic Example of Files:
```python
with open("data.txt") as f:
    content = f.read()
# file is automatically closed here, even if read() raised an exception
```

Without a context manager, you’d need a try/finally to guarantee the file closes:

```python
f = open("data.txt")
try:
    content = f.read()
finally:
    f.close()
```

## How it works

A context manager is any object that implements two methods:

* `__enter__(self)`: runs when entering the with block. Its return value is bound to the name after as.
* `__exit__(self, exc_type, exc_value, traceback)`: runs when leaving the block, whether normally or because of an exception. If it returns True, the exception is suppressed.

```python
class Timer:
    def __enter__(self):
        import time
        self.start = time.time()
        return self

    def __exit__(self, exc_type, exc_value, traceback):
        import time
        print(f"Elapsed: {time.time() - self.start:.2f}s")

with Timer():
    sum(range(10_000_000))
```

## The easier way: contextlib

```python
from contextlib import contextmanager

@contextmanager
def timer():
    import time
    start = time.time()
    try:
        yield               # code inside the with block runs here
    finally:
        print(f"Elapsed: {time.time() - start:.2f}s")

with timer():
    sum(range(10_000_000))
```
Everything before yield is the setup, and everything after (in finally) is the teardown.

## Common uses
* Opening and closing files
* Database connections and transactions
* Acquiring and releasing locks (threading.Lock)
* Temporarily changing state (e.g., decimal.localcontext, unittest.mock.patch)
* Timing or logging blocks of code
* Suppressing specific exceptions with contextlib.suppress

## Multiple context managers
```python
with open("in.txt") as src, open("out.txt", "w") as dst:
    dst.write(src.read())
```
The main benefit is reliable cleanup: you don’t have to remember to release resources, and the code stays shorter and safer.


## Reference
- https://www.youtube.com/watch?v=LffQVBq3P9o
- https://www.youtube.com/watch?v=HKlCLxEpLf8