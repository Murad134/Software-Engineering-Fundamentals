# API Design Fundamentals — Complete Learning Guide

A structured learning guide for understanding API fundamentals, HTTP communication, REST principles, request–response lifecycle, and practical API design.

This document is divided into two parts:

- **Part 1:** English Version
- **Part 2:** Bangla Version

---

# Part 1: English Version

## 1. API, Web API, and REST API

### 1.1 What Is an API?

**API (Application Programming Interface)** is a defined interface that allows two software components or systems to communicate and exchange information according to established rules.

An API specifies how a client can request an operation, what information it must provide, and what kind of response it can receive.

**Real-World Example: Restaurant**

Imagine that you visit a restaurant to order food.

- **Client:** You, who place the order.
- **API:** The waiter, who communicates your order to the kitchen and brings the result back.
- **Server:** The kitchen, which processes the order.
- **Response:** The prepared food delivered to your table.

The waiter represents the communication interface between you and the kitchen.

In software, a frontend application can request user information from a backend API without directly accessing the database.

### 1.2 What Is a Web API?

A **Web API** is an interface that enables software applications to communicate over web-based protocols, commonly HTTP or HTTPS.

For example, a React application can request user information from a Node.js backend.

**Request:**

```http
GET /api/users/42
```

**Response:**

```json
{
  "id": 42,
  "name": "Rohim",
  "email": "rohim@example.com"
}
```

Here, the frontend sends an HTTP request, and the backend returns the requested user information.

### 1.3 What Is a REST API?

**REST (Representational State Transfer)** is an architectural style for designing networked applications. A REST API follows REST constraints to expose and manipulate resources through a uniform interface.

Important REST constraints include:

- **Client–Server:** Separates client responsibilities from server responsibilities.
- **Statelessness:** Each request contains the information necessary to process it without depending on client session state stored from previous requests.
- **Cacheability:** Responses explicitly indicate whether they can be cached.
- **Uniform Interface:** Provides a consistent way to identify and interact with resources.
- **Layered System:** Allows intermediaries, such as gateways and proxies, without requiring the client to understand the internal architecture.
- **Code on Demand (Optional):** A server may optionally provide executable code to a client.

**Example:**

```http
GET    /api/users
GET    /api/users/42
POST   /api/users
PATCH  /api/users/42
DELETE /api/users/42
```

In this example:

- `/api/users` represents the user collection.
- `/api/users/42` represents a specific user resource.

**Key Takeaway:** Every REST API is a type of Web API, but not every Web API is a REST API. GraphQL and RPC-based APIs are alternative approaches to API design.

---

## 2. Client–Server Architecture and Request–Response Lifecycle

### 2.1 Client–Server Architecture

Client–Server Architecture separates an application's responsibilities between the client and the server.

**Client**

The client initiates requests and presents the results to the user.

Examples:

- React application
- Web browser
- Android or iOS application

**Server**

The server receives requests, validates input, executes business logic, interacts with databases or external services when necessary, and returns responses.

**Database**

The database stores and retrieves application data according to the server's requirements.

### 2.2 Request–Response Lifecycle

Consider a user logging into an application.

```text
User
  |
  v
React Frontend
  |
  | POST /api/auth/login
  | Email + Password
  v
Backend API
  |
  v
Validate Request
  |
  v
Verify Credentials
  |
  v
Database
  |
  | User Information
  v
Backend API
  |
  | HTTP Response + Status Code
  v
React Frontend
  |
  v
Display Result
```

### 2.3 Step-by-Step Explanation

1. **User Action:** The user enters an email address and password.
2. **Request Creation:** The frontend creates an HTTP request.
3. **Network Transmission:** The request travels to the backend server.
4. **Request Validation:** The server validates required fields, data types, and input formats.
5. **Business Logic Execution:** The server verifies the user's credentials.
6. **Database Interaction:** The server queries the database when necessary.
7. **Response Generation:** The server generates an appropriate HTTP status code and response body.
8. **Client Processing:** The frontend processes the response and updates the user interface.

### 2.4 Important Concepts

- **Request:** Information sent by the client to the server.
- **Response:** Information returned by the server to the client.
- **Latency:** The time required for a request and its associated processing to produce a response.
- **Timeout:** A limit on how long a client or server waits for an operation.
- **Error Handling:** The process of managing failed requests and unexpected conditions.

**Key Takeaway:** Not every request requires a database query. A response may come from a cache, and some endpoints may perform operations without accessing a database.

---

## 3. HTTP Methods and CRUD Operations

HTTP methods communicate the intended operation that a client wants to perform on a resource.

CRUD stands for:

- **Create**
- **Read**
- **Update**
- **Delete**

### 3.1 Common HTTP Methods

| Method | Purpose | Example |
|---|---|---|
| `GET` | Retrieve a resource | `GET /api/users/42` |
| `POST` | Create a resource or perform an operation | `POST /api/users` |
| `PUT` | Create or replace a resource at a known target URI, depending on the API contract | `PUT /api/users/42` |
| `PATCH` | Apply a partial modification | `PATCH /api/users/42` |
| `DELETE` | Remove a resource | `DELETE /api/users/42` |

### 3.2 GET — Retrieve Data

**Request:**

```http
GET /api/users/42
```

**Response:**

```json
{
  "id": 42,
  "name": "Rohim",
  "email": "rohim@example.com"
}
```

GET is intended for retrieving information and should not change the application's resource state.

### 3.3 POST — Create a Resource

