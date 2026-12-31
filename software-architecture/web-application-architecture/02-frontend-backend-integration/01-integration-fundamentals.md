# Frontend–Backend Integration

Prerequisite: [01 — Frontend Fundamentals](../01-foundations/01-frontend-fundamentals.md).

## 1. End-to-end request flow

A typical interactive web application follows this flow (not every interaction needs a server request):

```text
FRONTEND — browser
    Page loading → application initialization
    User interaction → event listener → event handler
    Application logic → API adapter → HTTP client → fetch()
                           ↓ HTTP request
BACKEND — server
    API routing → endpoint/controller → application service
    Domain/business rules → persistence (when needed)
                           ↓ HTTP response
FRONTEND — browser
    Read response → client state update → UI update
```

| Concept | Responsibility |
| --- | --- |
| Composition root | Central location where components are created and connected. |
| Dependency injection (DI) | Supply a component with its dependencies instead of having it create them itself. |
| Browser event | Notification that something happened, such as a click or page visibility change. |
| Event listener | Registers interest in an event. |
| Event handler | Function executed when the event occurs; can delegate to other functions. |
| Client application logic | Coordinates user actions and preliminary validation. |
| API invocation | Calls an API to request data or an operation. |
| Server application logic | Coordinates backend operations. |
| Domain logic | Enforces business rules. |
| State update/rendering | Updates the client model and presentation. |

Example: Click **Create Planet** → handler reads the form → checks dimensions are positive → adapter calls the API → server validates and creates the planet → frontend displays the result.

Client-side validation improves user experience, but the server cannot trust client input. FastAPI can use Pydantic models to define and validate data structures; domain rules must also be enforced server-side.

## 2. Traditional Java vs. modern web architecture

| Location | Responsibility | Traditional Java | Modern Java | Python-based web app |
| --- | --- | --- | --- | --- |
| Frontend | Presentation | HTML/CSS generated using JSP | HTML/CSS, optionally React/Angular | HTML/CSS |
| Frontend | Event handling | JavaScript | JavaScript/TypeScript | JavaScript |
| Frontend | API invocation | Form submission or AJAX | Fetch/Axios | Fetch |
| Backend | Web framework/routing | Struts 2 | Spring MVC (often Spring Boot) | FastAPI |
| Backend | Request handling | Action class | REST controller | API endpoint handler |
| Backend | Application coordination | Service/business class | Service class | Service class |
| Backend | Business rules | Business classes | Domain models/services | Domain models/services |
| Backend | Data access | DAO | Repository/DAO | Repository/DAO |
| Backend | ORM (object-relational mapping) | Hibernate | Hibernate | SQLAlchemy |
| Data layer | Persistence | Oracle, for example | Oracle/PostgreSQL | PostgreSQL, for example |

JSP templates execute on the server to produce HTML; the browser displays the resulting HTML. Hibernate and SQLAlchemy are persistence tools, not web frameworks. SQLAlchemy and PostgreSQL are potential future additions to Sentinel, not existing implementations.

The architecture can remain similar while technologies change. Struts 2.0 is obsolete, but the Apache Struts project and Hibernate are still maintained. Modern Spring Boot is worth understanding for enterprise Java; rewriting a Python project is unnecessary for learning these concepts.

## 3. HTTP requests and routing

HTTP is the application-layer protocol for exchanging requests and responses. An API endpoint is an interface exposed by the server.

A server router generally selects a handler using the **HTTP method + URL path**.

| Method | Example | Typical purpose |
| --- | --- | --- |
| GET | /api/planets | Read a collection |
| GET | /api/robots | Read a different collection |
| POST | /api/planets | Create or submit |
| PUT | /api/planets/123 | Replace resource |
| PATCH | /api/planets/123 | Partially update resource |
| DELETE | /api/planets/123 | Delete resource |

Routes are illustrative; not every endpoint is implemented in Sentinel.

### Same-origin communication and static hosting

