# API Design: Authentication, Authorization & Security Best Practices
## Topics 22–28 | English & Bangla Learning Guide

This document covers essential API security concepts required to design secure, reliable, and production-ready APIs. It explains authentication, authorization, session management, JWT, access control, rate limiting, web security risks, and sensitive data protection with practical examples and implementation guidelines.

---

# Part 1: English Version

## 22. Authentication vs Authorization

### Core Concept

Authentication and authorization are two different security mechanisms that work together to protect APIs.

**Authentication (AuthN):** Authentication verifies the identity of a user or client. It answers the question: **Who are you?**

Examples:
- Logging in with an email and password.
- Verifying an OTP.
- Using a fingerprint or another supported authentication method.
- Validating a Firebase ID token or JWT.

**Authorization (AuthZ):** Authorization determines what an authenticated user or client is allowed to access or perform. It answers the question: **What are you allowed to do?**

Examples:
- A regular user can view and update their own profile.
- An administrator can manage users.
- A moderator can review reported content but cannot manage administrator accounts.

### Authentication vs Authorization

| Aspect | Authentication | Authorization |
|---|---|---|
| Purpose | Verify identity | Verify permissions |
| Main question | Who are you? | What can you do? |
| When it occurs | Before protected access is granted | After identity is established |
| Common mechanisms | Passwords, OTP, JWT validation, identity providers | RBAC, permissions, ownership policies |
| Failure response | `401 Unauthorized` | `403 Forbidden` |
| Example | Verify a user's access token | Check whether the user can delete a post |

> **Important:** A valid token proves that a credential is valid; it does not automatically grant permission to every resource.

### Request Processing Flow

1. The client sends a request containing its authentication credentials.
2. The server validates the credentials or access token.
3. The server identifies the user or client.
4. The authorization layer checks the required role, permission, and resource ownership.
5. The server performs the operation only if all required checks pass.

### Example

```http
GET /api/admin/users
Authorization: Bearer <access_token>
```

The server first validates the token. It then checks whether the authenticated user has permission to access the administrator endpoint.

If the token is invalid, the server returns `401 Unauthorized`. If the token is valid but the user lacks the required permission, the server returns `403 Forbidden`.

### What to Learn

- Authentication vs authorization.
- The `401` and `403` HTTP status codes.
- Middleware-based authentication.
- Role and permission checks.
- Resource ownership validation.
- Authentication and authorization at API endpoints.

---

## 23. Session vs JWT Authentication

### Core Concept

Session-based authentication and JWT-based authentication are two approaches to managing authenticated requests.

### A. Session-Based Authentication (Stateful)

In session-based authentication, the server creates a session after a successful login and stores session-related information on the server.

The client typically stores a session identifier in a cookie and sends that cookie with subsequent requests.

**Request flow:**

1. The user submits login credentials.
2. The server validates the credentials.
3. The server creates a session and stores its identifier and associated state.
4. The browser receives a session cookie.
5. The browser sends the cookie with subsequent requests.
6. The server validates the session before allowing protected operations.

**Advantages:**
- Sessions can be revoked centrally.
- Sensitive session state can remain on the server.
- Browser-based applications can use secure, HTTP-only cookies.

**Challenges:**
- Sessions must be stored and managed.
- Multiple application instances need access to shared session storage.
- Session expiration, cleanup, and revocation must be handled.

### B. JWT-Based Authentication (Token-Based)

JWT stands for **JSON Web Token**. It is a token format that can carry claims and be digitally signed or authenticated using a cryptographic mechanism.

After login, the server or identity provider issues an access token. The client sends that token with subsequent requests.

```http
GET /api/profile
Authorization: Bearer <access_token>
```

The server validates the token's signature, expiration, issuer, audience, and other required claims before accepting it.

**Advantages:**
- A service can validate a token without querying a central session store on every request.
- Tokens can support authentication across multiple services.
- Standard claims make interoperability easier.

**Challenges:**
- A stolen token may be usable until it expires or is otherwise rejected.
- Immediate revocation requires additional mechanisms.
- JWT payloads are encoded, not automatically encrypted.
- Key rotation and token expiration must be managed carefully.

> **Important:** JWT authentication is often stateless, but JWT-based systems are not necessarily completely stateless. They may use refresh-token storage, revocation lists, or session records.

### JWT Structure

A typical signed JWT contains three parts:

```text
Header.Payload.Signature
```

1. **Header:** Specifies token metadata, including the signing algorithm.
2. **Payload:** Contains claims such as subject, issuer, expiration, and possibly roles.
3. **Signature:** Allows the recipient to verify that the signed content has not been altered and was signed by an accepted key.

Example payload:

```json
{
  "sub": "user_123",
  "role": "user",
  "iss": "https://auth.example.com",
  "aud": "api.example.com",
  "exp": 1790000000
}
```

This is an illustrative payload, not a production token. Real tokens must use appropriate timestamps and validated claims.

### Access Token vs Refresh Token

- **Access Token:** A short-lived credential used to access protected APIs.
- **Refresh Token:** A credential used to obtain a new access token without requiring the user to log in again.

Recommended practices:
- Keep access tokens short-lived.
- Store refresh tokens securely.
- Rotate refresh tokens when appropriate and detect reuse.
- Revoke refresh tokens during logout or suspected compromise.
- Avoid storing sensitive information in JWT payloads.
- Validate token signatures and all required claims.

For browser applications, secure `HttpOnly`, `Secure`, and appropriate `SameSite` cookies can help protect credentials. If cookies are used for authentication, CSRF protection must also be considered.

### Session vs JWT Comparison

| Aspect | Session | JWT |
|---|---|---|
| Server-side state | Session state is stored server-side | Access-token validation may not require session lookup |
| Client storage | Usually a session cookie | Cookie or authorization header |
| Revocation | Usually straightforward with session deletion | Requires expiration or additional revocation mechanisms |
| Scalability | Requires shared or distributed session storage across instances | Can simplify distributed token validation |
| Main risk | Session theft or session fixation | Token theft or incorrect token validation |
| Best fit | Many traditional browser applications | Distributed APIs and service ecosystems when appropriate |

### What to Learn

- Stateful vs stateless authentication.
- JWT structure and claims.
- Access tokens and refresh tokens.
- Token expiration and revocation.
- Secure cookie configuration.
- Token signature, issuer, and audience validation.

---

## 24. RBAC and Resource Ownership Validation

### Core Concept

Authentication identifies the requester. Authorization determines whether that requester can perform a specific action on a particular resource.

**RBAC (Role-Based Access Control):** Permissions are assigned to roles, and users receive permissions through their assigned roles.

Common roles:
- `Admin`
- `Moderator`
- `User`

**Resource Ownership Validation:** The API checks whether the requester owns the requested resource or has another explicit permission to access it.

A user should not be able to modify another user's private data merely by changing a resource ID in the request.

### A. RBAC Example

```text
Admin:
  - Manage users
  - Delete posts
  - View administrative reports

Moderator:
  - Review reported posts
  - Remove content when permitted

User:
  - View public posts
  - Create posts
  - Edit or delete owned posts
```

These permissions are examples. Actual permissions must follow the application's business requirements.

### B. Resource Ownership Example

Suppose User A creates a post:

```json
{
  "id": "post_101",
  "authorId": "user_A",
  "content": "My first post"
}
```

User B sends:

