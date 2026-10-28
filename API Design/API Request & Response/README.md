# API Design: Request/Response, Validation, Error Handling, Status Codes, Contracts & Versioning

A well-designed API is not just about choosing the correct HTTP method and URL. It must also define how clients send data, how servers respond, how invalid input is handled, which HTTP status codes are returned, and how API changes are managed over time.

This guide covers seven essential API Design topics with practical examples using REST APIs, JSON, Node.js, and Express.js.

## Table of Contents

### English Version

1. Request Body and Response Body Design
2. Consistent Response Structure
3. API Error Response Format
4. Input Validation and Schema Validation
5. HTTP Status Code Selection
6. API Contract and OpenAPI/Swagger
7. API Versioning and Backward Compatibility

### বাংলা সংস্করণ

1. Request Body ও Response Body Design
2. Consistent Response Structure
3. API Error Response Format
4. Input Validation ও Schema Validation
5. HTTP Status Code নির্বাচন
6. API Contract ও OpenAPI/Swagger
7. API Versioning ও Backward Compatibility

---

# Part 1: English Version

## 1. Request Body and Response Body Design

### 1.1 What Is Request Body Design?

Request Body Design defines the structure of the data a client sends to a server when creating or updating a resource.

For example, when a client registers a new user, it may send the user's name, email, and password to the server.

**Endpoint:** `POST /api/v1/users`

**Request Body:**

```json
{
  "name": "Rahim",
  "email": "rahim@example.com",
  "password": "SecurePass123!"
}
```

The server receives this JSON data, validates it, applies the business rules, and creates the user if the request is valid.

### 1.2 What Is Response Body Design?

Response Body Design defines the structure of the data the server returns to the client after processing a request.

**Response Body:**

```json
{
  "success": true,
  "message": "User created successfully",
  "data": {
    "id": "user_101",
    "name": "Rahim",
    "email": "rahim@example.com"
  }
}
```

The response includes the newly created user's ID, name, and email.

Notice that the password is not returned. Sensitive information should not be exposed in API responses.

### 1.3 Request Body vs Response Body

| Aspect | Request Body | Response Body |
|---|---|---|
| Purpose | Sends data to the server | Returns data to the client |
| Direction | Client → Server | Server → Client |
| Defined by | API input contract | API output contract |
| Example | User registration data | Created user information |
| Validation | Server validates input | Server controls exposed output |

### 1.4 Best Practices

- Use JSON consistently for request and response bodies when appropriate.
- Use meaningful and consistent field names, such as `firstName`, `email`, and `createdAt`.
- Accept only fields required by the operation.
- Never trust client-provided values without validation.
- Never return passwords, access tokens, internal secrets, or unnecessary sensitive data.
- Use appropriate data types: strings for names, numbers for quantities, booleans for flags, and arrays for collections.
- Distinguish between omitted fields and explicit `null` values when designing update operations.
- Document required and optional fields.
- Use pagination for large collections rather than returning unlimited records.

### 1.5 Example: Updating a User

**Endpoint:** `PATCH /api/v1/users/user_101`

**Request Body:**

```json
{
  "name": "Rahim Ahmed"
}
```

A `PATCH` request typically updates selected fields. A `PUT` request generally represents replacing the resource's current representation, although exact behavior depends on the API contract.

**Important:** The server must verify that the authenticated user is allowed to update the specified resource.

---

## 2. Consistent Response Structure

### 2.1 What Is a Consistent Response Structure?

A consistent response structure means that APIs follow predictable conventions for returning successful results.

For example, every successful API response may use the following structure:

```json
{
  "success": true,
  "message": "User fetched successfully",
  "data": {
    "id": "user_101",
    "name": "Rahim"
  }
}
```

Here:

- `success` indicates whether the operation succeeded.
- `message` provides a human-readable description.
- `data` contains the requested result.

A consistent structure reduces frontend complexity because developers can handle responses using the same conventions across different endpoints.

### 2.2 Example: List of Users

**Endpoint:** `GET /api/v1/users`

```json
{
  "success": true,
  "message": "Users fetched successfully",
  "data": [
    {
      "id": "user_101",
      "name": "Rahim"
    },
    {
      "id": "user_102",
      "name": "Karim"
    }
  ],
  "meta": {
    "page": 1,
    "limit": 10,
    "total": 2,
    "totalPages": 1
  }
}
```

The `meta` object contains pagination information. It is useful when an endpoint returns a collection of resources.

### 2.3 Recommended Response Conventions

| Field | Purpose |
|---|---|
| `success` | Indicates application-level success or failure |
| `message` | Provides a readable explanation |
| `data` | Contains the returned resource or result |
| `meta` | Contains pagination or other response metadata |
| `error` | Contains structured error information |

These fields are a design convention, not a mandatory REST standard. A project may choose another consistent structure.

### 2.4 Best Practices

- Use the same response conventions across the API.
- Keep response fields predictable.
- Include `meta` when pagination or other metadata is useful.
- Avoid returning unnecessary nested objects.
- Do not use HTTP `200 OK` for every situation simply because the response contains `"success": false`.
- Ensure that the HTTP status code and response body communicate compatible outcomes.
- Do not include `data` or `meta` in every response if they are not meaningful for that operation.

**Key Principle:** Consistency matters more than choosing one particular JSON envelope.

---

## 3. API Error Response Format

### 3.1 Why Is Error Response Design Important?

Errors are a normal part of API operation. A user may provide an invalid email, enter the wrong password, request a nonexistent resource, or attempt an operation without sufficient permission.

A well-designed API should return errors that are predictable, understandable, and safe.

### 3.2 Recommended Error Response

**Scenario:** A user requests a nonexistent user.

**Endpoint:** `GET /api/v1/users/user_999`

**HTTP Status:** `404 Not Found`

```json
{
  "success": false,
  "error": {
    "code": "USER_NOT_FOUND",
    "message": "The requested user does not exist."
  }
}
```

Here:

- `success` indicates that the operation failed.
- `error.code` is a stable machine-readable identifier.
- `error.message` explains the problem in human-readable language.

### 3.3 Validation Error Example

**Scenario:** The client sends an invalid email address.

