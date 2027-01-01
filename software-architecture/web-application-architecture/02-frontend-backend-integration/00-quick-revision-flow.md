# 00 — Quick Revision: End-to-End Integration Flow

A quick reference connecting the frontend entry point, event handling, application logic, API adapter, HTTP client, serialization, Fetch, content negotiation and the HTTP response. Use the generic customer management example below to revise the complete flow.

## 1. Non-technical example — Sending a letter

```text
Customer makes a request
    ↓
Department understands the request     ← Event Handler / Application Logic
    ↓
Identifies recipient and requirements   ← API Adapter
    └── Adapts request form              ← Data Mapper (if required)
    ↓
Central mailing department             ← HTTP Client
    ├── Identifies sent and desired formats ← Content-Type / Accept
    ├── Formats the letter              ← Serializer
    └── Dispatches the letter           ← Fetch API
    ↓
Receiving organization                 ← Backend

Receiving organization selects a supported reply format ← Content Negotiation
    ↓
Receiving organization prepares reply
    ↓
Reply arrives at the mailing department ← HTTP Client
    └── Converts reply into usable form  ← Deserializer
    ↓
Department adapts reply to internal form ← Data Mapper (if required)
    ↓
Department receives the result          ← Application Logic
```

The mailing department coordinates communication. It uses other capabilities to format and dispatch the letter. Adapting a form's fields is a different responsibility from converting it into a transferable format.

## 2. Technical flow — Outgoing HTTP request

```text
Load page                          ← index.html
    ↓
Initialize application             ← app.js
    ↓
User clicks Create Customer
    ↓
Browser generates click event
    ↓
createCustomer()                   ← app.js (event handler)
    ↓
postCustomer(customer)             ← customerAdapter.js
    └── Data Mapping (if required)  ← customerMapper.js
    ↓
post(path, data, contentType, accept) ← api.js (HTTP client)
    ├── Sets Content-Type
    └── Sets Accept
    ↓
serialize(data, contentType)        ← serializer.js
    ↓
Serialized JSON returned           ← api.js (HTTP client)
    ↓
fetch(path, options)               ← Browser API
    ↓
════════ NETWORK BOUNDARY ════════
    ↓
HTTP POST /api/customers           ← Backend API
    ↓
API Routing                        ← Backend Web Framework
    ↓
Deserialization                    ← Backend Web Framework
    ↓
Request Validation                 ← Backend (API Contract)
    ↓
Data Mapping (if required)          ← Backend Mapper
    ↓
Application / Domain Logic         ← Backend
```

Serialization is invoked by the HTTP client. It is not a separate component that receives the application request before the HTTP client.

## 3. Technical flow — Incoming HTTP response

```text
Application / Domain Logic         ← Backend
    ↓
Data Mapping (if required)          ← Backend Mapper
    ↓
Content Negotiation                ← Select response format
    ↓
Serialization                      ← Backend Web Framework
    ↓
Set response Content-Type          ← Backend Web Framework
    ↓
════════ NETWORK BOUNDARY ════════
    ↓
await fetch()                      ← api.js (status and headers)
    ↓
deserialize(response)              ← deserializer.js
    ├── Check actual Content-Type
    └── Select appropriate parser
    ↓
Read complete body and parse JSON  ← response.json() (JSON example)
    ↓
JavaScript customer data           ← api.js
    ↓
Adapter receives parsed data       ← customerAdapter.js
    ├── Response validation (as appropriate)
    └── Data Mapping (if required)  ← customerMapper.js
    ↓
Promise resolves with application object
    ↓
await postCustomer(customer)       ← app.js
    ↓
Application continues
```

This is a logical response flow. The exact placement of content negotiation may vary by framework. The client cannot force a specific format; it checks the actual response Content-Type and handles unsupported formats appropriately.

The adapter returns a Promise to the caller when the request is initiated. If required, the adapter maps the external data into the application model before the Promise resolves with the customer data. There is one HTTP request and one response in this example, even though several functions use await.

## 4. API contract — the shared boundary agreement

```text
FRONTEND (API Consumer)
  Application → Adapter → HTTP Client
               ↕
========= NETWORK BOUNDARY =========
  API CONTRACT — SHARED AGREEMENT
  Endpoint / method / headers
  Request and response schemas
  Authentication / expected behaviour
  Success and error responses
====================================
               ↕
BACKEND (API Provider)
  API Endpoint → Application / Domain
```

The contract governs the request and response. It is **not a function, component or execution layer** that the request passes through.

