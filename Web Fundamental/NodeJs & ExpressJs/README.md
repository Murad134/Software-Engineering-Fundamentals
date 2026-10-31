# Node.js, Express & Authentication — Interview Preparation

This section covers important **Node.js, Express.js, Authentication, Authorization, JWT, RBAC, and Firebase Authentication** concepts for Junior Software Engineer interviews and viva preparation.

প্রতিটি প্রশ্নের উত্তর English ও বাংলা—দুই ভাষায় দেওয়া হয়েছে, যাতে technical concepts বোঝা এবং interview-তে explain করা সহজ হয়।

---

# 7. Node.js + Express

## 153. What is Node.js?

**English:**

Node.js is a JavaScript runtime built on Chrome's V8 engine. It allows us to run JavaScript outside the browser, mainly for backend development.

**বাংলা:**

Node.js হলো V8 engine-এর উপর তৈরি JavaScript runtime। এর মাধ্যমে browser-এর বাইরে JavaScript দিয়ে backend/server application তৈরি করা যায়।

---

## 154. Why Node.js?

**English:**

I use Node.js because it is fast, lightweight, and supports non-blocking asynchronous operations. It is also suitable for building scalable APIs.

**বাংলা:**

Node.js fast এবং lightweight। এর asynchronous এবং non-blocking architecture-এর কারণে অনেক request efficiently handle করতে পারে।

---

## 155. Is Node.js single-threaded?

**English:**

Yes, Node.js mainly uses a single-threaded event loop for JavaScript execution. However, it can handle I/O operations using the underlying system and thread pool.

**বাংলা:**

হ্যাঁ, JavaScript execution মূলত একটি thread-এর event loop-এ হয়। তবে I/O operation-এর জন্য Node.js background thread pool এবং operating system ব্যবহার করতে পারে।

---

## 156. What is the Event Loop?

**English:**

The Event Loop allows Node.js to handle asynchronous operations without blocking the main thread. It checks for completed tasks and executes their callbacks.

**বাংলা:**

Event Loop asynchronous কাজগুলো handle করে main thread block না করে। কোনো asynchronous কাজ শেষ হলে তার callback বা continuation execute করে।

---

## 157. What is Asynchronous Programming?

**English:**

Asynchronous programming allows a program to start a task without waiting for it to finish before executing other code.

**বাংলা:**

Asynchronous programming-এ একটি কাজ শেষ হওয়ার জন্য পুরো program অপেক্ষা করে না। অন্য কাজ meanwhile চলতে পারে।

---

## 158. Synchronous vs Asynchronous?

**English:**

Synchronous code executes tasks sequentially and waits for each task to finish. Asynchronous code can continue other tasks while waiting for slow operations.

**বাংলা:**

Synchronous-এ একটার পর একটা কাজ হয় এবং আগের কাজ শেষ না হওয়া পর্যন্ত অপেক্ষা করে। Asynchronous-এ অপেক্ষা না করে অন্য কাজ চলতে পারে।

---

## 159. What is a Callback?

**English:**

A callback is a function passed to another function and executed later, usually after an asynchronous operation is completed.

**বাংলা:**

Callback হলো এমন একটি function যেটি অন্য function-এর argument হিসেবে পাঠানো হয় এবং পরে কোনো কাজ শেষ হলে execute করা হয়।

---

## 160. What is a Promise?

**English:**

A Promise represents the eventual result of an asynchronous operation. It can be in pending, fulfilled, or rejected state.

**বাংলা:**

Promise asynchronous operation-এর future result represent করে। এর তিনটি state হলো **Pending, Fulfilled এবং Rejected**।

---

## 161. What is async/await?

**English:**

`async/await` is a cleaner way to work with Promises. It makes asynchronous code look more like synchronous code and improves readability.

**বাংলা:**

`async/await` Promise handle করার সহজ syntax। এতে asynchronous code অনেক বেশি readable হয়।

---

## 162. What is Middleware?

**English:**

Middleware is a function that runs between receiving a request and sending the response. It can modify the request, response, or perform checks.

**বাংলা:**

