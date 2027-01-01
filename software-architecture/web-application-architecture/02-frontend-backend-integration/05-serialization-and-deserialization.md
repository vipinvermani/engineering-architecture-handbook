# Serialization and Deserialization

Prerequisite: [01 — Integration Fundamentals](01-integration-fundamentals.md).

## 1. What are they?

Applications use objects, dictionaries and other data structures in memory. Different programming languages represent these values differently. To exchange data, applications agree on a transferable format, such as JSON.

| Concept | Meaning |
| --- | --- |
| Serialization | Converts an in-memory value into a representation suitable for transmission or storage. |
| Deserialization | Converts that representation back into a usable value in the receiving application. |
| JSON (JavaScript Object Notation) | A language-independent text format for exchanging structured data. |

The sender serializes. The receiver deserializes. This applies in either direction.

## 2. Flow 1 — Frontend to backend (HTTP request)

Example: A user fills out a customer registration form.

```text
FRONTEND — JavaScript object
              ↓ JSON.stringify()
           SERIALIZATION
              ↓ JSON text in HTTP request body
           DESERIALIZATION
              ↓ json.loads()
BACKEND — Python dictionary
```

### Step 1: Frontend creates an object

```javascript
const customer = {
    name: "Alex",
    age: 30
};
```

This is a JavaScript object in browser memory. It is not yet JSON text.

### Step 2: Frontend serializes the object

```javascript
const requestBody = JSON.stringify(customer);
```

The resulting JSON text is:

```json
{"name":"Alex","age":30}
```

### Step 3: Browser sends the HTTP request

```javascript
const response = await fetch("/api/customers", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: requestBody
});
```

The JSON is carried in the request body. The Content-Type header identifies the body format.

### Step 4: Backend deserializes the request body

```python
import json

# Illustrative: the web framework has received this request body.
request_body = '{"name":"Alex","age":30}'

customer = json.loads(request_body)

print(customer["name"])  # Alex
print(customer["age"])   # 30
```

The Python backend now has a dictionary it can use for validation and business processing.

**Remember:** Frontend serializes → HTTP carries JSON → backend deserializes.

## 3. Flow 2 — Backend to frontend (HTTP response)

Example: The backend creates the customer and assigns an ID.

```text
BACKEND — Python dictionary
              ↓ json.dumps()
           SERIALIZATION
              ↓ JSON text in HTTP response body
           DESERIALIZATION
              ↓ response.json()
FRONTEND — JavaScript object
```

### Step 1: Backend prepares its result

```python
customer = {
    "id": 101,
    "name": "Alex",
    "age": 30
}
```

This is a Python dictionary in memory.

### Step 2: Backend serializes the dictionary

```python
import json

response_body = json.dumps(customer)
```

The serialized JSON is equivalent to:

```json
{"id":101,"name":"Alex","age":30}
```

Whitespace may differ without changing the data.

### Step 3: Backend sends the HTTP response

For example, the server returns status **201 Created**, header Content-Type: application/json, and the JSON above as its response body.

### Step 4: Frontend reads and deserializes the response

Using the Response object from the POST request in Flow 1:

```javascript
const createdCustomer = await response.json();

console.log(createdCustomer.id);   // 101
console.log(createdCustomer.name); // Alex
```

The result is a JavaScript object in browser memory. The frontend can now update its state and display the new customer.

**Remember:** Backend serializes → HTTP carries JSON → frontend deserializes.

## 4. The complete round trip

| Stage | Frontend → Backend | Backend → Frontend |
| --- | --- | --- |
| Sender | Browser | Server |
| Original value | JavaScript object | Python dictionary |
| Serialization | JSON.stringify() | json.dumps() |
| Transfer | HTTP request body containing JSON text | HTTP response body containing JSON text |
| Deserialization | json.loads() | await response.json() |
| Receiver's value | Python dictionary | JavaScript object |

The same principle applies between two backend services, across messaging systems, or when writing structured data to storage.

## 5. Language and framework independence

| Operation | JavaScript | Python | Java (Jackson ObjectMapper) |
| --- | --- | --- | --- |
| Serialize to JSON | JSON.stringify(value) | json.dumps(value) | writeValueAsString(value) |
| Deserialize JSON | JSON.parse(text) | json.loads(text) | readValue(text, targetType) |

A frontend does not need to change its JSON if a backend changes from Python to Java, provided the API contract remains compatible.

Web frameworks such as FastAPI and Spring Boot commonly handle serialization and deserialization automatically. For example, a framework can deserialize a JSON request into a typed model and serialize a returned model into a JSON response. The manual Python examples above demonstrate the underlying operations; they are not full HTTP endpoint implementations.

## 6. Important distinctions

- JSON is a data format; HTTP is a communication protocol.
- JSON text and in-memory objects are different representations of data.
- Serialization is not encryption.
- Deserialization is not validation: successfully parsing JSON does not prove the data is safe or satisfies business rules.
- JSON is one possible format; XML and Protocol Buffers are other examples.
- In the browser, await fetch(...) obtains the Response object. await response.json() reads the complete body and parses it. It does not send another request.

