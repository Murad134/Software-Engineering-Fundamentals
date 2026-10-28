# API Design Learning Guide: From Problem Statement to RESTful APIs

# Part 1: English Version

## 7. Identifying Functional Requirements and Business Operations

### Core Concept

After receiving a problem statement, do not immediately start writing code or designing URLs. First, understand what the system must do, who will use it, and which business rules must be enforced.

The goal is to identify three things:

1. **Entities:** The main objects or resources in the system.
2. **Functional Requirements:** The operations and capabilities the system must support.
3. **Business Rules and Constraints:** The conditions that determine whether an operation is allowed.

### Step-by-Step Process

#### Step 1: Identify Nouns — Entities and Resources

Nouns usually represent the main entities in a system. They may become database entities or API resources.

**Example Problem Statement:**

"A customer places an order, makes a payment, and receives the purchased products."

Identified entities:

- Customer
- Order
- Payment
- Product

#### Step 2: Identify Verbs — Operations and Actions

Verbs describe what users or the system need to do. These actions help identify functional requirements and business operations.

Examples:

- Place an order
- View order details
- Process a payment
- Cancel an order
- Update product information
- Track a delivery

These operations can later be mapped to HTTP methods and API endpoints.

#### Step 3: Identify Business Rules and Constraints

Business rules define the conditions under which operations can be performed.

Examples:

- An order cannot be placed if the requested product is out of stock.
- An unpaid order must be cancelled after 10 minutes if that is the defined business policy.
- A customer can cancel an order only while its status allows cancellation.
- A customer can view only their own orders.
- A payment must not be processed twice for the same payment request.

#### Step 4: Convert Requirements into API Operations

| Functional Requirement | API Operation | Example Endpoint |
|---|---|---|
| View all products | List products | `GET /api/v1/products` |
| View product details | Retrieve a product | `GET /api/v1/products/{productId}` |
| Place an order | Create an order | `POST /api/v1/orders` |
| View personal orders | List current customer's orders | `GET /api/v1/me/orders` |
| Cancel an order | Cancel an order | `POST /api/v1/orders/{orderId}/cancel` |
| Check payment status | Retrieve payment status | `GET /api/v1/payments/{paymentId}` |

**Important:** These are example mappings. The final API contract must follow the actual requirements, resource relationships, authorization rules, and business constraints.

**Senior Engineer Tip:** Derive the domain model and business rules from user stories before designing endpoints. Otherwise, you may create URLs that look RESTful but fail to represent the actual business workflow.

---

## 8. Identifying Actors, Roles, and Permissions

### Core Concept

Not every user should have the same level of access. API design must define who can perform each operation and which resources they are allowed to access.

Authentication identifies the caller, while authorization determines what that caller is allowed to do.

### Role-Permission Matrix

| Actor | Authentication | Allowed Operations | Forbidden Operations |
|---|---|---|---|
| Guest | None | Browse products, search categories | Place orders, access private profiles |
| Customer | Authenticated session or access token | View own profile, place orders, make payments | Access other customers' private orders, manage products |
| Delivery Driver | Authenticated identity and assigned role | View assigned deliveries, update permitted delivery statuses | Change product prices, access unrelated deliveries |
| Admin | Authenticated identity with administrative privileges | Create products, manage users, initiate authorized refunds | Perform operations outside assigned privileges |

### How to Apply Authorization

#### 1. Use `/me` for the Current User

Instead of requiring the client to send a user ID to access their own profile:

```http
GET /api/v1/users/52/profile
```

Prefer:

```http
GET /api/v1/me/profile
```

The server identifies the authenticated user from the validated access token or session.

This avoids trusting a client-supplied user ID for self-service operations.

#### 2. Verify Resource Ownership

For example:

```http
GET /api/v1/orders/ord_89x21a
```

The server must verify that the authenticated customer owns the order or has another legitimate permission to access it.

Knowing an order ID must never be sufficient to access private order information.

#### 3. Enforce Permissions on the Server

Hiding a button in the frontend is not authorization. Every protected operation must enforce access control on the server.

For sensitive administrative operations, use appropriate safeguards such as multi-factor authentication, role-based permissions, audit logs, and restricted access.

**Important:** JWT is a token format, not an authorization policy by itself. The server must validate the token and enforce the relevant permissions.

---

## 9. Mapping Database Schemas to API Resources

### Core Concept

A database schema and an API resource representation serve different purposes.

- **Database Schema:** Organizes data for storage, integrity, relationships, and efficient querying.
- **API Resources:** Present data in a stable, understandable, and secure format for clients.

One API resource may combine data from multiple database tables. Conversely, one database table may contribute to several API resources.

### Example: Database-to-API Mapping

```text
DATABASE TABLES                         API RESOURCES

users ────────────────┐
                      ├──────────────> User JSON
user_profiles ────────┘                 (No password hash)

orders ───────────────┐
order_items ──────────┼──────────────> Order JSON
shipping_addresses ───┘                 (Order, items, address)

payments ────────────────────────────> Payment JSON
                                        (Safe payment details)
```

### Important Design Rules

#### 1. Never Expose Sensitive Fields

Do not return internal or sensitive fields such as:

- `password_hash`
- `otp_code`
- `reset_token`
- `failed_attempts`
- Internal security metadata

Example of a safe user response:

```json
{
  "id": "usr_72ab91",
  "name": "Rahim",
  "email": "rahim@example.com"
}
```

The response should contain only the fields required by the client.

#### 2. Do Not Expose Internal Database Structure Unnecessarily

Use API resource identifiers that fit the system's requirements.

Example:

```json
{
  "id": "ord_89x21a",
  "status": "pending",
  "totalAmount": 1500
}
```

Opaque identifiers, UUIDs, or prefixed IDs can reduce accidental disclosure of internal database structure. However, they do not replace authorization.

Sequential IDs are not inherently insecure if access control is correctly enforced.

#### 3. Keep API Representations Independent of Database Normalization

For example, an order response can combine order data, order items, and a shipping address into one JSON representation.