An origin consists of **scheme + hostname + port**. A page delivered at `http://localhost:8000/ui/` can request `/api/planets` from the same origin. The path is not part of the origin.

A backend may serve frontend HTML, CSS and JavaScript as static files alongside API routes. Downloaded frontend JavaScript runs in the browser, not on the backend. Browser runtime state is generally in memory; HTTP caching is separate from mechanisms such as local storage, session storage and Cache Storage.

**CORS (Cross-Origin Resource Sharing)** controls whether a browser may expose a cross-origin response to script. Same-origin requests do not require CORS permission. CORS is not authentication.

## 4. API adapter vs. HTTP client

An **adapter** translates application-specific operations into calls to another interface. An **HTTP client** centralizes how HTTP requests are made.

Simplified example (not verbatim Sentinel source):

```javascript
// transport/api.js
export function get(path) {
    return fetch(path);
}
```

```javascript
// adapters/live.js
import { get } from "../transport/api.js";

export function getPlanets() {
    return get("/api/planets");
}

export function getRobots() {
    return get("/api/robots");
}
```

Both GET calls reuse the same transport but request different resources. To introduce a buildings API, add an adapter operation; the generic HTTP client need not change.

| Component | Responsibility |
| --- | --- |
| API adapter | Which API operation and endpoint to call, API-specific request/response mapping. |
| HTTP client | How to communicate: base address, common headers, execution, response/error handling. |
| Browser Fetch API | Performs HTTP requests and provides responses. |
| Backend router | Maps incoming method/path to a server handler. |

**Design principles:** Separation of concerns, reusability, abstraction, loose coupling and high cohesion. Keep domain-specific knowledge out of generic transport. Avoid duplicating network code in every event handler.

Sentinel's frontend organization separates config, transport, adapters, contracts and mappers under shared/integration. Live and demo adapters provide different data sources. Resilience, caching and serialization may remain documented placeholders until dedicated implementations are justified.

## 5. Fetch and AJAX

`fetch()` is a browser-provided Web API invoked using JavaScript. It accepts a URL and optional request options and starts an asynchronous HTTP request. GET is the default.

```javascript
fetch("/api/planets");
fetch("/api/robots");

fetch("/api/planets", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({
        name: "Mars",
        planet_type: "rocky",
        width: 100,
        height: 100
    })
});

fetch("/api/planets/123", { method: "DELETE" });
```

**AJAX** (Asynchronous JavaScript and XML) is a technique for exchanging data with a server without reloading the entire page. It is not a competing HTTP protocol.

- Traditional Struts applications often submitted a form and received a newly rendered HTML page.
- AJAX requests can update the existing page using returned data.
- XMLHttpRequest is an older browser API; jQuery AJAX is a library abstraction; Fetch is a modern Web API.
- JSON can be used instead of XML despite the name AJAX.

## 6. Asynchronous execution: Promise, async and await

A **Promise** represents the future outcome of an operation. It can be pending, fulfilled or rejected.

```javascript
const pending = fetch("/api/planets");
console.log("Continues without waiting");
```

The first line returns a Promise immediately, not the planet data and not nothing.

```javascript
async function getPlanets() {
    const response = await fetch("/api/planets");
    return response;
}
```

| Term | Meaning |
| --- | --- |
| Promise | Represents a future result or failure. |
| async | Declares an asynchronous function that always returns a Promise. |
| await | Suspends the surrounding async function until the awaited value settles; does not block the entire browser. |
| fetch() | Asynchronous operation that initiates an HTTP request and returns a Promise. |

Calling getPlanets() without awaiting it returns a Promise. While an async function waits for network I/O, the browser can process other events if the main thread is free.

Asynchronous does not necessarily mean parallel execution. CPU-intensive JavaScript can still block the browser's main thread. Multiple clicks can initiate duplicate requests; idempotency belongs to a later reliability lesson.

## 7. Critical distinction: response status and headers vs. body

An HTTP response contains status information, headers (metadata) and an optional body (content).

