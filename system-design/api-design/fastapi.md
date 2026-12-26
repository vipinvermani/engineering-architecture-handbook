# FastAPI Fundamentals

A practical reference for building Python HTTP APIs. New concepts are added incrementally as they are learned.

## 1. FastAPI, Uvicorn and ASGI

| Component | Responsibility |
|---|---|
| FastAPI | Python web framework for routing, request validation, response serialization and API documentation. |
| Uvicorn | ASGI web server that listens for network connections and runs the application. |
| ASGI | Standard interface between an ASGI-compatible Python application and its server. |
| Application logic | The actual business operations, independent of HTTP where practical. |

FastAPI is not the operating system process itself. Uvicorn runs the application and exchanges requests and responses with it through ASGI.

## 2. Python environment and dependencies

Use a virtual environment for an independently running Python application rather than creating one for every module.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Example `requirements.txt`:

```text
fastapi
uvicorn
```

Commit the dependency configuration, not the virtual environment. Pin or lock dependency versions when reproducibility becomes important.

## 3. The FastAPI application object

```python
from fastapi import FastAPI

app = FastAPI()
```

`FastAPI` is a class provided by the installed framework. `app` is an instance of that class. It manages the HTTP-facing application, including registered routes, middleware and API metadata. Creating it does not automatically instantiate business domain objects or start a listening server.

Application services and domain models can remain ordinary Python objects. The API layer explicitly connects requests to them.

## 4. HTTP methods, paths and route handlers

```python
@app.get("/health")
def health():
    return {"status": "healthy"}
```

| Element | Meaning |
|---|---|
| `app` | FastAPI application object |
| `get` | HTTP method |
| `/health` | URL path |
| `health()` | Python function invoked for a matching request |
| `@` | Python decorator syntax |

The function is registered when the module is loaded; it runs when a matching request arrives. The Python function name does not determine the HTTP path, although meaningful names aid readability and can affect generated OpenAPI operation identifiers.

The decorator can also be expressed through explicit route registration:

```python
def health():
    return {"status": "healthy"}

app.add_api_route("/health", health, methods=["GET"])
```

FastAPI serializes the dictionary into a JSON object. A Python set, such as `{"healthy"}`, is not the same as a dictionary.

## 5. Resource-oriented API design

| HTTP method | Example | Typical intent |
|---|---|---|
| GET | `/api/items` | List resources |
| GET | `/api/items/{id}` | Retrieve a resource |
| POST | `/api/items` | Create a resource |
| PATCH | `/api/items/{id}` | Partially update a resource |
| DELETE | `/api/items/{id}` | Remove a resource |

Resource-oriented URLs generally use nouns; the HTTP method expresses the operation. This is a design convention rather than a FastAPI syntax requirement. The same path can be registered for different HTTP methods.

## 6. Running an application

For an application object named `app` in `example/main.py`:

```bash
uvicorn example.main:app --host 0.0.0.0 --port 8000
```

- `example.main`: importable Python module (not a required filename).
- `app`: application object within that module.
- `--host 0.0.0.0`: listen on all available network interfaces; use appropriate network access controls.
- `--port 8000`: TCP port on which the process listens.

Uvicorn must be running to receive HTTP requests. The underlying Python domain logic can be exercised independently without starting an HTTP server.

## 7. API documentation and troubleshooting

FastAPI generates interactive Swagger UI at `/docs` by default, backed by an OpenAPI schema (normally `/openapi.json`).

| Symptom | Interpretation |
|---|---|
| Connection refused | The address/port may not be reachable or a server may not be listening. |
| 200 OK | Successful request. |
| 201 Created | Common response to successful creation. |
| 404 Not Found | No matching route or requested resource. |
| 409 Conflict | Request conflicts with the current resource/application state. |
| 422 Unprocessable Content | Typically FastAPI's default invalid-request validation response. |
| 500 Internal Server Error | Unexpected server-side failure; inspect the logs. |

A reachable server does not imply that every application route is healthy. For example, requesting an undefined path can return 404 even when the server is running correctly.

## 8. Modularity: one application with routers vs. multiple applications

Modularity does not require a separate FastAPI application object for every capability.

Within a modular monolith, use one application and compose capability-specific routers:

```python
# items/api.py
from fastapi import APIRouter

router = APIRouter(prefix="/items")

@router.get("")
def list_items():
    return []
```

```python
# main.py
from fastapi import FastAPI
from .items.api import router as items_router

app = FastAPI()
app.include_router(items_router)
```

`APIRouter` groups routes without creating an independently running web application. This keeps each feature cohesive while preserving shared application configuration and deployment.

Multiple `FastAPI()` instances are also valid. They can be mounted as sub-applications, or run separately with their own server processes, ports and lifecycle. Separate application objects alone do not make a system microservices; independent deployment and operational boundaries are architectural decisions.

| Approach | Benefits | Trade-offs |
|---|---|---|
| All routes in one file | Simple for a very small prototype | Poor navigability as capabilities grow |
| One app with feature routers | High cohesion, shared configuration, simpler deployment | Shared runtime and application lifecycle |
| Multiple independently run apps | Separate lifecycle, configuration and scaling | More network, deployment and operational overhead |

Choose the runtime application boundary based on operational requirements, not merely a desire to organize source code.

## References

- [FastAPI — First Steps](https://fastapi.tiangolo.com/tutorial/first-steps/)
- [FastAPI — Bigger Applications](https://fastapi.tiangolo.com/tutorial/bigger-applications/)
- [FastAPI — Virtual Environments](https://fastapi.tiangolo.com/virtual-environments/)
- [FastAPI — Response Status Codes](https://fastapi.tiangolo.com/tutorial/response-status-code/)
