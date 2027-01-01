# 04 — Asynchronous Communication

Prerequisites: [API Adapters](02-api-adapters.md) and [Centralized HTTP Client](03-http-client.md).

## 1. Synchronous vs. Asynchronous Execution

**Non-technical example:** Ordering coffee.

- **Synchronous:** You wait at the counter until your coffee is ready.
- **Asynchronous:** You receive an order ticket and can do other things while your coffee is being prepared.

| Characteristics | Synchronous blocking execution | Asynchronous execution |
| --- | --- | --- |
| Waits before continuing | Yes | Not necessarily |
| Allows other work while waiting | No, on the blocked thread | Yes |
| Advantage | Simpler execution flow | Responsiveness and efficient use of waiting time |
| Challenge | Blocking and waiting | Managing dependencies, results and failures |

## 2. Promise, Async and Await

| Concept | Responsibility | Analogy |
| --- | --- | --- |
| Promise | Represents a future result or failure | Coffee order ticket |
| async | Declares a function that always returns a Promise | Coffee shop accepting orders |
| await | Suspends a function until a Promise settles | Waiting for the coffee |

A Promise has three possible states:

- **Pending:** Waiting for the result.
- **Fulfilled:** Result is available.
- **Rejected:** An error occurred.

Await suspends the surrounding asynchronous function while waiting, not the entire browser. When the Promise fulfills, await produces its value; if it rejects, await throws the rejection.

## 3. Technical Implementation

We continue using our customer management application. These snippets show the relevant functions; the imports and event listeners are established in the preceding chapters.

### app.js — Event Handler

```javascript
async function loadCustomer() {
    const customer = await getCustomer(101);
    // ↑ customerAdapter.js

    console.log(customer.name);
}
```

The event handler needs the actual customer data before continuing.

### customerAdapter.js — API Adapter

```javascript
export function getCustomer(id) {
    return get("/api/customers/" + id);
    //     ↑ api.js
}
```

The adapter simply passes the Promise back to its caller. It does not need async or await in this example.

### api.js — Centralized HTTP Client

```javascript
export async function get(path) {
    const response = await fetch(path);

    return await response.json();
}
```

The HTTP client waits for the response and deserializes its body. This example focuses on successful responses; a production client also checks HTTP status and handles failures.

## 4. Complete Execution Flow

**Outgoing request:**

```text
loadCustomer()             ← app.js
    ↓
getCustomer(101)           ← customerAdapter.js
    ↓
get("/api/customers/101")  ← api.js
    ↓
fetch()                    ← Browser
    ↓
════════ NETWORK BOUNDARY ════════
    ↓
Backend API
```

**Incoming response:**

```text
Backend API
    ↓
HTTP status and headers    ← await fetch()
    ↓
Read and deserialize body  ← await response.json()
    ↓
Customer data              ← api.js
    ↓
Promise passed through     ← customerAdapter.js
    ↓
Resolved customer data     ← await in app.js
    ↓
Application continues
```

The adapter passes the Promise back when the request is initiated; its eventual resolution carries the customer data to the waiting event handler.

**Multiple await statements do not mean multiple HTTP requests.** In this example, fetch() is called only once.

## 5. Why Does the HTTP Client Use Two Awaits?

| Statement | Responsibility |
| --- | --- |
| await fetch(path) | Waits for HTTP response status and headers |
| await response.json() | Reads the complete response body and deserializes JSON |

The response body may still be downloading when the headers become available.

## 6. Application Responsiveness vs. Workflow Dependencies

Asynchronous execution allows the user to continue interacting with the application.

However, the application must decide which interactions are permitted.

| User action while creating a customer | Allowed? |
| --- | --- |
| Open Settings | Yes — independent action |
| View another customer | Yes — independent action |
| Update the customer currently being created | Should wait — dependent action |

Developers can temporarily disable dependent buttons, display loading indicators, or enforce workflow rules.

**Await does not automatically manage UI interactions.**

## 7. Important Architectural Distinctions

| Concept | Category |
| --- | --- |
| Synchronous vs. asynchronous communication | Architecture |
| Promise | Programming concept |
| async and await | JavaScript language features |
| Coordinating dependent actions | Application logic |
| Loading indicators and button states | State management |

An asynchronous HTTP request still uses a request–response communication model. This is distinct from asynchronous message-based integration using message queues or Kafka.

## 8. Interview Revision

| Question | Answer |
| --- | --- |
| Why use asynchronous execution? | Avoid blocking while waiting for operations such as network requests. |
| What does an async function return? | A Promise. |
| Does await block the entire browser? | No. It suspends the surrounding async function. |
| Must every function use await? | No. A function can pass a Promise back to its caller. |
| Does await make fetch synchronous? | No. |
| Why use two awaits with Fetch? | To obtain the HTTP Response and then read and deserialize its body. |
| Does asynchronous execution automatically prevent conflicting user actions? | No. Application logic must manage dependencies. |

[Previous: Centralized HTTP Client](03-http-client.md) · [Serialization and Deserialization](05-serialization-and-deserialization.md) · [Module index](README.md)