**Request:**

```http
POST /api/users
Content-Type: application/json
```

```json
{
  "name": "Karim",
  "email": "karim@example.com",
  "password": "StrongPassword123"
}
```

**Response:**

```http
201 Created
```

```json
{
  "id": 43,
  "name": "Karim",
  "email": "karim@example.com"
}
```

The server should never return the user's plaintext password.

### 3.4 PUT — Replace a Resource

**Request:**

```http
PUT /api/users/42
Content-Type: application/json
```

```json
{
  "name": "Rohim Ahmed",
  "email": "rohim.ahmed@example.com"
}
```

PUT generally replaces the target resource's representation. The API contract should define the required fields and replacement behavior.

### 3.5 PATCH — Partially Update a Resource

**Request:**

```http
PATCH /api/users/42
Content-Type: application/json
```

```json
{
  "name": "Rohim Ahmed"
}
```

Only the specified field is updated, assuming the API defines this partial-update behavior.

### 3.6 DELETE — Remove a Resource

**Request:**

```http
DELETE /api/users/42
```

**Possible successful response:**

```http
204 No Content
```

A `204` response does not contain a response body.

### 3.7 Safe and Idempotent Methods

**Safe Method:** A method is safe when its intended operation does not modify the server's resource state.

**Idempotent Method:** A method is idempotent when repeating the same request produces the same intended final server state as performing it once.

| Method | Safe | Idempotent |
|---|---|---|
| `GET` | Yes | Yes |
| `POST` | No | Not guaranteed |
| `PUT` | No | Yes |
| `PATCH` | Not necessarily | Not guaranteed |
| `DELETE` | No | Yes |

**Example:**

A DELETE request may return `204` the first time and `404` the next time. It can still be idempotent because the resource remains deleted.

**Key Takeaway:** Choose HTTP methods according to the operation's semantics, not simply according to the frontend action.

---

## 4. HTTP Status Codes

HTTP status codes indicate the outcome of an HTTP request.

### 4.1 Status Code Categories

| Category | Meaning |
|---|---|
| `1xx` | Informational |
| `2xx` | Successful |
| `3xx` | Redirection |
| `4xx` | Client Error |
| `5xx` | Server Error |

### 4.2 Common Success Codes

| Code | Meaning | Example |
|---|---|---|
| `200 OK` | Request completed successfully | Retrieve user data |
| `201 Created` | Resource created successfully | Register a user |
| `202 Accepted` | Request accepted for processing | Submit a background job |
| `204 No Content` | Successful response without a body | Delete a resource |

### 4.3 Common Redirection Codes

| Code | Meaning | Example |
|---|---|---|
| `301 Moved Permanently` | Resource permanently moved | Permanent URL migration |
| `302 Found` | Temporary redirection | Temporary redirect |
| `304 Not Modified` | Cached representation remains usable | Conditional GET |

### 4.4 Common Client Error Codes

| Code | Meaning | Example |
|---|---|---|
| `400 Bad Request` | Invalid request | Malformed JSON |
| `401 Unauthorized` | Authentication is missing or invalid | Missing or invalid access token |
| `403 Forbidden` | Access is not permitted | Insufficient permission |
| `404 Not Found` | Resource does not exist or is unavailable | Unknown user ID |
| `405 Method Not Allowed` | HTTP method is not supported for the target resource | Unsupported method |
| `409 Conflict` | Request conflicts with the current resource state | Duplicate booking |
| `422 Unprocessable Content` | Request is syntactically valid but cannot be processed | Business validation failure |
| `429 Too Many Requests` | Rate limit exceeded | Too many requests |

### 4.5 Common Server Error Codes

| Code | Meaning | Example |
|---|---|---|
| `500 Internal Server Error` | Unexpected server-side failure | Unhandled exception |
| `502 Bad Gateway` | Gateway received an invalid upstream response | Upstream service failure |
| `503 Service Unavailable` | Service temporarily cannot handle requests | Overload or maintenance |
| `504 Gateway Timeout` | Gateway did not receive a timely upstream response | Upstream timeout |

### 4.6 Choosing the Appropriate Status Code

Consider a train booking API:

- Missing required input: `400 Bad Request`
- Missing or invalid authentication: `401 Unauthorized`
- Authenticated user lacks permission: `403 Forbidden`
- Requested booking does not exist: `404 Not Found`
- Seat reservation conflicts with an existing booking: `409 Conflict`
- Booking created successfully: `201 Created`
- Unexpected internal failure: `500 Internal Server Error`

**Important:** Status codes should reflect the actual outcome. Do not return `200 OK` for every request regardless of success or failure.

---

## 5. HTTP Headers, Path Parameters, Query Parameters, and Request Body

HTTP requests contain different components that serve different purposes.

### 5.1 HTTP Headers

Headers carry metadata about the request or response.

**Example:**

```http
GET /api/users/42 HTTP/1.1
Host: api.example.com
Authorization: Bearer <access_token>
Accept: application/json
```

Common headers:

| Header | Purpose |
|---|---|
| `Authorization` | Carries authentication credentials |
| `Content-Type` | Identifies the media type of the message body |
| `Accept` | Specifies acceptable response media types |
| `Cache-Control` | Defines caching directives |
| `User-Agent` | Identifies the client software |

### 5.2 Path Parameters

Path parameters identify a specific resource or nested resource.

**Example:**

```http
GET /api/users/42
```

Here, `42` identifies the user.

Another example:

```http
GET /api/trips/105/seats
```

