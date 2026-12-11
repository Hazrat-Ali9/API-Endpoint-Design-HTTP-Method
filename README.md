# 🚀 API Endpoint Design & HTTP Methods Engineering

\<p align="center">   \<strong>Designing Clean, Consistent, Scalable, and RESTful APIs\</strong> \</p>

\<p align="center">   A comprehensive engineering guide to REST API endpoint design, HTTP methods, resource modeling, request-response standards, API versioning, error handling, and production-ready backend architecture. \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/API-Design-blue?style=for-the-badge](https://img.shields.io/badge/API-Design-blue?style=for-the-badge)" alt="API Design"/>   \<img src="[https://img.shields.io/badge/REST-Architecture-green?style=for-the-badge](https://img.shields.io/badge/REST-Architecture-green?style=for-the-badge)" alt="REST Architecture"/>   \<img src="[https://img.shields.io/badge/HTTP-Methods-orange?style=for-the-badge](https://img.shields.io/badge/HTTP-Methods-orange?style=for-the-badge)" alt="HTTP Methods"/>   \<img src="[https://img.shields.io/badge/Backend-Engineering-purple?style=for-the-badge](https://img.shields.io/badge/Backend-Engineering-purple?style=for-the-badge)" alt="Backend Engineering"/> \</p>

---

## 📌 Overview

**API Endpoint Design & HTTP Methods Engineering** is a knowledge hub focused on designing predictable, maintainable, secure, and scalable HTTP APIs.

It explores how to structure endpoints, select appropriate HTTP methods, model resources, validate requests, standardize responses, manage errors, and establish consistent API contracts.

The goal is to understand not only how APIs work, but also how to design APIs that other developers can easily understand, integrate, test, and maintain.

## 🎯 Core Objectives

- Understand RESTful API design principles.
- Master HTTP methods and their semantics.
- Design meaningful resource-based endpoints.
- Build consistent URL and naming conventions.
- Implement request validation and response formatting.
- Understand HTTP status codes and error handling.
- Apply pagination, filtering, sorting, and searching.
- Design secure and versioned API contracts.
- Improve API maintainability and scalability.
- Follow industry-standard backend engineering practices.

## 🏗️ API Architecture

```mermaid
flowchart TD
    A[Client Application] --> B[HTTP Request]
    B --> C[API Gateway / Router]
    C --> D[Authentication]
    D --> E[Request Validation]
    E --> F[Controller]
    F --> G[Business Logic]
    G --> H[Service Layer]
    H --> I[Repository / Data Access]
    I --> J[(Database)]
    J --> K[Response Serializer]
    K --> L[HTTP Response]
    L --> A
```

## 🌐 1. HTTP Methods Explained

HTTP methods define the intended operation performed on a resource.

| Method  | Purpose                        | Safe | Idempotent      |
| ------- | ------------------------------ | ---- | --------------- |
| GET     | Retrieve resources             | Yes  | Yes             |
| POST    | Create or process resources    | No   | No, generally   |
| PUT     | Replace a resource             | No   | Yes             |
| PATCH   | Partially update a resource    | No   | Not necessarily |
| DELETE  | Remove a resource              | No   | Yes             |
| HEAD    | Retrieve response headers      | Yes  | Yes             |
| OPTIONS | Discover communication options | Yes  | Yes             |

**Important concepts:**

- **Safe:** The method is intended not to modify server state.
- **Idempotent:** Repeating the same request has the same intended effect as making it once.
- POST is generally non-idempotent, although an API can implement idempotency keys for specific operations.
- PATCH is not automatically idempotent; its behavior depends on the patch operation.

## 🧭 2. RESTful Endpoint Design

A well-designed REST API uses nouns to represent resources and HTTP methods to describe operations.

### Recommended endpoint structure

| Operation          | HTTP Method | Endpoint             |
| ------------------ | ----------- | -------------------- |
| Get all users      | GET         | `/api/v1/users`      |
| Get one user       | GET         | `/api/v1/users/{id}` |
| Create user        | POST        | `/api/v1/users`      |
| Replace user       | PUT         | `/api/v1/users/{id}` |
| Update user fields | PATCH       | `/api/v1/users/{id}` |
| Delete user        | DELETE      | `/api/v1/users/{id}` |

### Resource naming conventions

**Recommended:**

```http
GET    /api/v1/users
GET    /api/v1/users/101
POST   /api/v1/users
PATCH  /api/v1/users/101
DELETE /api/v1/users/101
```

**Avoid inconsistent endpoint patterns:**

```http
GET  /getAllUsers
POST /createNewUser
POST /deleteUser/101
```

Prefer resource-oriented URLs and let HTTP methods express the operation.

### Nested resources

```http
GET    /api/v1/users/101/orders
GET    /api/v1/users/101/orders/501
POST   /api/v1/users/101/orders
DELETE /api/v1/users/101/orders/501
```

Use nested routes when the parent-child relationship is meaningful. Avoid unnecessarily deep URL structures.

## 💻 3. Practical REST API Implementation with Python

The following example demonstrates a small FastAPI application using resource-oriented endpoint design.

### Install dependencies

```bash
pip install fastapi uvicorn
```

### `main.py`

```python
from fastapi import FastAPI, HTTPException, status
from pydantic import BaseModel, Field

app = FastAPI(
    title="User Management API",
    version="1.0.0"
)

users = {}
next_id = 1


class UserCreate(BaseModel):
    name: str = Field(min_length=2, max_length=100)
    email: str


class UserUpdate(BaseModel):
    name: str | None = Field(default=None, min_length=2)
    email: str | None = None


@app.get("/api/v1/users")
def get_users():
    return {
        "success": True,
        "data": list(users.values())
    }


@app.get("/api/v1/users/{user_id}")
def get_user(user_id: int):
    user = users.get(user_id)

    if not user:
        raise HTTPException(
            status_code=404,
            detail="User not found"
        )

    return {"success": True, "data": user}


@app.post(
    "/api/v1/users",
    status_code=status.HTTP_201_CREATED
)
def create_user(payload: UserCreate):
    global next_id

    user = {
        "id": next_id,
        **payload.model_dump()
    }

    users[next_id] = user
    next_id += 1

    return {
        "success": True,
        "message": "User created successfully",
        "data": user
    }


@app.put("/api/v1/users/{user_id}")
def replace_user(user_id: int, payload: UserCreate):
    if user_id not in users:
        raise HTTPException(
            status_code=404,
            detail="User not found"
        )

    user = {
        "id": user_id,
        **payload.model_dump()
    }

    users[user_id] = user

    return {"success": True, "data": user}


@app.patch("/api/v1/users/{user_id}")
def update_user(user_id: int, payload: UserUpdate):
    if user_id not in users:
        raise HTTPException(
            status_code=404,
            detail="User not found"
        )

    updates = payload.model_dump(exclude_unset=True)

    users[user_id].update(updates)

    return {
        "success": True,
        "message": "User updated successfully",
        "data": users[user_id]
    }


@app.delete("/api/v1/users/{user_id}")
def delete_user(user_id: int):
    if user_id not in users:
        raise HTTPException(
            status_code=404,
            detail="User not found"
        )

    del users[user_id]

    return {
        "success": True,
        "message": "User deleted successfully"
    }
```

### Run the application

```bash
uvicorn main:app --reload
```

Open the interactive API documentation:

```text
http://127.0.0.1:8000/docs
```

> **Implementation note:** This is an educational in-memory example. Data is lost when the application restarts. Production systems should use persistent storage, authentication, authorization, database transactions, and appropriate validation. The example also omits duplicate-email handling.

## 🟢 4. Node.js and Express API Example

A basic implementation of RESTful endpoint design using JavaScript and Express.

### Install

```bash
npm install express
```

### `server.js`

```javascript
const express = require("express");

const app = express();

app.use(express.json());

const users = [
  { id: 1, name: "Hazrat Ali", email: "user@example.com" }
];

app.get("/api/v1/users", (req, res) => {
  res.status(200).json({
    success: true,
    data: users
  });
});

app.get("/api/v1/users/:id", (req, res) => {
  const user = users.find(
    item => item.id === Number(req.params.id)
  );

  if (!user) {
    return res.status(404).json({
      success: false,
      message: "User not found"
    });
  }

  res.status(200).json({
    success: true,
    data: user
  });
});

app.post("/api/v1/users", (req, res) => {
  const { name, email } = req.body;

  if (!name || !email) {
    return res.status(400).json({
      success: false,
      message: "Name and email are required"
    });
  }

  const user = {
    id: users.length + 1,
    name,
    email
  };

  users.push(user);

  res.status(201).json({
    success: true,
    data: user
  });
});

app.patch("/api/v1/users/:id", (req, res) => {
  const user = users.find(
    item => item.id === Number(req.params.id)
  );

  if (!user) {
    return res.status(404).json({
      success: false,
      message: "User not found"
    });
  }

  Object.assign(user, req.body);

  res.status(200).json({
    success: true,
    data: user
  });
});

app.delete("/api/v1/users/:id", (req, res) => {
  const index = users.findIndex(
    item => item.id === Number(req.params.id)
  );

  if (index === -1) {
    return res.status(404).json({
      success: false,
      message: "User not found"
    });
  }

  users.splice(index, 1);

  res.status(204).send();
});

app.listen(3000, () => {
  console.log("API running on http://localhost:3000");
});
```

> This is a minimal demonstration, not a production-ready implementation. Add schema validation, authorization, database persistence, safe field allowlists, and centralized error handling before deployment.

## 📊 5. HTTP Status Codes

Status codes communicate the outcome of an HTTP request.

| Code | Meaning                | Common Usage                          |
| ---- | ---------------------- | ------------------------------------- |
| 200  | OK                     | Successful GET or update              |
| 201  | Created                | Resource created                      |
| 202  | Accepted               | Processing accepted asynchronously    |
| 204  | No Content             | Successful deletion or empty response |
| 301  | Moved Permanently      | Permanent redirect                    |
| 304  | Not Modified           | Conditional request                   |
| 400  | Bad Request            | Invalid request                       |
| 401  | Unauthorized           | Missing or invalid authentication     |
| 403  | Forbidden              | Insufficient permission               |
| 404  | Not Found              | Resource does not exist               |
| 405  | Method Not Allowed     | Unsupported method                    |
| 409  | Conflict               | Resource state conflict               |
| 415  | Unsupported Media Type | Unsupported request format            |
| 422  | Unprocessable Content  | Semantically invalid content          |
| 429  | Too Many Requests      | Rate limit exceeded                   |
| 500  | Internal Server Error  | Unexpected server failure             |
| 502  | Bad Gateway            | Invalid upstream response             |
| 503  | Service Unavailable    | Temporary service failure             |

## 📦 6. Standard API Response Design

### Successful response

```json
{
  "success": true,
  "message": "User retrieved successfully",
  "data": {
    "id": 101,
    "name": "Hazrat Ali",
    "email": "user@example.com"
  }
}
```

### Error response

```json
{
  "success": false,
  "error": {
    "code": "USER_NOT_FOUND",
    "message": "The requested user does not exist."
  }
}
```

### Validation response

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Request validation failed.",
    "details": [
      {
        "field": "email",
        "message": "A valid email address is required."
      }
    ]
  }
}
```

Establish one response contract for the API and document exceptions where necessary.

## 🔎 7. Filtering, Sorting, Searching & Pagination

Large collections should support query parameters.

### Filtering

```http
GET /api/v1/products?category=electronics
```

### Sorting

```http
GET /api/v1/products?sort_by=price&order=asc
```

### Searching

```http
GET /api/v1/products?search=laptop
```

### Pagination

```http
GET /api/v1/products?page=1&limit=20
```

### Example paginated response

```json
{
  "success": true,
  "data": [],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 150,
    "totalPages": 8
  }
}
```

Validate query parameters, enforce maximum page sizes, and use stable ordering for reliable pagination.

## 🔐 8. API Security & Best Practices

- Use HTTPS for all production API traffic.
- Validate and sanitize incoming data.
- Implement authentication and authorization.
- Apply role-based access control where appropriate.
- Use rate limiting and abuse protection.
- Avoid exposing internal database errors.
- Prevent SQL injection through parameterized queries.
- Apply strict CORS policies.
- Avoid sensitive information in URLs.
- Use secure token and session management.
- Apply request size limits and timeouts.
- Protect against mass assignment vulnerabilities.
- Avoid logging passwords, tokens, and secrets.
- Document authentication requirements for each endpoint.

## 🔄 9. API Versioning Strategies

Versioning helps APIs evolve without unexpectedly breaking existing clients.

### URI versioning

```http
/api/v1/users
/api/v2/users
```

### Header versioning

```http
Accept: application/vnd.example.v2+json
```

### Query parameter versioning

```http
/api/users?version=2
```

Choose a strategy, document it, and establish a clear deprecation policy.

## 🧪 10. API Testing Checklist

| Test Category  | What to Verify                          |
| -------------- | --------------------------------------- |
| Functional     | Correct endpoint behavior               |
| Validation     | Required fields and data types          |
| Authentication | Valid and invalid credentials           |
| Authorization  | Role and permission enforcement         |
| Boundary       | Minimum, maximum, and empty values      |
| Negative       | Invalid IDs and unsupported operations  |
| Integration    | API and database interaction            |
| Regression     | Existing behavior remains correct       |
| Performance    | Latency and throughput                  |
| Security       | Injection, access control, and exposure |

### Example API test using Pytest

Install:

```bash
pip install pytest requests
```

```python
import requests