```json
{
  "id": "ord_89x21a",
  "status": "confirmed",
  "items": [
    {
      "productId": "prod_101",
      "name": "Wireless Mouse",
      "quantity": 2,
      "unitPrice": 500
    }
  ],
  "shippingAddress": {
    "city": "Dhaka",
    "area": "Nikunja"
  },
  "totalAmount": 1000
}
```

The database may store these details in multiple normalized tables. The API can combine them when that representation is useful to the client.

For transactional records, preserve historical values where required. For example, an order item should normally retain the purchase-time unit price even if the product's current price changes.

**Important:** API responses should be designed around client needs and security requirements, not copied blindly from database rows.

---

## 10. Resource-Oriented URL Design and Naming Conventions

### Core Concept

In RESTful API design, a URL identifies a resource. The HTTP method describes the operation to perform on that resource.

Prefer resource-oriented paths rather than naming endpoints after controller functions.

### Five Golden Rules

#### Rule 1: Use Plural Nouns for Collections

Recommended:

```http
GET /api/v1/products
GET /api/v1/orders
GET /api/v1/users
```

Avoid:

```http
GET /api/v1/product
GET /api/v1/getAllProducts
```

Plural nouns provide consistent collection naming.

#### Rule 2: Use Kebab-Case for Multiword Paths

Recommended:

```http
GET /api/v1/payment-methods
GET /api/v1/order-items
```

Avoid inconsistent alternatives such as:

```http
GET /api/v1/payment_methods
GET /api/v1/paymentMethods
```

Choose one convention and apply it consistently.

#### Rule 3: Avoid CRUD Verbs in Resource URLs

Recommended:

```http
POST   /api/v1/products
DELETE /api/v1/users/42
```

Avoid:

```http
POST /api/v1/createProduct
POST /api/v1/deleteUser
```

The HTTP method already communicates the operation.

#### Rule 4: Represent State Transitions Explicitly

Some business actions are more complex than basic CRUD operations.

For example, cancelling an order can be represented as:

```http
POST /api/v1/orders/{orderId}/cancel
```

Alternatively, if the API permits direct state updates:

```http
PATCH /api/v1/orders/{orderId}
Content-Type: application/json

{
  "status": "cancelled"
}
```

Use the first approach when cancellation is a dedicated business command with specific validation, side effects, or authorization requirements.

Use the second only when clients are legitimately allowed to update that state through the generic resource-update operation.

The server must enforce valid state transitions. A client must not be able to bypass cancellation rules simply by sending `"status": "cancelled"`.

#### Rule 5: Version the API When Necessary

Example:

```http
GET /api/v1/orders
```

If a future change breaks compatibility with existing clients, introduce a new API version when required by the versioning strategy:

```http
GET /api/v2/orders
```

Not every internal change requires a new API version. Add versioning rules to the API contract and document backward compatibility.

---

## 11. Choosing the Correct HTTP Method

### Core Concept

HTTP methods communicate the intended operation. Choosing the correct method makes an API more predictable and helps clients understand caching, retries, and update behavior.

### HTTP Method Reference

| Method | Purpose | Typical Use | Idempotent? |
|---|---|---|---|
| `GET` | Retrieve a resource | Fetch product or order details | Yes |
| `POST` | Submit data or execute an operation | Create an order or initiate a payment | Not guaranteed |
| `PUT` | Replace a resource representation | Replace the editable representation of a product | Yes |
| `PATCH` | Partially update a resource | Update a product's price | Not guaranteed |
| `DELETE` | Delete a resource | Delete a product | Yes |

### Understanding Idempotency

An operation is idempotent when repeating the same request has the same intended effect on server state as performing it once.

#### GET

```http
GET /api/v1/products/101
```

Repeated requests retrieve the resource without changing its state.

#### POST

```http
POST /api/v1/orders
```

Repeated requests may create multiple orders unless the API uses an idempotency mechanism or otherwise prevents duplicate processing.

#### PUT

```http
PUT /api/v1/products/101
Content-Type: application/json

{
  "name": "Wireless Mouse",
  "price": 450,
  "stock": 20
}
```

Repeating the same replacement request should leave the resource in the same intended state.

#### PATCH

```http
PATCH /api/v1/products/101
Content-Type: application/json

{
  "price": 450
}
```

PATCH is not inherently idempotent. A patch that sets a field to a fixed value can be idempotent, while an operation that increments a value may not be.

#### DELETE

```http
DELETE /api/v1/products/101
```

Repeated deletion requests should not recreate the resource or cause additional deletion effects. The API may return different response codes depending on whether the resource existed.

### Important Distinction: Idempotency and Response Codes

Idempotency concerns the intended effect on server state, not whether every repeated request returns exactly the same status code or response body.

For example, the first DELETE might return `204 No Content`, while a repeated DELETE might return `404 Not Found`. The operation can still be idempotent.

**Senior Engineer Tip:** For payments, bookings, and order creation, use an idempotency strategy where duplicate requests could cause financial loss, duplicate records, or inconsistent state.

---

## 12. Nested Resources and Relationship Endpoints

### Core Concept

Resources often have relationships. Nested endpoints can express these relationships when a child resource is meaningfully scoped to a parent.

However, excessive nesting makes URLs harder to maintain and can create unnecessary coupling.

### 1. Dependent Resources

An order item belongs to an order and is usually managed within that order's context.

List the items in an order:

```http
GET /api/v1/orders/{orderId}/items
```

Add an item to an order:

```http
POST /api/v1/orders/{orderId}/items
Content-Type: application/json

{
  "productId": "prod_101",
  "quantity": 2
}
```

The server must validate the order's status, the customer's permissions, product availability, and other relevant business rules.

### 2. Independent Resources

A book may belong to an author, but it can also be accessed as an independent resource.

List an author's books:

```http
GET /api/v1/authors/{authorId}/books
```

Retrieve a specific book:

```http
GET /api/v1/books/{bookId}
```

A flat endpoint is useful when the resource has its own stable identifier and can be accessed independently of its parent.

### 3. Follow the Two-Level Nesting Guideline

Prefer keeping resource nesting to approximately two levels when possible.

Overly nested example:

```http
GET /api/v1/schools/1/classes/2/students/3/marks
```