Here, `105` identifies the trip.

**Use Path Parameters When:** The request targets a specific resource.

### 5.3 Query Parameters

Query parameters commonly support filtering, sorting, searching, and pagination.

**Example:**

```http
GET /api/products?category=electronics&sort=price&page=2&limit=10
```

- `category=electronics` — Filter by category.
- `sort=price` — Sort by price.
- `page=2` — Request the second page.
- `limit=10` — Return up to 10 items per page.

Another example:

```http
GET /api/trains?from=Dhaka&to=Jashore&date=2026-11-01
```

This request searches for trains according to the specified route and date.

### 5.4 Request Body

The request body carries data required for creating or updating resources.

**Example:**

```http
POST /api/users
Content-Type: application/json
```

```json
{
  "name": "Rohim",
  "email": "rohim@example.com",
  "password": "StrongPassword123"
}
```

Sensitive information can be sent in the request body, but HTTPS is necessary to protect data in transit. A request body is not automatically secure simply because the information is not in the URL.

### 5.5 Comparison

| Component | Primary Purpose | Example |
|---|---|---|
| Headers | Metadata and authentication | `Authorization: Bearer ...` |
| Path Parameters | Identify a resource | `/api/users/42` |
| Query Parameters | Filtering and pagination | `/api/users?page=2` |
| Request Body | Provide input data | `{"name":"Rohim"}` |

**Design Rule:** Use path parameters to identify resources, query parameters to refine collections, headers for metadata, and the request body for operation data.

---

## 6. JSON, Content-Type, and Accept Headers

### 6.1 What Is JSON?

**JSON (JavaScript Object Notation)** is a lightweight data-interchange format used to exchange structured information between applications.

**Example:**

```json
{
  "id": 1,
  "name": "Tanvir",
  "role": "Developer",
  "isActive": true,
  "skills": ["JavaScript", "React", "Node.js"]
}
```

JSON supports:

- Strings
- Numbers
- Booleans
- Null values
- Arrays
- Objects

JSON object keys and string values must use double quotes. JSON does not allow comments or trailing commas.

### 6.2 Content-Type Header

The `Content-Type` header specifies the media type of the message body.

**Example:**

```http
POST /api/users
Content-Type: application/json
```

This tells the server that the request body is JSON.

Common media types:

| Content-Type | Purpose |
|---|---|
| `application/json` | JSON data |
| `application/x-www-form-urlencoded` | URL-encoded form data |
| `multipart/form-data` | File uploads and form fields |
| `text/plain` | Plain text |

### 6.3 Accept Header

The `Accept` header indicates which response media types the client can accept.

**Example:**

```http
GET /api/users
Accept: application/json
```

The client indicates that it can accept a JSON response.

### 6.4 Content-Type vs. Accept

| Header | Meaning | Usage |
|---|---|---|
| `Content-Type` | What type of data does the body contain? | Request or response |
| `Accept` | Which response media types can the client accept? | Client request |

**Remember:**

- `Content-Type` = What type of data am I sending?
- `Accept` = What type of response can I accept?

---

## 7. Practical API Design: Train Ticket Booking System

Consider a system that allows users to search for trains and book seats.

The first step is to identify the required business operations. Then define the resources, endpoints, request formats, response formats, and failure cases.

### 7.1 API Endpoint Design

| Method | Endpoint | Purpose | Typical Success Status |
|---|---|---|---|
| `POST` | `/api/auth/register` | Register a user | `201 Created` |
| `POST` | `/api/auth/login` | Authenticate a user | `200 OK` |
| `GET` | `/api/trains` | Search trains | `200 OK` |
| `GET` | `/api/trips/:tripId/seats` | Check seat availability | `200 OK` |
| `POST` | `/api/bookings` | Create a booking | `201 Created` |
| `GET` | `/api/bookings/:bookingId` | Retrieve booking details | `200 OK` |
| `POST` | `/api/bookings/:bookingId/cancel` | Request booking cancellation | `200 OK` |
| `POST` | `/api/payments/webhook` | Receive payment provider events | `200 OK` |

These are example endpoints and typical success responses. Actual endpoint design and status codes depend on the system requirements and API contract.

### 7.2 Example: Search for Trains

**Request:**

```http
GET /api/trains?from=Dhaka&to=Jashore&date=2026-11-01
Accept: application/json
```

**Response:**

```http
200 OK
Content-Type: application/json
```

```json
{
  "data": [
    {
      "id": "train_101",
      "name": "Example Express",
      "departureStation": "Dhaka",
      "arrivalStation": "Jashore",
      "departureTime": "08:00:00"
    }
  ]
}
```

### 7.3 Example: Create a Booking

**Request:**

```http
POST /api/bookings
Authorization: Bearer <access_token>
Content-Type: application/json
Accept: application/json
```

```json
{
  "tripId": "trip_101",
  "seatNumbers": ["A1", "A2"]
}
```

**Response:**

```http
201 Created
Content-Type: application/json
```

```json
{
  "id": "booking_501",
  "status": "PENDING",
  "tripId": "trip_101",
  "seatNumbers": ["A1", "A2"]
}
```

### 7.4 Important Design Considerations

- **Authentication:** Identify the user from the authenticated identity instead of trusting a client-provided user ID.
- **Validation:** Validate input on the server.
- **Concurrency:** Prevent the same seat from being assigned to multiple users through simultaneous booking requests.
- **Idempotency:** Consider idempotency keys to handle duplicate booking submissions safely.
- **Consistency:** Define booking, seat reservation, and payment state transitions explicitly.
- **Security:** Never expose passwords, private tokens, or unnecessary sensitive information.
- **Error Handling:** Return meaningful status codes and consistent error responses.

