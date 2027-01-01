# Frontend–Backend Integration — 2-Minute Recap

A short revision of the ten foundational chapters. For examples and file pointers, see the [detailed Quick Revision Flow](00-quick-revision-flow.md).

## Complete flow

```text
FRONTEND
HTML → JavaScript Initialization
    ↓
User Interaction → Browser Event → Event Handler
    ↓
Application Logic
    ↓
API Adapter ← Optional Data Mapping
    ↓
HTTP Client
    ├── Headers
    ├── Serialization
    └── Fetch
    ↓
════ HTTP / API CONTRACT ════
    ↓
BACKEND
Routing → Deserialization → Validation
    ↓
Optional Data Mapping → Application / Domain Logic
    ↓
Content Negotiation → Serialization
    ↓
════ HTTP RESPONSE ════
    ↓
FRONTEND
HTTP Client → Deserialization
    ↓
Validation (as appropriate) → Optional Data Mapping
    ↓
Application State → UI Update
```

The API contract is the shared agreement, not an additional execution stage.

## Ten essential concepts

| Concept | Remember |
| --- | --- |
| [Integration Fundamentals](01-integration-fundamentals.md) | Browser handles interactions; HTTP connects frontend and backend. |
| [API Adapter](02-api-adapters.md) | Knows **which API** to call and hides API-specific details. |
| [HTTP Client](03-http-client.md) | Knows **how to communicate**. Centralizes shared request logic. |
| [Asynchronous Communication](04-asynchronous-communication.md) | Avoids blocking while waiting. A Promise represents a future outcome; await suspends the current async function. |
| [Serialization](05-serialization-and-deserialization.md) | Converts outgoing objects into transferable data. Deserialization reverses it. |
| [Content Negotiation](06-content-types-and-negotiation.md) | Content-Type describes; Accept requests; server negotiation selects. |
| [API Contract](07-api-contracts.md) | Shared communication agreement between provider and consumer. |
| [Data Mapping](08-data-mapping.md) | Adapts external data structures to internal application models. |
| [OpenAPI & Swagger](09-openapi-and-swagger.md) | OpenAPI describes; Swagger UI displays; code implements. |
| [API Versioning](10-api-versioning.md) | Evolves the interface while managing compatibility and migration. |

## Five distinctions not to forget

- **Adapter vs. HTTP client:** Which API versus how to communicate.
- **Fetch vs. HTTP client:** Browser functionality versus reusable architectural component.
- **Two awaits:** Obtain response status and headers, then read and parse the body. One HTTP request.
- **Validation vs. mapping:** Check conformance versus transform structure.
- **Deprecation vs. retirement:** Still available but being phased out versus no longer available.

## Core architectural principles

- **Separation of Concerns:** Distinct responsibilities.
- **Abstraction:** Hide implementation details.
- **Loose Coupling:** Reduce dependencies between components.
- **Reusability:** Implement shared functionality once.
- **Single Responsibility:** Keep components focused.
- **Backward Compatibility:** Protect existing consumers.
- **Defensive Programming:** Anticipate failures at system boundaries.

**Do not introduce additional layers simply because a design pattern exists. Every abstraction should solve a meaningful problem.**

[Detailed revision and code examples](00-quick-revision-flow.md) · [Module index](README.md)
