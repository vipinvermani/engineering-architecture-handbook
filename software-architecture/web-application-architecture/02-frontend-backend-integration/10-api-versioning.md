# 10 — API Versioning

Prerequisite: [API Contracts](07-api-contracts.md).

## 1. What is API Versioning?

API versioning allows providers to evolve their external interfaces while managing the impact on existing consumers.

**Non-technical example:** A bank introduces a new registration form but continues accepting the old form until its branches complete their migration.

## 2. Technical example

| Version 1 | Version 2 |
| --- | --- |
| /api/v1/customers | /api/v2/customers |
| name | first_name and last_name |

Existing consumers can continue using V1 while migrating to V2.

## 3. Versioning strategies

| Strategy | Example |
| --- | --- |
| URL versioning | /api/v2/customers |
| Header versioning | API-Version: 2 |
| Query parameter | /api/customers?version=2 |
| Media type versioning | Accept: application/vnd.customer.v2+json |

URL versioning is generally straightforward to understand and troubleshoot. The appropriate strategy depends on organizational standards and integration requirements.

## 4. Backward compatibility

| Change | New API version generally needed? |
| --- | --- |
| Internal code refactoring | No |
| Database migration | No, if externally observable behaviour remains compatible |
| Add optional request field | No |
| Add response field | Usually no, with tolerant consumers |
| Remove required field | Often yes |
| Rename existing field | Often yes |
| Change existing data type | Often yes |
| Change expected operation behaviour | Often yes |

**API versions are generally driven by externally visible compatibility requirements, not every software release.**

Application versioning and API versioning are separate concerns. An application can have multiple software releases while exposing the same API version. Organizations define their own versioning and compatibility policies.

## 5. API lifecycle

```text
V1 Active
    ↓
Introduce V2
    ↓
V1 Deprecated (still available during migration)
    ↓
Consumers migrate and test
    ↓
V1 Retired (no longer available)
```

| Lifecycle state | Meaning |
| --- | --- |
| Active | Available and supported. |
| Deprecated | Still available, but consumers are encouraged to migrate. |
| Retired | No longer available. |

The provider communicates changes and migration deadlines, supports agreed overlapping versions, and coordinates retirement. Consumers assess impact, update their integrations, and verify compatibility before moving.

## 6. Architectural placement

**customerAdapter.js — Before migration**

```javascript
export function getCustomer(id) {
    return get("/api/v1/customers/" + id);
    //     ↑ api.js
}
```

**After migration**

```javascript
export function getCustomer(id) {
    return get("/api/v2/customers/" + id);
    //     ↑ api.js
}
```

If the returned structure changes, we can also update the mapper.

```text
app.js                     ← Potentially unchanged
    ↓
customerAdapter.js         ← Update API version
    ├── customerMapper.js  ← Adapt new data if required
    ↓
api.js                     ← Unchanged
    ↓
Backend API V2
```

This assumes the application-facing interface and expected behaviour can be preserved. If V2 changes the operation's semantics, consumer application logic may also need to change.

See [API Adapters](02-api-adapters.md), [Data Mapping](08-data-mapping.md) and the [Quick Revision Flow](00-quick-revision-flow.md).

## 7. Trade-offs

| Benefits | Challenges |
| --- | --- |
| Backward compatibility | Maintaining multiple versions |
| Controlled migration | Additional testing |
| Independent consumer upgrades | Increased operational complexity |
| Reduced integration disruption | Coordinating deprecation and retirement |

**Design principles:** Loose coupling, backward compatibility, abstraction and maintainability.

**Memory aid:** Version when necessary. Deprecate gradually. Retire responsibly.

[Previous: OpenAPI and Swagger](09-openapi-and-swagger.md) · [2-Minute Recap](00-quick-recap.md) · [Module index](README.md)