**Key Takeaway:** A well-designed API must define not only the successful request flow but also invalid input, duplicate requests, permission failures, concurrent operations, and external service failures.

---

## 8. API Design Learning Checklist

After understanding these fundamentals, study the following topics in sequence.

### Foundation

- [ ] API and REST Fundamentals
- [ ] Resource Naming and URL Design
- [ ] HTTP Methods and Idempotency
- [ ] HTTP Status Codes
- [ ] Request and Response Design
- [ ] JSON and HTTP Headers

### API Design

- [ ] Functional Requirements and Business Operations
- [ ] Resource Modeling
- [ ] Request Validation
- [ ] Standardized Error Responses
- [ ] Filtering, Sorting, Searching, and Pagination
- [ ] API Versioning
- [ ] OpenAPI and Swagger Documentation

### Security and Reliability

- [ ] Authentication and Authorization
- [ ] JWT and Access Token Handling
- [ ] Rate Limiting and Throttling
- [ ] API Security and OWASP API Security Risks
- [ ] Caching and Conditional Requests
- [ ] Idempotency Keys and Retry Handling
- [ ] Timeouts and Failure Handling

### Advanced API Design

- [ ] Transactions and Concurrency
- [ ] Race Conditions
- [ ] Webhooks and Signature Verification
- [ ] Asynchronous APIs and Background Jobs
- [ ] API Testing and Contract Testing
- [ ] Backward Compatibility
- [ ] API Gateway and Microservices Communication

---

## 9. Key Takeaways

1. An API provides a defined interface for communication between software components.
2. A Web API commonly uses HTTP or HTTPS to exchange information.
3. REST is an architectural style based on specific constraints.
4. HTTP methods express the intended operation on a resource.
5. Idempotency is important for reliable retries and distributed operations.
6. HTTP status codes communicate the outcome of a request.
7. Path parameters identify resources, while query parameters refine collection requests.
8. Headers carry metadata, and request bodies carry operation data.
9. `Content-Type` describes the body format, while `Accept` specifies acceptable response formats.
10. Production-ready API design requires validation, authentication, authorization, error handling, concurrency control, and consistent resource state management.

---

# Part 2: বাংলা Version

## ১. API, Web API এবং REST API

### ১.১ API কী?

**API (Application Programming Interface)** হলো একটি নির্ধারিত interface, যার মাধ্যমে দুটি software component বা system নির্দিষ্ট নিয়ম অনুসরণ করে একে অপরের সঙ্গে যোগাযোগ এবং data আদান-প্রদান করতে পারে।

API নির্ধারণ করে client কীভাবে একটি operation-এর request পাঠাবে, কী information দিতে হবে এবং কী ধরনের response পেতে পারে।

**বাস্তব উদাহরণ: Restaurant**

ধরো, তুমি একটি restaurant-এ খাবার অর্ডার করতে গেলে।

- **Client:** তুমি, যে খাবার অর্ডার করছ।
- **API:** Waiter, যে তোমার order kitchen-এ পৌঁছে দেয় এবং ফলাফল ফিরিয়ে আনে।
- **Server:** Kitchen, যেখানে order process করা হয়।
- **Response:** তৈরি খাবার, যা তোমার টেবিলে পরিবেশন করা হয়।

এই উদাহরণে waiter তোমার এবং kitchen-এর মধ্যে communication interface হিসেবে কাজ করে।

Software-এর ক্ষেত্রে frontend application backend API-এর মাধ্যমে user information সংগ্রহ করতে পারে, database-এ সরাসরি access না করেই।

### ১.২ Web API কী?

**Web API** হলো এমন একটি interface, যার মাধ্যমে software application সাধারণত HTTP বা HTTPS protocol ব্যবহার করে যোগাযোগ করে।

উদাহরণস্বরূপ, একটি React application Node.js backend থেকে user information সংগ্রহ করতে পারে।

**Request:**

```http
GET /api/users/42
```

**Response:**

```json
{
  "id": 42,
  "name": "Rohim",
  "email": "rohim@example.com"
}
```

এখানে frontend একটি HTTP request পাঠায় এবং backend প্রয়োজনীয় user information ফেরত দেয়।

### ১.৩ REST API কী?

**REST (Representational State Transfer)** হলো networked application design করার একটি architectural style। REST constraints অনুসরণ করে resource expose এবং manipulate করার জন্য তৈরি API-কে REST API বলা হয়।

REST-এর গুরুত্বপূর্ণ constraints:

- **Client–Server:** Client এবং server-এর দায়িত্ব আলাদা থাকে।
- **Statelessness:** প্রতিটি request process করার জন্য প্রয়োজনীয় information request থেকে পাওয়া যায়; server আগের request-এর client session state-এর ওপর নির্ভর করে না।
- **Cacheability:** Response cache করা যাবে কি না, তা স্পষ্টভাবে নির্দেশ করা হয়।
- **Uniform Interface:** Resource identify এবং access করার জন্য consistent interface থাকে।
- **Layered System:** Gateway এবং proxy-এর মতো intermediary ব্যবহার করা যায়, client-কে internal architecture জানতে হয় না।
- **Code on Demand (Optional):** Server চাইলে client-কে executable code দিতে পারে।

**উদাহরণ:**