**HTTP Status:** `400 Bad Request`

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The request contains invalid fields.",
    "details": [
      {
        "field": "email",
        "message": "Enter a valid email address."
      },
      {
        "field": "password",
        "message": "Password must contain at least 8 characters."
      }
    ]
  }
}
```

The `details` array allows the frontend to identify which fields need correction.

For larger applications, a project may standardize this structure further, including field paths and error categories.

### 3.4 Recommended Error Codes

| Error Code | Meaning | Typical HTTP Status |
|---|---|---|
| `VALIDATION_ERROR` | Input validation failed | `400` |
| `UNAUTHENTICATED` | Authentication is missing or invalid | `401` |
| `FORBIDDEN` | The caller lacks permission | `403` |
| `USER_NOT_FOUND` | Requested user does not exist | `404` |
| `RESOURCE_CONFLICT` | Request conflicts with the current resource state | `409` |
| `RATE_LIMIT_EXCEEDED` | Too many requests | `429` |
| `INTERNAL_SERVER_ERROR` | Unexpected server failure | `500` |

The correct status code depends on the specific failure and the API contract.

### 3.5 Best Practices

- Use stable error codes that clients can handle programmatically.
- Keep error messages clear and actionable.
- Return field-level details for validation failures when useful.
- Never expose stack traces, database credentials, internal secrets, or sensitive implementation details.
- Log detailed diagnostic information on the server.
- Keep the public error response separate from internal logs.
- Avoid leaking whether an account exists in authentication flows when that information could enable account enumeration.
- Document the error responses clients can expect.

---

## 4. Input Validation and Schema Validation

### 4.1 What Is Input Validation?

Input validation checks whether client-provided data meets the API's expected requirements before the application processes it.

For example, when registering a user, the server may check that:

- The name is not empty.
- The email has a valid format.
- The password meets the minimum length requirement.
- Unexpected fields are rejected or handled according to the API contract.

**Never trust client-side validation alone.** A client can bypass frontend checks and send requests directly to the server.

### 4.2 What Is Schema Validation?

Schema validation defines the expected structure, data types, constraints, and optional or required fields of an input object.

For example:

```text
User Registration Schema
|
|-- name: string, required
|
|-- email: valid email, required
|
|-- password: string, minimum 8 characters, required
```

### 4.3 Popular Validation Libraries in Node.js

| Library | Purpose |
|---|---|
| Zod | Type-friendly schema validation |
| Joi | Schema-based validation |
| express-validator | Express middleware for validating request data |

Choose a library based on the project's requirements and existing stack.

### 4.4 Practical Example Using Zod

Install the required packages:

```bash
npm install zod express
```

Create a validation schema:

```javascript
import { z } from "zod";

export const registerUserSchema = z.object({
  name: z.string().trim().min(2).max(100),

  email: z
    .string()
    .trim()
    .email(),

  password: z
    .string()
    .min(8)
    .max(128)
});
```

Validate the request in an Express route:

```javascript
import express from "express";
import { registerUserSchema } from "./schemas/user.schema.js";

const app = express();

app.use(express.json());

app.post("/api/v1/users", async (req, res, next) => {
  try {
    const result = registerUserSchema.safeParse(req.body);

    if (!result.success) {
      return res.status(400).json({
        success: false,
        error: {
          code: "VALIDATION_ERROR",
          message: "The request contains invalid fields.",
          details: result.error.issues.map((issue) => ({
            field: issue.path.join("."),
            message: issue.message
          }))
        }
      });
    }

    const { name, email, password } = result.data;

    // Continue with business logic.
    // Hash the password before storing it.
    // Check business constraints and create the user.

    return res.status(201).json({
      success: true,
      message: "User data validated successfully",
      data: {
        name,
        email
      }
    });
  } catch (error) {
    next(error);
  }
});
```

This example demonstrates validation and response formatting. A production registration endpoint must also implement password hashing, duplicate-account handling, persistence, and centralized error handling. It must never store plaintext passwords.

### 4.5 Validation vs Business Rule Validation

These are related but different concepts.

**Input validation:**

- Is the email correctly formatted?
- Is the quantity an integer?
- Is the required field present?

**Business rule validation:**

- Is the email already registered?
- Is the requested seat still available?
- Is the account allowed to perform this operation?
- Has the booking deadline passed?

A value can be structurally valid but still violate a business rule.

### 4.6 Best Practices

- Validate request bodies, query parameters, and route parameters.
- Validate data on the server, even if the frontend also validates it.
- Reject unexpected fields when strict input contracts are required.
- Apply size limits to request bodies.
- Normalize data where appropriate, such as trimming whitespace.
- Do not rely on validation alone for authorization or database integrity.
- Use database constraints for invariants that must remain true under concurrent requests.
- Never trust client-provided prices, roles, ownership, or payment status without server-side verification.

---

## 5. HTTP Status Code Selection

### 5.1 What Are HTTP Status Codes?

HTTP status codes communicate the outcome of an HTTP request.

Selecting the correct status code helps clients determine whether a request succeeded, needs correction, requires authentication, or failed because of a server-side problem.

### 5.2 Important HTTP Status Codes

| Status Code | Name | When to Use |
|---|---|---|
| `200 OK` | OK | Request succeeded and a response body is returned |
| `201 Created` | Created | A new resource was successfully created |
| `202 Accepted` | Accepted | Request was accepted for asynchronous processing |
| `204 No Content` | No Content | Request succeeded and no response body is returned |
| `400 Bad Request` | Bad Request | Request is malformed or violates input requirements |
| `401 Unauthorized` | Unauthorized | Authentication is missing or invalid |
| `403 Forbidden` | Forbidden | Authenticated caller is not allowed to perform the operation |
| `404 Not Found` | Not Found | Requested resource does not exist or is not exposed to the caller |
| `405 Method Not Allowed` | Method Not Allowed | HTTP method is unsupported for the target resource |
| `409 Conflict` | Conflict | Request conflicts with the resource's current state |
| `415 Unsupported Media Type` | Unsupported Media Type | Request content type is unsupported |
| `422 Unprocessable Content` | Unprocessable Content | Content is syntactically valid but cannot be processed under the API's semantic rules |
| `429 Too Many Requests` | Too Many Requests | Client exceeded a rate limit |
| `500 Internal Server Error` | Internal Server Error | Unexpected server-side failure |
| `502 Bad Gateway` | Bad Gateway | Gateway received an invalid response from an upstream server |
| `503 Service Unavailable` | Service Unavailable | Service is temporarily unable to handle the request |
| `504 Gateway Timeout` | Gateway Timeout | Gateway did not receive an upstream response in time |

`400` and `422` can both be valid for validation-related failures. Choose a clear convention and document it.

### 5.3 Example: User Registration

**Request:**

```http
POST /api/v1/users
Content-Type: application/json
```

```json
{
  "name": "Rahim",
  "email": "rahim@example.com",
  "password": "SecurePass123!"
}
```

**Successful response:**

```http
HTTP/1.1 201 Created
```

```json
{
  "success": true,
  "message": "User created successfully",
  "data": {
    "id": "user_101",
    "name": "Rahim",
    "email": "rahim@example.com"
  }
}
```

**Invalid request response:**

```http
HTTP/1.1 400 Bad Request
```

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "A valid email address is required."
  }
}
```

