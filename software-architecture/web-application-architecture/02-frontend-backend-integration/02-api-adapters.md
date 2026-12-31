# 02 — API Adapters

Prerequisites: [Frontend Fundamentals](../01-foundations/01-frontend-fundamentals.md) and [Integration Fundamentals](01-integration-fundamentals.md).

## 1. What is an API adapter?

Imagine traveling with a laptop charger that does not fit the electrical socket in another country. A plug adapter connects the two interfaces without requiring the laptop or socket to be redesigned.

An API adapter similarly connects an application's operations to the interface exposed by a backend API.

An adapter is not a special JavaScript function or class. It is a design pattern and a logical responsibility. Adapters can exist on the frontend or backend. The example below is a frontend adapter.

## 2. Example folder structure

A simple customer management application:

```text
frontend/
├── index.html
├── app.js
└── integration/
    ├── adapters/
    │   └── customerAdapter.js
    └── transport/
        └── api.js
```

Each file has a separate responsibility. The arrows in the following examples identify where a function is implemented or where execution moves next.

## 3. Step 1 — HTML entry point

**index.html**

```html
<button id="create">Create Customer</button>
<button id="retrieve">Get Customer</button>

<script type="module" src="./app.js"></script>
```

The browser loads the HTML document, discovers app.js and initializes its JavaScript modules. The entry point can import functions from other files.

## 4. Step 2 — Application initialization and event handling

**app.js**

```javascript
import { postCustomer, getCustomer }
    from "./integration/adapters/customerAdapter.js";

// Register event listeners during initialization.
document.getElementById("create")
    .addEventListener("click", createCustomer);

document.getElementById("retrieve")
    .addEventListener("click", loadCustomer);

// Event handler for Create Customer.
function createCustomer() {
    const customer = { name: "Alex" };

    return postCustomer(customer); // → customerAdapter.js
}

// Event handler for Get Customer.
function loadCustomer() {
    return getCustomer(101); // → customerAdapter.js
}
```

| Concept | Example |
| --- | --- |
| Browser event | click |
| Event listener registration | addEventListener() |
| Event handler | createCustomer() or loadCustomer() |
| API adapter function | postCustomer() or getCustomer() |

The user clicks the button; the browser generates the click event; the registered event handler runs. An event handler can delegate to additional application logic.

An event handler may be defined inside a script tag in HTML, in app.js, or in another imported JavaScript module. These examples separate files to make their responsibilities clear.

## 5. Step 3 — API adapter

**customerAdapter.js**

```javascript
import { post, get } from "../transport/api.js";

export function postCustomer(customer) {
    return post("/api/customers", customer); // → api.js
}

export function getCustomer(id) {
    return get("/api/customers/" + id); // → api.js
}
```

The adapter knows which API endpoint to call, which HTTP operation to request and what API-specific data to provide. For this example it delegates network communication to a reusable HTTP client.

The adapter does not need to know how Fetch executes a request or how JSON is serialized. Those are transport responsibilities in this design.

**Next step:** The HTTP client's implementation of post() and get() is shown in [03 — Centralized HTTP Client](03-http-client.md).

## 6. Complete annotated flow — POST (Create Customer)

```text
Load HTML                         ← index.html
    ↓
Initialize application            ← app.js
    ↓
User clicks Create Customer
    ↓
Browser generates click event
    ↓
createCustomer()                  ← app.js (event handler)
    ↓
postCustomer(customer)            ← customerAdapter.js
    ↓
post("/api/customers", customer)  ← api.js
    ↓
JSON.stringify(customer)          ← api.js
    ↓
fetch()                           ← Built-in browser API
    ↓
════════ NETWORK BOUNDARY ════════
    ↓
POST /api/customers               ← Backend API
```

Until fetch() initiates the HTTP request, the functions shown here execute on the frontend inside the browser.

## 7. Complete annotated flow — GET (Get Customer)

```text
Load HTML                         ← index.html
    ↓
Initialize application            ← app.js
    ↓
User clicks Get Customer
    ↓
Browser generates click event
    ↓
loadCustomer()                    ← app.js (event handler)
    ↓
getCustomer(101)                  ← customerAdapter.js
    ↓
get("/api/customers/101")         ← api.js
    ↓
fetch()                           ← Built-in browser API
    ↓
════════ NETWORK BOUNDARY ════════
    ↓
GET /api/customers/101            ← Backend API
```

Unlike this POST example, the GET example does not send a JSON request body.

## 8. Why separate an adapter?

Suppose a backend changes the customer route from /api/customers to /api/users.

The adapter can be updated without changing the calling application:

```javascript
export function getCustomer(id) {
    return get("/api/users/" + id); // → api.js
}
```

The application still calls getCustomer(101). This assumes the new endpoint preserves the expected operation and data; otherwise additional adaptation or consumer changes may be necessary.

| Design principle | Benefit |
| --- | --- |
| Separation of Concerns | Each component has a distinct responsibility. |
| Abstraction | The application does not need to know the endpoint details. |
| Loose Coupling | Application logic is less dependent on the external interface. |
| Reusability | Many adapters can share the same HTTP client. |
| Encapsulation | API-specific implementation details stay within the adapter. |
| Maintainability | Changes are localized. |

## 9. Quick revision

| Component | Responsibility |
| --- | --- |
| HTML | Loads the document and JavaScript entry point. |
| Event listener | Registers interest in an event. |
| Event handler | Responds to an event. |
| API adapter | Which API to call. |
| HTTP client | How to communicate. |
| Fetch | Initiates the HTTP request. |

These are simplified examples focusing on request initiation, not full production implementations with response processing and error handling.

[Next: Centralized HTTP Client](03-http-client.md) · [Module index](README.md)