Simpler alternatives:

```http
GET /api/v1/students/3/marks
GET /api/v1/marks?studentId=3
```

Choose the endpoint that best represents the resource relationship and query requirements.

**Important:** Two levels is a guideline, not an absolute REST restriction. Some deeper nesting may be justified, but it should remain understandable and useful.

---

## 13. CRUD API Design Pattern

CRUD stands for Create, Read, Update, and Delete. A consistent CRUD design makes APIs easier to understand and maintain.

### Example: Product Resource

| HTTP Method | Endpoint | Purpose | Typical Status Code | Request Body |
|---|---|---|---|---|
| `GET` | `/api/v1/products` | List products | `200 OK` | Not required |
| `POST` | `/api/v1/products` | Create a product | `201 Created` | Product fields |
| `GET` | `/api/v1/products/{id}` | Retrieve a product | `200 OK` or `404 Not Found` | Not required |
| `PUT` | `/api/v1/products/{id}` | Replace the editable representation | `200 OK` or `204 No Content` | Full editable representation |
| `PATCH` | `/api/v1/products/{id}` | Partially update a product | `200 OK` or `204 No Content` | Changed fields |
| `DELETE` | `/api/v1/products/{id}` | Delete a product | `204 No Content` | Not required |

### Example Requests

Create a product:

```http
POST /api/v1/products
Content-Type: application/json

{
  "name": "Wireless Mouse",
  "price": 500,
  "stock": 20
}
```

Update only the price:

```http
PATCH /api/v1/products/prod_101
Content-Type: application/json

{
  "price": 450
}
```

Delete a product:

```http
DELETE /api/v1/products/prod_101
```

### Design Considerations

- Return `201 Created` when a resource is successfully created.
- Return `200 OK` when a request succeeds and a response representation is provided.
- Return `204 No Content` when a request succeeds without a response body.
- Return `404 Not Found` when the requested resource does not exist or is not accessible under the API's disclosure policy.
- Validate request fields and business rules before applying changes.
- Do not allow ordinary customers to create, update, or delete resources reserved for administrators.

CRUD is a starting point, not the entire API design. Real business systems also need workflows such as payments, refunds, bookings, cancellations, and approvals.

---

## 14. Search, Filtering, Sorting, and Pagination

### Core Concept

Returning every record in a large database can increase response time, memory consumption, network traffic, and database load.

Query parameters allow clients to request only the relevant data in a controlled format.

### 1. Filtering

Filtering returns resources that match specified conditions.

Example:

```http
GET /api/v1/products?category=electronics&brand=samsung
```

Meaning:

- Return products in the electronics category.
- Include products matching the Samsung brand.

The API should define how multiple filters combine, how invalid values are handled, and which fields can be filtered.

### 2. Searching

Searching finds resources that match a text query.

```http
GET /api/v1/products?q=wireless%20keyboard
```

The `q` parameter is a convention, not a universal requirement. An API can use another documented name, such as `search`.

Define which fields are searched and whether the search supports partial matches, exact matches, or full-text search.

### 3. Sorting

Sorting controls the order in which results are returned.

```http
GET /api/v1/products?sort=-price,createdAt
```

Under this convention:

- `-price` means price in descending order.
- `createdAt` means creation time in ascending order.

This syntax is an API design choice, not an HTTP standard. Document the supported sort fields and directions.

For stable pagination, include a unique tie-breaker when sorting values are not unique, such as:

```http
GET /api/v1/products?sort=-createdAt,-id
```

### 4. Offset-Based Pagination

Offset pagination is simple and useful for administrative tables and many small-to-medium result sets.

Request:

```http
GET /api/v1/products?page=2&limit=20
```

Example response:

```json
{
  "data": [
    {
      "id": "prod_101",
      "name": "Wireless Mouse",
      "price": 500
    }
  ],
  "pagination": {
    "currentPage": 2,
    "pageSize": 20,
    "totalRecords": 500,
    "totalPages": 25
  }
}
```

Advantages:

- Easy to implement.
- Supports direct page navigation.
- Convenient for administrative interfaces.

Limitations:

- Large offsets may become expensive.
- Inserts or deletes between requests can cause records to shift between pages.
- Exact total counts can add database overhead.

Always validate `page` and `limit`, and enforce a maximum page size.

### 5. Cursor-Based Pagination

Cursor pagination uses a reference to the last item or position in the previous result set.

Example request:

```http
GET /api/v1/products?limit=20&starting_after=prod_9872
```

A response may include:

```json
{
  "data": [
    {
      "id": "prod_9873",
      "name": "Keyboard",
      "price": 1200
    }
  ],
  "pagination": {
    "nextCursor": "prod_9892",
    "hasMore": true
  }
}
```

Advantages:

- Often performs better for large datasets when supported by suitable indexes.
- Works well for feeds, timelines, and infinite scrolling.
- Avoids many of the shifting-page problems associated with offset pagination.

Limitations:

- Direct navigation to an arbitrary page is less convenient.
- Correct cursor design requires deterministic ordering.
- A cursor based only on an ID works correctly only when that ID and ordering match the query's pagination strategy.

A cursor is not automatically faster just because it is a cursor. Database indexes, filtering conditions, ordering, and query execution determine performance.

### 6. Combining Query Parameters

A client may combine filtering, searching, sorting, and pagination:

```http
GET /api/v1/products?category=electronics&q=wireless&sort=-price,-id&page=1&limit=20
```

The API should document:

- Supported filters and searchable fields.
- Valid sorting fields and directions.
- Default and maximum page sizes.
- Pagination response format.
- Behavior when parameters are invalid or conflicting.

**Senior Engineer Tip:** API design is not just choosing endpoints. A production-ready API contract also defines validation, authorization, business constraints, response formats, error handling, pagination behavior, and duplicate-request handling.

---

# Part 2: বাংলা Version

## ৭. Functional Requirements ও Business Operations বের করা

### মূল ধারণা (Core Concept)