### 5.4 Important Distinctions

- `401` means valid authentication has not been established.
- `403` means the caller is not permitted to perform the requested action.
- `404` means the requested resource is unavailable or not found.
- `409` is appropriate when the request conflicts with the current state, such as trying to reserve an already-booked seat.
- `500` should be reserved for unexpected server failures, not ordinary validation errors.

**Key Principle:** The HTTP status code describes the request outcome; the response body provides additional details.

---

## 6. API Contract and OpenAPI/Swagger

### 6.1 What Is an API Contract?

An API Contract defines how a client and server communicate.

It specifies:

- Endpoint paths and HTTP methods.
- Path parameters, query parameters, and request headers.
- Request body schemas.
- Successful response structures.
- Error response structures.
- Authentication and authorization requirements.
- HTTP status codes.
- Validation constraints and relevant business expectations.

A clear API contract allows frontend and backend teams to work independently while agreeing on the same interface.

### 6.2 What Is OpenAPI?

OpenAPI is a specification for describing HTTP APIs in a machine-readable format, commonly YAML or JSON.

Swagger is a related ecosystem of tools. Swagger UI can render an OpenAPI document as interactive API documentation.

OpenAPI can support documentation generation, client generation, contract review, and API testing workflows.

### 6.3 Example OpenAPI Specification

The following is a minimal OpenAPI 3.0 example for a user registration endpoint.

```yaml
openapi: 3.0.3

info:
  title: User API
  version: 1.0.0
  description: API for user registration

servers:
  - url: http://localhost:3000

paths:
  /api/v1/users:
    post:
      summary: Create a user
      operationId: createUser

      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required:
                - name
                - email
                - password
              properties:
                name:
                  type: string
                  minLength: 2
                  maxLength: 100
                email:
                  type: string
                  format: email
                password:
                  type: string
                  minLength: 8
                  maxLength: 128

      responses:
        "201":
          description: User created successfully
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
                    example: true
                  message:
                    type: string
                    example: User created successfully
                  data:
                    type: object
                    properties:
                      id:
                        type: string
                      name:
                        type: string
                      email:
                        type: string
                        format: email

        "400":
          description: Invalid request
        "409":
          description: User already exists
        "500":
          description: Unexpected server error
```

This specification documents the endpoint. It does not automatically implement the route or guarantee that the server follows the contract. The implementation and specification must be kept aligned.

### 6.4 Setting Up Swagger UI in Express

Install the packages:

```bash
npm install swagger-ui-express yaml
```

Save the OpenAPI specification in `openapi.yaml`.

Load it in your Express application:

```javascript
import express from "express";
import swaggerUi from "swagger-ui-express";
import fs from "node:fs";
import YAML from "yaml";

const app = express();

const openApiDocument = YAML.parse(
  fs.readFileSync("./openapi.yaml", "utf8")
);

app.use(
  "/api-docs",
  swaggerUi.serve,
  swaggerUi.setup(openApiDocument)
);

app.listen(3000, () => {
  console.log("Server running on port 3000");
});
```

Open the following URL in your browser:

```text
http://localhost:3000/api-docs
```

The exact file path and module configuration may vary depending on your project setup.

### 6.5 Benefits of an API Contract

- Frontend developers know what data to send and expect.
- Backend developers have a clear implementation target.
- API documentation becomes easier to maintain.
- Testing can verify request and response behavior.
- Breaking changes can be identified before deployment.
- Client SDKs and test artifacts can be generated from the specification.

**Best Practice:** Treat the API specification as a maintained contract, not merely documentation written after implementation.

---

## 7. API Versioning and Backward Compatibility

### 7.1 What Is API Versioning?

API versioning allows an API to evolve while managing the impact of changes on existing clients.

Suppose a mobile application uses:

```text
GET /api/v1/users
```

Later, the API introduces a significantly different response structure. If the change breaks existing clients, the team may introduce:

```text
GET /api/v2/users
```

The old version can continue operating during a planned migration period.

### 7.2 Common API Versioning Strategies

| Strategy | Example | Description |
|---|---|---|
| URL versioning | `/api/v1/users` | Version is part of the URL path |
| Header versioning | `API-Version: 2` | Version is specified in a request header |
| Media type versioning | `Accept: application/vnd.example.v2+json` | Version is expressed through content negotiation |

URL versioning is straightforward and widely used. Header and media type versioning are also valid options.

Choose one strategy and apply it consistently.

### 7.3 What Is Backward Compatibility?

Backward compatibility means that a new API implementation continues to support existing clients that rely on the previously documented behavior.

For example, suppose version 1 returns:

```json
{
  "id": "user_101",
  "name": "Rahim"
}
```

Adding a new optional field may be backward-compatible:

```json
{
  "id": "user_101",
  "name": "Rahim",
  "phone": null
}
```

However, this change is not automatically safe for every client. Some clients use strict schemas and reject unknown fields. Compatibility must be evaluated against actual client expectations.

### 7.4 Potentially Breaking Changes

The following changes may break existing clients:

- Removing an existing response field.
- Renaming a field.
- Changing a field's data type.
- Changing an endpoint's meaning.
- Making an optional request field required.
- Changing authentication requirements.
- Changing pagination semantics or error behavior in an incompatible way.

### 7.5 A Safe API Evolution Strategy

1. Define and document the existing API contract.
2. Identify whether a proposed change is backward-compatible.
3. Prefer additive changes when possible.
4. Introduce a new version for significant breaking changes when necessary.
5. Publish a migration guide for affected clients.
6. Monitor usage of older versions.
7. Communicate deprecation timelines clearly.
8. Remove an old version only after the migration policy and support commitments permit it.

