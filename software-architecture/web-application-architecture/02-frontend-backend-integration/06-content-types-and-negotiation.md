# 06 — Content Types and Content Negotiation

Prerequisite: [Serialization and Deserialization](05-serialization-and-deserialization.md).

## 1. Non-technical example

Imagine two organizations exchanging documents.

The sending organization says:

- I am sending you a document in English.
- I would prefer your reply in French.

The receiving organization may respond in French if it supports that language, return another supported language, or decline the request if it cannot provide an acceptable response.

HTTP uses headers to communicate similar preferences about data formats.

## 2. Content-Type vs. Accept

| HTTP Header | Responsibility |
| --- | --- |
| Content-Type | Identifies the actual format of the message body. |
| Accept | Identifies the response formats the client is willing to receive. |

### Example — HTTP POST

```javascript
fetch("/api/customers", {
    method: "POST",
    headers: {
        "Content-Type": "application/json",
        "Accept": "application/xml"
    },
    body: JSON.stringify(customer)
});
```

The frontend is sending JSON and requesting XML in return.

### Example — HTTP GET

```javascript
fetch("/api/customers", {
    method: "GET",
    headers: {
        "Accept": "application/json"
    }
});
```

Because this request has no body, there is no need to specify its Content-Type.

Content-Type describes the body; setting it does not itself convert the data. Serialization performs the conversion.

## 3. Common media types

| Media type | Data format |
| --- | --- |
| application/json | JSON |
| application/xml | XML |
| text/html | HTML |
| text/plain | Plain text |
| text/csv | CSV |

These identifiers are also known as MIME types.

## 4. Content Negotiation

Content negotiation is the mechanism by which the server selects a response representation based on client preferences and available formats.

```text
Frontend requests XML
    ↓
Accept: application/xml
    ↓
Backend receives request
    ↓
Content Negotiation
    ├── XML supported → Return XML
    ├── Alternative permitted → Return another format
    └── No acceptable format → May return 406
    ↓
Serialization into selected format
    ↓
HTTP Response with actual Content-Type
```

The frontend cannot force the backend to support a particular format. A server may disregard an Accept preference and return another representation rather than send 406.

## 5. Dynamic Deserialization

The frontend should inspect the actual response's Content-Type before selecting its parser.

**deserializer.js**

```javascript
const contentType =
    response.headers.get("Content-Type");
```

If the frontend requested XML but receives JSON, it can use the JSON parser provided it supports and permits JSON as a fallback. Otherwise, it should report an unsupported response format.

See the dynamic JSON/XML deserialization example in [Chapter 05](05-serialization-and-deserialization.md).

## 6. Relevant HTTP Status Codes

| Status | Meaning |
| --- | --- |
| 415 — Unsupported Media Type | The backend does not support the format of the incoming request. |
| 406 — Not Acceptable | The backend declines to return a response because it cannot provide an acceptable representation. |

## 7. Architectural Responsibilities

| Component | Responsibility |
| --- | --- |
| API Adapter | Identifies the endpoint and API-specific format requirements. |
| HTTP Client | Sets Content-Type and Accept headers. |
| Serializer | Converts outgoing data into the selected format. |
| Backend | Performs content negotiation. |
| Deserializer | Inspects the actual response format and parses it. |

See the [Quick Revision Flow](00-quick-revision-flow.md) for the full request and response architecture.

## 8. Quick Interview Revision

| Question | Short answer |
| --- | --- |
| What is Content-Type? | Identifies the format of the message body. |
| What is Accept? | Specifies acceptable response formats. |
| What is content negotiation? | Selection of a response representation based on client preferences and server capabilities. |
| Can request and response formats differ? | Yes. |
| Can Accept force the backend to return a specific format? | No. |
| Which header determines the response parser? | The actual response Content-Type. |

**Memory aid: Content-Type describes. Accept requests. Content negotiation selects. Serialization converts.**

[Previous: Serialization and Deserialization](05-serialization-and-deserialization.md) · [Next: API Contracts](07-api-contracts.md) · [Module index](README.md)