```http
DELETE /api/posts/post_101
Authorization: Bearer <user_B_access_token>
```

The API must verify that User B is allowed to delete `post_101`. If User B neither owns the post nor has an authorized administrative permission, the request must be denied.

### C. Preventing IDOR

**IDOR (Insecure Direct Object Reference)** occurs when an application exposes a resource identifier but fails to enforce access control on the referenced resource.

For example, changing:

```text
/api/users/user_A/profile
```

to:

```text
/api/users/user_B/profile
```

must not grant access to User B's private profile.

### Recommended Implementation Pattern

1. Authenticate the request.
2. Load the resource using its identifier.
3. Check the user's role and required permission.
4. Check resource ownership or another explicit access policy.
5. Perform the operation only after authorization succeeds.

Example:

```javascript
const post = await Post.findById(req.params.postId);

if (!post) {
  return res.status(404).json({
    message: "Post not found"
  });
}

const isOwner = post.authorId.toString() === req.user.id;
const isAdmin = req.user.role === "Admin";

if (!isOwner && !isAdmin) {
  return res.status(403).json({
    message: "You do not have permission to delete this post"
  });
}

await Post.findByIdAndDelete(req.params.postId);
```

This is an illustrative Express/Mongoose example. Production code must also consider concurrent changes, policy requirements, and whether administrator access is permitted for this operation.

Where practical, ownership restrictions can be enforced directly in database queries, such as querying a post by both its ID and the authenticated user's ID.

### What to Learn

- Role-Based Access Control (RBAC).
- Permission-based access control.
- Middleware for role verification.
- Resource ownership checks.
- IDOR and Broken Object Level Authorization (BOLA).
- Authorization at the database query level.
- Deny-by-default security policies.

---

## 25. API Keys and Service-to-Service Authentication

### Core Concept

APIs need to identify and authenticate not only human users but also external applications and internal services.

### A. API Key Authentication

An API key is a credential used to identify or authorize an application making API requests.

Example:

```http
GET /api/external/data
X-API-Key: <api_key>
```

API keys are commonly used for:
- Identifying third-party integrations.
- Applying usage quotas.
- Tracking API consumption.
- Controlling access to specific API products.

**Important:** An API key does not automatically prove a human user's identity and should not be treated as sufficient protection for sensitive user-specific operations.

Recommended practices:
- Generate high-entropy keys using a cryptographically secure random generator.
- Store a hash of the key when feasible.
- Associate each key with an owner, permissions, expiration policy, and usage limits.
- Support key rotation and revocation.
- Use HTTPS.
- Never commit secrets to Git or expose private API keys in frontend code.
- Prefer request headers over query parameters because URLs may appear in logs, browser history, and monitoring systems.

### B. Service-to-Service Authentication

In a microservices architecture, services must authenticate one another before accessing protected internal APIs.

Example:

```text
Booking Service
      |
      | Authenticated Request
      v
Payment Service
```

Common mechanisms include:

**1. Mutual TLS (mTLS)**

Both the client and server present certificates to authenticate each other and establish an encrypted connection.

**2. OAuth 2.0 Client Credentials Grant**

A service obtains an access token using its own client credentials and sends that token to another service.

**3. Signed Service Tokens**

Services use appropriately issued and validated tokens to establish service identity and permissions.

**4. Managed Workload Identity**

A cloud platform or identity system provides credentials to workloads without requiring long-lived secrets to be embedded in application code.

### Security Considerations

- Give each service only the permissions it needs.
- Keep internal endpoints protected; network location alone is not authentication.
- Use short-lived credentials where possible.
- Rotate secrets and certificates.
- Validate service identity and token audience.
- Keep service-to-service traffic encrypted.
- Audit sensitive internal operations.

### What to Learn

- API key generation, validation, rotation, and revocation.
- OAuth 2.0 client credentials.
- Mutual TLS.
- Service identity and least-privilege access.
- Secret management.
- Authentication between microservices.

---

## 26. Rate Limiting and Throttling

### Core Concept

Rate limiting and throttling help protect APIs from excessive traffic, resource exhaustion, and abuse.

**Rate Limiting:** Defines how many requests a client may make within a specified period.

Example:

```text
Maximum: 100 requests per minute per API key
```

When the limit is exceeded, the server may reject additional requests.

**Throttling:** Controls the rate at which requests are accepted or processed. Depending on the system, excess requests may be delayed, queued, or rejected.

Rate limiting and throttling are related concepts, but they are not identical. Throttling does not always mean slowing down requests; it can also mean enforcing a processing rate.

### Common Rate-Limiting Algorithms

**1. Fixed Window Counter**

Counts requests within fixed time intervals.

- Simple to implement.
- May allow a burst around a window boundary.

**2. Sliding Window Log**

Stores request timestamps and counts requests within a moving time interval.

- Accurate within the defined window.
- Can require significant memory for high traffic.

**3. Sliding Window Counter**

Combines time-window counters to estimate or calculate a moving request rate.

- Reduces boundary-related bursts.
- Often more memory-efficient than a full sliding-window log.

**4. Token Bucket**

Tokens are added to a bucket at a defined rate. Each request consumes a token.

- Supports controlled bursts.
- Commonly used for API rate limiting.

**5. Leaky Bucket**

Requests are processed or released at a controlled rate, depending on the implementation.

- Helps smooth bursts.
- Can be useful when downstream processing needs a steady flow.

### Implementing Rate Limiting with Redis

Redis can maintain shared counters or token-bucket state across multiple API instances.

Example policy:

```text
Key: rate_limit:user_123
Limit: 100 requests
Window: 60 seconds
```

A production implementation should use atomic operations or a Redis script to avoid race conditions between concurrent requests. It must also define how keys expire, how clients are identified, and how distributed instances share the same limit.

### Handling Rate-Limit Responses