### 7.6 Deprecation Example

An API response or documentation may indicate that an older endpoint is scheduled for retirement.

```http
Deprecation: true
Sunset: Wed, 30 Jun 2027 23:59:59 GMT
```

These headers are illustrative. Use them according to the applicable HTTP specifications and your API's deprecation policy.

**Key Principle:** Versioning manages incompatible interface changes; backward compatibility reduces unnecessary disruption for existing clients.

---

## 8. Final API Design Checklist

Before implementing or releasing an API, verify the following:

- [ ] Request and response schemas are clearly defined.
- [ ] Field names and data types are consistent.
- [ ] Required and optional fields are documented.
- [ ] Sensitive fields are excluded from responses.
- [ ] Input validation runs on the server.
- [ ] Business rules are enforced independently of schema validation.
- [ ] Success and error response conventions are documented.
- [ ] HTTP status codes match the actual outcome.
- [ ] Authentication and authorization requirements are specified.
- [ ] OpenAPI documentation matches the implementation.
- [ ] API versioning and deprecation policies are defined.
- [ ] Tests cover successful requests, validation failures, authorization failures, and resource conflicts.

## 9. Learning Order

For practical API Design mastery, study these topics in the following order:

1. Request and Response Schema Design
2. Consistent Response Structure
3. Error Handling and Error Codes
4. Input Validation with Zod
5. HTTP Status Code Selection
6. OpenAPI Specification and Swagger UI
7. API Versioning and Backward Compatibility

After studying the concepts, implement a small User API with registration, login, profile retrieval, and profile updates. Document its contract and test both successful and unsuccessful requests.

---

# Part 2: বাংলা সংস্করণ

## ১. Request Body ও Response Body Design

### ১.১ Request Body Design কী?

Request Body Design হলো ক্লায়েন্ট সার্ভারে কোন ডেটা পাঠাবে, সেই ডেটার structure, field, data type এবং validation requirement নির্ধারণ করা।

ধরুন, একজন ব্যবহারকারী নতুন অ্যাকাউন্ট তৈরি করতে চান। Frontend থেকে সার্ভারে তাঁর নাম, ইমেইল এবং পাসওয়ার্ড পাঠাতে হবে।

**Endpoint:** `POST /api/v1/users`

**Request Body:**

```json
{
  "name": "Rahim",
  "email": "rahim@example.com",
  "password": "SecurePass123!"
}
```

সার্ভার এই JSON ডেটা গ্রহণ করবে, validation করবে, business rules যাচাই করবে এবং সবকিছু সঠিক হলে নতুন user তৈরি করবে।

### ১.২ Response Body Design কী?

Response Body Design হলো সার্ভার কোনো request process করার পর ক্লায়েন্টকে কী ডেটা এবং কোন structure-এ ফেরত দেবে, তা নির্ধারণ করা।

**Response Body:**

```json
{
  "success": true,
  "message": "User created successfully",
  "data": {
    "id": "user_101",
    "name": "Rahim",
    "email": "rahim@example.com"
  }
}
```

এখানে নতুন user-এর ID, নাম ও ইমেইল ফেরত দেওয়া হচ্ছে।

লক্ষ করুন, password response-এ পাঠানো হয়নি। API response-এ password, internal secret বা অপ্রয়োজনীয় sensitive information প্রকাশ করা উচিত নয়।

### ১.৩ Request Body বনাম Response Body

| বিষয় | Request Body | Response Body |
|---|---|---|
| কাজ | সার্ভারে ডেটা পাঠানো | ক্লায়েন্টকে ডেটা ফেরত দেওয়া |
| ডেটার দিক | Client → Server | Server → Client |
| মূল উদ্দেশ্য | Input নির্ধারণ | Output নির্ধারণ |
| উদাহরণ | User registration data | Created user information |
| Validation | সার্ভার input যাচাই করে | সার্ভার নির্ধারণ করে কোন output প্রকাশ করবে |

### ১.৪ Best Practices

- উপযুক্ত ক্ষেত্রে request ও response body-তে JSON ব্যবহার করুন।
- `firstName`, `email`, `createdAt`-এর মতো অর্থবহ ও consistent field name ব্যবহার করুন।
- যে operation-এর জন্য যতটুকু ডেটা প্রয়োজন, শুধু ততটুকুই গ্রহণ করুন।
- Client থেকে আসা ডেটা validation ছাড়া বিশ্বাস করবেন না।
- Password বা sensitive information response-এ পাঠাবেন না।
- সঠিক data type ব্যবহার করুন—নামের জন্য string, quantity-এর জন্য number এবং collection-এর জন্য array।
- Update operation-এ কোনো field বাদ দেওয়া এবং `null` পাঠানোর মধ্যে পার্থক্য নির্ধারণ করুন।
- কোন field required এবং কোনটি optional, তা document করুন।
- বড় collection ফেরত দেওয়ার ক্ষেত্রে pagination ব্যবহার করুন।

### ১.৫ উদাহরণ: User Update

**Endpoint:** `PATCH /api/v1/users/user_101`

**Request Body:**

```json
{
  "name": "Rahim Ahmed"
}
```

সাধারণত `PATCH` দিয়ে নির্দিষ্ট কিছু field update করা হয়। অন্যদিকে, `PUT` সাধারণত resource-এর বর্তমান representation প্রতিস্থাপনের জন্য ব্যবহৃত হয়। তবে সুনির্দিষ্ট আচরণ API contract-এ নির্ধারণ করতে হবে।

**গুরুত্বপূর্ণ:** যে user authenticated অবস্থায় request পাঠিয়েছে, সে নির্দিষ্ট resource update করার অনুমতি রাখে কি না, তা সার্ভারকে যাচাই করতে হবে।

---

## ২. Consistent Response Structure

### ২.১ Consistent Response Structure কী?

Consistent Response Structure মানে পুরো API-তে response দেওয়ার জন্য একটি নির্দিষ্ট ও predictable convention অনুসরণ করা।

উদাহরণ:

```json
{
  "success": true,
  "message": "User fetched successfully",
  "data": {
    "id": "user_101",
    "name": "Rahim"
  }
}
```

এখানে:

- `success`: operation সফল হয়েছে কি না বোঝায়।
- `message`: response সম্পর্কে সংক্ষিপ্ত তথ্য দেয়।
- `data`: প্রয়োজনীয় resource বা result ধারণ করে।

