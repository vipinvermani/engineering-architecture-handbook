# 07 — API Contracts

Prerequisite: [Content Types and Content Negotiation](06-content-types-and-negotiation.md).

## 1. What is an API Contract?

An API contract is an agreement between an **API provider** and an **API consumer** defining how they interact.

### Non-technical example

Imagine a bank's central processing department receives customer registration forms from hundreds of branches.

The department defines:

- Which form must be submitted.
- Which fields are mandatory.
- What information is acceptable.
- What confirmation or error will be returned.

Each branch must follow the same agreement, without needing to understand how the central department processes the form internally.

## 2. Technical example

Consider a customer registration API.

| Contract element | Agreement |
| --- | --- |
| Endpoint | /api/customers |
| HTTP method | POST |
| Authentication | Bearer token |
| Content-Type | application/json |
| Accept | application/json |
| Required fields | Name and age |
| Successful response | 201 Created |

**Expected HTTP request body:**

```json
{
    "name": "Alex",
    "age": 30
}
```

**Expected HTTP response body:**

```json
{
    "id": 101,
    "name": "Alex",
    "age": 30
}
```

A complete contract can also describe authorization requirements, input constraints, error responses and externally observable operation behaviour.

## 3. Contract, Schema and Specification

| Concept | Meaning |
| --- | --- |
| API Contract | Complete externally visible communication agreement. |
| API Schema | Defines data structures, types, mandatory fields and constraints. |
| API Specification | Formal description of the API contract, such as an OpenAPI document. |

For example, the request schema might define:

| Field | Data type | Mandatory |
| --- | --- | --- |
| name | String | Yes |
| age | Integer | Yes |

OpenAPI will be covered in a separate chapter.

## 4. API Contract Validation

Consider an invalid request:

```json
{
    "name": "Alex",
    "age": "thirty"
}
```

Even though this is valid JSON, it violates the expected schema because age must be an integer.

The backend should reject this request according to its documented validation rules, independently of any client-side validation.

| Technology | Validation mechanism |
| --- | --- |
| Python / FastAPI | Pydantic models |
| Java / Spring Boot | Request binding and Jakarta Bean Validation |

**Deserialization is not the same as validation.** Data can be successfully deserialized but still violate the contract.

## 5. Provider and Consumer Responsibilities

| API Provider | API Consumer |
| --- | --- |
| Defines the contract | Follows the contract |
| Implements and enforces the contract | Validates and processes responses |
| Communicates upcoming changes | Assesses changes and their impact |
| Maintains agreed compatibility | Updates and tests its integration |
| Coordinates API retirement | Migrates before agreed deadlines |

## 6. What is outside the API contract?

The consumer generally does not need to know the provider's internal implementation.

| Internal implementation | Can change without affecting consumers? |
| --- | --- |
| Programming language | Yes |
| Database technology | Yes |
| Internal folder structure | Yes |
| Design patterns | Yes |
| Internal business logic implementation | Yes |

This assumes the externally observable behaviour and contract remain compatible.

**Architectural principle:** Consumers depend on the contract, not the implementation.

## 7. Backward Compatibility

| Proposed change | Potential impact |
| --- | --- |
| Add an optional request field | Generally compatible |
| Add a response field | Generally compatible with tolerant consumers |
| Remove a required field | Breaking |
| Rename an existing field | Potentially breaking |
| Change a data type | Potentially breaking |
| Introduce a mandatory request field | Breaking |

Providers should communicate breaking changes, provide an appropriate migration period and coordinate with consumers before retiring an existing interface.

Detailed versioning and deprecation strategies will be covered later.

## 8. Contract Testing

Contract testing helps verify that the provider and consumer continue to follow their agreed interface.

Automated tests can verify:

- Expected endpoints and operations.
- Required response fields and data types.
- Expected HTTP status codes.
- Agreed request and response behaviour.

This reduces the risk of breaking integrations when independently maintained applications evolve.

## 9. Where the contract fits architecturally

```text
FRONTEND — API Consumer
    Application Logic
          ↓
    API Adapter             ← customerAdapter.js
          ↓
    HTTP Client             ← api.js
          ↕ HTTP requests and responses

========== NETWORK BOUNDARY ==========
   API CONTRACT — SHARED AGREEMENT
   Endpoints · Methods · Headers
   Schemas · Authentication · Behaviour · Errors
======================================

          ↕ HTTP requests and responses
    API Endpoint / Controller
          ↓
    Application / Domain Logic
BACKEND — API Provider
```

The API contract is **not an additional execution layer**. It is the agreement governing communication across the boundary.

See [Quick Revision Flow](00-quick-revision-flow.md) for the complete request and response sequence.

## 10. Design principles

| Principle | Benefit |
| --- | --- |
| Abstraction | Hides internal implementation details. |
| Loose Coupling | Allows applications to evolve independently when compatibility is maintained. |
| Encapsulation | Keeps internal logic behind a defined interface. |
| Maintainability | Makes integration requirements explicit. |
| Interoperability | Enables applications using different technologies to communicate. |

## 11. Interview Revision

| Question | Short answer |
| --- | --- |
| What is an API contract? | The communication agreement between an API provider and consumer. |
| Is a schema the complete API contract? | No. It describes the data structure and constraints. |
| Who enforces request validation? | The API provider. |
| Can valid JSON violate an API contract? | Yes. Valid syntax does not guarantee valid data. |
| What is a breaking change? | A change that makes existing consumers incompatible. |
| Why perform contract testing? | To detect integration incompatibilities before deployment. |
| Can the backend change its programming language? | Yes, provided the contract remains compatible. |

**Memory aid: Consumers depend on the agreement, not the implementation.**

[Previous: Content Types and Content Negotiation](06-content-types-and-negotiation.md) · [Next: Data Mapping](08-data-mapping.md) · [Module index](README.md)
