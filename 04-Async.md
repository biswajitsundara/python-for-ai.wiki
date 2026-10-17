Async programming lets a single-threaded Python program handle many tasks concurrently, without waiting for slow operations to finish.

- An `async` function can **pause** at an `await` while it waits for a result, such as a network response.
- While it is paused, the **event loop** runs other tasks, so the program never freezes.
- Normal code runs line by line and **blocks** on every slow call. Async code overlaps the waiting time.
- It is best for **I/O-bound** work: calling APIs and LLMs, querying databases, reading files and streaming data.
- It does not speed up **CPU-bound** work such as heavy computation. Use `multiprocessing` for that.

```python
import asyncio


async def fetch_data():
    print("Fetching data...")
    await asyncio.sleep(3)  # Simulate a network request (non-blocking)
    print("Data fetched!")
    return "Data"


result = asyncio.run(fetch_data())  # Starts the event loop and runs the coroutine
print(result)
```
- `async def` defines a coroutine, a function that can pause.
- `await asyncio.sleep(3)` pauses it for 3 seconds without blocking the event loop.
- `asyncio.run()` starts the event loop and runs the coroutine until it finishes.
- With only one task, async gives no speed-up. The benefit appears when several tasks overlap, as the next sections show.

<br><br>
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


<br><br>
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


<br><br>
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

<br><br>
## 4. Tasks

A **task** wraps a coroutine and schedules it to run on the event loop right away, in the background.

- `asyncio.create_task()` starts the coroutine immediately. It does not wait for an `await`.
- While one task is waiting (for example in `asyncio.sleep`), the event loop runs the others.
- Tasks run **concurrently**, not in parallel: they share one thread and overlap their waiting time.
- This improves efficiency for I/O-bound work, because the total time is roughly the longest task, not the sum.

```python
import asyncio
import time


# Coroutine that simulates a time-consuming task
async def fetch_data(id, delay):
    print(f"Fetching data for ID: {id}")
    await asyncio.sleep(delay)  # Simulate a network request with a delay
    return {"id": id, "data": f"data from coroutine {id}"}


async def main():
    start = time.perf_counter()

    # Each task starts running in the background immediately
    task1 = asyncio.create_task(fetch_data(1, 2))
    task2 = asyncio.create_task(fetch_data(2, 2))
    task3 = asyncio.create_task(fetch_data(3, 2))

    # All three are already running, so these awaits overlap
    result1 = await task1
    result2 = await task2
    result3 = await task3

    print(result1, result2, result3)
    print(f"Total time: {time.perf_counter() - start:.2f}s")


asyncio.run(main())
```

#### Output

```text
Fetching data for ID: 1
Fetching data for ID: 2
Fetching data for ID: 3
{'id': 1, 'data': 'data from coroutine 1'} {'id': 2, 'data': 'data from coroutine 2'} {'id': 3, 'data': 'data from coroutine 3'}
Total time: 2.00s
```

#### Explanation

- All three "Fetching data" lines print right away, before any result is ready. This shows the tasks started together.
- Each task takes 2 seconds, but they overlap, so the total is about 2 seconds instead of 6.
- `await task1` only waits for the result. The task was already running.

<br><br>
## 5. Gather

Instead of creating tasks manually, we can use `asyncio.gather()` to run several coroutines concurrently and collect their results.

- `gather` wraps each coroutine in a task and starts them all together.
- It waits until every one has finished.
- It returns the results as a **list, in the same order as the inputs**, regardless of which finished first.

```python
import asyncio
import time


# Coroutine that simulates a time-consuming task
async def fetch_data(id, delay):
    print(f"Fetching data for ID: {id}")
    await asyncio.sleep(delay)  # Simulate a network request with a delay
    return {"id": id, "data": f"data from coroutine {id}"}


async def main():
    start = time.perf_counter()

    # Run coroutines concurrently and gather their results
    results = await asyncio.gather(
        fetch_data(1, 2),
        fetch_data(2, 2),
        fetch_data(3, 2),
    )

    for result in results:
        print(result)

    print(f"Total time: {time.perf_counter() - start:.2f}s")


# Run the main coroutine
asyncio.run(main())
```