সব endpoint-এ একই convention থাকলে frontend developer-দের response handle করা সহজ হয়।

### ২.২ একাধিক User ফেরত দেওয়ার উদাহরণ

**Endpoint:** `GET /api/v1/users`

```json
{
  "success": true,
  "message": "Users fetched successfully",
  "data": [
    {
      "id": "user_101",
      "name": "Rahim"
    },
    {
      "id": "user_102",
      "name": "Karim"
    }
  ],
  "meta": {
    "page": 1,
    "limit": 10,
    "total": 2,
    "totalPages": 1
  }
}
```

এখানে `meta` object-এ pagination-এর তথ্য রাখা হয়েছে। বড় collection-এর ক্ষেত্রে এটি বিশেষভাবে কার্যকর।

### ২.৩ Recommended Response Fields

| Field | কাজ |
|---|---|
| `success` | Application-level success বা failure নির্দেশ করে |
| `message` | সহজ ভাষায় ফলাফল ব্যাখ্যা করে |
| `data` | মূল resource বা result ধারণ করে |
| `meta` | Pagination বা অতিরিক্ত metadata ধারণ করে |
| `error` | Structured error information ধারণ করে |

এই field-গুলো একটি প্রচলিত design convention; এগুলো REST-এর বাধ্যতামূলক নিয়ম নয়। আপনার project অন্য consistent structure-ও ব্যবহার করতে পারে।

### ২.৪ Best Practices

- সব endpoint-এ একই response convention অনুসরণ করুন।
- Response field-গুলো predictable রাখুন।
- Pagination প্রয়োজন হলে `meta` ব্যবহার করুন।
- অপ্রয়োজনীয় nested object এড়িয়ে চলুন।
- প্রতিটি response-এ `"success": false` পাঠিয়ে HTTP `200 OK` ব্যবহার করবেন না।
- HTTP status code এবং response body যেন পরস্পরের সঙ্গে সামঞ্জস্যপূর্ণ হয়।
- কোনো operation-এ প্রয়োজন না হলে জোর করে `data` বা `meta` যোগ করবেন না।

**মূলনীতি:** নির্দিষ্ট JSON structure বেছে নেওয়ার চেয়ে পুরো API-তে consistency বজায় রাখা বেশি গুরুত্বপূর্ণ।

---

## ৩. API Error Response Format

### ৩.১ Error Response Design কেন গুরুত্বপূর্ণ?

API ব্যবহার করার সময় বিভিন্ন ধরনের error ঘটতে পারে। যেমন:

- ভুল ইমেইল দেওয়া।
- ভুল পাসওয়ার্ড দেওয়া।
- এমন user খোঁজা, যিনি database-এ নেই।
- অনুমতি ছাড়া কোনো operation করার চেষ্টা করা।

একটি ভালো API-তে error response এমন হতে হবে, যাতে frontend বুঝতে পারে কী সমস্যা হয়েছে এবং কীভাবে তা handle করতে হবে।

### ৩.২ Standard Error Response

**পরিস্থিতি:** Client এমন একটি user খুঁজছে, যিনি database-এ নেই।

**Endpoint:** `GET /api/v1/users/user_999`

**HTTP Status:** `404 Not Found`

```json
{
  "success": false,
  "error": {
    "code": "USER_NOT_FOUND",
    "message": "The requested user does not exist."
  }
}
```

এখানে:

- `success`: operation ব্যর্থ হয়েছে বোঝায়।
- `error.code`: error-এর নির্দিষ্ট machine-readable identifier।
- `error.message`: error সম্পর্কে সহজ ভাষায় ব্যাখ্যা।

### ৩.৩ Validation Error-এর উদাহরণ

**পরিস্থিতি:** Client ভুল email format পাঠিয়েছে।

**HTTP Status:** `400 Bad Request`

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The request contains invalid fields.",
    "details": [
      {
        "field": "email",
        "message": "Enter a valid email address."
      },
      {
        "field": "password",
        "message": "Password must contain at least 8 characters."
      }
    ]
  }
}
```

`details` array ব্যবহার করার ফলে frontend বুঝতে পারে কোন field-এ সমস্যা রয়েছে।

### ৩.৪ গুরুত্বপূর্ণ Error Codes

| Error Code | অর্থ | সাধারণ HTTP Status |
|---|---|---|
| `VALIDATION_ERROR` | Input validation ব্যর্থ | `400` |
| `UNAUTHENTICATED` | Authentication নেই বা invalid | `401` |
| `FORBIDDEN` | প্রয়োজনীয় permission নেই | `403` |
| `USER_NOT_FOUND` | User পাওয়া যায়নি | `404` |
| `RESOURCE_CONFLICT` | Resource-এর বর্তমান অবস্থার সঙ্গে request-এর conflict | `409` |
| `RATE_LIMIT_EXCEEDED` | অতিরিক্ত request পাঠানো হয়েছে | `429` |
| `INTERNAL_SERVER_ERROR` | অপ্রত্যাশিত server failure | `500` |

কোন status code ব্যবহার করবেন, তা error-এর প্রকৃতি এবং API contract-এর ওপর নির্ভর করবে।

### ৩.৫ Best Practices

- প্রতিটি error-এর জন্য stable ও unique code ব্যবহার করুন।
- Error message পরিষ্কার এবং প্রয়োজনে actionable রাখুন।
- Validation failure হলে প্রয়োজন অনুযায়ী field-level details দিন।
- Stack trace, database credentials, internal secrets বা implementation details প্রকাশ করবেন না।
- বিস্তারিত diagnostic information server log-এ রাখুন।
- Public error response এবং internal log আলাদা রাখুন।
- Authentication flow-তে এমন তথ্য প্রকাশ করা এড়িয়ে চলুন, যা ব্যবহার করে কেউ কোনো account আছে কি না অনুমান করতে পারে।
- API documentation-এ সম্ভাব্য error response উল্লেখ করুন।

---

## ৪. Input Validation ও Schema Validation

### ৪.১ Input Validation কী?

Input Validation হলো client থেকে আসা ডেটা সার্ভারের নির্ধারিত শর্ত পূরণ করে কি না, তা যাচাই করা।

ধরুন, user registration-এর সময় সার্ভারকে যাচাই করতে হবে:

- নাম খালি কি না।
- ইমেইলের format সঠিক কি না।
- পাসওয়ার্ড নির্ধারিত minimum length পূরণ করে কি না।
- অপ্রত্যাশিত field পাঠানো হয়েছে কি না।

**শুধু frontend validation-এর ওপর নির্ভর করা যাবে না।** Client-side validation bypass করে সরাসরি server-এ request পাঠানো সম্ভব।

### ৪.২ Schema Validation কী?

Schema Validation দিয়ে input object-এর expected structure, data type, required field, optional field এবং অন্যান্য constraint নির্ধারণ করা হয়।

উদাহরণ:

```text
User Registration Schema
|
|-- name: string, required
|
|-- email: valid email, required
|
|-- password: string, minimum 8 characters, required
```

### ৪.৩ Node.js-এর জনপ্রিয় Validation Library

| Library | কাজ |
|---|---|
| Zod | Type-friendly schema validation |
| Joi | Schema-based validation |
| express-validator | Express middleware দিয়ে request validation |

Project-এর প্রয়োজন এবং existing technology stack অনুযায়ী library নির্বাচন করতে হবে।

### ৪.৪ Zod দিয়ে Practical Example

প্রথমে package install করুন:

```bash
npm install zod express
```

একটি validation schema তৈরি করুন:

```javascript
import { z } from "zod";