When a request exceeds the permitted rate, an API can return:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 30
Content-Type: application/json
```

```json
{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Too many requests. Please try again later."
  }
}
```

The `Retry-After` value is illustrative and should reflect the actual retry policy.

### Rate-Limiting Strategies

Apply different limits to different types of requests:

- Login and OTP endpoints: strict limits to reduce brute-force attacks.
- Public read endpoints: limits based on IP, API key, or user.
- Expensive search endpoints: tighter limits based on resource consumption.
- Authenticated users: account-level quotas.
- Internal services: service-specific limits and capacity controls.

Do not rely exclusively on IP-based limiting because multiple users can share an IP address, and attackers can distribute traffic across many IP addresses.

### What to Learn

- Fixed Window, Sliding Window, Token Bucket, and Leaky Bucket.
- Redis-based distributed rate limiting.
- HTTP `429 Too Many Requests`.
- `Retry-After` and rate-limit response headers.
- Brute-force prevention.
- API quotas and fair usage policies.

---

## 27. CORS, CSRF, XSS, and Injection Risks

### Core Concept

Web security vulnerabilities can expose user data, compromise accounts, or allow unauthorized operations. API design must consider how browsers, clients, authentication mechanisms, and database queries interact.

### A. CORS (Cross-Origin Resource Sharing)

CORS is a browser-enforced mechanism that controls whether frontend JavaScript from one origin can access responses from another origin.

An origin consists of the scheme, hostname, and port.

Example:

```text
Frontend: https://app.example.com
API:      https://api.example.com
```

The API must return appropriate CORS headers for permitted origins and methods.

Best practices:
- Allow only trusted origins when possible.
- Restrict permitted methods and request headers.
- Handle preflight `OPTIONS` requests.
- Configure credentialed requests carefully.
- Do not combine `Access-Control-Allow-Credentials: true` with a wildcard allowed origin.

**Important:** CORS is not an authentication mechanism. Non-browser clients are not generally restricted by browser CORS enforcement.

### B. CSRF (Cross-Site Request Forgery)

CSRF occurs when an attacker causes a user's browser to send an unwanted request to a website where the user is already authenticated.

This risk is especially relevant when browsers automatically attach authentication cookies.

Defenses include:
- CSRF tokens for state-changing requests where appropriate.
- `SameSite` cookie settings.
- Checking `Origin` or, where appropriate, `Referer` headers.
- Avoiding state-changing operations through `GET` requests.
- Requiring appropriate authentication and authorization checks.

`SameSite` cookies provide useful protection but should not automatically be treated as a complete defense for every application.

### C. XSS (Cross-Site Scripting)

XSS occurs when an attacker injects executable content into a page that runs in another user's browser.

Common types:
- Stored XSS.
- Reflected XSS.
- DOM-based XSS.

Potential consequences:
- Unauthorized actions performed in the victim's browser.
- Exposure of accessible tokens or sensitive page data.
- Manipulation of application content.

Defenses include:
- Context-aware output encoding.
- Safe rendering APIs and frameworks.
- Avoiding unsafe HTML insertion.
- Sanitizing HTML when user-supplied HTML must be supported.
- Using a Content Security Policy (CSP) as an additional defense.
- Keeping dependencies updated.

`HttpOnly` cookies can prevent JavaScript from reading a session cookie directly, but they do not eliminate the risk of XSS.

### D. Injection Risks

Injection occurs when untrusted input changes the intended meaning of a command or query.

Examples include:
- SQL injection.
- NoSQL injection.
- Operating-system command injection.

Unsafe SQL example:

```javascript
const query =
  `SELECT * FROM users WHERE email = '${email}'`;