একটি Problem Statement পাওয়ার পর সরাসরি কোডিং বা URL তৈরি করা শুরু করা উচিত নয়। প্রথমে বুঝতে হবে সিস্টেমটি কী কাজ করবে, কারা ব্যবহার করবে এবং কোন Business Rules মেনে কাজগুলো সম্পন্ন হবে।

প্রথমে তিনটি বিষয় শনাক্ত করতে হবে:

১. **Entities:** সিস্টেমের প্রধান উপাদান বা অবজেক্ট।

২. **Functional Requirements:** সিস্টেমে কী কী কাজ করার সুবিধা থাকতে হবে।

৩. **Business Rules ও Constraints:** কোন শর্তে একটি কাজ করা যাবে বা যাবে না।

### Step-by-Step Process

#### ধাপ ১: Nouns (বিশেষ্য) শনাক্ত করুন — Entities ও Resources

Nouns সাধারণত সিস্টেমের প্রধান উপাদানগুলোকে নির্দেশ করে। এগুলো Database Entity অথবা API Resource হিসেবে ব্যবহৃত হতে পারে।

**উদাহরণ Problem Statement:**

"একজন গ্রাহক একটি অর্ডার করেন, পেমেন্ট সম্পন্ন করেন এবং কেনা পণ্য গ্রহণ করেন।"

এখানে Entities:

- Customer
- Order
- Payment
- Product

#### ধাপ ২: Verbs (ক্রিয়াপদ) শনাক্ত করুন — Operations ও Actions

Verbs থেকে বোঝা যায় ব্যবহারকারী বা সিস্টেমকে কী কী কাজ করতে হবে। এগুলো Functional Requirements ও Business Operations শনাক্ত করতে সাহায্য করে।

উদাহরণ:

- অর্ডার করা (Place an Order)
- অর্ডারের বিস্তারিত দেখা (View Order Details)
- পেমেন্ট সম্পন্ন করা (Process a Payment)
- অর্ডার বাতিল করা (Cancel an Order)
- পণ্যের তথ্য আপডেট করা (Update Product Information)
- ডেলিভারির অবস্থা দেখা (Track a Delivery)

পরবর্তী ধাপে এই Operations-গুলোকে HTTP Method ও API Endpoint-এর সঙ্গে ম্যাপ করা যায়।

#### ধাপ ৩: Business Rules ও Constraints বের করুন

Business Rules নির্ধারণ করে কোন শর্তে একটি Operation সম্পন্ন করা যাবে।

উদাহরণ:

- প্রয়োজনীয় পণ্যের স্টক না থাকলে অর্ডার করা যাবে না।
- নির্ধারিত Business Policy অনুযায়ী, ১০ মিনিটের মধ্যে পেমেন্ট না করলে Unpaid Order বাতিল করতে হবে।
- অর্ডারের বর্তমান Status অনুযায়ী বাতিল করার অনুমতি থাকলেই Customer অর্ডার Cancel করতে পারবেন।
- একজন Customer শুধু নিজের অর্ডার দেখতে পারবেন।
- একই Payment Request-এর জন্য একাধিকবার Payment Process করা যাবে না।

#### ধাপ ৪: Requirements থেকে API Operations তৈরি করুন

| Functional Requirement | API Operation | উদাহরণ Endpoint |
|---|---|---|
| সব পণ্য দেখা | List Products | `GET /api/v1/products` |
| নির্দিষ্ট পণ্যের বিস্তারিত দেখা | Retrieve a Product | `GET /api/v1/products/{productId}` |
| অর্ডার করা | Create an Order | `POST /api/v1/orders` |
| নিজের অর্ডার দেখা | List Current Customer's Orders | `GET /api/v1/me/orders` |
| অর্ডার বাতিল করা | Cancel an Order | `POST /api/v1/orders/{orderId}/cancel` |
| পেমেন্টের অবস্থা দেখা | Retrieve Payment Status | `GET /api/v1/payments/{paymentId}` |

**গুরুত্বপূর্ণ:** এগুলো উদাহরণ। চূড়ান্ত API Contract তৈরি করতে হবে প্রকৃত Requirements, Resource Relationships, Authorization Rules এবং Business Constraints অনুযায়ী।

**Senior Engineer Tip:** Endpoint ডিজাইন করার আগে User Story থেকে Domain Model এবং Business Rules তৈরি করুন। তা না হলে URL দেখতে RESTful হলেও বাস্তব Business Workflow সঠিকভাবে প্রকাশ নাও করতে পারে।

---

## ৮. Actors, Roles ও Permissions শনাক্ত করা

### মূল ধারণা (Core Concept)

সিস্টেমের প্রত্যেক ব্যবহারকারীর সমান Access থাকবে না। কে কোন Operation সম্পন্ন করতে পারবেন এবং কোন Resource Access করতে পারবেন, তা API Design-এর শুরুতেই নির্ধারণ করতে হবে।

**Authentication** ব্যবহারকারীকে শনাক্ত করে, আর **Authorization** নির্ধারণ করে সেই ব্যবহারকারী কী কী কাজ করতে পারবেন।

### Role-Permission Matrix

| Actor | Authentication | যেসব কাজ করতে পারবেন | যেসব কাজ করতে পারবেন না |
|---|---|---|---|
| Guest | প্রয়োজন নেই | পণ্য দেখা, ক্যাটাগরি সার্চ করা | অর্ডার করা, Private Profile দেখা |
| Customer | Authenticated Session বা Access Token | নিজের Profile দেখা, অর্ডার করা, পেমেন্ট করা | অন্য Customer-এর Private Order দেখা, পণ্য পরিচালনা করা |
| Delivery Driver | Authenticated Identity ও Assigned Role | নিজের জন্য বরাদ্দ করা Delivery দেখা, অনুমোদিত Status Update করা | পণ্যের দাম পরিবর্তন করা, অন্যের Delivery Access করা |
| Admin | Administrative Privileges-সহ Authenticated Identity | পণ্য তৈরি, User Management, অনুমোদিত Refund Initiate করা | নিজের অনুমোদনের বাইরে থাকা Operation সম্পন্ন করা |

### Authorization কীভাবে প্রয়োগ করবেন

#### ১. Current User-এর জন্য `/me` ব্যবহার করুন