export const registerUserSchema = z.object({
  name: z.string().trim().min(2).max(100),

  email: z
    .string()
    .trim()
    .email(),

  password: z
    .string()
    .min(8)
    .max(128)
});
```

Express route-এ validation করুন:

```javascript
import express from "express";
import { registerUserSchema } from "./schemas/user.schema.js";

const app = express();

app.use(express.json());

app.post("/api/v1/users", async (req, res, next) => {
  try {
    const result = registerUserSchema.safeParse(req.body);

    if (!result.success) {
      return res.status(400).json({
        success: false,
        error: {
          code: "VALIDATION_ERROR",
          message: "The request contains invalid fields.",
          details: result.error.issues.map((issue) => ({
            field: issue.path.join("."),
            message: issue.message
          }))
        }
      });
    }

    const { name, email, password } = result.data;

    // Continue with business logic.
    // Hash the password before storing it.
    // Check business constraints and create the user.

    return res.status(201).json({
      success: true,
      message: "User data validated successfully",
      data: {
        name,
        email
      }
    });
  } catch (error) {
    next(error);
  }
});
```

এই উদাহরণে validation এবং response structure দেখানো হয়েছে। Production registration endpoint-এ password hashing, duplicate account handling, database persistence এবং centralized error handling-ও implement করতে হবে। কখনো plaintext password database-এ সংরক্ষণ করা যাবে না।

### ৪.৫ Input Validation বনাম Business Rule Validation

দুটি বিষয় সম্পর্কিত হলেও এক নয়।

**Input Validation:**

- Email format সঠিক কি না?
- Quantity integer কি না?
- Required field পাঠানো হয়েছে কি না?

**Business Rule Validation:**

- এই email দিয়ে আগে account তৈরি হয়েছে কি না?
- নির্দিষ্ট train seat এখনো available কি না?
- User-এর operation করার permission আছে কি না?
- Booking deadline পার হয়ে গেছে কি না?

কোনো ডেটা schema অনুযায়ী valid হলেও business rule ভঙ্গ করতে পারে।

### ৪.৬ Best Practices

- Request body, query parameter এবং route parameter validate করুন।
- Frontend validation থাকলেও server-side validation বাধ্যতামূলক রাখুন।
- Strict input contract প্রয়োজন হলে অপ্রত্যাশিত field reject করুন।
- Request body-এর size limit নির্ধারণ করুন।
- প্রয়োজন অনুযায়ী whitespace trim করার মতো normalization করুন।
- Validation-কে authorization বা database integrity-এর বিকল্প হিসেবে ব্যবহার করবেন না।
- Concurrent request-এর মধ্যেও যে invariant ঠিক থাকতে হবে, তার জন্য database constraint ব্যবহার করুন।
- Client থেকে পাঠানো price, role, ownership বা payment status যাচাই ছাড়া বিশ্বাস করবেন না।

---

## ৫. HTTP Status Code নির্বাচন

### ৫.১ HTTP Status Code কী?

HTTP Status Code দিয়ে server একটি request-এর ফলাফল সম্পর্কে client-কে জানায়।

সঠিক status code ব্যবহার করলে client বুঝতে পারে request সফল হয়েছে, input সংশোধন করতে হবে, authentication প্রয়োজন, নাকি server-side সমস্যা হয়েছে।

### ৫.২ গুরুত্বপূর্ণ HTTP Status Codes

| Status Code | নাম | কখন ব্যবহার করবেন |
|---|---|---|
| `200 OK` | OK | Request সফল এবং response body ফেরত দেওয়া হচ্ছে |
| `201 Created` | Created | নতুন resource সফলভাবে তৈরি হয়েছে |
| `202 Accepted` | Accepted | Asynchronous processing-এর জন্য request গ্রহণ করা হয়েছে |
| `204 No Content` | No Content | Request সফল, কিন্তু response body নেই |
| `400 Bad Request` | Bad Request | Request malformed বা input requirement পূরণ করেনি |
| `401 Unauthorized` | Unauthorized | Authentication নেই বা invalid |
| `403 Forbidden` | Forbidden | Caller-এর operation করার অনুমতি নেই |
| `404 Not Found` | Not Found | Resource পাওয়া যায়নি বা caller-এর কাছে প্রকাশ করা হচ্ছে না |
| `405 Method Not Allowed` | Method Not Allowed | Resource-এর জন্য HTTP method সমর্থিত নয় |
| `409 Conflict` | Conflict | Request resource-এর বর্তমান অবস্থার সঙ্গে conflict করছে |
| `415 Unsupported Media Type` | Unsupported Media Type | Request-এর content type সমর্থিত নয় |
| `422 Unprocessable Content` | Unprocessable Content | Request syntax সঠিক, কিন্তু semantic requirement অনুযায়ী process করা যাচ্ছে না |
| `429 Too Many Requests` | Too Many Requests | Client rate limit অতিক্রম করেছে |
| `500 Internal Server Error` | Internal Server Error | অপ্রত্যাশিত server-side failure |
| `502 Bad Gateway` | Bad Gateway | Gateway upstream server থেকে invalid response পেয়েছে |
| `503 Service Unavailable` | Service Unavailable | Service সাময়িকভাবে request handle করতে পারছে না |
| `504 Gateway Timeout` | Gateway Timeout | Gateway নির্ধারিত সময়ের মধ্যে upstream response পায়নি |

Validation error-এর ক্ষেত্রে `400` এবং `422`—দুটিই ব্যবহার করা যেতে পারে। একটি convention বেছে নিয়ে documentation-এ পরিষ্কারভাবে উল্লেখ করুন।

### ৫.৩ User Registration-এর উদাহরণ

**Request:**

```http
POST /api/v1/users
Content-Type: application/json
```

```json
{
  "name": "Rahim",
  "email": "rahim@example.com",
  "password": "SecurePass123!"
}
```

**সফল Response:**

```http
HTTP/1.1 201 Created
```

```json
{
  "success": true,
  "message": "User created successfully",
  "data": {
    "id": "user_101",
    "name": "Rahim",
    "email": "rahim@example.com"
  }
}
```

**Invalid Request Response:**

```http
HTTP/1.1 400 Bad Request
```

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "A valid email address is required."
  }
}
```