Middleware হলো request এবং response-এর মাঝখানে execute হওয়া function। যেমন authentication, logging, validation ইত্যাদি।

---

## 163. How does Express Middleware work?

**English:**

Express executes middleware functions in order. A middleware can end the response or call `next()` to pass control to the next middleware.

**বাংলা:**

Express middleware-গুলো sequentially execute করে। Middleware response পাঠাতে পারে অথবা `next()` call করে পরের middleware-এ যেতে পারে।

---

## 164. What is Routing?

**English:**

Routing defines how an application responds to different HTTP methods and URL paths.

**বাংলা:**

Routing নির্ধারণ করে কোন URL এবং HTTP method-এর request কোন handler/controller-এর কাছে যাবে।

**Example:**

```http
GET /users     → Get users
POST /users    → Create user
GET /users/:id → Get a specific user
DELETE /users/:id → Delete user
```

---

## 165. What is a Controller?

**English:**

A controller handles the incoming request and sends the appropriate response. It usually coordinates between routes and the service layer.

**বাংলা:**

Controller request receive করে এবং appropriate response দেয়। সাধারণত এটি route এবং service layer-এর মধ্যে coordination করে।

---

## 166. What is a Service Layer?

**English:**

The service layer contains the main business logic of the application. It keeps business logic separate from controllers and routes.

**বাংলা:**

Service layer-এ মূল business logic থাকে। এতে controller পরিষ্কার থাকে এবং code maintain করা সহজ হয়।

---

## 167. What is Error Handling Middleware?

**English:**

Error-handling middleware centrally handles application errors and sends a consistent response to the client.

**বাংলা:**

Error-handling middleware application-এর error centrally handle করে এবং client-কে consistent error response দেয়।

**Express Example:**

```javascript
app.use((err, req, res, next) => {
    res.status(err.statusCode || 500).json({
        success: false,
        message: err.message || "Internal Server Error"
    });
});
```

---

## 168. How do you validate API input?

**English:**

I validate request body, parameters, and query data before processing the request. We can use libraries like Joi, Zod, or express-validator.

**বাংলা:**

API process করার আগে body, params এবং query data validate করি। এর জন্য Joi, Zod বা express-validator ব্যবহার করা যায়।

---

## 169. How do you handle Authentication in Express?

**English:**

I use authentication middleware to verify the user's token before allowing access to protected routes.

**বাংলা:**

Protected route-এ যাওয়ার আগে authentication middleware দিয়ে user's token verify করি। Valid হলে request continue করে।

---

## 170. How do you protect an API Endpoint?

**English:**

I protect an endpoint using authentication and authorization middleware. First I verify the token, then I check whether the user has the required role or permission.

**বাংলা:**

প্রথমে token verify করি, তারপর user's role বা permission check করি। Valid হলে API access দেওয়া হয়।

---

## 171. What are `req` and `res`?

**English:**

`req` represents the incoming HTTP request, while `res` represents the HTTP response sent back to the client.

**বাংলা:**

`req` দিয়ে client-এর request-এর information পাওয়া যায়। `res` দিয়ে client-কে response পাঠানো হয়।

**Example:**

```javascript
req.body;
req.params;

res.json();
res.status(200);
```

---

## 172. What is `next()`?

**English:**

`next()` passes control from the current middleware to the next middleware or route handler.

**বাংলা:**

`next()` current middleware-এর কাজ শেষ করে request-কে পরবর্তী middleware বা handler-এর কাছে পাঠায়।

---

# 8. Authentication & Authorization

## 173. What is Authentication?

**English:**

Authentication is the process of verifying who a user is. For example, checking a user's email and password or verifying an authentication token.

**বাংলা:**

Authentication হলো user আসলে কে সেটা verify করা। যেমন login করার সময় email/password বা token verify করা।

**Easy:** Authentication = Who are you?

---

## 174. What is Authorization?

**English:**

Authorization determines what an authenticated user is allowed to access or perform.

**বাংলা:**

Authorization নির্ধারণ করে authenticated user কোন resource access করতে পারবে বা কোন কাজ করতে পারবে।