নিজের Profile Access করার জন্য Client-কে User ID পাঠাতে না দিয়ে:

```http
GET /api/v1/users/52/profile
```

এর পরিবর্তে ব্যবহার করুন:

```http
GET /api/v1/me/profile
```

Server Validated Access Token অথবা Session থেকে Authenticated User-কে শনাক্ত করবে।

এতে নিজের Profile Access করার ক্ষেত্রে Client-এর পাঠানো User ID-এর ওপর নির্ভর করতে হয় না।

#### ২. Resource Ownership যাচাই করুন

উদাহরণ:

```http
GET /api/v1/orders/ord_89x21a
```

Server-কে যাচাই করতে হবে Authenticated Customer ওই Order-এর মালিক কি না অথবা তাঁর অন্য কোনো বৈধ Access Permission আছে কি না।

শুধু Order ID জানলেই Private Order Information Access করা যাবে না।

#### ৩. Server-Side Permission Enforce করুন

Frontend-এ কোনো Button লুকিয়ে রাখলেই Authorization সম্পন্ন হয় না। প্রত্যেকটি Protected Operation-এর ক্ষেত্রে Server-এ Access Control Enforce করতে হবে।

Sensitive Administrative Operation-এর জন্য Multi-Factor Authentication, Role-Based Permissions, Audit Logs এবং Restricted Access-এর মতো উপযুক্ত নিরাপত্তাব্যবস্থা ব্যবহার করুন।

**গুরুত্বপূর্ণ:** JWT একটি Token Format; এটি নিজে কোনো Authorization Policy নয়। Server-কে Token Validate করতে হবে এবং সংশ্লিষ্ট Permissions Enforce করতে হবে।

---

## ৯. Database Schema থেকে API Resources Mapping

### মূল ধারণা (Core Concept)

Database Schema এবং API Resource Representation একই জিনিস নয়। এদের উদ্দেশ্য আলাদা।

- **Database Schema:** ডেটা সংরক্ষণ, Data Integrity, Relationships এবং Efficient Query-এর জন্য তৈরি করা হয়।
- **API Resources:** Client-কে স্থিতিশীল, সহজবোধ্য ও নিরাপদ Format-এ ডেটা দেওয়ার জন্য তৈরি করা হয়।

একটি API Resource একাধিক Database Table-এর ডেটা একত্র করতে পারে। আবার একটি Database Table-এর ডেটা একাধিক API Resource-এ ব্যবহার হতে পারে।

### উদাহরণ: Database থেকে API Resource Mapping

```text
DATABASE TABLES                         API RESOURCES

users ────────────────┐
                      ├──────────────> User JSON
user_profiles ────────┘                 (password hash ছাড়া)

orders ───────────────┐
order_items ──────────┼──────────────> Order JSON
shipping_addresses ───┘                 (Order, items, address)

payments ────────────────────────────> Payment JSON
                                        (নিরাপদ Payment Details)
```

### গুরুত্বপূর্ণ Design Rules

#### ১. Sensitive Field কখনো প্রকাশ করবেন না

API Response-এ নিচের মতো Internal বা Sensitive Field পাঠাবেন না:

- `password_hash`
- `otp_code`
- `reset_token`
- `failed_attempts`
- Internal Security Metadata

নিরাপদ User Response-এর উদাহরণ:

```json
{
  "id": "usr_72ab91",
  "name": "Rahim",
  "email": "rahim@example.com"
}
```

Client-এর প্রয়োজন অনুযায়ী শুধু প্রয়োজনীয় Field-গুলো Response-এ রাখুন।

#### ২. অপ্রয়োজনে Internal Database Structure প্রকাশ করবেন না

সিস্টেমের প্রয়োজন অনুযায়ী API Resource Identifier ব্যবহার করুন।

উদাহরণ:

```json
{
  "id": "ord_89x21a",
  "status": "pending",
  "totalAmount": 1500
}
```

Opaque Identifier, UUID অথবা Prefix-যুক্ত ID ব্যবহার করলে Internal Database Structure অনিচ্ছাকৃতভাবে প্রকাশ পাওয়ার ঝুঁকি কমতে পারে। তবে এগুলো Authorization-এর বিকল্প নয়।

Access Control সঠিকভাবে প্রয়োগ করা হলে Sequential ID নিজে থেকেই অনিরাপদ নয়।

#### ৩. Database Normalization থেকে API Representation আলাদা রাখুন

উদাহরণস্বরূপ, একটি Order Response-এ Order Data, Order Items এবং Shipping Address একত্র করে একটি JSON Representation তৈরি করা যায়।

```json
{
  "id": "ord_89x21a",
  "status": "confirmed",
  "items": [
    {
      "productId": "prod_101",
      "name": "Wireless Mouse",
      "quantity": 2,
      "unitPrice": 500
    }
  ],
  "shippingAddress": {
    "city": "Dhaka",
    "area": "Nikunja"
  },
  "totalAmount": 1000
}
```

Database-এ এই ডেটাগুলো একাধিক Normalized Table-এ থাকতে পারে। Client-এর সুবিধার জন্য API সেগুলো একত্র করতে পারে।

Transactional Record-এর ক্ষেত্রে প্রয়োজন অনুযায়ী ঐতিহাসিক Value সংরক্ষণ করুন। যেমন, Product-এর বর্তমান দাম পরিবর্তিত হলেও Order Item-এ সাধারণত কেনার সময়কার Unit Price সংরক্ষিত থাকা উচিত।

**গুরুত্বপূর্ণ:** API Response ডিজাইন করতে হবে Client-এর প্রয়োজন ও Security Requirements অনুযায়ী; Database Row সরাসরি কপি করে Response তৈরি করা উচিত নয়।

---

## ১০. Resource-Oriented URL Design ও Naming Conventions

### মূল ধারণা (Core Concept)

RESTful API Design-এ URL একটি Resource-কে শনাক্ত করে। HTTP Method নির্দেশ করে সেই Resource-এর ওপর কী Operation সম্পন্ন হবে।

Controller Function-এর নামে Endpoint তৈরি না করে Resource-Oriented Path ব্যবহার করুন।

