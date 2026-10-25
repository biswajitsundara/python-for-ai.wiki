A generator is a function that produces a sequence of values lazily, one at a time, instead of building the whole sequence in memory.

* It uses yield instead of return.
* Calling it returns a generator object, which you iterate over to get the values.


## 1. A Generator Function Returns a Generator Object
A regular function runs its body when called and returns a value. A generator function does not run its body when called. It returns a generator object instead.
```python
def gen_values():
    yield 1
    yield 2
    yield 3

gen_obj = gen_values()
print(gen_obj)  # <generator object gen_values at 0x00000221E8DF5BC0>
```
The hex number is a memory address and will differ on every run.

## 2. Getting Values with next()
The `next()` function asks the generator for its next value.

* The first call runs the function body until the first yield, returns that value, and pauses.
* Each later call resumes from where it paused, runs to the next yield, returns that value, and pauses again.
* Local variables and the current position are preserved between calls.

```python
gen_obj = gen_values()

print(next(gen_obj))  # 1  (runs to the first yield, then pauses)
print(next(gen_obj))  # 2  (resumes, runs to the second yield, then pauses)
print(next(gen_obj))  # 3  (resumes, runs to the third yield, then pauses)
```

## 3. Calling next() Beyond the Last Value
When the function finishes with no more yield statements, the next call raises a `StopIteration` exception. This signals that the generator is exhausted.

```python
gen_obj = gen_values()

next(gen_obj)  # 1
next(gen_obj)  # 2
next(gen_obj)  # 3
next(gen_obj)  # raises StopIteration
```

## 4. Iterating with a for Loop
A for loop calls next() automatically and handles StopIteration quietly, so the loop simply ends when the values run out.
```python
for i in gen_values():
    print(i)
# 1
# 2
# 3
```
A generator can only be used once. If you reuse an exhausted generator object, the loop produces nothing:
```python
gen_obj = gen_values()

for i in gen_obj:
    print(i)   # 1, 2, 3

for i in gen_obj:
    print(i)   # prints nothing: already exhausted
```


***

## 5. Generators in AI Agents: Streaming LLM Responses
The most common real-world use of generators in AI work is streaming. 
- An LLM produces output token by token, and a generator lets you hand each piece to the caller the moment it arrives, instead of waiting for the full response.

### Why It Matters

Without streaming, the user stares at a blank screen for 10 to 30 seconds, then the whole answer appears. With streaming, text appears as it’s generated. Agents also need this to show intermediate steps (thinking, tool calls, results) while they are still running.

### Use Case 1: Streaming Tokens from an LLM

Here is a simulated LLM so the example runs without an API key:

```python
import time

def fake_llm_stream(prompt):
    """Simulates an LLM producing tokens one at a time."""
    response = "Generators let you stream tokens as they are produced."
    for token in response.split():
        time.sleep(0.3)          # simulate network/model latency
        yield token + " "

for token in fake_llm_stream("Explain generators"):
    print(token, end="", flush=True)
```
We can use with real LLM call in lang chain

### Use Case 2: An Agent Loop That Streams Its Steps
```python
import time

def run_agent(question):
    yield {"type": "thinking", "content": f"I need to answer: {question}"}
    time.sleep(0.5)

    yield {"type": "tool_call", "tool": "search", "input": "generators in python"}
    time.sleep(1)                 # the tool is slow

    result = "Generators are lazy iterators."
    yield {"type": "tool_result", "content": result}
    time.sleep(0.5)

    yield {"type": "final_answer", "content": f"Answer: {result}"}


for event in run_agent("What are generators?"):
    print(f"[{event['type']}] {event.get('content') or event.get('input')}")
```

### Use Case 3: Pipelines for RAG and Data Processing

When preparing documents for a RAG system, you may have thousands of files. Loading and embedding everything at once would exhaust memory. A generator pipeline handles one item at a time:

```python
def read_documents(paths):
    for path in paths:
        with open(path) as f:
            yield f.read()

def chunk(documents, size=500):
    for doc in documents:
        for i in range(0, len(doc), size):
            yield doc[i:i + size]

def embed(chunks):
    for c in chunks:
        yield (c, fake_embedding(c))   # replace with a real embedding call

for text, vector in embed(chunk(read_documents(file_paths))):
    store_in_vector_db(text, vector)
```
Only one document and one chunk are in memory at a time, no matter how large the corpus is. Here fake_embedding and store_in_vector_db are placeholders for your own embedding and storage code.



### Use Case 4: Streaming an API Response with FastAPI
```python
import json
import asyncio
from fastapi import FastAPI, Request
from fastapi.responses import StreamingResponse
from pydantic import BaseModel

app = FastAPI()

class ChatRequest(BaseModel):
    message: str

async def llm_stream(prompt: str):
    # Replace with a real async LLM call
    for token in ["Generators ", "stream ", "tokens."]:
        await asyncio.sleep(0.3)          # non-blocking
        yield token

def sse(event: str, data: dict) -> str:
    return f"event: {event}\ndata: {json.dumps(data)}\n\n"

@app.post("/chat")
async def chat(body: ChatRequest, request: Request):
    async def event_stream():
        try:
            async for token in llm_stream(body.message):
                if await request.is_disconnected():   # client left: stop work
                    break
                yield sse("token", {"text": token})
            yield sse("done", {})
        except Exception as e:
            yield sse("error", {"message": "Something went wrong"})

    return StreamingResponse(
        event_stream(),
        media_type="text/event-stream",
        headers={
            "Cache-Control": "no-cache",
            "X-Accel-Buffering": "no",     # tell nginx not to buffer
        },
    )
```

## Reference
https://www.youtube.com/watch?v=GWZf_B129zs&pp=ugUEEgJlbg%3D%3D