The consumer follows the agreement. The provider implements it and independently validates incoming requests. Deserialization alone does not prove that a request conforms to the contract. The internal implementation on either side can change as long as externally observable compatibility is preserved.

Learn more in [API Contracts](07-api-contracts.md).

## 5. Where exactly is the HTTP client?

**api.js is the centralized HTTP client component.** It contains reusable functions such as post(), get(), put(), patch() or deleteRequest().

A function such as post() is part of the HTTP client. Fetch is a browser-provided Web API that the client uses to initiate the request. They are not the same thing.

```text
customerAdapter.js
    postCustomer()
          ↓
api.js                        ← HTTP CLIENT
    post()
      ├── Set Content-Type and Accept
      ├── serialize()        ← serializer.js
      ├── fetch()            ← Built-in browser API
      └── deserialize()      ← deserializer.js
```

## 6. Quick code reference

Illustrative folder structure:

```text
frontend/
├── index.html
├── app.js
└── integration/
    ├── adapters/
    │   └── customerAdapter.js
    ├── transport/
    │   └── api.js
    └── serialization/
        ├── serializer.js
        └── deserializer.js
```

### index.html — Entry point

```html
<button id="create">Create Customer</button>
<script type="module" src="./app.js"></script>
```

### app.js — Application initialization and event handler

```javascript
import { postCustomer } from "./integration/adapters/customerAdapter.js";

document.getElementById("create")
    .addEventListener("click", createCustomer);

async function createCustomer() {
    const customer = { name: "Alex", age: 30 };

    const result = await postCustomer(customer);
    //                   ↑ customerAdapter.js

    console.log(result);
}
```

### customerAdapter.js — Which API to call

```javascript
import { post } from "../transport/api.js";

export function postCustomer(customer) {
    return post("/api/customers", customer,
                "application/json", "application/json");
    //     ↑ api.js
}
```

### api.js — HTTP client: how to communicate

```javascript
import { serialize } from "../serialization/serializer.js";
import { deserialize } from "../serialization/deserializer.js";

export async function post(path, data, contentType, accept) {
    const body = serialize(data, contentType);
    //           ↑ serializer.js

    const response = await fetch(path, {
        //                     ↑ Built-in browser API
        method: "POST",
        headers: {
            "Content-Type": contentType,
            "Accept": accept
        },
        body: body
    });

    return await deserialize(response);
    //           ↑ deserializer.js
}
```

The entire post() function is a reusable operation of the HTTP client. It coordinates serialization, prepares the request, calls Fetch and delegates response deserialization.

### serializer.js — Outgoing data conversion

```javascript
export function serialize(data, contentType) {
    if (contentType === "application/json") {
        return JSON.stringify(data);
    }

    throw new Error("Unsupported content type");
}
```

### deserializer.js — Incoming data conversion

```javascript
export function deserialize(response) {
    const type = response.headers.get("Content-Type") || "";

    if (type.includes("application/json")) {
        return response.json();
    }

    throw new Error("Unsupported response format");
}
```

These simplified examples assume successful HTTP responses and support only JSON. Authentication and complete contract validation are omitted to focus on the request and response flow. They check the received format before parsing. A more complete deserializer can select parsers for additional supported and permitted formats; production code also needs HTTP error handling.

Separate serialization files are an architectural choice, not a requirement. For simple JSON-only applications it can be reasonable to keep conversion inside the HTTP client.

### Optional customerMapper.js — External model to internal model

If an API response uses a different structure, the adapter can map it after deserialization and appropriate validation.

For example, a customer GET endpoint could return:

```json
{"id":101,"full_name":"Alex"}
```

**integration/mappers/customerMapper.js**

```javascript
export function mapCustomer(data) {
    return {
        customerId: String(data.id),
        name: data.full_name
    };
}
```

**customerAdapter.js** (additional GET operation, using the get() client function from Chapter 04):

```javascript
import { get } from "../transport/api.js";
import { mapCustomer } from "../mappers/customerMapper.js";

export async function getCustomer(id) {
    const data = await get("/api/customers/" + id);
    //                 ↑ api.js

    return mapCustomer(data);
    //     ↑ customerMapper.js
}
```

The external fields follow the API contract; the mapper adapts them to the internal application model. This separate GET example assumes the returned data conforms to the described contract. Mapping should not silently hide unexpected contract violations. The original POST example above does not need a mapper because its models match.

## 7. Responsibilities at a glance