```http
GET    /api/users
GET    /api/users/42
POST   /api/users
PATCH  /api/users/42
DELETE /api/users/42
```

এখানে:

- `/api/users` হলো user collection।
- `/api/users/42` হলো নির্দিষ্ট একটি user resource।

**মূল বিষয়:** প্রতিটি REST API-ই এক ধরনের Web API, কিন্তু প্রতিটি Web API REST API নয়। GraphQL এবং RPC-based API হলো API design-এর বিকল্প পদ্ধতি।

---

## ২. Client–Server Architecture এবং Request–Response Lifecycle

### ২.১ Client–Server Architecture

Client–Server Architecture-এ application-এর দায়িত্ব client এবং server-এর মধ্যে ভাগ করা থাকে।

**Client**

Client request পাঠায় এবং ফলাফল user-এর কাছে display করে।

উদাহরণ:

- React application
- Web browser
- Android বা iOS application

**Server**

Server request গ্রহণ করে, input validation করে, business logic execute করে এবং প্রয়োজন হলে database বা external service-এর সঙ্গে যোগাযোগ করে response ফেরত দেয়।

**Database**

Database application-এর প্রয়োজনীয় data সংরক্ষণ এবং retrieve করে।

### ২.২ Request–Response Lifecycle

ধরো, একজন user application-এ login করতে চায়।

```text
User
  |
  v
React Frontend
  |
  | POST /api/auth/login
  | Email + Password
  v
Backend API
  |
  v
Validate Request
  |
  v
Verify Credentials
  |
  v
Database
  |
  | User Information
  v
Backend API
  |
  | HTTP Response + Status Code
  v
React Frontend
  |
  v
Display Result
```

### ২.৩ ধাপে ধাপে ব্যাখ্যা

1. **User Action:** User login form-এ email এবং password দেয়।
2. **Request Creation:** Frontend একটি HTTP request তৈরি করে।
3. **Network Transmission:** Request network-এর মাধ্যমে backend server-এ পৌঁছায়।
4. **Request Validation:** Server required fields, data types এবং input format যাচাই করে।
5. **Business Logic Execution:** Server user-এর credentials যাচাই করে।
6. **Database Interaction:** প্রয়োজন হলে server database query করে।
7. **Response Generation:** Server উপযুক্ত HTTP status code এবং response body তৈরি করে।
8. **Client Processing:** Frontend response process করে এবং user interface update করে।

### ২.৪ গুরুত্বপূর্ণ Concepts

- **Request:** Client থেকে server-এ পাঠানো information।
- **Response:** Server থেকে client-এ ফেরত আসা information।
- **Latency:** Request এবং তার processing-এর মাধ্যমে response পেতে যে সময় লাগে।
- **Timeout:** কোনো operation-এর জন্য client বা server সর্বোচ্চ যতক্ষণ অপেক্ষা করবে।
- **Error Handling:** Failed request এবং unexpected condition পরিচালনা করার প্রক্রিয়া।

**মূল বিষয়:** প্রতিটি request-এর জন্য database query প্রয়োজন হয় না। Response cache থেকে আসতে পারে, আবার কিছু endpoint database access ছাড়াই কাজ করতে পারে।

---

## ৩. HTTP Methods এবং CRUD Operations

HTTP methods client কোন operation execute করতে চায়, তা server-কে নির্দেশ করে।

CRUD-এর পূর্ণরূপ:

- **Create:** নতুন data তৈরি করা
- **Read:** Data পড়া বা সংগ্রহ করা
- **Update:** Data পরিবর্তন করা
- **Delete:** Data মুছে ফেলা

### ৩.১ Common HTTP Methods

| Method | কাজ | উদাহরণ |
|---|---|---|
| `GET` | Resource retrieve করা | `GET /api/users/42` |
| `POST` | Resource তৈরি বা operation execute করা | `POST /api/users` |
| `PUT` | API contract অনুযায়ী নির্দিষ্ট URI-তে resource তৈরি বা replace করা | `PUT /api/users/42` |
| `PATCH` | Resource-এর আংশিক পরিবর্তন করা | `PATCH /api/users/42` |
| `DELETE` | Resource মুছে ফেলা | `DELETE /api/users/42` |

### ৩.২ GET — Data Retrieve করা

**Request:**

```http
GET /api/users/42
```

**Response:**

```json
{
  "id": 42,
  "name": "Rohim",
  "email": "rohim@example.com"
}
```

GET method information retrieve করার জন্য ব্যবহৃত হয়। এর উদ্দেশ্য server-এর resource state পরিবর্তন করা নয়।

### ৩.৩ POST — Resource তৈরি করা

**Request:**

```http
POST /api/users
Content-Type: application/json
```

```json
{
  "name": "Karim",
  "email": "karim@example.com",
  "password": "StrongPassword123"
}
```

**Response:**

```http
201 Created
```

```json
{
  "id": 43,
  "name": "Karim",
  "email": "karim@example.com"
}
```

Server কখনো user-এর plaintext password response-এ ফেরত দেবে না।

### ৩.৪ PUT — Resource Replace করা

**Request:**

```http
PUT /api/users/42
Content-Type: application/json
```

```json
{
  "name": "Rohim Ahmed",
  "email": "rohim.ahmed@example.com"
}
```

PUT সাধারণত target resource-এর representation replace করে। API contract-এ required fields এবং replacement behavior স্পষ্টভাবে উল্লেখ করতে হবে।