BASE_URL = "http://127.0.0.1:8000"

def test_get_users():
    response = requests.get(
        f"{BASE_URL}/api/v1/users"
    )

    assert response.status_code == 200

    body = response.json()

    assert body["success"] is True
    assert isinstance(body["data"], list)


def test_get_missing_user():
    response = requests.get(
        f"{BASE_URL}/api/v1/users/999999"
    )

    assert response.status_code == 404
```

Run:

```bash
pytest -v
```

For reliable automated tests, use an isolated test database or test application instance and control test data rather than depending on shared development state.

## 🧰 11. Recommended API Engineering Tools

| Tool       | Purpose                            |
| ---------- | ---------------------------------- |
| Postman    | API development and manual testing |
| Insomnia   | HTTP request testing               |
| Swagger UI | Interactive API documentation      |
| OpenAPI    | API contract specification         |
| cURL       | Command-line HTTP requests         |
| Newman     | Postman collection automation      |
| Pytest     | Python testing                     |
| Jest       | JavaScript testing                 |
| Supertest  | Node.js API testing                |
| k6         | Performance and load testing       |
| OWASP ZAP  | Security testing                   |

## 📁 12. Recommended Repository Structure

```text
API-Endpoint-Design-HTTP-Method/
│
├── README.md
│
├── fundamentals/
│   ├── http-methods.md
│   ├── http-status-codes.md
│   └── rest-principles.md
│
├── endpoint-design/
│   ├── resource-modeling.md
│   ├── naming-conventions.md
│   ├── nested-resources.md
│   └── api-versioning.md
│
├── examples/
│   ├── python-fastapi/
│   └── nodejs-express/
│
├── request-response/
│   ├── request-validation.md
│   ├── response-standards.md
│   └── error-handling.md
│
├── security/
│   ├── authentication.md
│   ├── authorization.md
│   └── api-security.md
│
├── testing/
│   ├── functional-testing.md
│   ├── integration-testing.md
│   └── performance-testing.md
│
├── documentation/
│   └── openapi.yaml
│
└── projects/
    ├── user-management-api/
    ├── ecommerce-api/
    └── booking-api/