### URL Design-এর পাঁচটি Golden Rule

#### Rule 1: Collection-এর জন্য Plural Noun ব্যবহার করুন

সঠিক:

```http
GET /api/v1/products
GET /api/v1/orders
GET /api/v1/users
```

এড়িয়ে চলুন:

```http
GET /api/v1/product
GET /api/v1/getAllProducts
```

Plural Noun ব্যবহার করলে Collection-এর Naming Consistent থাকে।

#### Rule 2: একাধিক শব্দের Path-এ Kebab-Case ব্যবহার করুন

সঠিক:

```http
GET /api/v1/payment-methods
GET /api/v1/order-items
```

এড়িয়ে চলুন:

```http
GET /api/v1/payment_methods
GET /api/v1/paymentMethods
```

একটি Naming Convention নির্বাচন করে পুরো API-তে ধারাবাহিকভাবে ব্যবহার করুন।

#### Rule 3: Resource URL-এ CRUD Verb ব্যবহার করবেন না

সঠিক:

```http
POST   /api/v1/products
DELETE /api/v1/users/42
```

এড়িয়ে চলুন:

```http
POST /api/v1/createProduct
POST /api/v1/deleteUser
```

HTTP Method-ই Operation-এর ধরন প্রকাশ করে।

#### Rule 4: State Transition স্পষ্টভাবে প্রকাশ করুন

কিছু Business Action সাধারণ CRUD Operation-এর চেয়ে বেশি জটিল।

উদাহরণস্বরূপ, Order Cancel করার জন্য ব্যবহার করতে পারেন:

```http
POST /api/v1/orders/{orderId}/cancel
```

অথবা API যদি সরাসরি State Update করার অনুমতি দেয়:

```http
PATCH /api/v1/orders/{orderId}
Content-Type: application/json

{
  "status": "cancelled"
}
```

Cancellation-এর জন্য আলাদা Validation, Side Effect অথবা Authorization প্রয়োজন হলে প্রথম পদ্ধতিটি ব্যবহার করুন।

Generic Resource Update-এর মাধ্যমে Client-কে ওই State পরিবর্তনের বৈধ অনুমতি থাকলেই দ্বিতীয় পদ্ধতিটি ব্যবহার করুন।

Server-কে Valid State Transition Enforce করতে হবে। Client যেন `"status": "cancelled"` পাঠিয়ে Cancellation Rules এড়িয়ে যেতে না পারে।

#### Rule 5: প্রয়োজন অনুযায়ী API Versioning করুন

উদাহরণ:

```http
GET /api/v1/orders
```

ভবিষ্যতে কোনো পরিবর্তন Existing Client-এর সঙ্গে Compatibility নষ্ট করলে Versioning Strategy অনুযায়ী নতুন API Version তৈরি করা যেতে পারে:

```http
GET /api/v2/orders
```

প্রতিটি Internal Change-এর জন্য নতুন API Version প্রয়োজন হয় না। API Contract-এ Versioning Rules এবং Backward Compatibility Document করুন।

---

## ১১. সঠিক HTTP Method নির্বাচন

### মূল ধারণা (Core Concept)

HTTP Method দিয়ে Client-এর প্রত্যাশিত Operation প্রকাশ করা হয়। সঠিক Method ব্যবহার করলে API Predictable হয় এবং Client সহজে Caching, Retry ও Update Behavior বুঝতে পারে।

### HTTP Method Reference

| Method | উদ্দেশ্য | সাধারণ ব্যবহার | Idempotent? |
|---|---|---|---|
| `GET` | Resource Retrieve করা | Product বা Order-এর তথ্য পাওয়া | হ্যাঁ |
| `POST` | Data Submit বা Operation Execute করা | Order তৈরি বা Payment Initiate করা | নিশ্চিত নয় |
| `PUT` | Resource Representation Replace করা | Product-এর Editable Representation সম্পূর্ণ Replace করা | হ্যাঁ |
| `PATCH` | Resource-এর আংশিক Update | Product-এর দাম পরিবর্তন | নিশ্চিত নয় |
| `DELETE` | Resource Delete করা | Product Delete করা | হ্যাঁ |

### Idempotency বুঝুন

একটি Operation Idempotent হলে একই Request বারবার পাঠানোর ফলে Server State-এর ওপর একবার Request পাঠানোর মতোই Intended Effect তৈরি হয়।

#### GET

```http
GET /api/v1/products/101
```

একই Request বারবার পাঠালেও Resource-এর State পরিবর্তন হয় না।

#### POST

```http
POST /api/v1/orders
```

একই Request বারবার পাঠালে একাধিক Order তৈরি হতে পারে, যদি API-তে Idempotency Mechanism অথবা Duplicate Processing প্রতিরোধের ব্যবস্থা না থাকে।

#### PUT

```http
PUT /api/v1/products/101
Content-Type: application/json

{
  "name": "Wireless Mouse",
  "price": 450,
  "stock": 20
}
```

একই Replacement Request বারবার পাঠালেও Resource-এর Intended State একই থাকা উচিত।

#### PATCH

```http
PATCH /api/v1/products/101
Content-Type: application/json

{
  "price": 450
}
```

PATCH স্বয়ংক্রিয়ভাবে Idempotent নয়। কোনো Field-এ নির্দিষ্ট Value Set করা Idempotent হতে পারে, কিন্তু Value Increment করার মতো Operation Idempotent নাও হতে পারে।

#### DELETE

```http
DELETE /api/v1/products/101
```

একই Resource বারবার Delete করার Request পাঠালেও Resource পুনরায় তৈরি হওয়া বা অতিরিক্ত Deletion Effect তৈরি হওয়া উচিত নয়। Resource আগে থেকেই Delete হয়ে থাকলে API ভিন্ন Status Code দিতে পারে।

### গুরুত্বপূর্ণ পার্থক্য: Idempotency ও Response Code

Idempotency বলতে Server State-এর ওপর Intended Effect বোঝায়। প্রতিটি Repeated Request-এ একই Status Code বা Response Body পাওয়া বাধ্যতামূলক নয়।

