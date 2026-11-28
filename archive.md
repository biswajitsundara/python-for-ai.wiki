## 1. Core Python Patterns

### Async / Concurrency
The single biggest one. LLM calls are I/O-bound, so almost every production agent uses:

* asyncio — async/await, asyncio.gather() for parallel LLM/tool calls
* asyncio.Queue for task pipelines
* httpx / aiohttp for async HTTP (calling APIs, LLM endpoints)
* concurrent.futures for CPU-bound tasks (embeddings at scale)

### Pydantic (Everywhere)
Arguably the most-used library in the AI stack:

* Structured LLM outputs (.with_structured_output() in LangChain)
* Tool/function call schemas (auto-generates JSON schema)
* Config management (BaseSettings)
* Request/response validation in FastAPI

### Decorators & Context Managers

* Retry decorators (tenacity) — LLM APIs fail, rate-limit, timeout
* Tracing/logging decorators — wrapping every LLM call for observability
* @contextmanager for managing resources (DB connections, sessions)

### Generators & Streaming

* yield for streaming LLM token responses
* Async generators (async for chunk in stream) — core to any chat UI
* Memory-efficient processing of large document corpora

### Type Hints & Protocols

* Used religiously in production for IDE support, validation, and documentation
* Protocol for duck-typed tool interfaces
* TypedDict for LLM message schemas
* Literal types for constrained fields (roles: "user" | "assistant" | "system")

## 2. Design Patterns
### Dependency Injection
FastAPI's Depends() system — injecting LLM clients, DB connections, config into route handlers cleanly.

### Factory & Registry Patterns
Dynamically loading tools, models, or retrievers by name (e.g. tool_registry["web_search"]).

### Strategy Pattern
Swapping LLM providers, embedding models, or retrieval strategies without changing business logic.

### Observer / Event Pattern
Publishing agent step events for tracing/logging without coupling the agent loop to observability code.


## 3. Performance Techniques

* lru_cache / functools.cache — cache embedding calls, config lookups
* Connection pooling — reuse DB and HTTP connections (asyncpg, httpx.AsyncClient as singleton)
* Batching — group embedding requests, reduce API calls
* Lazy loading — don't load models/indexes until first request
* __slots__ — memory savings when creating thousands of small objects (chunks, tokens)


## 4. Production Infra Patterns
### Configuration Management

* pydantic-settings with .env files — secrets, model names, API keys
* Environment-specific configs (dev/staging/prod)

### Logging & Structured Output

* structlog or logging with JSON formatters — machine-readable logs
* Correlation IDs threaded through async context (contextvars.ContextVar)


### CLI & Scripting

* typer or click for agent CLI tools, evaluation runners, data pipelines
* argparse for simple scripts


## 5. Testing Patterns

* pytest with asyncio support (pytest-asyncio)
* Mocking LLM calls with unittest.mock.patch or pytest-mock
* Fixtures for vector DBs, LLM clients, test corpora
* Parametrized tests for prompt variants
* Contract testing for tool schemas


## 6. Summary
```js
1. asyncio + async/await          (everything is async)
2. Pydantic v2                    (structured I/O, validation)
3. FastAPI                        (serving agents as APIs)
4. Decorators + context managers  (retry, tracing, resource mgmt)
5. Type hints + Protocols         (maintainability at scale)
6. Generators + streaming         (LLM token streaming)
7. Exception handling + tenacity  (resilience)
8. Logging + contextvars          (observability)
9. pytest + mocking               (test LLM pipelines)
10. Dataclasses / Pydantic models  (data contracts everywhere)
```