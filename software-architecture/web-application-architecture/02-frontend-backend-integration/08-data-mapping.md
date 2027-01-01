# 08 — Data Mapping

Prerequisites: [Serialization and Deserialization](05-serialization-and-deserialization.md) and [API Contracts](07-api-contracts.md).

## 1. What is Data Mapping?

Data mapping converts data from one structure into another so that different applications or components can maintain their own internal data models.

### Non-technical example

Imagine two organizations maintain customer records.

One organization uses a form containing **Customer Number** and **Full Name**. Another uses a form containing **Customer ID** and **Name**.

The information is the same, but each organization organizes it differently.

Instead of redesigning their internal systems, they translate the information into their preferred structure.

This is data mapping.

## 2. Technical example

Consider an API whose customer response contract uses the following fields:

```json
{
    "id": 101,
    "full_name": "Alex"
}
```

However, the frontend application expects:

```javascript
{
    customerId: "101",
    name: "Alex"
}
```

We can create a reusable mapper.

**customerMapper.js**

```javascript
export function mapCustomer(data) {
    return {
        customerId: String(data.id),
        name: data.full_name
    };
}
```

| External API model | Internal application model |
| --- | --- |
| id | customerId |
| Integer | String |
| full_name | name |

The consumer respects the external API contract while maintaining its own internal data structure.

## 3. Where does the mapper get called?

**customerAdapter.js**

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

The HTTP client retrieves and deserializes the response. The adapter calls the mapper to convert it into the application's expected structure.

This simplified example assumes a successful response matching the stated contract. Appropriate response validation and error handling should occur before mapping.

**app.js**

```javascript
const customer = await getCustomer(101);

console.log(customer.name);
```

The application does not need to know that the backend uses full_name.

## 4. Mapping on both sides

```text
FRONTEND
Internal application model
    ↓ Data Mapping
API request model
    ↓ Serialization
JSON — HTTP Request
════════ NETWORK BOUNDARY ════════
    ↓ Deserialization
API request model
    ↓ Validation and Data Mapping
Internal domain model
BACKEND
```

The reverse process applies to HTTP responses:

```text
BACKEND — Internal domain model
    ↓ Optional Data Mapping
API response model
    ↓ Serialization
JSON — HTTP Response
════════ NETWORK BOUNDARY ════════
    ↓ Deserialization
API response model
    ↓ Appropriate Validation and optional Data Mapping
FRONTEND — Internal application model
```

Mapping protects the frontend application model and the backend domain model from unnecessary dependencies on external API representations.

See the [Quick Revision Flow](00-quick-revision-flow.md) for the complete request and response sequence.

## 5. Validation vs. Deserialization vs. Mapping

| Concept | Question it answers |
| --- | --- |
| API Contract | What have we agreed to exchange? |
| Deserialization | Can I convert the received representation into usable data? |
| Validation | Did I receive what was agreed? |
| Data Mapping | How do I adapt received data to my application's requirements? |

### Valid response requiring mapping

The contract specifies an integer:

```json
{"id":101}
```

The application requires a string:

```javascript
const internalId = String(data.id);
```

This is a legitimate mapping operation.

### Invalid response requiring validation

The contract specifies an integer, but the backend returns:

```json
{"id":"ABC"}
```

This violates the contract. The consumer should detect and appropriately handle the violation rather than silently map unexpected data.

## 6. Defensive Programming

Invalid responses can occur because of:

- Software defects.
- Breaking API changes.
- Deployment version mismatches.
- Unexpected data quality issues.
- Third-party integration failures.

Consumers should validate responses according to the risk and criticality of the integration. This practice is an example of **Defensive Programming**.

## 7. Architectural principles

| Principle | Benefit |
| --- | --- |
| Loose Coupling | Internal models are less dependent on external representations. |
| Separation of Concerns | Data transformation is separated from communication and business logic. |
| Abstraction | Application logic does not need to understand external field names and formats. |
| Encapsulation | Transformation rules are contained within the adapter or mapper. |
| Single Responsibility | The mapper focuses on transforming data structures. |

## 8. Trade-offs

| Advantages | Disadvantages |
| --- | --- |
| Independent data models | Additional code |
| Localized changes | Maintenance overhead |
| Consistent internal structures | Additional testing |
| Improved maintainability | Potential unnecessary abstraction |

If external and internal models already match, a separate mapping component may not be necessary.

## 9. Interview Revision

| Question | Answer |
| --- | --- |
| What is data mapping? | Transformation between different data structures or models. |
| Can mapping happen on both frontend and backend? | Yes. |
| Is mapping the same as deserialization? | No. Deserialization converts the representation; mapping adapts the structure. |
| Is mapping the same as validation? | No. Validation checks conformance; mapping transforms data. |
| Why introduce a separate mapper? | To protect internal application models from external dependencies. |
| Is a separate mapper always necessary? | No. Introduce it when it provides meaningful architectural value. |

**Memory aid: Validation protects against invalid data. Mapping protects against unnecessary coupling.**

[Previous: API Contracts](07-api-contracts.md) · [Next: OpenAPI and Swagger](09-openapi-and-swagger.md) · [Module index](README.md)
