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
A coroutine is a function that can pause in the middle and resume later. In Python, you create one by writing `async def`
- A normal function runs from start to finish in one go. 
- A coroutine can stop at an await
- let other code run while it waits, and then carry on from where it stopped.

```python
import asyncio

# Coroutine function
async def main():
    print("Hello ...")

main()
```
- This will result an error.
- Here the main function is a coroutine, and when `main()` is invoked it doesn't run the body, it creates a coroutine object
- So it throws run time error that coroutine is not awated
```python
import asyncio


# Coroutine function
async def main():
    print("Hello ...")


asyncio.run(main()) # starts the event loop and runs the top-level coroutine
```
- asyncio.run starts the event loop and run the coroutine