#### Output

```text
Fetching data for ID: 1
Fetching data for ID: 2
Fetching data for ID: 3
{'id': 1, 'data': 'data from coroutine 1'}
{'id': 2, 'data': 'data from coroutine 2'}
{'id': 3, 'data': 'data from coroutine 3'}
Total time: 2.00s
```

#### Explanation

- All three "Fetching data" lines print immediately, so the coroutines started together.
- Each takes 2 seconds, but they overlap, so the total is about 2 seconds instead of 6.
- `gather` does the same work as `create_task` plus `await` for each task, with less code.



> Note: by default, if one coroutine raises an exception, `gather` raises it immediately, but the other coroutines are **not cancelled** and keep running in the background. Use `return_exceptions=True` to collect errors as results, or `asyncio.TaskGroup` (Python 3.11+) for safer cancellation.


<br><br>
## 6. Task Group

`asyncio.TaskGroup` (Python 3.11+) is the recommended way to run several coroutines concurrently.

- Tasks are created with `tg.create_task()` inside an `async with` block, and start running immediately.
- The block waits until **all** tasks have finished before the code after it runs.
- If any task raises an exception, the remaining tasks are **cancelled automatically**, and the errors are raised together as an `ExceptionGroup`.
- No task can outlive the block, which is called **structured concurrency**.

```python
import asyncio
import time


# Coroutine that simulates a time-consuming task
async def fetch_data(id, delay):
    print(f"Fetching data for ID: {id}")
    await asyncio.sleep(delay)  # Simulate a network request with a delay
    return {"id": id, "data": f"data from coroutine {id}"}


async def main():
    start = time.perf_counter()
    tasks = []

    async with asyncio.TaskGroup() as tg:
        for i, delay in enumerate([2, 2, 2], start=1):
            task = tg.create_task(fetch_data(i, delay))  # Starts running immediately
            tasks.append(task)
    # The block exits only after every task has finished

    results = [task.result() for task in tasks]

    for result in results:
        print(result)

    print(f"Total time: {time.perf_counter() - start:.2f}s")


asyncio.run(main())
```

#### Output

```text
Fetching data for ID: 1
Fetching data for ID: 2
Fetching data for ID: 3
{'id': 1, 'data': 'data from coroutine 1'}
{'id': 2, 'data': 'data from coroutine 2'}
{'id': 3, 'data': 'data from coroutine 3'}
Total time: 2.00s
```

#### Handling failures

```python
async def fail(delay):
    await asyncio.sleep(delay)
    raise ValueError("Something went wrong")


async def main():
    try:
        async with asyncio.TaskGroup() as tg:
            tg.create_task(fetch_data(1, 5))  # Cancelled when the other task fails
            tg.create_task(fail(1))
    except* ValueError as eg:                 # Note: except*, not except
        print(f"Caught: {eg.exceptions}")
```

- After 1 second `fail` raises, so `fetch_data(1, 5)` is cancelled instead of running its full 5 seconds.
- Errors from a `TaskGroup` arrive as an `ExceptionGroup`, so use `except*` to handle them.

#### Key takeaway

| | `gather` | `TaskGroup` |
|---|---|---|
| Python version | 3.4+ | 3.11+ |
| When one task fails | Raises, but other tasks keep running | Cancels the other tasks |
| Error type | The first exception | `ExceptionGroup` (use `except*`) |
| Tasks outliving the call | Possible | Not possible |
| Best for | Simple, quick fan-out | Reliable, production code |

<br><br>
## 7. Lock

A **lock** makes sure only one coroutine at a time can use a shared resource, such as a file, a database record or a shared variable.

- While one coroutine holds the lock and works on the resource, the others wait.
- When it releases the lock, the next waiting coroutine acquires it and continues (waiting coroutines are served in order).
- Use `async with lock:` so the lock is always released, even if an error occurs.

