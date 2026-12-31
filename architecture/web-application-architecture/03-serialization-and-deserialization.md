# Serialization and Deserialization

Prerequisite: [02 — Frontend–Backend Integration](02-frontend-backend-integration.md).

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

## 7. Interview revision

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

**Core rule:** Sender serializes. Receiver deserializes. The direction of communication determines which component performs each operation.