### ৩.৫ PATCH — Resource আংশিক Update করা

**Request:**

```http
PATCH /api/users/42
Content-Type: application/json
```

```json
{
  "name": "Rohim Ahmed"
}
```

API-তে এভাবে partial update নির্ধারিত থাকলে শুধু উল্লেখ করা field-টি update হবে।

### ৩.৬ DELETE — Resource মুছে ফেলা

**Request:**

```http
DELETE /api/users/42
```

**সম্ভাব্য successful response:**

```http
204 No Content
```

`204` response-এ response body থাকে না।

### ৩.৭ Safe এবং Idempotent Methods

**Safe Method:** যে method-এর intended operation server-এর resource state পরিবর্তন করে না।

**Idempotent Method:** একই request একাধিকবার execute করলেও server-এর intended final state একই থাকে।

| Method | Safe | Idempotent |
|---|---|---|
| `GET` | Yes | Yes |
| `POST` | No | নিশ্চিত নয় |
| `PUT` | No | Yes |
| `PATCH` | সবসময় নয় | নিশ্চিত নয় |
| `DELETE` | No | Yes |

**উদাহরণ:**

একটি DELETE request প্রথমবার `204` এবং পরেরবার `404` return করতে পারে। তবুও resource deleted থাকলে operation-টি idempotent হতে পারে।

**মূল বিষয়:** শুধু frontend-এর action দেখে HTTP method নির্বাচন করবে না; operation-এর প্রকৃত semantics অনুযায়ী method নির্বাচন করবে।

---

## ৪. HTTP Status Codes

HTTP status code একটি HTTP request-এর ফলাফল নির্দেশ করে।

### ৪.১ Status Code Categories

| Category | অর্থ |
|---|---|
| `1xx` | Informational |
| `2xx` | Successful |
| `3xx` | Redirection |
| `4xx` | Client Error |
| `5xx` | Server Error |

### ৪.২ Common Success Codes

| Code | অর্থ | উদাহরণ |
|---|---|---|
| `200 OK` | Request সফলভাবে সম্পন্ন হয়েছে | User data retrieve করা |
| `201 Created` | Resource সফলভাবে তৈরি হয়েছে | User registration |
| `202 Accepted` | Processing-এর জন্য request গ্রহণ করা হয়েছে | Background job submit করা |
| `204 No Content` | সফল response, কিন্তু body নেই | Resource delete করা |

### ৪.৩ Common Redirection Codes

| Code | অর্থ | উদাহরণ |
|---|---|---|
| `301 Moved Permanently` | Resource স্থায়ীভাবে অন্য স্থানে স্থানান্তরিত | Permanent URL migration |
| `302 Found` | Temporary redirection | Temporary redirect |
| `304 Not Modified` | Cached representation এখনও ব্যবহারযোগ্য | Conditional GET |

### ৪.৪ Common Client Error Codes

| Code | অর্থ | উদাহরণ |
|---|---|---|
| `400 Bad Request` | Invalid request | Malformed JSON |
| `401 Unauthorized` | Authentication নেই বা invalid | Missing বা invalid access token |
| `403 Forbidden` | Access অনুমোদিত নয় | Permission নেই |
| `404 Not Found` | Resource পাওয়া যায়নি | Unknown user ID |
| `405 Method Not Allowed` | Target resource-এর জন্য HTTP method সমর্থিত নয় | Unsupported method |
| `409 Conflict` | Request বর্তমান resource state-এর সঙ্গে conflict করছে | Duplicate booking |
| `422 Unprocessable Content` | Request syntax সঠিক, কিন্তু content process করা যাচ্ছে না | Business validation failure |
| `429 Too Many Requests` | Rate limit অতিক্রম করেছে | অতিরিক্ত request |

### ৪.৫ Common Server Error Codes

| Code | অর্থ | উদাহরণ |
|---|---|---|
| `500 Internal Server Error` | Unexpected server-side failure | Unhandled exception |
| `502 Bad Gateway` | Gateway invalid upstream response পেয়েছে | Upstream service failure |
| `503 Service Unavailable` | Service সাময়িকভাবে request handle করতে পারছে না | Overload বা maintenance |
| `504 Gateway Timeout` | Gateway সময়মতো upstream response পায়নি | Upstream timeout |

### ৪.৬ সঠিক Status Code নির্বাচন

একটি train booking API বিবেচনা করো:

- Required input missing: `400 Bad Request`
- Authentication missing বা invalid: `401 Unauthorized`
- Authenticated user-এর permission নেই: `403 Forbidden`
- Booking resource নেই: `404 Not Found`
- Seat reservation-এর সঙ্গে existing booking conflict: `409 Conflict`
- Booking সফলভাবে তৈরি হয়েছে: `201 Created`
- Unexpected internal failure: `500 Internal Server Error`

**গুরুত্বপূর্ণ:** Status code অবশ্যই প্রকৃত ফলাফল নির্দেশ করবে। Success বা failure যাই হোক, প্রতিটি request-এর জন্য `200 OK` return করা সঠিক design নয়।

---

## ৫. HTTP Headers, Path Parameters, Query Parameters এবং Request Body

HTTP request-এর বিভিন্ন component বিভিন্ন উদ্দেশ্যে information বহন করে।

### ৫.১ HTTP Headers

Headers request অথবা response-এর metadata বহন করে।

**উদাহরণ:**

```http
GET /api/users/42 HTTP/1.1
Host: api.example.com
Authorization: Bearer <access_token>
Accept: application/json
```