```

If untrusted input is inserted directly into a query string, the query may behave differently from what the developer intended.

Safer parameterized SQL:

```javascript
const result = await db.query(
  "SELECT * FROM users WHERE email = $1",
  [email]
);
```

For NoSQL databases, validate input types and structures, avoid passing arbitrary client-controlled query objects to the database, and use safe query-building practices.

### Security Checklist

- Validate inputs using explicit schemas.
- Use parameterized database queries.
- Enforce authorization independently of input validation.
- Apply output encoding and safe rendering.
- Configure CORS according to actual client requirements.
- Protect cookie-authenticated state-changing requests against CSRF.
- Keep dependencies and frameworks updated.
- Avoid exposing stack traces and sensitive internal errors.

### What to Learn

- CORS policies and preflight requests.
- CSRF and cookie-based authentication risks.
- Stored, reflected, and DOM-based XSS.
- SQL and NoSQL injection.
- Input validation vs output encoding.
- Parameterized queries and Content Security Policy.

---

## 28. Sensitive Data Protection and HTTPS

### Core Concept

API security requires protecting sensitive information both when it is stored and when it travels between systems.

Two important concepts are:

- **Data at Rest:** Data stored in databases, files, backups, or other storage systems.
- **Data in Transit:** Data transmitted between clients, APIs, databases, and services.

### A. Protecting Data at Rest

Sensitive data may include:
- Passwords.
- Authentication tokens.
- Personal information.
- Payment-related information.
- API keys and service credentials.

Different data types require different protection mechanisms.

**Password Hashing**

Passwords should not be stored in plaintext or encrypted using a reversible scheme merely for login verification.

Use a dedicated password-hashing algorithm such as:
- Argon2id.
- bcrypt.
- scrypt.

Password hashing is intentionally computationally expensive. Use an appropriate work factor and follow current security recommendations for the chosen library.

**Encryption**

Encryption protects data using cryptographic keys and allows authorized parties to decrypt it when necessary.

Examples:
- Database or disk encryption.
- Application-level encryption for selected sensitive fields.
- Encryption of backups.

Encryption at rest does not eliminate the need for access control, secure key management, and appropriate database permissions.

### B. Hashing vs Encryption

| Aspect | Hashing | Encryption |
|---|---|---|
| Main purpose | Verify or compare data without recovering the original | Protect data while allowing authorized recovery |
| Reversible | Designed to be one-way | Reversible with the correct key |
| Key required | Password hashing typically uses a salt and algorithm parameters | Requires appropriate encryption keys |
| Common use | Password verification and integrity-related operations | Sensitive data storage and secure communication |

Passwords should generally use dedicated password hashing, not ordinary fast hashes such as plain SHA-256.

### C. Protecting Data in Transit with HTTPS

HTTPS uses TLS to protect communication between a client and a server.

It provides:
- **Confidentiality:** Helps prevent unauthorized parties from reading transmitted data.
- **Integrity:** Helps detect unauthorized modification of data in transit.
- **Authentication:** Helps the client verify the server's identity through certificate validation.

Best practices:
- Enforce HTTPS for public APIs.
- Use valid TLS certificates and keep the TLS configuration updated.
- Redirect HTTP traffic to HTTPS where appropriate.
- Enable HTTP Strict Transport Security (HSTS) where suitable.
- Avoid transmitting credentials or sensitive data in URLs.
- Use TLS for internal service communication when required by the threat model.
- Never disable certificate verification in production clients.

TLS protects data in transit; it does not protect against compromised endpoints, insecure application logic, or unauthorized access by itself.

### D. Managing Secrets and Environment Variables

Store configuration and secrets outside source code.

Example `.env` file:

```env
DATABASE_URL=your_database_connection_string
JWT_SECRET=your_strong_secret
PAYMENT_API_KEY=your_payment_api_key
```

Recommended practices:
- Add `.env` files containing secrets to `.gitignore`.
- Never commit real credentials to a public repository.
- Use a secrets manager for production credentials when available.
- Restrict access to secrets using least privilege.
- Rotate exposed or compromised credentials.
- Avoid printing secrets in application logs.
- Separate development, testing, and production credentials.

Environment variables help separate configuration from code, but they are not a complete secrets-management solution by themselves.

### E. Additional Data Protection Practices

- Collect only the information the application needs.
- Return only the fields the client is authorized to see.
- Mask sensitive values in logs and API responses.
- Set appropriate data-retention and deletion policies.
- Restrict access to backups and production databases.
- Apply least-privilege permissions to application database accounts.
- Avoid exposing stack traces, internal identifiers, and secrets in error responses.

### What to Learn

- Data at rest vs data in transit.
- Password hashing with Argon2id or bcrypt.
- Encryption vs hashing.
- HTTPS and TLS certificates.
- Secure secret management.
- Environment variables and `.gitignore`.
- Data minimization, masking, and least privilege.

---

# Part 2: বাংলা সংস্করণ

## ২২. Authentication vs Authorization (প্রমাণীকরণ বনাম অনুমোদন)

### মূল ধারণা

Authentication এবং Authorization দুটি আলাদা Security Mechanism, যা একসঙ্গে API-কে সুরক্ষিত রাখে।

**Authentication (AuthN):** Authentication-এর মাধ্যমে কোনো User বা Client-এর পরিচয় যাচাই করা হয়। এর মূল প্রশ্ন: **আপনি কে?**

উদাহরণ:
- Email ও Password দিয়ে Login করা।
- OTP যাচাই করা।
- Fingerprint বা অন্য কোনো সমর্থিত Authentication Method ব্যবহার করা।
- Firebase ID Token বা JWT যাচাই করা।

**Authorization (AuthZ):** Authorization নির্ধারণ করে একজন Authenticated User বা Client কোন Resource Access করতে পারবে এবং কোন Operation সম্পন্ন করতে পারবে। এর মূল প্রশ্ন: **আপনি কী করার অনুমতি রাখেন?**

উদাহরণ:
- সাধারণ User নিজের Profile দেখতে ও Update করতে পারবে।
- Admin User Management করতে পারবে।
- Moderator Report করা Content Review করতে পারবে, কিন্তু Admin Account Manage করতে পারবে না।

### Authentication বনাম Authorization

| বিষয় | Authentication | Authorization |
|---|---|---|
| উদ্দেশ্য | পরিচয় যাচাই করা | Permission যাচাই করা |
| মূল প্রশ্ন | আপনি কে? | আপনি কী করতে পারবেন? |
| কখন কাজ করে | Protected Access দেওয়ার আগে | পরিচয় প্রতিষ্ঠিত হওয়ার পরে |
| সাধারণ পদ্ধতি | Password, OTP, JWT Validation, Identity Provider | RBAC, Permission, Ownership Policy |
| ব্যর্থ হলে | `401 Unauthorized` | `403 Forbidden` |
| উদাহরণ | User-এর Access Token যাচাই করা | User কোনো Post Delete করতে পারবে কি না যাচাই করা |

> **গুরুত্বপূর্ণ:** একটি Valid Token প্রমাণ করে যে Credential গ্রহণযোগ্য। কিন্তু এর অর্থ এই নয় যে User স্বয়ংক্রিয়ভাবে সব Resource Access করতে পারবে।

### Request Processing Flow

১. Client Authentication Credential-সহ Request পাঠায়।

২. Server Credential অথবা Access Token যাচাই করে।

৩. Server User বা Client-এর পরিচয় নির্ধারণ করে।

৪. Authorization Layer প্রয়োজনীয় Role, Permission এবং Resource Ownership যাচাই করে।

৫. সব প্রয়োজনীয় Check সফল হলে Server Operation সম্পন্ন করে।

### উদাহরণ

```http
GET /api/admin/users
Authorization: Bearer <access_token>
```

প্রথমে Server Token Validate করবে। এরপর Authenticated User-এর Admin Endpoint Access করার Permission আছে কি না তা যাচাই করবে।

Token Invalid হলে Server `401 Unauthorized` ফেরত দেবে। Token Valid হলেও প্রয়োজনীয় Permission না থাকলে `403 Forbidden` ফেরত দেবে।

### যা শিখবেন

- Authentication ও Authorization-এর পার্থক্য।
- `401` এবং `403` HTTP Status Code।
- Middleware-ভিত্তিক Authentication।
- Role ও Permission Check।
- Resource Ownership Validation।
- API Endpoint-এ Authentication ও Authorization প্রয়োগ।

---

## ২৩. Session vs JWT Authentication (সেশন বনাম জেটিডব্লিউটি প্রমাণীকরণ)

### মূল ধারণা

Session-based Authentication এবং JWT-based Authentication হলো Authenticated Request পরিচালনার দুটি পদ্ধতি।

### A. Session-Based Authentication (Stateful)

Session-based Authentication-এ Login সফল হলে Server একটি Session তৈরি করে এবং Server-Side-এ Session-সংক্রান্ত তথ্য সংরক্ষণ করে।

Client সাধারণত একটি Cookie-এর মধ্যে Session Identifier সংরক্ষণ করে এবং পরবর্তী Request-এ সেই Cookie পাঠায়।

**Request Flow:**

১. User Login Credential পাঠায়।

২. Server Credential যাচাই করে।

৩. Server একটি Session তৈরি করে এবং তার Identifier ও সংশ্লিষ্ট State সংরক্ষণ করে।

৪. Browser একটি Session Cookie পায়।

৫. Browser পরবর্তী Request-এ Cookie পাঠায়।

৬. Server Protected Operation অনুমোদন করার আগে Session যাচাই করে।

**সুবিধা:**
- Server থেকে Session সহজে Revoke করা যায়।
- Sensitive Session State Server-Side-এ রাখা যায়।
- Browser Application-এ Secure ও HTTP-only Cookie ব্যবহার করা যায়।

**চ্যালেঞ্জ:**
- Session Store ও Manage করতে হয়।
- একাধিক Application Instance থাকলে Shared Session Storage প্রয়োজন হতে পারে।
- Session Expiration, Cleanup ও Revocation পরিচালনা করতে হয়।

### B. JWT-Based Authentication (Token-Based)

JWT-এর পূর্ণরূপ **JSON Web Token**। এটি এমন একটি Token Format, যার মধ্যে Claims থাকতে পারে এবং যা Cryptographic Mechanism ব্যবহার করে Sign বা Authenticate করা যায়।

Login সফল হলে Server অথবা Identity Provider একটি Access Token ইস্যু করে। Client পরবর্তী Request-এ Token পাঠায়।

```http
GET /api/profile
Authorization: Bearer <access_token>
```

Server Token গ্রহণ করার আগে Signature, Expiration, Issuer, Audience এবং প্রয়োজনীয় অন্যান্য Claims যাচাই করে।

**সুবিধা:**
- প্রতিটি Request-এ Central Session Store Query না করেও Token Validate করা সম্ভব।
- একাধিক Service-এর মধ্যে Authentication পরিচালনা করা যায়।
- Standard Claims বিভিন্ন System-এর মধ্যে Interoperability সহজ করে।

**চ্যালেঞ্জ:**
- চুরি হওয়া Token Expire হওয়া বা অন্যভাবে Reject করা পর্যন্ত ব্যবহার করা যেতে পারে।
- তাৎক্ষণিক Revocation-এর জন্য অতিরিক্ত ব্যবস্থা প্রয়োজন হতে পারে।
- JWT Payload সাধারণত Encoded থাকে, Encrypted নয়।
- Signing Key Rotation ও Token Expiration সঠিকভাবে পরিচালনা করতে হয়।

> **গুরুত্বপূর্ণ:** JWT Authentication সাধারণত Stateless হতে পারে, কিন্তু JWT ব্যবহার করা মানেই সম্পূর্ণ System Stateless হবে এমন নয়। Refresh Token Storage, Revocation List বা Session Record ব্যবহার করা হতে পারে।

### JWT-এর গঠন

একটি সাধারণ Signed JWT-এর তিনটি অংশ থাকে:

```text
Header.Payload.Signature
```

১. **Header:** Token-এর Metadata এবং Signing Algorithm-সংক্রান্ত তথ্য থাকে।

২. **Payload:** Subject, Issuer, Expiration এবং প্রয়োজনে Role-এর মতো Claims থাকে।

৩. **Signature:** Signed Content পরিবর্তন করা হয়েছে কি না এবং সেটি গ্রহণযোগ্য Key দিয়ে Sign করা হয়েছে কি না যাচাই করতে সাহায্য করে।

উদাহরণ Payload:

```json
{
  "sub": "user_123",
  "role": "user",
  "iss": "https://auth.example.com",
  "aud": "api.example.com",
  "exp": 1790000000
}
```

এটি শুধু একটি উদাহরণ; Production Token নয়। বাস্তবে সঠিক Timestamp এবং যাচাইযোগ্য Claims ব্যবহার করতে হবে।

### Access Token বনাম Refresh Token

- **Access Token:** স্বল্প সময়ের জন্য ব্যবহৃত Credential, যা দিয়ে Protected API Access করা হয়।
- **Refresh Token:** User-কে আবার Login না করিয়ে নতুন Access Token পাওয়ার জন্য ব্যবহৃত Credential।

প্রস্তাবিত Best Practices:

- Access Token-এর Lifetime তুলনামূলকভাবে ছোট রাখুন।
- Refresh Token নিরাপদভাবে সংরক্ষণ করুন।
- প্রয়োজন অনুযায়ী Refresh Token Rotate করুন এবং Reuse শনাক্ত করুন।
- Logout বা Compromise সন্দেহ হলে Refresh Token Revoke করুন।
- JWT Payload-এ Sensitive Information রাখবেন না।
- Token Signature এবং প্রয়োজনীয় সব Claims Validate করুন।

Browser Application-এ Secure, `HttpOnly` এবং উপযুক্ত `SameSite` Cookie Credential সুরক্ষায় সাহায্য করতে পারে। Authentication-এর জন্য Cookie ব্যবহার করলে CSRF Protection-ও বিবেচনা করতে হবে।

### Session বনাম JWT Comparison

| বিষয় | Session | JWT |
|---|---|---|
| Server-Side State | Server-এ Session State থাকে | Access Token Validate করতে সব সময় Session Lookup প্রয়োজন হয় না |
| Client Storage | সাধারণত Session Cookie | Cookie অথবা Authorization Header |
| Revocation | Session Delete করে সাধারণত সহজে করা যায় | Expiration বা অতিরিক্ত Revocation Mechanism দরকার হতে পারে |
| Scalability | একাধিক Instance-এর জন্য Shared বা Distributed Session Storage দরকার হতে পারে | Distributed Token Validation সহজ হতে পারে |
| প্রধান ঝুঁকি | Session Theft বা Session Fixation | Token Theft বা ভুল Token Validation |
| উপযুক্ত ব্যবহার | প্রচলিত Browser Application | উপযুক্ত ক্ষেত্রে Distributed API ও Service Ecosystem |

### যা শিখবেন

- Stateful বনাম Stateless Authentication।
- JWT Structure ও Claims।
- Access Token ও Refresh Token।
- Token Expiration ও Revocation।
- Secure Cookie Configuration।
- Token Signature, Issuer ও Audience Validation।

---

## ২৪. RBAC ও Resource Ownership Validation

### মূল ধারণা

Authentication Request পাঠানো ব্যক্তির পরিচয় নির্ধারণ করে। Authorization নির্ধারণ করে সেই ব্যক্তি নির্দিষ্ট Resource-এর ওপর নির্দিষ্ট Action সম্পন্ন করতে পারবেন কি না।

**RBAC (Role-Based Access Control):** Role-এর সঙ্গে Permission যুক্ত থাকে এবং User তার Assigned Role-এর মাধ্যমে Permission পায়।

সাধারণ Role:
- `Admin`
- `Moderator`
- `User`

**Resource Ownership Validation:** Request পাঠানো User নির্দিষ্ট Resource-এর মালিক কি না অথবা অন্য কোনো Explicit Permission-এর মাধ্যমে সেটি Access করার অধিকার রাখেন কি না, তা যাচাই করা।

শুধু Request-এর Resource ID পরিবর্তন করে একজন User যেন অন্য User-এর ব্যক্তিগত Data পরিবর্তন করতে না পারে, সেটি নিশ্চিত করতে হবে।

### A. RBAC-এর উদাহরণ

```text
Admin:
  - User Manage করা
  - Post Delete করা
  - Administrative Report দেখা