উদাহরণস্বরূপ, প্রথম DELETE Request-এ `204 No Content` এবং পরবর্তী Request-এ `404 Not Found` পাওয়া যেতে পারে। তারপরও Operation-টি Idempotent হতে পারে।

**Senior Engineer Tip:** Payment, Booking এবং Order Creation-এর ক্ষেত্রে Duplicate Request থেকে Financial Loss, Duplicate Record অথবা Inconsistent State তৈরি হওয়ার ঝুঁকি থাকলে Idempotency Strategy ব্যবহার করুন।

---

## ১২. Nested Resources ও Relationship Endpoints

### মূল ধারণা (Core Concept)

বাস্তব সিস্টেমে Resource-গুলোর মধ্যে Relationship থাকে। কোনো Child Resource-কে Parent-এর Context অনুযায়ী Access বা Manage করতে হলে Nested Endpoint ব্যবহার করা যায়।

তবে অতিরিক্ত Nesting URL জটিল করে এবং অপ্রয়োজনীয় Coupling তৈরি করতে পারে।

### ১. Dependent Resources

Order Item একটি Order-এর অধীনে থাকে এবং সাধারণত ওই Order-এর Context-এ Manage করা হয়।

একটি Order-এর সব Item দেখা:

```http
GET /api/v1/orders/{orderId}/items
```

একটি Order-এ Item যোগ করা:

```http
POST /api/v1/orders/{orderId}/items
Content-Type: application/json

{
  "productId": "prod_101",
  "quantity": 2
}
```

Server-কে Order-এর Status, Customer-এর Permission, Product Availability এবং অন্যান্য প্রাসঙ্গিক Business Rules যাচাই করতে হবে।

### ২. Independent Resources

একটি Book কোনো Author-এর অধীনে থাকতে পারে, কিন্তু Book-কে স্বাধীন Resource হিসেবেও Access করা যায়।

একজন Author-এর সব Book দেখা:

```http
GET /api/v1/authors/{authorId}/books
```

একটি নির্দিষ্ট Book-এর তথ্য পাওয়া:

```http
GET /api/v1/books/{bookId}
```

Resource-এর নিজস্ব Stable Identifier থাকলে এবং Parent ছাড়াও সেটিকে Access করা গেলে Flat Endpoint ব্যবহার করা সুবিধাজনক।

### ৩. Two-Level Nesting Guideline অনুসরণ করুন

সম্ভব হলে Resource Nesting প্রায় দুই স্তরের মধ্যে রাখুন।

অতিরিক্ত Nested Endpoint:

```http
GET /api/v1/schools/1/classes/2/students/3/marks
```

সহজ বিকল্প:

```http
GET /api/v1/students/3/marks
GET /api/v1/marks?studentId=3
```

Resource Relationship এবং Query Requirements সবচেয়ে ভালোভাবে প্রকাশ করে—এমন Endpoint নির্বাচন করুন।

**গুরুত্বপূর্ণ:** দুই স্তরের নিয়ম REST-এর কোনো কঠোর বাধ্যবাধকতা নয়; এটি একটি Design Guideline। আরও গভীর Nesting যুক্তিযুক্ত হতে পারে, তবে URL যেন বোঝা ও ব্যবহার করা সহজ থাকে।

---

## ১৩. CRUD API Design Pattern

CRUD-এর পূর্ণরূপ হলো Create, Read, Update এবং Delete। Consistent CRUD Design API-কে বোঝা ও Maintain করা সহজ করে।

### উদাহরণ: Product Resource

| HTTP Method | Endpoint | উদ্দেশ্য | সাধারণ Status Code | Request Body |
|---|---|---|---|---|
| `GET` | `/api/v1/products` | সব Product দেখা | `200 OK` | প্রয়োজন নেই |
| `POST` | `/api/v1/products` | Product তৈরি | `201 Created` | Product Fields |
| `GET` | `/api/v1/products/{id}` | নির্দিষ্ট Product দেখা | `200 OK` অথবা `404 Not Found` | প্রয়োজন নেই |
| `PUT` | `/api/v1/products/{id}` | Editable Representation Replace | `200 OK` অথবা `204 No Content` | সম্পূর্ণ Editable Representation |
| `PATCH` | `/api/v1/products/{id}` | আংশিক Update | `200 OK` অথবা `204 No Content` | পরিবর্তিত Field |
| `DELETE` | `/api/v1/products/{id}` | Product Delete | `204 No Content` | প্রয়োজন নেই |

### Example Requests

Product তৈরি:

```http
POST /api/v1/products
Content-Type: application/json

{
  "name": "Wireless Mouse",
  "price": 500,
  "stock": 20
}
```

শুধু দাম পরিবর্তন:

```http
PATCH /api/v1/products/prod_101
Content-Type: application/json

{
  "price": 450
}
```

Product Delete:

```http
DELETE /api/v1/products/prod_101
```

### Design Considerations

- সফলভাবে Resource তৈরি হলে `201 Created` Return করুন।
- Request সফল হলে এবং Response Representation দেওয়া হলে `200 OK` ব্যবহার করুন।
- Request সফল হলেও Response Body না থাকলে `204 No Content` ব্যবহার করুন।
- Requested Resource না থাকলে অথবা API-এর Disclosure Policy অনুযায়ী Access করা না গেলে `404 Not Found` ব্যবহার করা যেতে পারে।
- পরিবর্তন করার আগে Request Field এবং Business Rules Validate করুন।
- সাধারণ Customer-কে Admin-এর জন্য সংরক্ষিত Resource Create, Update অথবা Delete করতে দেবেন না।

CRUD হলো API Design-এর শুরু, সম্পূর্ণ API Design নয়। বাস্তব Business System-এ Payment, Refund, Booking, Cancellation এবং Approval-এর মতো Workflow-ও প্রয়োজন হয়।

---

## ১৪. Search, Filtering, Sorting ও Pagination API

### মূল ধারণা (Core Concept)

Database-এ অনেক ডেটা থাকলে একবারে সব Record Return করলে Response Time, Memory Consumption, Network Traffic এবং Database Load বেড়ে যেতে পারে।