### ৫.৪ গুরুত্বপূর্ণ পার্থক্য

- `401`: Valid authentication প্রতিষ্ঠিত হয়নি।
- `403`: Caller authenticated হলেও operation করার অনুমতি নেই।
- `404`: Resource পাওয়া যায়নি বা প্রকাশ করা হচ্ছে না।
- `409`: Request resource-এর বর্তমান অবস্থার সঙ্গে conflict করছে। যেমন, ইতোমধ্যে বুক করা seat আবার reserve করার চেষ্টা।
- `500`: অপ্রত্যাশিত server failure-এর জন্য। সাধারণ validation error-এর জন্য নয়।

**মূলনীতি:** HTTP status code request-এর ফলাফল বোঝায়; response body অতিরিক্ত বিস্তারিত তথ্য দেয়।

---

## ৬. API Contract ও OpenAPI/Swagger

### ৬.১ API Contract কী?

API Contract হলো client এবং server-এর মধ্যে যোগাযোগের নিয়ম ও কাঠামো নির্ধারণকারী specification।

এতে সাধারণত থাকে:

- Endpoint path এবং HTTP method।
- Path parameter, query parameter এবং request header।
- Request body schema।
- Successful response structure।
- Error response structure।
- Authentication ও authorization requirement।
- HTTP status code।
- Validation constraint এবং প্রয়োজনীয় business expectation।

API contract পরিষ্কার থাকলে frontend ও backend team একই interface অনুসরণ করে আলাদাভাবে কাজ করতে পারে।

### ৬.২ OpenAPI কী?

OpenAPI হলো HTTP API বর্ণনা করার একটি specification, যা সাধারণত YAML বা JSON format-এ লেখা হয়।

Swagger হলো এর সঙ্গে সম্পর্কিত tool ecosystem। Swagger UI ব্যবহার করে OpenAPI document-কে interactive API documentation হিসেবে দেখা ও পরীক্ষা করা যায়।

OpenAPI ব্যবহার করে documentation তৈরি, client code generation, contract review এবং API testing workflow সহজ করা যায়।

### ৬.৩ OpenAPI Specification-এর উদাহরণ

নিচে user registration endpoint-এর জন্য একটি minimal OpenAPI 3.0 specification দেওয়া হলো।

```yaml
openapi: 3.0.3

info:
  title: User API
  version: 1.0.0
  description: API for user registration

servers:
  - url: http://localhost:3000

paths:
  /api/v1/users:
    post:
      summary: Create a user
      operationId: createUser

      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required:
                - name
                - email
                - password
              properties:
                name:
                  type: string
                  minLength: 2
                  maxLength: 100
                email:
                  type: string
                  format: email
                password:
                  type: string
                  minLength: 8
                  maxLength: 128

      responses:
        "201":
          description: User created successfully
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
                    example: true
                  message:
                    type: string
                    example: User created successfully
                  data:
                    type: object
                    properties:
                      id:
                        type: string
                      name:
                        type: string
                      email:
                        type: string
                        format: email

        "400":
          description: Invalid request
        "409":
          description: User already exists
        "500":
          description: Unexpected server error
```

এই specification endpoint-এর contract document করে। এটি নিজে থেকে Express route implement করে না বা server contract মেনে চলছে—এমন নিশ্চয়তা দেয় না। Implementation এবং specification নিয়মিত মিলিয়ে রাখতে হবে।

### ৬.৪ Express-এ Swagger UI Setup

প্রথমে package install করুন:

```bash
npm install swagger-ui-express yaml
```

OpenAPI specification-টি `openapi.yaml` ফাইলে সংরক্ষণ করুন।

Express application-এ সেটি load করুন:

```javascript
import express from "express";
import swaggerUi from "swagger-ui-express";
import fs from "node:fs";
import YAML from "yaml";

const app = express();

const openApiDocument = YAML.parse(
  fs.readFileSync("./openapi.yaml", "utf8")
);

app.use(
  "/api-docs",
  swaggerUi.serve,
  swaggerUi.setup(openApiDocument)
);

app.listen(3000, () => {
  console.log("Server running on port 3000");
});
```

Browser-এ খুলুন:

```text
http://localhost:3000/api-docs
```

Project-এর setup অনুযায়ী file path এবং module configuration পরিবর্তন করতে হতে পারে।

### ৬.৫ API Contract-এর সুবিধা

- Frontend developer জানেন কী ডেটা পাঠাতে হবে এবং কী response পাবেন।
- Backend developer-এর implementation target পরিষ্কার থাকে।
- API documentation maintain করা সহজ হয়।
- Request ও response behavior test করা যায়।
- Deployment-এর আগে breaking change শনাক্ত করা যায়।
- Specification থেকে client SDK এবং test artifact তৈরি করা যায়।

**Best Practice:** API specification-কে শুধু implementation-এর পর লেখা documentation হিসেবে নয়, বরং নিয়মিত maintain করা contract হিসেবে বিবেচনা করুন।

---

## ৭. API Versioning ও Backward Compatibility

### ৭.১ API Versioning কী?