Illustrative HTTP/1.1 response:

```http
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 15

{"name":"Mars"}
```

Status and headers become available before the complete response body is necessarily available. The body may still be streaming/downloading. This is a logical distinction, not a guarantee that the parts arrive in separate network packets.

```javascript
const response = await fetch("/api/planets");
const data = await response.json();
```

| Operation | What am I waiting for? | What do I receive? |
| --- | --- | --- |
| await fetch(...) | Response status and headers become available | HTTP Response object |
| await response.json() | Body is fully read and parsed as JSON | JavaScript value (e.g. array or object) |

**One HTTP request, one HTTP response, two asynchronous operations.** The second await does not make another API call.

Useful Response properties:

- response.status — HTTP status code (e.g. 200).
- response.ok — true for status codes 200–299.
- response.headers — response metadata.
- response.body — readable body stream (or null).

HTTP error statuses such as 404 and 500 generally fulfill the fetch Promise with an HTTP Response. Fetch can reject for network failures, browser policy failures or aborts. JSON parsing can reject separately if the body is invalid JSON.

```javascript
async function loadPlanets() {
    const response = await fetch("/api/planets");
    if (!response.ok) {
        throw new Error("HTTP " + response.status);
    }
    return await response.json();
}
```

## 8. Serialization and deserialization — introduction

- **Serialization:** Convert an in-memory object into a transferable representation, e.g. JSON.stringify(planet).
- **Deserialization:** Read that representation and reconstruct a language-native value, e.g. JSON.parse(text) or await response.json().
- JSON is a text data format; a JavaScript object is an in-memory value. They are not the same thing.

Detailed serialization and deserialization are the next learning topic.

## 9. Observe the flow in browser Developer Tools

1. Open Network, select Fetch/XHR, and interact with the application.
2. Select a request such as GET /api/planets.
3. **Headers:** Examine request URL, method, response status and content type.
4. **Response:** Examine the payload, e.g. [] or a list of planets.
5. **Initiator:** Identify the JavaScript code that initiated the request.
6. **Timing:** Examine time spent waiting and downloading.
7. **Sources:** View frontend modules loaded by the browser.

| Observation | Meaning |
| --- | --- |
| 200 OK with [] | Request succeeded and returned an empty collection. |
| 404 Not Found | An HTTP server responded but the requested resource/route was not found. |
| 500 Internal Server Error | An HTTP server responded with an internal error. |
| No HTTP response / network error | Investigate connectivity, DNS, TLS, timeout or browser policy; do not assume the server never received the request. |
| Repeated request rows | Multiple requests were made; inspect the initiator and timing to determine whether refresh, polling, visibility events or other logic triggered them. |

## 10. Interview revision

| Question | Short answer |
| --- | --- |
| How does a browser interaction reach the backend? | Event handler → application logic → adapter/HTTP client → Fetch → server router and endpoint. |
| Why separate an adapter from the HTTP client? | Keep endpoint-specific knowledge separate from reusable communication logic. |
| How does the server distinguish two GET requests? | By method and URL path. |
| What is AJAX? | Server communication without a full page reload. |
| What does fetch return immediately? | A Promise that resolves to a Response once status and headers are available. |
| What does an async function return? | Always a Promise. |
| Does await block the browser? | It suspends the surrounding async function, not the main thread while waiting. |
| Why use two awaits? | First obtains the HTTP Response; second reads and parses the body. |
| Do two awaits mean two HTTP requests? | No. |
| Does fetch reject on every 404 or 500? | No. Check response.ok or response.status explicitly. |
| Why validate on the server if the frontend validates? | The client is untrusted; server validation enforces the actual rules. |
| Where do these topics fit? | Web application architecture, API integration, networking fundamentals, asynchronous programming and software design principles. |

**Remember:** Adapter = which API; HTTP client = how to communicate; Fetch = browser HTTP API; Promise = future result; await = suspend and resume; status/headers and body = separate logical parts of one response.
