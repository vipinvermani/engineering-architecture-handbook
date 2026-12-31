# 03 — Centralized HTTP Client

Prerequisite: [02 — API Adapters](02-api-adapters.md), which includes the HTML, application and adapter files plus the annotated GET and POST flows.

## 1. What is the HTTP client?

An HTTP client is a component that sends HTTP requests and receives responses. In this example the application creates a reusable HTTP client that delegates the actual browser request to Fetch.

- API adapter: knows which API to call.
- HTTP client: knows how to communicate.
- Fetch API: browser-provided functionality that initiates the request.

Imagine many departments using the same courier service. The departments choose their destinations and packages, while the courier handles the delivery process. The courier does not need to understand the contents of every package.

## 2. Implementation

**integration/transport/api.js**

```javascript
export function post(path, data) {
    return fetch(path, { // → Built-in browser API
        method: "POST",
        headers: {
            "Content-Type": "application/json"
        },
        body: JSON.stringify(data)
    });
}

export function get(path) {
    return fetch(path); // → Built-in browser API (default GET)
}
```

| Code | Responsibility |
| --- | --- |
| path | Receives the endpoint from the adapter. |
| data | Receives the data to send from the adapter. |
| method: "POST" | Specifies the HTTP method. |
| Content-Type | Tells the receiver that the body contains JSON. |
| JSON.stringify(data) | Serializes the JavaScript object into JSON text. |
| fetch() | Initiates the HTTP request and returns a Promise. |

The get() and post() functions in api.js are developer-created functions, not special browser functions.

## 3. File pointers and call examples

```text
POST — Create Customer
createCustomer()                  ← app.js
    ↓
postCustomer(customer)            ← customerAdapter.js
    ↓
post("/api/customers", customer)  ← api.js
    ↓
JSON.stringify(customer)          ← api.js
    ↓
fetch(path, options)              ← Built-in browser API
    ↓ HTTP request
POST /api/customers               ← Backend API

GET — Get Customer
loadCustomer()                    ← app.js
    ↓
getCustomer(101)                  ← customerAdapter.js
    ↓
get("/api/customers/101")         ← api.js
    ↓
fetch(path)                       ← Built-in browser API
    ↓ HTTP request
GET /api/customers/101            ← Backend API
```

See [the complete annotated flows](02-api-adapters.md) for the HTML entry point and browser event steps.

The same post() function can be reused from a different adapter (for example, an orders adapter). The transport does not need to know whether the data represents a customer, an employee or an order.

## 4. Common HTTP client responsibilities

A more complete centralized HTTP client can manage:

- Backend server address and configuration.
- Request methods and common headers.
- Serialization and deserialization.
- Authentication headers.
- Response and error handling.

Not all of these responsibilities are implemented in the simplified example. Different components or libraries can provide them when the application needs them.

## 5. Fetch API and alternatives

Fetch is a modern, built-in browser API. The same function supports different endpoints and HTTP methods:

```javascript
fetch("/api/customers"); // GET

fetch("/api/customers", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ name: "Alex" })
});

fetch("/api/customers/101", {
    method: "DELETE"
});
```

Each fetch() invocation initiates a request to the specified endpoint; the HTTP method and URL distinguish the requested operation. GET is the default.

| Technology | Description |
| --- | --- |
| Fetch | Modern, built-in browser API. |
| XMLHttpRequest (XHR) | Older, built-in browser API. |
| Axios | External HTTP client library. |
| jQuery AJAX | Library-based HTTP communication. |

Do not confuse a developer-created post() wrapper with the Fetch API itself.

## 6. Interview revision

| Question | Short answer |
| --- | --- |
| Why centralize HTTP communication? | Reuse common logic and avoid duplicating transport details across application features. |
| What does the adapter know? | Which operation, endpoint and API-specific data to use. |
| What does the HTTP client know? | How to construct and execute the HTTP request. |
| Is fetch() defined by the application? | No. In the browser it is a built-in Web API. |
| Can GET and POST use the same Fetch API? | Yes. The request options specify the method; GET is the default. |
| Does the HTTP client need domain-specific knowledge? | Generally no; the adapters handle it. |

**Remember:** Adapter = which API. HTTP client = how. Fetch = initiates the request.

These examples show request initiation only. Response processing, asynchronous execution, error handling and centralized serialization are consolidated in their respective chapters.

[Previous: API Adapters](02-api-adapters.md) · [Asynchronous Communication](04-asynchronous-communication.md) · [Module index](README.md)