**Easy:** Authorization = What can you do?

---

## 175. Authentication vs Authorization?

**English:**

Authentication verifies the user's identity, while authorization verifies the user's permissions.

**বাংলা:**

Authentication দেখে **user কে**, আর Authorization দেখে **user কী করতে পারবে**।

**Easy Example:**

- Login → Authentication
- Admin dashboard access → Authorization

---

## 176. What is JWT?

**English:**

JWT, or JSON Web Token, is a compact token format used to securely transmit claims between parties. It is commonly used for stateless authentication.

**বাংলা:**

JWT হলো একটি token format যা user identity বা claims securely transfer করতে ব্যবহৃত হয়। এটি stateless authentication-এর জন্য খুব common।

---

## 177. Why did you use JWT?

**English:**

I used JWT because it supports stateless authentication and works well with REST APIs. The server does not need to maintain a session for every user.

**বাংলা:**

JWT ব্যবহার করেছি কারণ এটি stateless এবং REST API-এর সাথে ভালোভাবে কাজ করে। Server-কে প্রতিটি user-এর session আলাদাভাবে maintain করতে হয় না।

---

## 178. What is inside a JWT?

**English:**

A JWT contains three parts: Header, Payload, and Signature.

**বাংলা:**

JWT-এর তিনটি অংশ থাকে:

1. Header
2. Payload
3. Signature

---

## 179. Header vs Payload vs Signature?

**English:**

The Header contains token metadata, the Payload contains claims such as user ID or role, and the Signature verifies that the token has not been tampered with.

**বাংলা:**

- **Header** → Token-এর metadata
- **Payload** → User ID, role ইত্যাদি claims
- **Signature** → Token পরিবর্তন করা হয়েছে কিনা verify করে।

**Important:** JWT payload encrypted নয় by default; তাই সেখানে password বা sensitive secret data রাখা উচিত নয়।

---

## 180. How does JWT Authentication work?

**English:**

After successful login, the server issues a JWT. The client sends the token with subsequent requests, and the server verifies the token before allowing access to protected resources.

**বাংলা:**

Login successful হলে server JWT দেয়। এরপর client protected API request-এর সাথে token পাঠায়। Server token verify করে valid হলে access দেয়।

**Flow:**

```text
Login
  ↓
JWT Issued
  ↓
Client Stores Token
  ↓
Request + Token
  ↓
Server Verifies Token
  ↓
Access Granted / Denied
```

---

## 181. Where should JWT be stored?

**English:**

For browser applications, a secure HttpOnly cookie is generally preferred for sensitive authentication tokens because JavaScript cannot directly access it.

**বাংলা:**

Browser application-এ sensitive authentication token রাখার জন্য সাধারণত **Secure + HttpOnly Cookie** ভালো option। এতে JavaScript সরাসরি token access করতে পারে না।

**Interview Note:**

`localStorage` সহজ হলেও XSS-এর ক্ষেত্রে token theft-এর ঝুঁকি থাকে। Cookie-based authentication-এ CSRF protection-ও বিবেচনা করতে হয়।

---

## 182. What happens if JWT expires?

**English:**

If the access token expires, the server rejects the request. If refresh-token authentication is implemented, the client can use a valid refresh token to obtain a new access token.

**বাংলা:**

Access token expire হলে server request reject করবে। Refresh token থাকলে সেটি ব্যবহার করে নতুন access token নেওয়া যায়।

---

## 183. What is a Refresh Token?

**English:**

A refresh token is a long-lived credential used to obtain a new access token without requiring the user to log in again.

**বাংলা:**

Refresh token তুলনামূলকভাবে দীর্ঘ সময় valid থাকে এবং access token expire হলে নতুন access token নেওয়ার জন্য ব্যবহার করা হয়।

---

## 184. Access Token vs Refresh Token?

**English:**

An access token is short-lived and used to access APIs. A refresh token is longer-lived and mainly used to obtain a new access token.

**বাংলা:**

**Access Token:**
- Short-lived
- API access-এর জন্য