Common headers:

| Header | কাজ |
|---|---|
| `Authorization` | Authentication credentials বহন করা |
| `Content-Type` | Message body-এর media type নির্ধারণ করা |
| `Accept` | Client কোন response media type গ্রহণ করতে পারে তা জানানো |
| `Cache-Control` | Caching rules নির্ধারণ করা |
| `User-Agent` | Client software identify করা |

### ৫.২ Path Parameters

Path parameters নির্দিষ্ট resource অথবা nested resource identify করে।

**উদাহরণ:**

```http
GET /api/users/42
```

এখানে `42` user-কে identify করে।

আরেকটি উদাহরণ:

```http
GET /api/trips/105/seats
```

এখানে `105` trip-কে identify করে।

**কখন ব্যবহার করবে:** যখন নির্দিষ্ট কোনো resource target করতে হবে।

### ৫.৩ Query Parameters

Query parameters সাধারণত filtering, sorting, searching এবং pagination-এর জন্য ব্যবহৃত হয়।

**উদাহরণ:**

```http
GET /api/products?category=electronics&sort=price&page=2&limit=10
```

- `category=electronics` — Category অনুযায়ী filtering।
- `sort=price` — Price অনুযায়ী sorting।
- `page=2` — দ্বিতীয় page চাওয়া।
- `limit=10` — প্রতি page-এ সর্বোচ্চ ১০টি item চাওয়া।

আরেকটি উদাহরণ:

```http
GET /api/trains?from=Dhaka&to=Jashore&date=2026-11-01
```

এই request নির্দিষ্ট route এবং date অনুযায়ী train search করে।

### ৫.৪ Request Body

Request body resource তৈরি বা update করার জন্য প্রয়োজনীয় data বহন করে।

**উদাহরণ:**

```http
POST /api/users
Content-Type: application/json
```

```json
{
  "name": "Rohim",
  "email": "rohim@example.com",
  "password": "StrongPassword123"
}
```

Request body-তে sensitive information পাঠানো যায়, কিন্তু data transit-এ সুরক্ষিত রাখতে HTTPS প্রয়োজন। URL-এ না পাঠিয়ে body-তে পাঠালেই data স্বয়ংক্রিয়ভাবে secure হয়ে যায় না।

### ৫.৫ তুলনা

| Component | প্রধান কাজ | উদাহরণ |
|---|---|---|
| Headers | Metadata এবং authentication | `Authorization: Bearer ...` |
| Path Parameters | Resource identify করা | `/api/users/42` |
| Query Parameters | Filtering এবং pagination | `/api/users?page=2` |
| Request Body | Input data পাঠানো | `{"name":"Rohim"}` |

**Design Rule:** Resource identify করতে path parameters, collection refine করতে query parameters, metadata-এর জন্য headers এবং operation data-এর জন্য request body ব্যবহার করো।

---

## ৬. JSON, Content-Type এবং Accept Headers

### ৬.১ JSON কী?

**JSON (JavaScript Object Notation)** হলো একটি lightweight data-interchange format, যা application-গুলোর মধ্যে structured information আদান-প্রদানে ব্যবহৃত হয়।

**উদাহরণ:**

```json
{
  "id": 1,
  "name": "Tanvir",
  "role": "Developer",
  "isActive": true,
  "skills": ["JavaScript", "React", "Node.js"]
}
```

JSON-এ সমর্থিত data types:

- Strings
- Numbers
- Booleans
- Null values
- Arrays
- Objects

JSON object-এর key এবং string value double quotes দিয়ে লিখতে হয়। JSON-এ comments এবং trailing commas অনুমোদিত নয়।

### ৬.২ Content-Type Header

`Content-Type` header message body-তে কোন media type-এর data রয়েছে তা নির্দেশ করে।

**উদাহরণ:**

```http
POST /api/users
Content-Type: application/json
```

এর অর্থ server-কে JSON format-এ request body পাঠানো হচ্ছে।

Common media types:

| Content-Type | কাজ |
|---|---|
| `application/json` | JSON data |
| `application/x-www-form-urlencoded` | URL-encoded form data |
| `multipart/form-data` | File upload এবং form fields |
| `text/plain` | Plain text |

### ৬.৩ Accept Header

`Accept` header client কোন ধরনের response media type গ্রহণ করতে পারে তা নির্দেশ করে।

**উদাহরণ:**

```http
GET /api/users
Accept: application/json
```

এখানে client জানাচ্ছে যে সে JSON response গ্রহণ করতে পারে।

### ৬.৪ Content-Type বনাম Accept

| Header | অর্থ | ব্যবহার |
|---|---|---|
| `Content-Type` | Body-তে কী ধরনের data রয়েছে? | Request অথবা response |
| `Accept` | Client কোন response media type গ্রহণ করতে পারে? | Client request |

**মনে রাখবে:**

- `Content-Type` = আমি কী ধরনের data পাঠাচ্ছি?
- `Accept` = আমি কী ধরনের response গ্রহণ করতে পারি?

---

## ৭. Practical API Design: Train Ticket Booking System

ধরো, এমন একটি system design করতে হবে যেখানে user train search করতে এবং seat booking করতে পারবে।

প্রথমে প্রয়োজনীয় business operations identify করতে হবে। এরপর resources, endpoints, request format, response format এবং failure cases নির্ধারণ করতে হবে।

### ৭.১ API Endpoint Design