```

## 💡 13. Real-World API Design Projects

1. **User Management API** — Registration, profiles, roles, and permissions.
2. **E-commerce API** — Products, categories, carts, and orders.
3. **Banking API** — Accounts, transactions, and financial operations.
4. **Booking API** — Reservations, availability, and cancellations.
5. **Learning Management API** — Courses, students, lessons, and enrollments.
6. **Inventory API** — Products, stock levels, and warehouse operations.
7. **Healthcare API** — Patients, appointments, and medical records with appropriate privacy controls.
8. **Payment Integration API** — Payment intents, webhooks, and transaction tracking.

## 📈 14. Engineering Roadmap

- [ ] HTTP fundamentals and request-response lifecycle
- [ ] HTTP methods and status codes
- [ ] REST architectural constraints
- [ ] Resource modeling and URL conventions
- [ ] CRUD endpoint design
- [ ] Request and response validation
- [ ] Standardized error handling
- [ ] Filtering, sorting, and pagination
- [ ] API authentication and authorization
- [ ] API versioning and documentation
- [ ] Automated API testing
- [ ] API security and performance
- [ ] Production deployment and monitoring

## 📚 15. Official Learning Resources

- [MDN — HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP)
- [MDN — HTTP Request Methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [RFC 5789 — PATCH Method](https://www.rfc-editor.org/rfc/rfc5789)
- [Roy Fielding — REST Dissertation](https://www.ics.uci.edu/~fielding/pubs/dissertation/top.htm)
- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html)
- [OWASP API Security](https://owasp.org/www-project-api-security/)

## 🤝 Contributions

Contributions are welcome!

You can contribute by:

- Improving endpoint design examples.
- Adding HTTP method demonstrations.
- Documenting API design patterns.
- Adding practical backend implementations.
- Improving API testing examples.
- Sharing real-world API architecture patterns.

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Open a pull request with a clear explanation.

## 👨‍💻 Author

**Hazrat Ali**

Software Engineer | Full-Stack Developer | Backend Engineering Enthusiast | AI/ML Researcher

- GitHub: [@Hazrat-Ali9](https://github.com/Hazrat-Ali9)
- Portfolio: [hazratali.dev](https://hazratali.dev/)
- LinkedIn: [Hazrat Ali](https://www.linkedin.com/in/hazratali9/)

---

\<p align="center">
&#x20; \<strong>Design Better APIs. Build Reliable Systems. Engineer for Scale.\</strong>
\</p>

\<p align="center">
&#x20; ⭐ Star this repository if you find it useful!
\</p>