Query Parameter ব্যবহার করে Client-কে প্রয়োজনীয় ডেটা নিয়ন্ত্রিতভাবে সরবরাহ করা যায়।

### ১. Filtering (ফিল্টারিং)

নির্দিষ্ট Condition অনুযায়ী Resource Return করাকে Filtering বলে।

উদাহরণ:

```http
GET /api/v1/products?category=electronics&brand=samsung
```

এর অর্থ:

- Electronics Category-এর Product Return করতে হবে।
- Samsung Brand-এর সঙ্গে মেলে এমন Product অন্তর্ভুক্ত করতে হবে।

একাধিক Filter কীভাবে একসঙ্গে কাজ করবে, Invalid Value কীভাবে Handle হবে এবং কোন Field Filter করা যাবে—এসব API Documentation-এ উল্লেখ করতে হবে।

### ২. Searching (সার্চ)

Text Query-এর সঙ্গে মেলে এমন Resource খুঁজে বের করাকে Searching বলে।

```http
GET /api/v1/products?q=wireless%20keyboard
```

এখানে `q` একটি প্রচলিত Naming Convention, বাধ্যতামূলক কোনো Standard নয়। API-তে `search`-এর মতো অন্য Parameter Name-ও ব্যবহার করা যায়।

কোন Field-এ Search হবে এবং Partial Match, Exact Match নাকি Full-Text Search ব্যবহার করা হবে, তা নির্ধারণ করতে হবে।

### ৩. Sorting (সর্টিং)

Response-এ Resource-গুলো কোন ক্রমে Return হবে, তা Sorting নির্ধারণ করে।

```http
GET /api/v1/products?sort=-price,createdAt
```

এই Convention অনুযায়ী:

- `-price` অর্থ দাম বড় থেকে ছোট (Descending)।
- `createdAt` অর্থ তৈরির সময় অনুযায়ী ছোট থেকে বড় (Ascending)।

এই Syntax API Design-এর একটি সিদ্ধান্ত, HTTP Standard নয়। কোন Field এবং Direction-এ Sorting করা যাবে, তা Document করতে হবে।

একই Sorting Value একাধিক Record-এর থাকলে Stable Pagination-এর জন্য একটি Unique Tie-Breaker ব্যবহার করুন।

উদাহরণ:

```http
GET /api/v1/products?sort=-createdAt,-id
```

### ৪. Offset-Based Pagination

Offset Pagination সহজ এবং Admin Table বা ছোট-মাঝারি Result Set-এর জন্য উপযোগী।

Request:

```http
GET /api/v1/products?page=2&limit=20
```

Example Response:

```json
{
  "data": [
    {
      "id": "prod_101",
      "name": "Wireless Mouse",
      "price": 500
    }
  ],
  "pagination": {
    "currentPage": 2,
    "pageSize": 20,
    "totalRecords": 500,
    "totalPages": 25
  }
}
```

সুবিধা:

- Implement করা সহজ।
- নির্দিষ্ট Page-এ সরাসরি যাওয়া যায়।
- Admin Interface-এর জন্য সুবিধাজনক।

সীমাবদ্ধতা:

- বড় Offset-এর ক্ষেত্রে Query ব্যয়বহুল হতে পারে।
- Request-এর মাঝখানে নতুন Record যোগ বা Delete হলে Page-গুলোর মধ্যে Record স্থান পরিবর্তন করতে পারে।
- Exact Total Count বের করতে অতিরিক্ত Database Load হতে পারে।

সবসময় `page` ও `limit` Validate করুন এবং সর্বোচ্চ Page Size নির্ধারণ করুন।

### ৫. Cursor-Based Pagination

Cursor Pagination আগের Result Set-এর শেষ Item অথবা অবস্থানকে Reference হিসেবে ব্যবহার করে।

উদাহরণ Request:

```http
GET /api/v1/products?limit=20&starting_after=prod_9872
```

Response-এর উদাহরণ:

```json
{
  "data": [
    {
      "id": "prod_9873",
      "name": "Keyboard",
      "price": 1200
    }
  ],
  "pagination": {
    "nextCursor": "prod_9892",
    "hasMore": true
  }
}
```

সুবিধা:

- উপযুক্ত Index থাকলে বড় Dataset-এ প্রায়ই ভালো Performance পাওয়া যায়।
- Social Feed, Timeline এবং Infinite Scrolling-এর জন্য উপযোগী।
- Offset Pagination-এর তুলনায় Page Shift-জনিত অনেক সমস্যা এড়ানো যায়।

সীমাবদ্ধতা:

- সরাসরি যেকোনো Page-এ যাওয়া কম সুবিধাজনক।
- সঠিক Cursor তৈরির জন্য Deterministic Ordering প্রয়োজন।
- শুধু ID-ভিত্তিক Cursor তখনই সঠিকভাবে কাজ করবে, যখন ID এবং Ordering Pagination Strategy-এর সঙ্গে সামঞ্জস্যপূর্ণ হবে।

শুধু Cursor ব্যবহার করলেই Query দ্রুত হয় না। Database Index, Filtering Condition, Ordering এবং Query Execution—সবকিছু Performance নির্ধারণ করে।

### ৬. একাধিক Query Parameter একসঙ্গে ব্যবহার

Client Filtering, Searching, Sorting এবং Pagination একসঙ্গে ব্যবহার করতে পারে।

```http
GET /api/v1/products?category=electronics&q=wireless&sort=-price,-id&page=1&limit=20
```

API Documentation-এ উল্লেখ করতে হবে:

- কোন Filter ও Searchable Field সমর্থিত।
- কোন Sorting Field এবং Direction বৈধ।
- Default ও Maximum Page Size কত।
- Pagination Response-এর Format কেমন।
- Invalid বা পরস্পরবিরোধী Parameter পাঠালে কী হবে।

**Senior Engineer Tip:** API Design শুধু Endpoint নির্বাচন করা নয়। একটি Production-Ready API Contract-এ Validation, Authorization, Business Constraints, Response Format, Error Handling, Pagination Behavior এবং Duplicate Request Handling-ও নির্ধারণ করতে হয়।

---