API Versioning হলো পুরোনো client-দের জন্য বিদ্যমান API আচরণ পরিচালনা করে API-তে পরিবর্তন আনার একটি পদ্ধতি।

ধরুন, একটি mobile application ব্যবহার করছে:

```text
GET /api/v1/users
```

পরবর্তীতে response structure-এ বড় পরিবর্তন আনা হলো। এই পরিবর্তনের ফলে পুরোনো client কাজ না করলে নতুন version তৈরি করা যেতে পারে:

```text
GET /api/v2/users
```

এতে পুরোনো version ব্যবহারকারী client-দের migration-এর জন্য সময় দেওয়া সম্ভব হয়।

### ৭.২ API Versioning-এর প্রচলিত পদ্ধতি

| পদ্ধতি | উদাহরণ | ব্যাখ্যা |
|---|---|---|
| URL Versioning | `/api/v1/users` | URL path-এর মধ্যে version থাকে |
| Header Versioning | `API-Version: 2` | Request header-এর মাধ্যমে version নির্ধারিত হয় |
| Media Type Versioning | `Accept: application/vnd.example.v2+json` | Content negotiation-এর মাধ্যমে version নির্ধারিত হয় |

URL versioning সহজ এবং বহুল ব্যবহৃত। Header ও media type versioning-ও বৈধ পদ্ধতি।

একটি পদ্ধতি নির্বাচন করে পুরো API-তে consistentভাবে ব্যবহার করুন।

### ৭.৩ Backward Compatibility কী?

Backward Compatibility মানে নতুন implementation-এ পরিবর্তন আনার পরও পুরোনো client যেন পূর্বের documented behavior অনুযায়ী কাজ করতে পারে।

ধরুন, Version 1-এর response:

```json
{
  "id": "user_101",
  "name": "Rahim"
}
```

একটি নতুন optional field যোগ করা হলো:

```json
{
  "id": "user_101",
  "name": "Rahim",
  "phone": null
}
```

এটি অনেক ক্ষেত্রে backward-compatible হতে পারে। তবে সব client-এর জন্য নিরাপদ হবে—এমন নিশ্চয়তা নেই। কিছু client strict schema ব্যবহার করে এবং নতুন field গ্রহণ করতে পারে না। তাই বাস্তব client behavior বিবেচনা করে compatibility যাচাই করতে হবে।

### ৭.৪ যেসব পরিবর্তনে Breaking Change হতে পারে

- Response থেকে পুরোনো field মুছে ফেলা।
- Field-এর নাম পরিবর্তন করা।
- Field-এর data type পরিবর্তন করা।
- Endpoint-এর অর্থ বা behavior পরিবর্তন করা।
- Optional request field-কে required করা।
- Authentication requirement পরিবর্তন করা।
- Pagination বা error behavior এমনভাবে পরিবর্তন করা, যাতে পুরোনো client আর কাজ না করে।

### ৭.৫ নিরাপদ API Evolution Strategy

১. বর্তমান API contract নির্ধারণ ও document করুন।

২. পরিবর্তনটি backward-compatible কি না যাচাই করুন।

৩. সম্ভব হলে additive change করুন, অর্থাৎ পুরোনো field না সরিয়ে নতুন field যোগ করুন।

৪. বড় breaking change-এর ক্ষেত্রে প্রয়োজন অনুযায়ী নতুন API version তৈরি করুন।

৫. প্রভাবিত client-দের জন্য migration guide তৈরি করুন।

৬. পুরোনো version কতটা ব্যবহার হচ্ছে তা monitor করুন।

৭. Deprecation timeline স্পষ্টভাবে জানান।

৮. Migration policy ও support commitment অনুমতি না দেওয়া পর্যন্ত পুরোনো version বন্ধ করবেন না।

### ৭.৬ Deprecation-এর উদাহরণ

পুরোনো endpoint বন্ধ করার পরিকল্পনা থাকলে API response বা documentation-এ deprecation সম্পর্কে জানানো যেতে পারে।

```http
Deprecation: true
Sunset: Wed, 30 Jun 2027 23:59:59 GMT
```

এগুলো উদাহরণস্বরূপ দেওয়া হয়েছে। প্রযোজ্য HTTP specification এবং API-এর deprecation policy অনুযায়ী header ব্যবহার করতে হবে।

**মূলনীতি:** Versioning incompatible interface change পরিচালনা করে; Backward Compatibility পুরোনো client-দের অপ্রয়োজনীয় সমস্যা থেকে রক্ষা করে।

---

## ৮. Final API Design Checklist

API implement বা release করার আগে নিচের বিষয়গুলো যাচাই করুন:

- [ ] Request ও response schema পরিষ্কারভাবে নির্ধারণ করা হয়েছে।
- [ ] Field name এবং data type consistent।
- [ ] Required ও optional field document করা হয়েছে।
- [ ] Sensitive information response থেকে বাদ দেওয়া হয়েছে।
- [ ] Server-side input validation implement করা হয়েছে।
- [ ] Business rule validation schema validation থেকে আলাদাভাবে প্রয়োগ করা হয়েছে।
- [ ] Success ও error response convention document করা হয়েছে।
- [ ] HTTP status code সঠিকভাবে নির্বাচন করা হয়েছে।
- [ ] Authentication ও authorization requirement নির্ধারণ করা হয়েছে।
- [ ] OpenAPI documentation implementation-এর সঙ্গে সামঞ্জস্যপূর্ণ।
- [ ] Versioning ও deprecation policy নির্ধারণ করা হয়েছে।
- [ ] Successful request, validation failure, authorization failure এবং resource conflict-এর test লেখা হয়েছে।

## ৯. শেখার সঠিক ক্রম

API Design ভালোভাবে আয়ত্ত করতে নিচের ক্রমে পড়ুন:

১. Request ও Response Schema Design

২. Consistent Response Structure

৩. Error Handling ও Error Codes

৪. Zod দিয়ে Input Validation

৫. HTTP Status Code Selection

৬. OpenAPI Specification ও Swagger UI

৭. API Versioning ও Backward Compatibility

সবশেষে registration, login, profile retrieval এবং profile update-সহ একটি ছোট User API implement করুন। এর API contract document করুন এবং successful ও unsuccessful—দুই ধরনের request test করুন।

এই practice শেষ হলে একই design principle ব্যবহার করে Train Booking API, E-commerce API অথবা Ride Booking API design করার চেষ্টা করুন।