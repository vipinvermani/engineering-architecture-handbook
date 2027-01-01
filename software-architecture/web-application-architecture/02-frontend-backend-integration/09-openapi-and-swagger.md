# 09 — OpenAPI and Swagger

Prerequisite: [API Contracts](07-api-contracts.md).

## 1. What is OpenAPI?

OpenAPI is a standardized, machine-readable way of describing HTTP APIs.

### Non-technical example

Imagine a bank publishes a standard instruction manual explaining how its branches should submit customer registration requests.

Every branch can refer to the same manual without independently contacting the central processing department.

OpenAPI provides a similar standardized description for software applications.

## 2. OpenAPI vs. YAML vs. Swagger

| Concept | Responsibility |
| --- | --- |
| API Contract | Defines the communication agreement. |
| OpenAPI | Standard for formally describing the agreement. |
| YAML / JSON | Formats used to represent the specification. |
| Swagger UI | Displays the specification as interactive documentation. |

Not every YAML file is an OpenAPI specification. It must follow the structure and rules defined by the OpenAPI standard.

## 3. Technical example

**openapi.yaml**

```yaml
openapi: 3.0.3

info:
  title: Customer Management API
  version: 1.0.0

paths:
  /api/customers:
    get:
      summary: Retrieve all customers
      responses:
        '200':
          description: Customers retrieved
```

The specification describes the endpoint, HTTP method and successful response.

A complete specification can also describe request parameters, data schemas, authentication requirements and error responses. The OpenAPI version identifies the specification standard; info.version identifies the API description's version.

## 4. How Swagger UI works

```text
OpenAPI Specification
        ↓
Swagger UI reads specification
        ↓
Interactive API documentation
        ↓
Developer executes an operation
        ↓
Actual HTTP request
        ↓
Backend API
```

Swagger UI does not implement the backend API. It displays the specification and provides an interface for invoking available endpoints.

## 5. Code-First vs. Design-First

```text
CODE-FIRST                         DESIGN-FIRST / CONTRACT-FIRST
Implement backend API              Define API contract
        ↓                                   ↓
Generate OpenAPI specification     Write OpenAPI specification
        ↓                                   ↓
Swagger UI                         Implement frontend and backend
```

| Code-First | Design-First / Contract-First |
| --- | --- |
| Convenient for smaller projects | Useful when multiple teams integrate |
| Documentation generated from code | Contract agreed before implementation |
| Faster initial development | Enables independent development |
| Risk of insufficient upfront design | Requires upfront coordination |

Neither approach is universally better.

## 6. Enterprise use cases and tools

| Use case | Example tool |
| --- | --- |
| Interactive API documentation | Swagger UI |
| Client and server code generation | OpenAPI Generator |
| Mock API development | Prism |
| API governance and specification linting | Spectral |
| Contract verification | Automated contract-testing tools |

The machine-readable specification enables automation beyond traditional documentation.

## 7. AI-Assisted API Development

A common OpenAPI specification can be provided to an AI coding agent to help implement both frontend and backend components.

```text
Business Requirements
        ↓
Reviewed OpenAPI Specification
        ↓ AI / Code Generation
        ├── FRONTEND
        │   ├── API clients
        │   ├── Adapters
        │   ├── Data models
        │   └── Mock responses
        └── BACKEND
            ├── Endpoint skeletons
            ├── Request models
            ├── Response models
            └── Validation rules
        ↓
Human Review and Automated Testing
```

### Benefits

- Faster application development.
- Reduced manual boilerplate.
- Parallel frontend and backend development.
- Reduced risk of contract mismatches.
- Improved developer onboarding.

### Limitations

OpenAPI does not necessarily describe:

- Internal business logic.
- Database design.
- Transaction management.
- Internal architectural patterns.
- Complete authorization and security policies.

Generated code must still be reviewed, tested and validated against business and security requirements. Traditional code-generation tools can already produce API clients and server skeletons from specifications without AI; AI can assist with the surrounding implementation and testing.

## 8. Architectural principles

| Principle | Benefit |
| --- | --- |
| Standardization | Common API description format |
| Interoperability | Different technologies can use the same specification |
| Loose Coupling | Teams can develop independently against an agreed interface |
| Automation | The specification supports reusable engineering workflows |
| Governance | Organizations can establish consistent API design standards |

## 9. Interview Revision

| Question | Short answer |
| --- | --- |
| What is OpenAPI? | A standard for describing HTTP APIs. |
| Is OpenAPI a programming language? | No. |
| Must OpenAPI use YAML? | No. JSON is also supported. |
| What does Swagger UI do? | Reads and displays the specification interactively. |
| Does OpenAPI implement an API? | No. The implementation must still exist. |
| What is Contract-First development? | Agreeing on the interface before implementing it. |
| How can AI leverage OpenAPI? | Generate API clients, endpoint skeletons, data models and tests from a common specification. |

**Memory aid: The contract defines. OpenAPI describes. Swagger displays. Code implements.**

OpenAPI and Swagger UI are supporting specification and documentation tools, not mandatory components in the application's runtime HTTP request sequence. See [Quick Revision Flow](00-quick-revision-flow.md).

[Previous: Data Mapping](08-data-mapping.md) · [Next: API Versioning](10-api-versioning.md) · [Module index](README.md)
