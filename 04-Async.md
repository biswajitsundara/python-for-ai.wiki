Async in Python lets a single threaded program handle many tasks concurrently, without waiting for slow operations to finish.
* An `async` function can pause at an `await` while it waits for a result, such as a network response.
* While it is paused, the event loop runs other tasks, so the program never freezes.
* Normal code runs line by line and blocks on every slow call. Async code overlaps the waiting time.
* It is best for `I/O-bound` work: calling APIs and LLMs, querying databases, reading files, and streaming data.
* It does not speed up CPU-bound work such as heavy computation. Use multiprocessing for that.