**Refresh Token:**
- Long-lived
- New access token নেওয়ার জন্য

---

## 185. What is RBAC?

**English:**

RBAC stands for Role-Based Access Control. It gives permissions to users based on their assigned roles.

**বাংলা:**

RBAC হলো Role-Based Access Control। User-এর role অনুযায়ী তার API বা resource access নির্ধারণ করা হয়।

**Example:**

```text
User → Admin → Super Admin
```

---

## 186. Why do you need RBAC?

**English:**

RBAC helps control access based on user roles and prevents users from accessing resources they are not authorized to use.

**বাংলা:**

RBAC ব্যবহার করলে role অনুযায়ী access control করা যায় এবং unauthorized user sensitive resource access করতে পারে না।

---

## 187. Explain your 3-tier RBAC.

**English:**

In my system, I use three roles: User, Admin, and Super Admin. Users have basic access, Admins can manage application data, and Super Admins have higher-level administrative control, such as managing administrators.

**বাংলা:**

আমার system-এ তিনটি role আছে:

- **User** → সাধারণ read-only/basic access
- **Admin** → Application data CRUD/manage করতে পারে
- **Super Admin** → Admin management সহ higher-level control করতে পারে।

**Viva Line:**

"The higher role has more privileges than the lower role."

---

## 188. How does your Backend verify a user's role?

**English:**

After verifying the user's authentication token, the backend identifies the user and retrieves their role. Then authorization middleware checks whether that role is allowed to access the requested resource.

**বাংলা:**

প্রথমে token verify করি। এরপর user-এর role বের করি এবং authorization middleware check করে ওই role-এর API access করার permission আছে কিনা।

**Flow:**

```text
Token
  ↓
Verify User
  ↓
Get Role
  ↓
Check Permission
  ↓
Allow / Deny
```

---

## 189. How do you prevent unauthorized users from accessing an API?

**English:**

I use authentication middleware to verify the token and authorization middleware to check the user's role or permission before executing the controller.

**বাংলা:**

API access-এর আগে token authentication এবং role/permission authorization check করি। Valid না হলে request reject করি।

**Example:**

```text
verifyToken → verifyAdmin → controller
```

---

## 190. JWT vs Session-based Authentication?

**English:**

In session-based authentication, the server stores session information and the client sends a session ID. With JWT, the token contains the authentication claims and the server can validate it without maintaining a traditional server-side session.

**বাংলা:**

Session-based authentication-এ server session information রাখে এবং client session ID পাঠায়। JWT-তে token-এর মধ্যে claims থাকে এবং server token verify করে authentication করতে পারে।

**Short Answer:**

- Session → Server-side state
- JWT → Commonly stateless authentication

---

## 191. How does Firebase Authentication work?

**English:**

Firebase Authentication provides ready-made authentication services such as email/password and social login. After successful authentication, Firebase issues an ID token that the backend can verify using Firebase Admin SDK.

**বাংলা:**

Firebase Authentication login/register এবং বিভিন্ন authentication method handle করে। Successful authentication-এর পর Firebase একটি **ID token** দেয়, যেটা backend Firebase Admin SDK দিয়ে verify করতে পারে।

**Flow:**

```text
User Login
    ↓
Firebase Authentication
    ↓
Firebase ID Token
    ↓
Backend
    ↓
Firebase Admin SDK Verification
    ↓
User Access
```

---

## 192. JWT vs Firebase Authentication — What is the difference?

**English:**

JWT is a token format, while Firebase Authentication is an authentication service. Firebase commonly uses ID tokens based on JWT technology, but Firebase also provides the complete authentication infrastructure.

**বাংলা:**

JWT হলো **token-এর format**, আর Firebase Authentication হলো **সম্পূর্ণ authentication service**। Firebase Authentication-এর ID token JWT-based হতে পারে, কিন্তু Firebase শুধু JWT তৈরি করে না—login, user management, providers এবং token verification-এর infrastructure-ও দেয়।

**Important Interview Line:**

"JWT is a token standard/format, whereas Firebase Authentication is a managed authentication service that can issue and manage JWT-based ID tokens."

---