| Method | Endpoint | কাজ | সাধারণ Success Status |
|---|---|---|---|
| `POST` | `/api/auth/register` | User registration | `201 Created` |
| `POST` | `/api/auth/login` | User authentication | `200 OK` |
| `GET` | `/api/trains` | Train search | `200 OK` |
| `GET` | `/api/trips/:tripId/seats` | Seat availability check | `200 OK` |
| `POST` | `/api/bookings` | Booking তৈরি | `201 Created` |
| `GET` | `/api/bookings/:bookingId` | Booking details retrieve | `200 OK` |
| `POST` | `/api/bookings/:bookingId/cancel` | Booking cancellation request | `200 OK` |
| `POST` | `/api/payments/webhook` | Payment provider event গ্রহণ | `200 OK` |

এগুলো example endpoint এবং সাধারণ successful response। প্রকৃত endpoint design ও status code system requirements এবং API contract-এর ওপর নির্ভর করবে।

### ৭.২ উদাহরণ: Train Search করা

**Request:**

```http
GET /api/trains?from=Dhaka&to=Jashore&date=2026-11-01
Accept: application/json
```

**Response:**

```http
200 OK
Content-Type: application/json
```

```json
{
  "data": [
    {
      "id": "train_101",
      "name": "Example Express",
      "departureStation": "Dhaka",
      "arrivalStation": "Jashore",
      "departureTime": "08:00:00"
    }
  ]
}
```

### ৭.৩ উদাহরণ: Booking তৈরি করা

**Request:**

```http
POST /api/bookings
Authorization: Bearer <access_token>
Content-Type: application/json
Accept: application/json
```

```json
{
  "tripId": "trip_101",
  "seatNumbers": ["A1", "A2"]
}
```

**Response:**

```http
201 Created
Content-Type: application/json
```

```json
{
  "id": "booking_501",
  "status": "PENDING",
  "tripId": "trip_101",
  "seatNumbers": ["A1", "A2"]
}
```

### ৭.৪ গুরুত্বপূর্ণ Design Considerations

- **Authentication:** Client-provided user ID বিশ্বাস না করে authenticated identity থেকে user identify করতে হবে।
- **Validation:** Server-side input validation করতে হবে।
- **Concurrency:** একসঙ্গে একাধিক booking request এলেও একই seat যেন একাধিক user-কে assign না হয়।
- **Idempotency:** Duplicate booking request নিরাপদে handle করতে প্রয়োজন অনুযায়ী idempotency key ব্যবহার করতে হবে।
- **Consistency:** Booking, seat reservation এবং payment status-এর state transition স্পষ্টভাবে নির্ধারণ করতে হবে।
- **Security:** Password, private token বা অপ্রয়োজনীয় sensitive information expose করা যাবে না।
- **Error Handling:** অর্থবহ status code এবং consistent error response দিতে হবে।

**মূল বিষয়:** ভালো API design-এ শুধু successful request flow নয়; invalid input, duplicate request, permission failure, concurrent operation এবং external service failure-ও বিবেচনা করতে হয়।

---

## ৮. API Design Learning Checklist

এই fundamentals শেখার পর নিচের topics-গুলো ধারাবাহিকভাবে শেখো।

### Foundation

- [ ] API এবং REST Fundamentals
- [ ] Resource Naming এবং URL Design
- [ ] HTTP Methods এবং Idempotency
- [ ] HTTP Status Codes
- [ ] Request এবং Response Design
- [ ] JSON এবং HTTP Headers

### API Design

- [ ] Functional Requirements এবং Business Operations
- [ ] Resource Modeling
- [ ] Request Validation
- [ ] Standardized Error Responses
- [ ] Filtering, Sorting, Searching এবং Pagination
- [ ] API Versioning
- [ ] OpenAPI এবং Swagger Documentation

### Security and Reliability

- [ ] Authentication এবং Authorization
- [ ] JWT এবং Access Token Handling
- [ ] Rate Limiting এবং Throttling
- [ ] API Security এবং OWASP API Security Risks
- [ ] Caching এবং Conditional Requests
- [ ] Idempotency Keys এবং Retry Handling
- [ ] Timeouts এবং Failure Handling

### Advanced API Design

- [ ] Transactions এবং Concurrency
- [ ] Race Conditions
- [ ] Webhooks এবং Signature Verification
- [ ] Asynchronous APIs এবং Background Jobs
- [ ] API Testing এবং Contract Testing
- [ ] Backward Compatibility
- [ ] API Gateway এবং Microservices Communication

---

## ৯. Key Takeaways

1. API software component-গুলোর মধ্যে communication-এর জন্য নির্ধারিত interface প্রদান করে।
2. Web API সাধারণত HTTP বা HTTPS ব্যবহার করে data আদান-প্রদান করে।
3. REST হলো নির্দিষ্ট constraints-ভিত্তিক একটি architectural style।
4. HTTP methods resource-এর ওপর intended operation প্রকাশ করে।
5. Reliable retry এবং distributed operation-এর জন্য idempotency গুরুত্বপূর্ণ।
6. HTTP status codes request-এর ফলাফল নির্দেশ করে।
7. Path parameters resource identify করে; query parameters collection request refine করে।
8. Headers metadata বহন করে এবং request body operation-এর data বহন করে।
9. `Content-Type` body-এর format নির্দেশ করে, আর `Accept` গ্রহণযোগ্য response format নির্ধারণ করে।
10. Production-ready API design-এর জন্য validation, authentication, authorization, error handling, concurrency control এবং consistent resource state management প্রয়োজন।