Moderator:
  - Report করা Post Review করা
  - অনুমোদিত ক্ষেত্রে Content Remove করা

User:
  - Public Post দেখা
  - Post তৈরি করা
  - নিজের Post Edit বা Delete করা
```

এগুলো উদাহরণমাত্র। প্রকৃত Permission নির্ধারণ করতে হবে Application-এর Business Requirements অনুযায়ী।

### B. Resource Ownership-এর উদাহরণ

ধরা যাক, User A একটি Post তৈরি করেছেন:

```json
{
  "id": "post_101",
  "authorId": "user_A",
  "content": "My first post"
}
```

User B নিচের Request পাঠালেন:

```http
DELETE /api/posts/post_101
Authorization: Bearer <user_B_access_token>
```

API-কে যাচাই করতে হবে User B `post_101` Delete করতে পারবেন কি না। User B যদি Post-এর Owner না হন এবং তাঁর কোনো অনুমোদিত Administrative Permission-ও না থাকে, তাহলে Request Reject করতে হবে।

### C. IDOR প্রতিরোধ

**IDOR (Insecure Direct Object Reference)** হলো এমন একটি Security Vulnerability, যেখানে Application Resource Identifier প্রকাশ করলেও সেই Resource Access করার Permission সঠিকভাবে যাচাই করে না।

উদাহরণ:

```text
/api/users/user_A/profile
```

পরিবর্তন করে:

```text
/api/users/user_B/profile
```

লিখলেই User B-এর Private Profile Access করা যাবে না।

### প্রস্তাবিত Implementation Pattern

১. Request Authenticate করুন।

২. Resource Identifier ব্যবহার করে Resource Load করুন।

৩. User-এর Role এবং প্রয়োজনীয় Permission Check করুন।

৪. Resource Ownership অথবা অন্য কোনো Explicit Access Policy যাচাই করুন।

৫. Authorization সফল হলেই Operation সম্পন্ন করুন।

উদাহরণ:

```javascript
const post = await Post.findById(req.params.postId);

if (!post) {
  return res.status(404).json({
    message: "Post not found"
  });
}

const isOwner = post.authorId.toString() === req.user.id;
const isAdmin = req.user.role === "Admin";

if (!isOwner && !isAdmin) {
  return res.status(403).json({
    message: "You do not have permission to delete this post"
  });
}