## 7. Centralized serialization and deserialization

Centralization allows applications to reuse data conversion logic instead of implementing it independently for every API request.

**Non-technical example:** Imagine a company communicates with organizations in different languages. Rather than every department learning every language, the company uses a centralized translation service. Similarly, an application can use shared conversion components to support JSON, XML and other formats.

### HTTP client: api.js

```javascript
export async function post(path, data, contentType) {

    const body = serialize(data, contentType);
    // ↑ serializer.js

    const response = await fetch(path, {
        method: "POST",
        headers: {
            "Content-Type": contentType
        },
        body: body
    });

    return await deserialize(response);
    // ↑ deserializer.js
}
```

The HTTP client coordinates communication and delegates data conversion.

### Outgoing conversion: serializer.js

```javascript
export function serialize(data, contentType) {

    if (contentType === "application/json") {
        return JSON.stringify(data);
    }

    if (contentType === "application/xml") {
        return convertToXML(data);
    }

    throw new Error("Unsupported format");
}
```

The adapter supplies the required request format. The serializer converts the outgoing data accordingly.

### Incoming conversion: deserializer.js

```javascript
export async function deserialize(response) {

    const contentType =
        response.headers.get("Content-Type") || "";

    if (contentType.includes("application/json")) {
        return await response.json();
    }

    if (contentType.includes("application/xml")) {
        const text = await response.text();

        return new DOMParser().parseFromString(
            text, "application/xml"
        );
    }

    throw new Error("Unsupported format");
}
```

The deserializer examines the actual response Content-Type to choose a parser.

These are illustrative implementations. convertToXML() represents a separate conversion function or library. The XML parser returns an XML document, not necessarily the application object; additional mapping may be required. Production implementations should also handle HTTP errors, precise media type matching and malformed payloads.

### Frontend vs. backend responsibilities

| Responsibility | Frontend | Backend |
| --- | --- | --- |
| Serialization | Outgoing request | Outgoing response |
| Deserialization | Incoming response | Incoming request |
| Centralized implementation | HTTP client or conversion modules | Web framework or conversion modules |
| Example technologies | JavaScript, Axios | FastAPI, Spring Boot, Jackson |

Both sides perform data conversion. However, modern frameworks can handle much of it automatically. The frontend and backend share an API contract, not necessarily the same conversion implementation.

### Serialization vs. data mapping

Suppose the backend sends:

```json
{"customer_id":101,"full_name":"Alex"}
```

After deserialization, the text becomes a JavaScript object with its original field names:

```javascript
{
    customer_id: 101,
    full_name: "Alex"
}
```

After data mapping, it becomes the application's preferred object:

```javascript
{
    id: 101,
    name: "Alex"
}
```

| Concept | Responsibility |
| --- | --- |
| Serialization | Changes data into a transferable representation. |
| Deserialization | Changes transferable data into a usable representation. |
| Data Mapping | Adapts data to the application's expected structure. |

Data mapping can happen on both sides, protecting internal application and domain models from changes to external API representations. If the structures already match, a separate mapping step may be unnecessary.

**Remember:** Deserialization converts the format. Data mapping adapts the structure.

See the [quick revision flow](00-quick-revision-flow.md) for the complete request and response architecture. [Data Mapping](08-data-mapping.md) will be studied as a separate topic.

### Architectural principles

| Principle | Benefit |
| --- | --- |
| Separation of Concerns | Communication, conversion and mapping have distinct responsibilities. |
| Single Responsibility | Each component focuses on its own responsibility. |
| Abstraction | Callers do not need to understand conversion details. |
| Loose Coupling | Internal application models are less dependent on external representations. |
| Reusability | Multiple APIs reuse conversion functionality. |

**Trade-off:** Additional components introduce complexity. A simple JSON-only application may not need separate serializer, deserializer and mapper files. Add an abstraction when it solves a meaningful problem.

## 8. Interview revision

| Question | Short answer |
| --- | --- |
| What is serialization? | Converting an in-memory value into a transferable or storable representation. |
| What is deserialization? | Converting that representation into a usable value. |
| Who serializes an HTTP request? | The sender, normally the frontend in a browser-to-server flow. |
| Who deserializes the request? | The receiving backend. |
| Who serializes an HTTP response? | The responding backend. |
| Who deserializes the response? | The receiving frontend. |
| Why use JSON between different languages? | It provides a common data format independent of their internal object representations. |
| Is parsing JSON the same as validating it? | No. Validation checks structure, types and business requirements. |
| Why centralize serialization? | Reuse conversion logic across HTTP operations rather than duplicating it. |
| Do frontend and backend both serialize and deserialize? | Yes. Each serializes its outgoing data and deserializes incoming data. |
| How is data mapping different from deserialization? | Deserialization converts the representation; mapping adapts the data structure. |

**Core rule:** Sender serializes. Receiver deserializes. The direction of communication determines which component performs each operation.