```python
import asyncio

shared_resource = 0

# asyncio lock
lock = asyncio.Lock()


async def modify_shared_resource(id, delay):
    global shared_resource
    print(f"Task {id} is waiting to acquire the lock...")
    async with lock:  # Only one task can be inside this block at a time
        print(f"Task {id} has acquired the lock.")
        await asyncio.sleep(delay)  # Simulate some work
        shared_resource += 1
        print(f"Task {id} has modified the shared resource to {shared_resource}.")
    print(f"Task {id} has released the lock.")


async def main():
    await asyncio.gather(*(modify_shared_resource(i, 1) for i in range(1, 6)))
    print(f"Final value: {shared_resource}")


asyncio.run(main())
```

#### Output (shortened)

```text
Task 1 is waiting to acquire the lock...
Task 1 has acquired the lock.
Task 2 is waiting to acquire the lock...
Task 3 is waiting to acquire the lock...
Task 4 is waiting to acquire the lock...
Task 5 is waiting to acquire the lock...
Task 1 has modified the shared resource to 1.
Task 1 has released the lock.
Task 2 has acquired the lock.
Task 2 has modified the shared resource to 2.
Task 2 has released the lock.
...
Task 5 has released the lock.
Final value: 5
```

- Tasks 2 to 5 queue up while task 1 holds the lock, then run one at a time.
- The total time is about 5 seconds, because the work inside the lock is serialized.

#### Why the lock matters

A race condition can happen whenever a coroutine reads a value, **awaits**, and then writes it back, because other coroutines run during the `await`.

```python
counter = 0


async def unsafe(id):
    global counter
    current = counter            # Read
    await asyncio.sleep(1)       # Other tasks run here and read the same value
    counter = current + 1        # Write back a stale value


async def safe(id):
    global counter
    async with lock:             # Read, wait and write happen as one unit
        current = counter
        await asyncio.sleep(1)
        counter = current + 1
```

Running 5 tasks of each gives:

| Version | Final `counter` | Time |
|---|---|---|
| `unsafe` | 1 (updates lost) | ~1s |
| `safe` | 5 (correct) | ~5s |

#### Key takeaway

- A lock trades speed for correctness. Keep the code inside it as short as possible.
- Use a lock only when a shared resource can be changed across an `await`. Code between two `await` points can't be interrupted, so a plain `shared_resource += 1` with no `await` inside is already safe in asyncio.
- Unlike `threading.Lock`, `asyncio.Lock` is not thread-safe and must be used from a single event loop.

<br><br>
## 8. Semaphore

A **semaphore** limits how many coroutines can use a resource at the same time. Where a lock allows only one, a semaphore allows up to N.

- `asyncio.Semaphore(3)` allows at most 3 coroutines inside the `async with` block at once.
- Other coroutines wait until one of the 3 finishes and releases its slot.
- Common uses: limiting concurrent API or LLM calls, database connections and file or network access, so you don't overload a service or hit rate limits.

```python
import asyncio
import time


async def access_resource(semaphore, resource_id):
    async with semaphore:  # Waits here if all 3 slots are taken
        print(f"Task {resource_id} is accessing the shared resource.")
        await asyncio.sleep(2)  # Simulate some work
        print(f"Task {resource_id} has finished accessing the shared resource.")


async def main():
    start = time.perf_counter()

    semaphore = asyncio.Semaphore(3)  # Limit to 3 concurrent accesses
    tasks = [access_resource(semaphore, i) for i in range(1, 6)]
    await asyncio.gather(*tasks)

    print(f"Total time: {time.perf_counter() - start:.2f}s")


asyncio.run(main())
```

#### Output (typical)

```text
Task 1 is accessing the shared resource.
Task 2 is accessing the shared resource.
Task 3 is accessing the shared resource.
Task 1 has finished accessing the shared resource.
Task 2 has finished accessing the shared resource.
Task 3 has finished accessing the shared resource.
Task 4 is accessing the shared resource.
Task 5 is accessing the shared resource.
Task 4 has finished accessing the shared resource.
Task 5 has finished accessing the shared resource.
Total time: 4.00s
```