await Post.findByIdAndDelete(req.params.postId);
```

এটি Express ও Mongoose-এর একটি উদাহরণ। Production Code-এ Concurrent Change, Policy Requirements এবং নির্দিষ্ট Operation-এ Admin Access অনুমোদিত কি না, সেগুলোও বিবেচনা করতে হবে।

যেখানে সম্ভব, Database Query-তেই Ownership Restriction প্রয়োগ করা ভালো। যেমন, Post ID-এর পাশাপাশি Authenticated User-এর ID ব্যবহার করে Post Query করা।

### যা শিখবেন

- Role-Based Access Control (RBAC)।
- Permission-Based Access Control।
- Role Verification Middleware।
- Resource Ownership Check।
- IDOR ও Broken Object Level Authorization (BOLA)।
- Database Query Level-এ Authorization।
- Deny-by-Default Security Policy।

---

## ২৫. API Key ও Service-to-Service Authentication

### মূল ধারণা

API-তে শুধু Human User নয়, External Application এবং Internal Service-কেও Identify ও Authenticate করতে হয়।

### A. API Key Authentication

API Key হলো একটি Credential, যা API Request পাঠানো Application-কে Identify বা Authorize করতে ব্যবহৃত হয়।

উদাহরণ:

```http
GET /api/external/data
X-API-Key: <api_key>
```

API Key সাধারণত ব্যবহৃত হয়:

- Third-party Integration শনাক্ত করতে।
- Usage Quota প্রয়োগ করতে।
- API Consumption Track করতে।
- নির্দিষ্ট API Product-এর Access নিয়ন্ত্রণ করতে।

**গুরুত্বপূর্ণ:** API Key থাকলেই কোনো Human User-এর পরিচয় প্রমাণিত হয় না। Sensitive User-specific Operation-এর জন্য শুধু API Key-এর ওপর নির্ভর করা উচিত নয়।

প্রস্তাবিত Best Practices:

- Cryptographically Secure Random Generator দিয়ে শক্তিশালী API Key তৈরি করুন।
- সম্ভব হলে Key-এর Hash সংরক্ষণ করুন।
- প্রতিটি Key-এর Owner, Permission, Expiration Policy ও Usage Limit নির্ধারণ করুন।
- Key Rotation ও Revocation-এর ব্যবস্থা রাখুন।
- HTTPS ব্যবহার করুন।
- Secret Git-এ Commit করবেন না এবং Private API Key Frontend Code-এ প্রকাশ করবেন না।
- Query Parameter-এর পরিবর্তে Header ব্যবহার করুন, কারণ URL Log, Browser History ও Monitoring System-এ সংরক্ষিত হতে পারে।

### B. Service-to-Service Authentication

Microservices Architecture-এ Protected Internal API Access করার আগে Service-গুলোকে একে অপরকে Authenticate করতে হয়।

উদাহরণ:

```text
Booking Service
      |
      | Authenticated Request
      v
Payment Service
```

প্রচলিত পদ্ধতি:

**১. Mutual TLS (mTLS)**

Client ও Server উভয়েই Certificate ব্যবহার করে একে অপরকে Authenticate করে এবং Encrypted Connection স্থাপন করে।

**২. OAuth 2.0 Client Credentials Grant**

একটি Service তার নিজস্ব Client Credential ব্যবহার করে Access Token সংগ্রহ করে এবং অন্য Service-এর কাছে সেই Token পাঠায়।

**৩. Signed Service Token**

Service-এর পরিচয় ও Permission প্রতিষ্ঠা করতে যথাযথভাবে Issued এবং Validated Token ব্যবহার করা হয়।

**৪. Managed Workload Identity**

Cloud Platform বা Identity System Application Code-এ Long-lived Secret রাখার প্রয়োজন ছাড়াই Workload-কে Credential প্রদান করতে পারে।

### Security Considerations

- প্রতিটি Service-কে শুধু প্রয়োজনীয় Permission দিন।
- Internal Endpoint সুরক্ষিত রাখুন; শুধু Network-এর ভেতরে থাকা Authentication-এর বিকল্প নয়।
- সম্ভব হলে Short-lived Credential ব্যবহার করুন।
- Secret ও Certificate Rotate করুন।
- Service Identity এবং Token Audience Validate করুন।
- Service-to-Service Traffic Encrypt করুন।
- Sensitive Internal Operation Audit করুন।

### যা শিখবেন

- API Key তৈরি, Validation, Rotation ও Revocation।
- OAuth 2.0 Client Credentials।
- Mutual TLS।
- Service Identity ও Least-Privilege Access।
- Secret Management।
- Microservices-এর মধ্যে Authentication।

---

## ২৬. Rate Limiting ও Throttling

### মূল ধারণা

Rate Limiting ও Throttling API-কে অতিরিক্ত Traffic, Resource Exhaustion এবং Abuse থেকে সুরক্ষিত রাখতে সাহায্য করে।

**Rate Limiting:** নির্দিষ্ট সময়ে একটি Client সর্বোচ্চ কতটি Request পাঠাতে পারবে, তা নির্ধারণ করে।

উদাহরণ:

```text
প্রতি API Key-তে প্রতি মিনিটে সর্বোচ্চ ১০০টি Request
```

Limit অতিক্রম করলে Server অতিরিক্ত Request Reject করতে পারে।

**Throttling:** Request গ্রহণ বা Process করার গতি নিয়ন্ত্রণ করে। System-এর Design অনুযায়ী অতিরিক্ত Request Delay করা, Queue-তে রাখা অথবা Reject করা হতে পারে।

Rate Limiting ও Throttling সম্পর্কিত হলেও একই বিষয় নয়। Throttling মানেই সব সময় Request ধীর করে দেওয়া নয়; নির্দিষ্ট Processing Rate বজায় রাখাও এর অংশ।

### প্রচলিত Rate-Limiting Algorithm

**১. Fixed Window Counter**

নির্দিষ্ট সময়ের প্রতিটি Window-তে Request Count করে।

- Implement করা সহজ।
- Window-এর শুরু ও শেষে অল্প সময়ে বেশি Request আসতে পারে।

**২. Sliding Window Log**

একটি Moving Time Interval-এর মধ্যে Request Count করার জন্য Timestamp সংরক্ষণ করে।

- নির্দিষ্ট Window-এর মধ্যে নির্ভুল হিসাব করা যায়।
- High Traffic-এ বেশি Memory লাগতে পারে।

**৩. Sliding Window Counter**

Moving Request Rate হিসাব করতে একাধিক Time Window-এর Counter ব্যবহার করে।

- Window Boundary-তে অতিরিক্ত Burst কমাতে সাহায্য করে।
- সম্পূর্ণ Sliding Window Log-এর তুলনায় Memory কম লাগতে পারে।

**৪. Token Bucket**

নির্দিষ্ট Rate-এ Bucket-এ Token যোগ হয়। প্রতিটি Request-এর জন্য একটি Token খরচ হয়।

- নিয়ন্ত্রিত Burst অনুমোদন করে।
- API Rate Limiting-এ বহুল ব্যবহৃত।

**৫. Leaky Bucket**

Implementation অনুযায়ী Request একটি নিয়ন্ত্রিত Rate-এ Process বা Release করা হয়।

- Request Burst নিয়ন্ত্রণ করতে সাহায্য করে।
- Downstream System-এ স্থির Traffic Flow বজায় রাখতে কার্যকর হতে পারে।

### Redis দিয়ে Rate Limiting

Redis ব্যবহার করে একাধিক API Instance-এর মধ্যে Shared Counter অথবা Token Bucket State সংরক্ষণ করা যায়।

উদাহরণ:

```text
Key: rate_limit:user_123
Limit: 100 requests
Window: 60 seconds
```

Production Implementation-এ Concurrent Request-এর Race Condition এড়াতে Atomic Operation অথবা Redis Script ব্যবহার করা উচিত। পাশাপাশি Key Expiration, Client Identification এবং Distributed Instance-গুলোর মধ্যে একই Limit কীভাবে বজায় থাকবে, তা নির্ধারণ করতে হবে।

### Rate Limit অতিক্রম করলে Response

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 30
Content-Type: application/json
```

```json
{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Too many requests. Please try again later."
  }
}
```

এখানে `Retry-After` একটি উদাহরণ। বাস্তবে এটি System-এর Retry Policy অনুযায়ী নির্ধারণ করতে হবে।

### Rate-Limiting Strategy

Request-এর ধরন অনুযায়ী আলাদা Limit প্রয়োগ করুন:

- Login ও OTP Endpoint: Brute-force Attack কমাতে কঠোর Limit।
- Public Read Endpoint: IP, API Key অথবা User অনুযায়ী Limit।
- Expensive Search Endpoint: Resource Consumption অনুযায়ী সীমিত Request।
- Authenticated User: Account-level Quota।
- Internal Service: Service-specific Limit ও Capacity Control।

শুধু IP-Based Limiting-এর ওপর নির্ভর করবেন না। কারণ অনেক User একই IP ব্যবহার করতে পারে এবং Attacker বিভিন্ন IP ব্যবহার করে Request পাঠাতে পারে।

### যা শিখবেন

- Fixed Window, Sliding Window, Token Bucket ও Leaky Bucket।
- Redis-ভিত্তিক Distributed Rate Limiting।
- HTTP `429 Too Many Requests`।
- `Retry-After` ও Rate-Limit Response Header।
- Brute-force Prevention।
- API Quota ও Fair Usage Policy।

---

## ২৭. CORS, CSRF, XSS ও Injection Risks

### মূল ধারণা

Web Security Vulnerability-এর কারণে User Data প্রকাশ, Account Compromise অথবা Unauthorized Operation হতে পারে। API Design করার সময় Browser, Client, Authentication Mechanism এবং Database Query-এর পারস্পরিক সম্পর্ক বিবেচনা করতে হবে।

### A. CORS (Cross-Origin Resource Sharing)

CORS হলো Browser-Enforced একটি Mechanism, যা নির্ধারণ করে একটি Origin-এর Frontend JavaScript অন্য Origin-এর Response Access করতে পারবে কি না।

একটি Origin গঠিত হয় Scheme, Hostname ও Port দিয়ে।

উদাহরণ:

```text
Frontend: https://app.example.com
API:      https://api.example.com
```

অনুমোদিত Origin ও Method-এর জন্য API-কে উপযুক্ত CORS Header ফেরত দিতে হয়।

Best Practices:

- সম্ভব হলে শুধু Trusted Origin Allow করুন।
- অনুমোদিত Method ও Request Header সীমিত রাখুন।
- Preflight `OPTIONS` Request Handle করুন।
- Credential-সহ Request সতর্কতার সঙ্গে Configure করুন।
- `Access-Control-Allow-Credentials: true`-এর সঙ্গে Wildcard Allowed Origin ব্যবহার করবেন না।

**গুরুত্বপূর্ণ:** CORS Authentication Mechanism নয়। Browser-এর CORS Enforcement সাধারণত Non-browser Client-কে নিয়ন্ত্রণ করে না।

### B. CSRF (Cross-Site Request Forgery)

CSRF ঘটে যখন Attacker কোনো User-এর Browser দিয়ে এমন একটি অনাকাঙ্ক্ষিত Request পাঠায়, যেখানে User আগে থেকেই Authenticated অবস্থায় রয়েছেন।

Browser স্বয়ংক্রিয়ভাবে Authentication Cookie পাঠালে এই ঝুঁকি বিশেষভাবে গুরুত্বপূর্ণ।

প্রতিরোধের উপায়:

- প্রয়োজন অনুযায়ী State-changing Request-এ CSRF Token ব্যবহার করুন।
- `SameSite` Cookie Setting Configure করুন।
- `Origin` অথবা উপযুক্ত ক্ষেত্রে `Referer` Header যাচাই করুন।
- `GET` Request দিয়ে State পরিবর্তন করবেন না।
- যথাযথ Authentication ও Authorization Check বজায় রাখুন।

`SameSite` Cookie গুরুত্বপূর্ণ সুরক্ষা দেয়, কিন্তু প্রতিটি Application-এর জন্য এটিকে একমাত্র CSRF Defense হিসেবে বিবেচনা করা উচিত নয়।

### C. XSS (Cross-Site Scripting)

XSS ঘটে যখন Attacker কোনো Web Page-এ Executable Content Inject করে, যা অন্য User-এর Browser-এ Execute হয়।

প্রধান ধরন:

- Stored XSS।
- Reflected XSS।
- DOM-based XSS।

সম্ভাব্য ক্ষতি:

- Victim-এর Browser থেকে Unauthorized Action সম্পন্ন করা।
- JavaScript-এর Access আছে এমন Token বা Sensitive Page Data প্রকাশ।
- Application Content পরিবর্তন করা।

প্রতিরোধের উপায়:

- Context-aware Output Encoding ব্যবহার করুন।
- Safe Rendering API ও Framework ব্যবহার করুন।
- Unsafe HTML Insertion এড়িয়ে চলুন।
- User-supplied HTML সমর্থন করতে হলে উপযুক্ত Sanitization করুন।
- অতিরিক্ত সুরক্ষার জন্য Content Security Policy (CSP) ব্যবহার করুন।
- Dependency Updated রাখুন।

`HttpOnly` Cookie JavaScript-এর মাধ্যমে সরাসরি Session Cookie পড়া ঠেকাতে পারে, কিন্তু XSS-এর সব ঝুঁকি দূর করে না।

### D. Injection Risks

Injection ঘটে যখন Untrusted Input কোনো Command বা Query-এর নির্ধারিত অর্থ পরিবর্তন করে দেয়।

উদাহরণ:

- SQL Injection।
- NoSQL Injection।
- Operating-System Command Injection।

Unsafe SQL Example:

```javascript
const query =
  `SELECT * FROM users WHERE email = '${email}'`;
```

Untrusted Input সরাসরি Query String-এ যুক্ত করলে Query Developer-এর প্রত্যাশার বাইরে কাজ করতে পারে।

নিরাপদ Parameterized SQL:

```javascript
const result = await db.query(
  "SELECT * FROM users WHERE email = $1",
  [email]
);
```

NoSQL Database-এর ক্ষেত্রে Input-এর Type ও Structure Validate করতে হবে। Client-নিয়ন্ত্রিত Arbitrary Query Object সরাসরি Database-এ পাঠানো এড়িয়ে চলতে হবে এবং Safe Query-Building Practice অনুসরণ করতে হবে।

### Security Checklist

- নির্দিষ্ট Schema অনুযায়ী Input Validate করুন।
- Parameterized Database Query ব্যবহার করুন।
- Input Validation-এর পাশাপাশি Authorization Enforce করুন।
- Output Encoding ও Safe Rendering ব্যবহার করুন।
- প্রকৃত Client Requirement অনুযায়ী CORS Configure করুন।
- Cookie-based Authentication-এর State-changing Request-এ CSRF Protection দিন।
- Framework ও Dependency Updated রাখুন।
- Stack Trace এবং Sensitive Internal Error প্রকাশ করবেন না।

### যা শিখবেন

- CORS Policy ও Preflight Request।
- CSRF এবং Cookie-based Authentication-এর ঝুঁকি।
- Stored, Reflected ও DOM-based XSS।
- SQL ও NoSQL Injection।
- Input Validation বনাম Output Encoding।
- Parameterized Query ও Content Security Policy।

---

## ২৮. Sensitive Data Protection ও HTTPS

### মূল ধারণা

API Security নিশ্চিত করতে Data সংরক্ষিত অবস্থায় এবং এক System থেকে অন্য System-এ যাওয়ার সময়—উভয় ক্ষেত্রেই সুরক্ষা দিতে হয়।

দুটি গুরুত্বপূর্ণ ধারণা:

- **Data at Rest:** Database, File, Backup অথবা অন্য Storage System-এ সংরক্ষিত Data।
- **Data in Transit:** Client, API, Database ও Service-এর মধ্যে আদান-প্রদান হওয়া Data।

### A. Data at Rest সুরক্ষা

Sensitive Data-এর উদাহরণ:

- Password।
- Authentication Token।
- Personal Information।
- Payment-related Information।
- API Key ও Service Credential।

ভিন্ন ধরনের Data-এর জন্য ভিন্ন Protection Mechanism প্রয়োজন।

**Password Hashing**

Password কখনো Plaintext-এ সংরক্ষণ করা উচিত নয়। Login Verification-এর জন্য Reversible Encryption ব্যবহার করাও সাধারণত উপযুক্ত নয়।

Password Hashing-এর জন্য Dedicated Algorithm ব্যবহার করুন:

- Argon2id।
- bcrypt।
- scrypt।

Password Hashing ইচ্ছাকৃতভাবে Computationally Expensive করা হয়। ব্যবহৃত Library-এর বর্তমান Security Recommendation অনুযায়ী উপযুক্ত Work Factor নির্ধারণ করুন।

**Encryption**

Encryption Cryptographic Key ব্যবহার করে Data সুরক্ষিত রাখে এবং অনুমোদিত পক্ষকে প্রয়োজন হলে Data Decrypt করার সুযোগ দেয়।

উদাহরণ:

- Database বা Disk Encryption।
- নির্দিষ্ট Sensitive Field-এর Application-level Encryption।
- Backup Encryption।

Data at Rest Encrypt করলেই Access Control, Secure Key Management এবং Database Permission-এর প্রয়োজন শেষ হয়ে যায় না।

### B. Hashing বনাম Encryption

| বিষয় | Hashing | Encryption |
|---|---|---|
| মূল উদ্দেশ্য | Original Data পুনরুদ্ধার না করে যাচাই বা তুলনা করা | Data সুরক্ষিত রেখে অনুমোদিতভাবে পুনরুদ্ধার করা |
| Reversible | একমুখী হওয়ার জন্য ডিজাইন করা | সঠিক Key দিয়ে Decrypt করা যায় |
| Key-এর প্রয়োজন | Password Hashing-এ সাধারণত Salt ও Algorithm Parameter লাগে | উপযুক্ত Encryption Key লাগে |
| সাধারণ ব্যবহার | Password Verification ও Integrity-সম্পর্কিত কাজ | Sensitive Data Storage ও Secure Communication |

Password-এর জন্য সাধারণ Fast Hash যেমন Plain SHA-256-এর পরিবর্তে Dedicated Password Hashing Algorithm ব্যবহার করা উচিত।

### C. HTTPS দিয়ে Data in Transit সুরক্ষা

HTTPS, TLS ব্যবহার করে Client ও Server-এর মধ্যে Communication সুরক্ষিত করে।

এটি প্রদান করে:

- **Confidentiality:** অননুমোদিত পক্ষের Data পড়ার ঝুঁকি কমায়।
- **Integrity:** চলমান Data-তে অননুমোদিত পরিবর্তন শনাক্ত করতে সাহায্য করে।
- **Authentication:** Certificate Validation-এর মাধ্যমে Client-কে Server-এর পরিচয় যাচাই করতে সাহায্য করে।

Best Practices:

- Public API-তে HTTPS Enforce করুন।
- Valid TLS Certificate ব্যবহার করুন এবং TLS Configuration Updated রাখুন।
- উপযুক্ত ক্ষেত্রে HTTP Traffic-কে HTTPS-এ Redirect করুন।
- প্রয়োজন অনুযায়ী HTTP Strict Transport Security (HSTS) Enable করুন।
- URL-এ Credential বা Sensitive Data পাঠাবেন না।
- Threat Model অনুযায়ী Internal Service Communication-এ TLS ব্যবহার করুন।
- Production Client-এ Certificate Verification Disable করবেন না।

TLS Data in Transit সুরক্ষিত করে; কিন্তু Compromised Endpoint, Insecure Application Logic অথবা Unauthorized Access নিজে থেকে প্রতিরোধ করতে পারে না।

### D. Secret ও Environment Variable Management

Configuration এবং Secret Source Code-এর বাইরে সংরক্ষণ করুন।

উদাহরণ `.env` File:

```env
DATABASE_URL=your_database_connection_string
JWT_SECRET=your_strong_secret
PAYMENT_API_KEY=your_payment_api_key
```

প্রস্তাবিত Best Practices:

- Secret-যুক্ত `.env` File `.gitignore`-এ রাখুন।
- Public Repository-তে Real Credential Commit করবেন না।
- Production Credential-এর জন্য সম্ভব হলে Secrets Manager ব্যবহার করুন।
- Least Privilege অনুসারে Secret Access সীমিত রাখুন।
- Secret প্রকাশিত বা Compromise হলে Rotate করুন।
- Application Log-এ Secret Print করবেন না।
- Development, Testing ও Production-এর Credential আলাদা রাখুন।

Environment Variable Code থেকে Configuration আলাদা রাখতে সাহায্য করে, কিন্তু এটি একাই সম্পূর্ণ Secrets Management Solution নয়।

### E. অতিরিক্ত Data Protection Practice

- Application-এর যতটুকু Data প্রয়োজন, শুধু ততটুকু সংগ্রহ করুন।
- Client-কে শুধু তার অনুমোদিত Field ফেরত দিন।
- Log ও API Response-এ Sensitive Value Mask করুন।
- উপযুক্ত Data Retention ও Deletion Policy রাখুন।
- Backup ও Production Database-এর Access সীমিত রাখুন।
- Application Database Account-এ Least-Privilege Permission দিন।
- Error Response-এ Stack Trace, Internal Identifier ও Secret প্রকাশ করবেন না।

### যা শিখবেন

- Data at Rest বনাম Data in Transit।
- Argon2id বা bcrypt দিয়ে Password Hashing।
- Encryption বনাম Hashing।
- HTTPS ও TLS Certificate।
- Secure Secret Management।
- Environment Variable ও `.gitignore`।
- Data Minimization, Masking ও Least Privilege।

---

# Final Learning Checklist

Use this checklist to track your progress while learning API Authentication, Authorization, and Security.

- [ ] Understand Authentication vs Authorization.
- [ ] Implement Session-based and JWT-based Authentication.
- [ ] Understand JWT Claims, Expiration, and Refresh Tokens.
- [ ] Implement RBAC and Resource Ownership Validation.
- [ ] Prevent IDOR/BOLA vulnerabilities.
- [ ] Secure API Keys and Service-to-Service Communication.
- [ ] Implement Rate Limiting using Redis.
- [ ] Understand Fixed Window, Sliding Window, Token Bucket, and Leaky Bucket.
- [ ] Configure CORS correctly.
- [ ] Understand and mitigate CSRF and XSS.
- [ ] Prevent SQL and NoSQL Injection.
- [ ] Protect sensitive data using appropriate hashing and encryption.
- [ ] Enforce HTTPS and configure TLS correctly.
- [ ] Manage secrets securely.
- [ ] Test authentication, authorization, and security failure scenarios.

## Practical Goal

After completing these topics, you should be able to design API security requirements from a problem statement, determine who can access each endpoint, validate resource ownership, choose an appropriate authentication strategy, define rate limits, and identify common security vulnerabilities before implementation.
