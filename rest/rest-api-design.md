# REST API Design: Senior Concepts & Best Practices

A quick-reference guide to advanced RESTful API principles, architectural constraints, and design patterns.

---

## 1. Statelessness
HTTP requests are self-contained. The server must not store any client context or session state between requests. All information required to process the request must be included in the request itself.

**Example (HTTP):** Authentication via JWT. The client must send the token in every single API call.

```http
GET /api/v1/orders HTTP/1.1
Host: api.example.com
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR...

```

---

## 2. Idempotency & Safety

* **Safe Methods:** Do not modify the resource state (`GET`, `HEAD`, `OPTIONS`).
* **Idempotent Methods:** Yield the same system state no matter how many times they are executed (`PUT`, `DELETE`).
* **Non-Idempotent:** Executing them multiple times changes the state or creates duplicates (`POST`).

**Example (HTTP):**
Executing this `DELETE` request once or one hundred times leaves the system in the exact same state (the user with ID 42 is gone).

```http
DELETE /api/v1/users/42 HTTP/1.1
Host: api.example.com

```

---

## 3. PUT vs PATCH

* **PUT:** Replaces the *entire* resource. If fields are omitted, they should be set to null or their default values.
* **PATCH:** Applies *partial* modifications to a resource. Only the provided fields are updated.

**Example (TypeScript & HTTP):**

```typescript
interface User {
  id: string;
  name: string;
  email: string;
  role: string;
}

// PUT requires the full payload
type PutPayload = Omit<User, 'id'>; 

// PATCH requires only the fields to update
type PatchPayload = Partial<Omit<User, 'id'>>;

```

*HTTP PUT Request (Full replacement):*

```http
PUT /api/v1/users/42 HTTP/1.1
Content-Type: application/json

{
  "name": "Jane Doe",
  "email": "jane@example.com",
  "role": "admin"
}

```

*HTTP PATCH Request (Partial update):*

```http
PATCH /api/v1/users/42 HTTP/1.1
Content-Type: application/json

{
  "role": "superadmin"
}

```

---

## 4. Resource Naming (Nouns vs Verbs)

URIs should identify entities (nouns), not actions (verbs). The action being performed is strictly defined by the HTTP method.

**Example (HTTP):**

❌ *Anti-pattern (RPC style):*

```http
POST /api/v1/createNewUser HTTP/1.1
GET /api/v1/getAllActiveUsers HTTP/1.1

```

✅ *Best Practice (RESTful style):*

```http
POST /api/v1/users HTTP/1.1
GET /api/v1/users?status=active HTTP/1.1

```

---

## 5. Cache Control

Leverage HTTP headers to prevent redundant network requests, reduce server load, and improve client latency.

* **`Cache-Control`**: Dictates who can cache the response and for how long.
* **`ETag`**: A unique fingerprint of the resource state. Used for conditional requests.

**Example (HTTP):**
The client requests a resource it already has, sending the known `ETag`. The server checks the state and, if unchanged, returns an empty body with a `304 Not Modified`.

*Client Request:*

```http
GET /api/v1/products/99 HTTP/1.1
If-None-Match: "33a64df551425fcc55e4d42a148795d9f25f89d4"

```

*Server Response:*

```http
HTTP/1.1 304 Not Modified
Cache-Control: max-age=3600
ETag: "33a64df551425fcc55e4d42a148795d9f25f89d4"

```

---

## 6. Pagination (Query Params & Headers)

Never return large datasets all at once. Use predictable query parameters for data chunking and HTTP headers for pagination metadata to keep the JSON payload clean.

* **Offset-based:** Simple, but slower on large datasets (`?page=2&size=50` or `?limit=50&offset=50`).
* **Cursor-based:** High performance, avoids skipping records during concurrent inserts (`?cursor=...&limit=50`).

**Example (HTTP):**
Using cursor pagination and returning pagination metadata strictly via headers.

*Request:*

```http
GET /api/v1/events?cursor=eyJsYXN0X2lkIjo0NTY3fQ==&limit=20 HTTP/1.1
Host: api.example.com

```

*Response:*

```http
HTTP/1.1 200 OK
X-Total-Count: 5240
Link: [https://api.example.com/events?cursor=eyJsYXN0X2lkIjo0NTg3fQ==&limit=20](https://api.example.com/events?cursor=eyJsYXN0X2lkIjo0NTg3fQ==&limit=20); rel="next"
Content-Type: application/json

[
  { "id": 4568, "type": "login" },
  { "id": 4569, "type": "purchase" }
]

```