| Component | Implementation | Responsibility |
| --- | --- | --- |
| HTML entry point | index.html | Loads the document and JavaScript entry point. |
| Event listener / handler | app.js | Registers for and responds to user interaction. |
| Application logic | app.js or imported modules | Decides what needs to happen. |
| API adapter | customerAdapter.js | Which API to call, plus API-specific details. |
| HTTP client | api.js | How to communicate; coordinates shared request and response logic. |
| Serializer | serializer.js | Converts outgoing data into transferable form. |
| Deserializer | deserializer.js | Converts incoming data into usable values. |
| Data Mapper (optional) | customerMapper.js or adapter | Adapts external and internal data structures on the frontend or backend. |
| Backend Web Framework | Server-side routing and conversion | Routes requests; commonly deserializes requests and serializes responses. |
| Content-Type | HTTP header | Describes the actual message body format. |
| Accept | HTTP request header | Specifies acceptable response formats. |
| Content Negotiation | Backend framework or application | Selects a response representation based on client preferences and available formats. |
| Fetch | fetch() | Browser-provided API that initiates HTTP requests. |
| Promise | Promise | Represents a future outcome. |
| Await | await | Waits for a Promise within an asynchronous function without blocking the browser while waiting. |
| Backend API | Server-side endpoint | Receives requests, enforces the API contract and returns responses. |
| API Contract | Shared agreement (not an execution layer) | Defines the externally visible interface between consumer and provider. |
| Request Validation | Backend framework and application | Enforces agreed input structure, constraints and rules. |
| Response Validation | Consumer boundary (adapter or validator) | Checks received data against the contract where appropriate to risk. |

**Key memory aid:** Adapter = which API; HTTP client = how to communicate; serializer/deserializer = convert representation; mapper = adapt structure; Fetch = initiate request. Content-Type describes; Accept requests; negotiation selects.

Mapping is optional in both directions and on both sides of the network boundary. The POST code example uses matching models; the optional GET mapping example demonstrates differing models. See [Data Mapping](08-data-mapping.md) for the distinction between validation, representation conversion and mapping.

**Validation protects against invalid data. Mapping protects against unnecessary coupling.**

## 8. OpenAPI and Swagger — Supporting development, not runtime layers

```text
API Contract
    ↓ Formally described using
OpenAPI Specification (YAML or JSON)
    ├── Swagger UI → Interactive documentation / Try it out
    ├── Code generation → API clients and server skeletons
    ├── Mock APIs → Independent frontend development
    ├── Contract tests and governance
    └── AI-assisted implementation → Human review and tests
```

The specification describes the shared agreement; Swagger UI reads it. Neither is a required processing stage between app.js, the adapter, the HTTP client and the backend API. Swagger UI can act as an API consumer when a developer explicitly executes an operation.

In a Code-First approach, the API implementation is written first and the specification is generated from it. In a Design-First approach, teams agree on the specification before implementing the consumer and provider.

A reviewed OpenAPI specification can guide both traditional code generators and AI coding agents. The resulting implementation must still be reviewed and tested; business logic and complete security rules require additional requirements.

**Memory aid: The contract defines. OpenAPI describes. Swagger displays. Code implements.**

## 9. API versioning — Evolving the shared agreement

```text
app.js                    ← Can remain unchanged
    ↓
customerAdapter.js        ← /api/v1/customers → /api/v2/customers
    ├── customerMapper.js ← Adapt response structure if required
    ↓
api.js                    ← Reusable HTTP client
    ↓
Backend API V2
```

When the provider evolves a contract, the adapter and optional mapper can localize consumer-side changes if application-facing behaviour remains compatible. A new API version is generally driven by compatibility requirements, not every application release.

V1 active → introduce V2 → deprecate V1 (still available) → migrate consumers → retire V1.

Supporting multiple versions reduces disruption but increases maintenance and testing. See [API Versioning](10-api-versioning.md).

## Detailed chapters

- [Integration Fundamentals](01-integration-fundamentals.md)
- [API Adapters](02-api-adapters.md)
- [Centralized HTTP Client](03-http-client.md)
- [Asynchronous Communication](04-asynchronous-communication.md)
- [Serialization and Deserialization](05-serialization-and-deserialization.md)
- [Content Types and Content Negotiation](06-content-types-and-negotiation.md)
- [API Contracts](07-api-contracts.md)
- [Data Mapping](08-data-mapping.md)
- [OpenAPI and Swagger](09-openapi-and-swagger.md)
- [API Versioning](10-api-versioning.md)

This reference can be extended as further topics are confirmed. It is not a production application implementation.

[2-Minute Recap](00-quick-recap.md) · [Module index](README.md)