#### Explanation

- Tasks 1 to 3 start immediately. Tasks 4 and 5 wait because all 3 slots are in use.
- After 2 seconds, slots free up and tasks 4 and 5 run.
- Total time is about 4 seconds, between fully sequential (10s) and fully concurrent (2s).
- The exact order of lines at the same moment can vary slightly.

#### Key takeaway

| Tool | Allows at the same time | Typical use |
|---|---|---|
| `Lock` | 1 coroutine | Protect shared data from being changed by two coroutines |
| `Semaphore(n)` | Up to `n` coroutines | Limit concurrency, e.g. rate-limit API or LLM calls |

> Note: `Semaphore(1)` behaves like a lock. Use `asyncio.BoundedSemaphore` if you want an error when a semaphore is released more times than it was acquired.


<br><br>
## 9. Event

An **event** lets one coroutine signal others that something has happened. Coroutines wait for the signal without polling or blocking the event loop.

An `asyncio.Event` holds an internal flag that starts as `False`:

| Method | What it does |
|---|---|
| `await event.wait()` | Pauses until the flag is `True`. Returns immediately if it is already `True` |
| `event.set()` | Sets the flag to `True` and wakes **all** waiting coroutines |
| `event.clear()` | Resets the flag to `False`, so the event can be reused |
| `event.is_set()` | Returns `True` if the flag is set (does not wait) |

```python
import asyncio

# 1. Initialize the Event (flag is False)
ready_event = asyncio.Event()


async def database_setup():
    print("Database: Starting migrations...")
    await asyncio.sleep(2)  # Simulate network/disk I/O setup
    print("Database: Migrations complete!")

    # 2. Trigger the Event (flag becomes True, all waiters wake up)
    ready_event.set()


async def background_worker(worker_id):
    print(f"Worker {worker_id}: Booted. Waiting for database...")

    # 3. Pause here until ready_event.set() is called
    await ready_event.wait()

    print(f"Worker {worker_id}: Database ready! Fetching background jobs...")


async def main():
    # Schedule workers and setup to run concurrently
    await asyncio.gather(
        background_worker(1),
        background_worker(2),
        database_setup(),
    )


asyncio.run(main())
```

### Output

```text
Worker 1: Booted. Waiting for database...
Worker 2: Booted. Waiting for database...
Database: Starting migrations...
Database: Migrations complete!
Worker 1: Database ready! Fetching background jobs...
Worker 2: Database ready! Fetching background jobs...
```

### Explanation

1. The workers start first. They print their message, then pause at `await ready_event.wait()`.
2. `database_setup` runs migrations for 2 seconds while the workers wait without using the CPU.
3. `ready_event.set()` flips the flag, and **both** workers wake up and continue.
4. The order in `gather` doesn't matter. Even if `database_setup()` were listed first, the workers would still wait correctly.

### Useful detail: the event stays set

Once the flag is `True`, any later call to `wait()` returns immediately, so a worker that starts after the database is ready doesn't wait at all.

```python
async def late_worker():
    await asyncio.sleep(5)       # Starts after the event was already set
    await ready_event.wait()     # Returns instantly
    print("Late worker: no waiting needed")
```

Use `ready_event.clear()` if you need to reuse the event for another round of signalling.

### Another common use: a shutdown signal

```python
stop_event = asyncio.Event()


async def worker():
    while not stop_event.is_set():
        print("Working...")
        await asyncio.sleep(1)
    print("Worker: stopping cleanly")


async def main():
    task = asyncio.create_task(worker())
    await asyncio.sleep(3)
    stop_event.set()             # Ask the worker to stop
    await task


asyncio.run(main())
```

This pattern is used for graceful shutdown in servers and AI agent loops, where a "cancel" or "human approved" signal tells running tasks what to do.

> Note: an `Event` carries no data. If you need to pass values between coroutines, use `asyncio.Queue`.

<br><br>
## 10. Reference
- https://www.youtube.com/watch?v=Qb9s3UiMSTA&t=128s
