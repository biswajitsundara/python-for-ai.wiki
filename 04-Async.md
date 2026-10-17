Async in Python lets a single threaded program handle many tasks concurrently, without waiting for slow operations to finish.
* An `async` function can pause at an `await` while it waits for a result, such as a network response.
* While it is paused, the event loop runs other tasks, so the program never freezes.
* Normal code runs line by line and blocks on every slow call. Async code overlaps the waiting time.
* It is best for `I/O-bound` work: calling APIs and LLMs, querying databases, reading files, and streaming data.
* It does not speed up CPU-bound work such as heavy computation. Use multiprocessing for that.

```python
import asyncio

async def fetch_data():
    print(f"Fetching data...")
    await asyncio.sleep(3)  # Simulate a network request
    print(f"Data fetched!")
    return f"Data"

asyncio.run(fetch_data())
```

## 1. Coroutine

A coroutine is a function that can pause in the middle and resume later. In Python, you create one by writing `async def`.

- A normal function runs from start to finish in one go.
- A coroutine can pause at an `await`, let other code run while it waits, and then continue from where it stopped.

#### Calling a coroutine without running it

```python
import asyncio

# Coroutine function
async def main():
    print("Hello ...")

main()  # Creates a coroutine object, but never runs it
```

- Nothing is printed. Python only shows a warning: `RuntimeWarning: coroutine 'main' was never awaited`.
- Calling `main()` does not run the body. It only creates a **coroutine object**.
- A coroutine runs only when it is awaited or scheduled on the event loop.

#### Running a coroutine

```python
import asyncio

# Coroutine function
async def main():
    print("Hello ...")

asyncio.run(main())  # Starts the event loop and runs the top-level coroutine
```

Output:

```text
Hello ...
```

- `asyncio.run()` starts the event loop and runs the coroutine until it finishes.
- Any function defined with `async def` returns a coroutine object when called.

#### Key takeaway

| Code | What happens |
|---|---|
| `main()` | Creates a coroutine object (the body does not run) |
| `asyncio.run(main())` | Runs the coroutine on the event loop |


## 2. Await

The `await` keyword runs a coroutine, waits for it to finish, and gives back its result.

```python
import asyncio


# Coroutine that simulates a time-consuming task
async def fetch_data(delay):
    print("Fetching data...")
    await asyncio.sleep(delay)  # Simulate a network request with a delay
    print("Data fetched!")
    return {"data": "Sample data"}


# Main coroutine that calls the first coroutine
async def main():
    print("Starting main coroutine...")
    task = fetch_data(3)  # Creates a coroutine object; the function body does NOT run yet
    print("End of main coroutine.")

    result = await task  # Runs the coroutine and waits for its result
    print(f"Result: {result}")


asyncio.run(main())
```

#### Output

```text
Starting main coroutine...
End of main coroutine.
Fetching data...
Data fetched!
Result: {'data': 'Sample data'}
```

#### Explanation

- `"Fetching data..."` is printed only after `"End of main coroutine."`, even though `fetch_data(3)` is called earlier.
- Calling `fetch_data(3)` only creates a **coroutine object**. It does not execute the function body.
- The body runs when we write `await task`. The program then waits (about 3 seconds) until the result is received.
- `asyncio.run(main())` starts the event loop and runs the top-level coroutine.

#### Key takeaway

| Code | What happens |
|---|---|
| `fetch_data(3)` | Creates a coroutine object (nothing runs) |
| `await fetch_data(3)` | Runs the coroutine and waits for the result |

> Note: `await` on its own does not run tasks concurrently. To overlap multiple coroutines, use `asyncio.create_task()` or `asyncio.gather()`.

## 3. Multiple Awaits

What happens when we `await` multiple coroutines one after another?

- Each `await` waits for its coroutine to finish before the next line runs.
- So `coro2` starts only after `coro1` has completed.
- There is no performance benefit: the total time is the sum of both delays (about 4 seconds here).

```python
import asyncio
import time


# Coroutine that simulates a time-consuming task
async def fetch_data(delay, id):
    print(f"Fetching data for ID: {id}")
    await asyncio.sleep(delay)  # Simulate a network request with a delay
    print(f"Data fetched for ID: {id}")
    return {"id": id, "data": "Sample data"}


# Main coroutine that awaits two coroutines one after another
async def main():
    start = time.perf_counter()

    coro1 = fetch_data(2, 1)  # Coroutine objects, nothing runs yet
    coro2 = fetch_data(2, 2)

    result1 = await coro1  # Runs and waits (2s)
    print(f"Result 1: {result1}")

    result2 = await coro2  # Starts only after coro1 is done (another 2s)
    print(f"Result 2: {result2}")

    print(f"Total time: {time.perf_counter() - start:.2f}s")


asyncio.run(main())
```

#### Output

```text
Fetching data for ID: 1
Data fetched for ID: 1
Result 1: {'id': 1, 'data': 'Sample data'}
Fetching data for ID: 2
Data fetched for ID: 2
Result 2: {'id': 2, 'data': 'Sample data'}
Total time: 4.00s
```

#### Explanation

- The output shows ID 1 fully finishes before ID 2 even starts.
- Creating both coroutine objects up front doesn't help. A coroutine only runs when it is awaited.
- Awaiting coroutines one by one is the same as running them sequentially, just like normal synchronous code.

