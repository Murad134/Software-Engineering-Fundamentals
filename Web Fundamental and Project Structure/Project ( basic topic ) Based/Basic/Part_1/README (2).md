# Full-Stack Web Development — Learning Notes (Part 1)
# ফুল-স্ট্যাক ওয়েব ডেভেলপমেন্ট — লার্নিং নোটস (পার্ট ১)

**English:** This README explains key topics in Full-Stack Web Development, from fundamentals to Backend, Database, Authentication, API Security and Frontend Integration.

**বাংলা:** এই README-তে Full-Stack Web Development-এর fundamental থেকে শুরু করে Backend, Database, Authentication, API Security এবং Frontend Integration পর্যন্ত গুরুত্বপূর্ণ বিষয়গুলো ব্যাখ্যা করা হয়েছে।

**Goal of each topic / প্রতিটি topic-এর উদ্দেশ্য:**
- Understand the concept clearly. / Concept পরিষ্কারভাবে বোঝা।
- Learn where and why it is used in real-world projects. / Real-world project-এ কোথায় এবং কেন ব্যবহার হয় তা শেখা।
- Understand implementation through practical code. / Practical code example দিয়ে implementation বোঝা।
- Prepare for Junior Software Engineer interviews. / Junior Software Engineer Interview-এর জন্য প্রস্তুতি নেওয়া।

---

# 1. Web Fundamentals | ওয়েব ফান্ডামেন্টালস

### 1.1 How the Web Works | ওয়েব কীভাবে কাজ করে

**English**
- When a user enters a URL in the browser, the browser sends a request to that website's server.
- The server processes the request and sends back the needed HTML, CSS, JavaScript or JSON.
- The browser receives the response and renders the webpage for the user.
- This whole communication usually happens over HTTP or HTTPS.

**বাংলা**
- যখন কোনো user browser-এ একটি URL প্রবেশ করায়, তখন browser সেই website-এর server-এর কাছে request পাঠায়।
- Server request process করে প্রয়োজনীয় HTML, CSS, JavaScript অথবা JSON response পাঠায়।
- Browser response receive করে webpage render করে user-কে দেখায়।
- এই পুরো communication সাধারণত HTTP অথবা HTTPS protocol-এর মাধ্যমে হয়।

### 1.2 Client–Server Architecture | ক্লায়েন্ট–সার্ভার আর্কিটেকচার

**English**
- A client is an application that sends requests to a server, such as a browser, mobile app or React application.
- The server accepts the request, executes business logic and sends the needed response.
- The client usually handles the user interface and user interaction.
- The server handles authentication, authorization, database operations and business logic.

**বাংলা**
- Client হলো যে application server-এর কাছে request পাঠায়, যেমন Browser, Mobile App বা React Application।
- Server client-এর request গ্রহণ করে business logic execute করে এবং প্রয়োজনীয় response পাঠায়।
- Client সাধারণত user interface এবং user interaction handle করে।
- Server authentication, authorization, database operation এবং business logic handle করে।

### 1.3 HTTP and HTTPS | HTTP ও HTTPS

**English**
- HTTP is a communication protocol used to exchange data between client and server.
- HTTPS is the secure version of HTTP and uses TLS encryption.
- With plain HTTP, network communication is not encrypted, while HTTPS secures data transmission.
- In real-world applications, HTTPS is important for login, payment and sensitive data transfer.

**বাংলা**
- HTTP হলো একটি communication protocol, যার মাধ্যমে client এবং server-এর মধ্যে data আদান-প্রদান হয়।
- HTTPS হলো HTTP-এর secure version, যেখানে TLS encryption ব্যবহার করা হয়।
- HTTP ব্যবহার করলে network communication encrypted থাকে না, কিন্তু HTTPS data transmission secure করে।
- Real-world application-এ login, payment এবং sensitive data transfer-এর জন্য HTTPS ব্যবহার করা গুরুত্বপূর্ণ।

### 1.4 Request–Response Lifecycle | রিকোয়েস্ট–রেসপন্স লাইফসাইকেল

**English**
- The client first sends an HTTP request to an endpoint on the server.
- A request contains the method, URL, headers, parameters and, if needed, a body.
- The server validates the request, executes business logic and may communicate with the database.
- When done, the server sends an HTTP response containing a status code, headers and possibly a body.

**বাংলা**
- Client প্রথমে server-এর একটি endpoint-এ HTTP request পাঠায়।
- Request-এর মধ্যে method, URL, headers, parameters এবং প্রয়োজন অনুযায়ী body থাকে।
- Server request validate করে, প্রয়োজনীয় business logic execute করে এবং database-এর সঙ্গে communicate করতে পারে।
- সব কাজ শেষ হলে server একটি HTTP response পাঠায়, যেখানে status code, headers এবং response body থাকতে পারে।

### 1.5 HTTP Methods | HTTP মেথড

**English**
- `GET` is used to retrieve data from the server.
- `POST` is used to create a new resource or initiate an operation.
- `PUT` is typically used to fully update a resource, and `PATCH` to partially update it.
- `DELETE` is used to delete a resource; choosing the right method makes the API predictable.

**বাংলা**
- `GET` ব্যবহার করা হয় server থেকে data retrieve করার জন্য।
- `POST` ব্যবহার করা হয় নতুন resource তৈরি বা কোনো operation initiate করার জন্য।
- `PUT` সাধারণত একটি resource সম্পূর্ণভাবে update করার জন্য এবং `PATCH` আংশিক update করার জন্য ব্যবহৃত হয়।
- `DELETE` ব্যবহার করা হয় কোনো resource delete করার জন্য; সঠিক method নির্বাচন API design-কে predictable করে।

### 1.6 HTTP Status Codes | HTTP স্ট্যাটাস কোড

**English**
- `2xx` indicates success, e.g. `200 OK`, `201 Created` and `204 No Content`.
- `3xx` indicates redirection, e.g. `301 Moved Permanently` and `304 Not Modified`.
- `4xx` indicates client-side errors, e.g. `400 Bad Request`, `401 Unauthorized`, `403 Forbidden` and `404 Not Found`.
- `5xx` indicates server-side errors, e.g. `500 Internal Server Error` and `503 Service Unavailable`.

**বাংলা**
- `2xx` success নির্দেশ করে, যেমন `200 OK`, `201 Created` এবং `204 No Content`।
- `3xx` redirection নির্দেশ করে, যেমন `301 Moved Permanently` এবং `304 Not Modified`।
- `4xx` client-side error নির্দেশ করে, যেমন `400 Bad Request`, `401 Unauthorized`, `403 Forbidden` এবং `404 Not Found`।
- `5xx` server-side error নির্দেশ করে, যেমন `500 Internal Server Error` এবং `503 Service Unavailable`।

### 1.7 Headers, Parameters and Request Body | হেডার, প্যারামিটার ও রিকোয়েস্ট বডি

**English**
- HTTP headers carry extra information about the request or response, such as `Content-Type`, `Authorization` and `Accept`.
- A path parameter identifies a specific resource; in `/users/10`, `10` is the user ID.
- Query parameters handle filtering, sorting, searching and pagination, e.g. `/products?page=1&limit=10`.
- The request body is typically used with `POST`, `PUT` and `PATCH` requests to send data.

**বাংলা**
- HTTP Headers request বা response সম্পর্কে অতিরিক্ত information বহন করে, যেমন `Content-Type`, `Authorization` এবং `Accept`।
- Path Parameter নির্দিষ্ট resource identify করে, যেমন `/users/10`-এ `10` হলো user ID।
- Query Parameter filtering, sorting, searching এবং pagination-এর মতো কাজ করে, যেমন `/products?page=1&limit=10`।
- Request Body সাধারণত `POST`, `PUT` এবং `PATCH` request-এর সঙ্গে data পাঠাতে ব্যবহৃত হয়।

**Example:**

```http
GET /api/users/10?page=1 HTTP/1.1
Host: example.com
Authorization: Bearer YOUR_ACCESS_TOKEN
Accept: application/json
```

### 1.8 JSON and Content Negotiation | JSON ও কনটেন্ট নেগোসিয়েশন

**English**
- JSON (JavaScript Object Notation) is a widely used format for data exchange between client and server.
- The `Content-Type` header states which data format the request or response body contains.
- The `Accept` header tells the server which response format the client can accept.
- On the backend, Express's `express.json()` middleware can handle JSON requests.

**বাংলা**
- JSON (JavaScript Object Notation) হলো client ও server-এর মধ্যে data exchange-এর বহুল ব্যবহৃত format।
- `Content-Type` header বলে request বা response body-তে কোন format-এর data রয়েছে।
- `Accept` header client server-কে জানায় কোন response format গ্রহণ করতে পারবে।
- Backend-এ JSON request handle করার জন্য Express-এর `express.json()` middleware ব্যবহার করা যায়।

**Example:**

```json
{
  "name": "Murad",
  "email": "murad@example.com",
  "role": "USER"
}
```

### 1.9 Cookies and Sessions | কুকি ও সেশন

**English**
- A cookie is small data stored in the browser that can be sent to the server with later requests.
- In session-based authentication, the server stores session information and sends a session identifier to the browser.
- An `HttpOnly` cookie cannot be accessed directly from JavaScript, which helps reduce some token-theft risks.
- The `Secure` and `SameSite` cookie attributes control cookie transmission and cross-site behavior.

**বাংলা**
- Cookie হলো browser-এ সংরক্ষিত ছোট data, যা পরবর্তী request-এর সঙ্গে server-এ পাঠানো যেতে পারে।
- Session-based authentication-এ server user-এর session information সংরক্ষণ করে এবং browser-এ session identifier পাঠায়।
- `HttpOnly` cookie JavaScript থেকে সরাসরি access করা যায় না, যা কিছু ধরনের token theft risk কমাতে সাহায্য করে।
- `Secure` এবং `SameSite` cookie attributes ব্যবহার করে cookie transmission ও cross-site behavior নিয়ন্ত্রণ করা যায়।

**Example:**

```javascript
res.cookie("sessionId", sessionId, {
  httpOnly: true,
  secure: process.env.NODE_ENV === "production",
  sameSite: "lax",
  maxAge: 24 * 60 * 60 * 1000
});
```

### 1.10 CORS (Cross-Origin Resource Sharing) | কোর্স

**English**
- CORS is a browser security mechanism that controls access to resources from one origin to another.
- An origin is the combination of protocol, domain and port.
- With CORS configuration on the backend, you can allow a specific frontend origin to access the API.
- Before some requests, the browser sends an `OPTIONS` preflight request to check whether the server permits the request.

**বাংলা**
- CORS হলো browser security mechanism, যা একটি origin থেকে অন্য origin-এর resource access নিয়ন্ত্রণ করে।
- Origin বলতে protocol, domain এবং port-এর combination বোঝায়।
- Backend-এ CORS configuration-এর মাধ্যমে নির্দিষ্ট frontend origin-কে API access করার permission দেওয়া যায়।
- কিছু request-এর আগে browser `OPTIONS` preflight request পাঠায়, যাতে server request-এর অনুমতি দেয় কি না যাচাই করা যায়।

**Example:** If the frontend is `http://localhost:5173` and the backend is `http://localhost:5000`, their origins are different. / Frontend `http://localhost:5173` এবং Backend `http://localhost:5000` হলে এদের origin আলাদা।

**Express CORS Configuration:**

Install the package first / প্রথমে package install করো:

```bash
npm install cors
```

Then in the Express application / তারপর Express application-এ:

```javascript
const express = require("express");
const cors = require("cors");

const app = express();

app.use(
  cors({
    origin: "http://localhost:5173",
    methods: ["GET", "POST", "PUT", "PATCH", "DELETE"],
    allowedHeaders: ["Content-Type", "Authorization"],
    credentials: true
  })
);

app.use(express.json());
```

**Frontend Axios Example:**

```javascript
import axios from "axios";

const api = axios.create({
  baseURL: "http://localhost:5000/api",
  withCredentials: true
});

export default api;
```

**Important | গুরুত্বপূর্ণ:**

**English**
- `origin` determines which frontend origin may make requests.
- `credentials: true` can be used for cookie-based authentication.
- When credentials are enabled, `origin: "*"` cannot be used; a specific origin must be given.
- CORS is a browser security policy; it is not a substitute for backend authentication or authorization.

**বাংলা**
- `origin` নির্ধারণ করে কোন frontend origin request করতে পারবে।
- `credentials: true` cookie-based authentication-এর ক্ষেত্রে ব্যবহার করা যায়।
- Credentials enable করলে `origin: "*"` ব্যবহার করা যাবে না; নির্দিষ্ট origin দিতে হবে।
- CORS browser-এর security policy; এটি backend authentication বা authorization-এর বিকল্প নয়।

---

# 2. Authentication and Authorization | অথেন্টিকেশন ও অথোরাইজেশন

### 2.1 Authentication | অথেন্টিকেশন

**English**
- Authentication is the process of verifying who the user is.
- Typically email-password, OTP, social login or biometric verification is used.
- At login, the server verifies the credentials and, if successful, issues a session or token.
- Example: when a user logs in with the correct email and password, the system verifies their identity.

**বাংলা**
- Authentication হলো user কে, তা যাচাই করার process।
- সাধারণত email-password, OTP, social login অথবা biometric verification ব্যবহার করা হয়।
- Login করার সময় server user-এর credentials verify করে এবং successful হলে session বা token issue করে।
- উদাহরণ: কোনো user সঠিক email ও password দিয়ে login করলে system তার identity verify করে।

### 2.2 Authorization | অথোরাইজেশন

**English**
- Authorization determines which resources an authenticated user can access or which operations they can execute.
- It can depend on the user's role, permission or ownership.
- Example: a regular user can update their own profile but not another user's profile.
- Authentication verifies identity, while authorization verifies access permission.

**বাংলা**
- Authorization হলো authenticated user কোন resource access করতে পারবে বা কোন operation execute করতে পারবে, তা নির্ধারণ করা।
- এটি user-এর role, permission অথবা ownership-এর উপর নির্ভর করতে পারে।
- উদাহরণ: একজন সাধারণ user নিজের profile update করতে পারবে, কিন্তু অন্য user-এর profile update করতে পারবে না।
- Authentication identity verify করে, আর authorization access permission verify করে।

### 2.3 Authentication vs Authorization | অথেন্টিকেশন বনাম অথোরাইজেশন

**English**
- Authentication asks "Who are you?"; Authorization asks "What are you allowed to do?"
- Without authentication, protected resources usually cannot be accessed.
- Authorization checks the user's role, permission or resource ownership.
- In real-world applications the two work together, but their responsibilities should be kept separate.

**বাংলা**
- Authentication-এর প্রশ্ন হলো: "Who are you?" আর Authorization-এর প্রশ্ন হলো: "What are you allowed to do?"
- Authentication ছাড়া সাধারণত protected resource access করা যায় না।
- Authorization check করার জন্য user-এর role, permission অথবা resource ownership যাচাই করা হয়।
- Real-world application-এ দুটি process একসঙ্গে কাজ করলেও এদের responsibility আলাদা রাখা উচিত।

### 2.4 Password Hashing | পাসওয়ার্ড হ্যাশিং

**English**
- A password should never be stored as plain text in the database.
- Password hashing converts the password into an irreversible hash value.
- Use `bcrypt` or `Argon2` to hash passwords, and verify with `compare` at login.
- Hashing is different from encryption because its purpose is not to recover the original password.

**বাংলা**
- Password কখনো plain text হিসেবে database-এ store করা উচিত নয়।
- Password hashing-এর মাধ্যমে password-কে এক ধরনের irreversible hash value-তে রূপান্তর করা হয়।
- `bcrypt` বা `Argon2` ব্যবহার করে password hash করা যায় এবং login-এর সময় `compare` করে verify করা হয়।
- Hashing encryption থেকে আলাদা, কারণ hashing-এর উদ্দেশ্য original password পুনরুদ্ধার করা নয়।

**Installation:**

```bash
npm install bcryptjs
```

**Password Hashing:**

```javascript
const bcrypt = require("bcryptjs");

async function hashPassword(password) {
  const saltRounds = 12;

  const hashedPassword = await bcrypt.hash(
    password,
    saltRounds
  );

  return hashedPassword;
}
```

**Password Verification:**

```javascript
async function verifyPassword(password, hashedPassword) {
  return await bcrypt.compare(password, hashedPassword);
}
```

**Usage:**

```javascript
const hashedPassword = await hashPassword("myPassword123");

const isMatch = await verifyPassword(
  "myPassword123",
  hashedPassword
);

console.log(isMatch); // true
```

### 2.5 JWT (JSON Web Token) | জেডব্লিউটি

**English**
- JWT is a compact token format that can carry claims between client and server.
- A JWT usually has three parts: Header, Payload and Signature.
- After authentication, the server can generate a JWT and give it to the client.
- The client sends the token with later protected requests, and the server verifies the signature and claims.

**বাংলা**
- JWT হলো একটি compact token format, যা client ও server-এর মধ্যে claims বহন করতে পারে।
- JWT সাধারণত তিনটি অংশ নিয়ে গঠিত: Header, Payload এবং Signature।
- Authentication-এর পরে server JWT generate করে client-কে দিতে পারে।
- Client পরবর্তী protected request-এ token পাঠায় এবং server signature ও claims verify করে।

**JWT Structure:**

```text
xxxxx.yyyyy.zzzzz

HEADER.PAYLOAD.SIGNATURE
```

### 2.6 JWT Header, Payload and Signature | JWT হেডার, পেলোড ও সিগনেচার

**English**
- The Header holds the token type and the signing algorithm.
- The Payload holds claims such as user ID, role, issued time (`iat`) and expiration time (`exp`).
- The Signature is created with a secret or private key and helps verify the token's integrity.
- A JWT payload is usually Base64URL encoded, not encrypted, so never put passwords or sensitive information in it.

**বাংলা**
- Header-এ token-এর type এবং signing algorithm সম্পর্কে information থাকে।
- Payload-এ claims থাকে, যেমন user ID, role, issued time (`iat`) এবং expiration time (`exp`)।
- Signature secret key অথবা private key ব্যবহার করে তৈরি হয়, যা token-এর integrity verify করতে সাহায্য করে।
- JWT-এর payload সাধারণত Base64URL encoded থাকে, encrypted নয়; তাই সেখানে password বা sensitive information রাখা উচিত নয়।

**JWT Header Example:**

```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

**JWT Payload Example:**

```json
{
  "userId": "12345",
  "role": "USER",
  "iat": 1794000000,
  "exp": 1794003600
}
```

**JWT Signature Concept:**

```text
HMACSHA256(
  base64UrlEncode(header) + "." +
  base64UrlEncode(payload),
  secret
)
```

Verifying the signature shows whether the token's data was changed after signing. / Signature verify করে বোঝা যায় token-এর data signing-এর পর পরিবর্তন করা হয়েছে কি না।

### 2.7 JWT Token Generation and Verification | JWT জেনারেশন ও ভেরিফিকেশন

Install the package for JWT implementation / JWT implementation-এর জন্য package install করো:

```bash
npm install jsonwebtoken
```

**Environment Variable:**

```env
JWT_SECRET=your_long_random_secret
JWT_EXPIRES_IN=15m
```

**Generate JWT:**

```javascript
const jwt = require("jsonwebtoken");

function generateAccessToken(user) {
  return jwt.sign(
    {
      userId: user._id,
      role: user.role
    },
    process.env.JWT_SECRET,
    {
      expiresIn: process.env.JWT_EXPIRES_IN || "15m"
    }
  );
}
```

**Verify JWT:**

```javascript
function verifyAccessToken(token) {
  try {
    const decoded = jwt.verify(
      token,
      process.env.JWT_SECRET
    );

    return decoded;
  } catch (error) {
    return null;
  }
}
```

**Important | গুরুত্বপূর্ণ:**

**English**
- `jwt.sign()` generates a token.
- `jwt.verify()` verifies the token's signature and expiration.
- `jwt.decode()` only decodes the token; it does not verify the signature.
- Keep the secret key in `.env` and never commit it to GitHub.
- Never put passwords or sensitive information in the JWT payload.

**বাংলা**
- `jwt.sign()` token generate করে।
- `jwt.verify()` token-এর signature এবং expiration verify করে।
- `jwt.decode()` শুধু token decode করে; signature verify করে না।
- Secret key `.env`-এ রাখবে এবং কখনো GitHub-এ commit করবে না।
- JWT payload-এ password বা sensitive information রাখবে না।

### 2.8 Access Token and Refresh Token | অ্যাক্সেস টোকেন ও রিফ্রেশ টোকেন

**English**
- An Access Token grants permission to access protected APIs for a short time.
- A Refresh Token can create a new Access Token when the previous one expires.
- It is good practice to keep the Access Token lifetime short and store the Refresh Token securely.
- Refresh Token rotation and revocation reduce the risk of token theft.

**বাংলা**
- Access Token স্বল্প সময়ের জন্য protected API access করার অনুমতি দেয়।
- Refresh Token ব্যবহার করে নতুন Access Token তৈরি করা যায়, যখন আগের Access Token expire হয়ে যায়।
- Access Token-এর lifetime ছোট রাখা এবং Refresh Token নিরাপদভাবে সংরক্ষণ করা ভালো practice।
- Refresh Token rotation ও revocation ব্যবহার করলে token theft-এর ঝুঁকি কমানো যায়।

**Example:**

```javascript
const accessToken = jwt.sign(
  { userId: user._id },
  process.env.ACCESS_TOKEN_SECRET,
  { expiresIn: "15m" }
);

const refreshToken = jwt.sign(
  { userId: user._id },
  process.env.REFRESH_TOKEN_SECRET,
  { expiresIn: "7d" }
);
```

**Difference | পার্থক্য:**

| Access Token | Refresh Token |
|---|---|
| Short lifetime / স্বল্প মেয়াদ | Longer lifetime / দীর্ঘ মেয়াদ |
| Accesses the API / API access করে | Creates a new access token / New access token তৈরি করে |
| Frequently sent to API / ঘন ঘন API-তে যায় | Used only at the refresh endpoint / Only refresh endpoint-এ ব্যবহার হয় |
| Short expiration | Longer expiration |

### 2.9 Role-Based Access Control (RBAC) | রোল-বেসড অ্যাক্সেস কন্ট্রোল

**English**
- RBAC grants permission to access resources and actions based on the user's role.
- Common roles include `ADMIN`, `USER`, `RIDER` or `MANAGER`.
- Example: an Admin can manage users, while a regular user can manage only their own account.
- Backend middleware can check roles to secure protected endpoints.

**বাংলা**
- RBAC-এ user-এর role অনুযায়ী system-এর বিভিন্ন resource এবং action access করার permission দেওয়া হয়।
- সাধারণ role হতে পারে `ADMIN`, `USER`, `RIDER` অথবা `MANAGER`।
- উদাহরণ: Admin user manage করতে পারবে, কিন্তু সাধারণ user শুধু নিজের account manage করতে পারবে।
- Backend middleware-এ role check করে protected endpoint secure করা যায়।

**Example:**

```javascript
function authorizeRoles(...allowedRoles) {
  return (req, res, next) => {
    if (!allowedRoles.includes(req.user.role)) {
      return res.status(403).json({
        success: false,
        message: "You do not have permission"
      });
    }

    next();
  };
}
```

**Usage:**

```javascript
app.get(
  "/api/admin/dashboard",
  authenticate,
  authorizeRoles("ADMIN"),
  (req, res) => {
    res.json({ message: "Welcome Admin" });
  }
);
```

### 2.10 OAuth 2.0 and Social Login | OAuth 2.0 ও সোশ্যাল লগইন

**English**
- OAuth 2.0 is an authorization framework that lets a third-party application access resources with specific permissions.
- In a social login flow such as Google Login, the user can complete authentication through Google.
- Using PKCE with the Authorization Code Flow improves security for public clients.
- OAuth 2.0 itself is not an authentication protocol; OpenID Connect is typically used to learn the user's identity.

**বাংলা**
- OAuth 2.0 হলো একটি authorization framework, যা third-party application-কে নির্দিষ্ট permission অনুযায়ী resource access করতে সাহায্য করে।
- Google Login-এর মতো social login flow-তে user Google-এর মাধ্যমে authentication সম্পন্ন করতে পারে।
- Authorization Code Flow-এর সঙ্গে PKCE ব্যবহার করা public client-এর জন্য security বাড়াতে সাহায্য করে।
- OAuth 2.0 নিজে authentication protocol নয়; user identity জানার জন্য সাধারণত OpenID Connect ব্যবহার করা হয়।

### 2.11 Session-Based vs Token-Based Authentication | সেশন-বেসড বনাম টোকেন-বেসড

**English**
- In session-based authentication, the server maintains session information and the browser sends a session cookie.
- In token-based authentication, the client sends a token with every protected request.
- A session-based system must manage the session store and session expiration.
- The token-based approach can be convenient in distributed API architectures, but token storage, expiration and revocation must be designed carefully.

**বাংলা**
- Session-based authentication-এ server session information maintain করে এবং browser session cookie পাঠায়।
- Token-based authentication-এ client প্রতিটি protected request-এর সঙ্গে token পাঠায়।
- Session-based system-এ session store ও session expiration manage করতে হয়।
- Token-based approach distributed API architecture-এ সুবিধাজনক হতে পারে, তবে token storage, expiration এবং revocation carefully design করতে হয়।

---

# 3. React Fundamentals | React ফান্ডামেন্টালস

### 3.1 What is React? | React কী?

**English**
- React is a JavaScript library used to build component-based user interfaces.
- A large UI can be split into small reusable components.
- When a component's state or props change, the UI updates as needed.
- React is widely used to build Single Page Applications (SPA).

**বাংলা**
- React হলো JavaScript library, যা component-based user interface তৈরি করতে ব্যবহৃত হয়।
- বড় UI-কে ছোট ছোট reusable component-এ ভাগ করা যায়।
- React component-এর state বা props পরিবর্তন হলে প্রয়োজন অনুযায়ী UI update হয়।
- Single Page Application (SPA) তৈরি করতে React ব্যাপকভাবে ব্যবহৃত হয়।

### 3.2 JSX | JSX

**English**
- JSX is a syntax extension of JavaScript that lets you write HTML-like structure inside JavaScript code.
- The browser does not execute JSX directly; build tools transform it into JavaScript.
- Use `{}` inside JSX to embed JavaScript expressions.
- JSX makes it easy to organize a component's structure and logic in one place.

**বাংলা**
- JSX হলো JavaScript-এর একটি syntax extension, যা JavaScript code-এর মধ্যে HTML-এর মতো structure লিখতে দেয়।
- JSX browser সরাসরি execute করে না; build tools এটিকে JavaScript-এ transform করে।
- JavaScript expression ব্যবহার করতে JSX-এর মধ্যে `{}` ব্যবহার করা হয়।
- JSX ব্যবহার করলে component-এর structure এবং logic একই জায়গায় সহজে organize করা যায়।

**Example:**

```jsx
function Welcome() {
  const name = "Murad";

  return <h1>Welcome, {name}!</h1>;
}
```

### 3.3 Components | কম্পোনেন্ট

**English**
- A component is a reusable and independent building block of a React UI.
- A functional component is usually written as a JavaScript function that returns JSX.
- A large application can be split into components like Navbar, Footer, ProductCard and Dashboard.
- Reusing components reduces code duplication and improves maintainability.

**বাংলা**
- Component হলো React UI-এর reusable এবং independent building block।
- Functional Component সাধারণত JavaScript function হিসেবে লেখা হয় এবং JSX return করে।
- একটি বড় application-কে Navbar, Footer, ProductCard এবং Dashboard-এর মতো component-এ ভাগ করা যায়।
- Component reuse করলে code duplication কমে এবং maintainability বাড়ে।

**Example:**

```jsx
function UserCard({ name, email }) {
  return (
    <div>
      <h2>{name}</h2>
      <p>{email}</p>
    </div>
  );
}

export default UserCard;
```

### 3.4 Props | প্রপস

**English**
- Props are used to send data from a parent component to a child component.
- Props are read-only; a child component cannot directly change the parent's props.
- The same component can display different data with different props.
- Example: a `UserCard` component can receive `name`, `email` and `image` props.

**বাংলা**
- Props ব্যবহার করে parent component থেকে child component-এ data পাঠানো হয়।
- Props read-only; child component সরাসরি parent-এর props পরিবর্তন করতে পারে না।
- একই component বিভিন্ন props নিয়ে ভিন্ন data display করতে পারে।
- উদাহরণ: একটি `UserCard` component-এ `name`, `email` এবং `image` props পাঠানো যায়।

**Example:**

```jsx
function App() {
  return (
    <UserCard
      name="Murad"
      email="murad@example.com"
    />
  );
}
```

### 3.5 State | স্টেট

**English**
- State is a component's own data that can change over time.
- The `useState` Hook manages state in functional components.
- When state updates, React re-renders the component as needed.
- Example: counter value, form input, modal visibility and selected product can be kept as state.

**বাংলা**
- State হলো component-এর নিজস্ব data, যা সময়ের সঙ্গে পরিবর্তিত হতে পারে।
- `useState` Hook ব্যবহার করে functional component-এ state manage করা হয়।
- State update হলে React প্রয়োজন অনুযায়ী component re-render করে।
- উদাহরণ: counter value, form input, modal visibility এবং selected product state হিসেবে রাখা যায়।

**Example:**

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <h2>{count}</h2>

      <button onClick={() => setCount(count + 1)}>
        Increase
      </button>
    </div>
  );
}
```

### 3.6 Props vs State | Props বনাম State

**English**
- Props are used to pass data from a parent to a child component.
- State manages a component's own changing data.
- Props are read-only for the child, while state can be updated with the component's setter function.
- When designing component architecture, decide where data lives and who updates it.

**বাংলা**
- Props parent component থেকে child component-এ data পাঠানোর জন্য ব্যবহৃত হয়।
- State component-এর নিজস্ব পরিবর্তনশীল data manage করে।
- Props child component-এর জন্য read-only, কিন্তু state নির্দিষ্ট component-এর setter function দিয়ে update করা যায়।
- Component architecture design করার সময় data কোথায় থাকবে এবং কে update করবে, তা নির্ধারণ করা গুরুত্বপূর্ণ।

### 3.7 React Hooks | React হুকস

**English**
- Hooks are React's built-in functions that let functional components use state and other React features.
- `useState` manages state and `useEffect` handles side effects.
- `useContext` accesses shared context data and `useRef` holds a mutable reference.
- Hooks must be called at the top level of a component or custom Hook, not inside conditions or loops.

**বাংলা**
- Hooks হলো React-এর built-in functions, যেগুলো functional component-এ state এবং অন্যান্য React features ব্যবহার করতে সাহায্য করে।
- `useState` state manage করে এবং `useEffect` side effect handle করে।
- `useContext` shared context data access করতে এবং `useRef` mutable reference রাখতে ব্যবহৃত হয়।
- Hooks সাধারণত component বা custom Hook-এর top level-এ call করতে হয়; condition বা loop-এর ভেতরে নয়।

### 3.8 useEffect | useEffect

**English**
- `useEffect` handles side effects coming from outside the component.
- Common use cases are API calls, event subscriptions and browser-related synchronization.
- The dependency array decides which reactive value change re-runs the effect.
- When needed, use a cleanup function to remove event listeners or subscriptions.

**বাংলা**
- `useEffect` component-এর বাইরে থেকে আসা side effect handle করতে ব্যবহৃত হয়।
- API call, event subscription এবং browser-related synchronization এর সাধারণ use case।
- Dependency array নির্ধারণ করে কোন reactive value পরিবর্তিত হলে effect আবার run করবে।
- প্রয়োজন অনুযায়ী cleanup function ব্যবহার করে event listener বা subscription remove করতে হয়।

**Example:**

```jsx
import { useEffect, useState } from "react";

function Users() {
  const [users, setUsers] = useState([]);

  useEffect(() => {
    async function fetchUsers() {
      const response = await fetch("/api/users");
      const data = await response.json();

      setUsers(data);
    }

    fetchUsers();
  }, []);

  return <div>{users.length} users found</div>;
}
```

### 3.9 Conditional Rendering | কন্ডিশনাল রেন্ডারিং

**English**
- Conditional Rendering displays UI according to a specific condition.
- You can use JavaScript's `if`, the ternary operator and `&&` to build conditional UI.
- Example: show the Dashboard if the user is logged in, otherwise the Login Page.
- It is important for controlling UI by loading, error, empty state and permissions.

**বাংলা**
- Conditional Rendering-এর মাধ্যমে নির্দিষ্ট condition অনুযায়ী UI display করা হয়।
- JavaScript-এর `if`, ternary operator এবং `&&` ব্যবহার করে conditional UI তৈরি করা যায়।
- উদাহরণ: user login করলে Dashboard এবং login না করলে Login Page দেখানো।
- Loading, error, empty state এবং permission অনুযায়ী UI control করতে এটি গুরুত্বপূর্ণ।

**Example:**

```jsx
function Dashboard({ isLoggedIn }) {
  return (
    <div>
      {isLoggedIn
        ? <h1>Welcome to Dashboard</h1>
        : <h1>Please Login</h1>
      }
    </div>
  );
}
```

### 3.10 Lists and Keys | লিস্ট ও কী

**English**
- In React, `map()` is used to create multiple UI elements from array data.
- Each list item should have a stable and unique `key`.
- Keys help React identify which item was added, removed or updated.
- A database ID is usually a good list key; an array index can cause problems for lists that change.

**বাংলা**
- React-এ array-এর data থেকে multiple UI element তৈরি করতে `map()` ব্যবহার করা হয়।
- প্রতিটি list item-এর জন্য stable এবং unique `key` দেওয়া উচিত।
- Key React-কে identify করতে সাহায্য করে কোন item add, remove অথবা update হয়েছে।
- Database ID সাধারণত list key হিসেবে ভালো পছন্দ; array index পরিবর্তনশীল list-এর জন্য সমস্যা তৈরি করতে পারে।

**Example:**

```jsx
const users = [
  { id: 1, name: "Murad" },
  { id: 2, name: "Rahim" }
];

function UserList() {
  return (
    <ul>
      {users.map(user => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

### 3.11 Controlled and Uncontrolled Components | কন্ট্রোল্ড ও আনকন্ট্রোল্ড কম্পোনেন্ট

**English**
- In a controlled component, the form input's value is controlled by React state.
- `value` and `onChange` synchronize the input's data with state.
- In an uncontrolled component, the DOM itself manages the input's current value, accessible via `ref`.
- Controlled components can be more convenient for complex validation and dynamic forms.

**বাংলা**
- Controlled component-এ form input-এর value React state দ্বারা নিয়ন্ত্রিত হয়।
- `value` এবং `onChange` ব্যবহার করে input-এর data state-এর সঙ্গে synchronize করা হয়।
- Uncontrolled component-এ input-এর current value DOM নিজে manage করে এবং `ref` দিয়ে access করা যায়।
- Complex validation ও dynamic form-এর ক্ষেত্রে controlled component বেশি সুবিধাজনক হতে পারে।

**Controlled Example:**

```jsx
import { useState } from "react";

function LoginForm() {
  const [email, setEmail] = useState("");

  return (
    <input
      type="email"
      value={email}
      onChange={(e) => setEmail(e.target.value)}
    />
  );
}
```

### 3.12 State Lifting | স্টেট লিফটিং

**English**
- When multiple child components need the same state, the state can be kept in a common parent component.
- This process is called State Lifting.
- The parent manages the state and passes data and callbacks to children via props.
- This makes it easier to keep data consistent across multiple components.

**বাংলা**
- যখন একাধিক child component-এর একই state প্রয়োজন হয়, তখন state common parent component-এ রাখা যায়।
- এই process-কে State Lifting বলা হয়।
- Parent state manage করে এবং props-এর মাধ্যমে child component-এ data ও callback পাঠায়।
- এতে multiple component-এর মধ্যে data consistency বজায় রাখা সহজ হয়।

### 3.13 Context API | কনটেক্সট API

**English**
- The Context API helps pass data deep into the component tree.
- It reduces the need to pass props at every level, known as the Prop Drilling problem.
- Context can be used for shared data like theme, authenticated user and language preference.
- For very large or frequently changing global state, a dedicated state management solution may be needed.

**বাংলা**
- Context API component tree-এর অনেক গভীরে data পাঠাতে সাহায্য করে।
- প্রতিটি level-এ props পাঠানোর প্রয়োজন কমে, যাকে Prop Drilling problem বলা হয়।
- Theme, authentication user এবং language preference-এর মতো shared data-তে Context ব্যবহার করা যায়।
- খুব বড় বা frequently changing global state-এর ক্ষেত্রে dedicated state management solution প্রয়োজন হতে পারে।

**Example:**

```jsx
import { createContext, useContext } from "react";

const AuthContext = createContext(null);

function Profile() {
  const user = useContext(AuthContext);

  return <h2>{user.name}</h2>;
}
```

### 3.14 Custom Hooks | কাস্টম হুকস

**English**
- A Custom Hook is your own reusable function whose name usually starts with `use`.
- It lets you reuse common stateful logic across multiple components.
- Examples: `useAuth`, `useFetch` and `useDebounce`.
- A Custom Hook shares reusable logic, not UI structure.

**বাংলা**
- Custom Hook হলো নিজের তৈরি reusable function, যার নাম সাধারণত `use` দিয়ে শুরু হয়।
- এর মাধ্যমে একাধিক component-এর মধ্যে common stateful logic reuse করা যায়।
- উদাহরণ: `useAuth`, `useFetch` এবং `useDebounce`।
- Custom Hook UI structure নয়, বরং reusable logic share করতে সাহায্য করে।

**Example:**

```jsx
import { useState } from "react";

function useToggle(initialValue = false) {
  const [value, setValue] = useState(initialValue);

  const toggle = () => setValue(prev => !prev);

  return [value, toggle];
}
```

---

# 4. React Router | React রাউটার

### 4.1 Client-Side Routing | ক্লায়েন্ট-সাইড রাউটিং

**English**
- With Client-Side Routing, components can change during page navigation without a full HTML page reload.
- React Router is used to define routes in a React application.
- A specific component is rendered according to the route.
- It helps create a smooth navigation experience in a Single Page Application.

**বাংলা**
- Client-Side Routing-এ page navigation-এর সময় সম্পূর্ণ HTML page reload না করেও component পরিবর্তন করা যায়।
- React Router ব্যবহার করে React application-এ route define করা যায়।
- Route অনুযায়ী নির্দিষ্ট component render করা হয়।
- এটি Single Page Application-এ smooth navigation experience তৈরি করতে সাহায্য করে।

### 4.2 BrowserRouter | BrowserRouter

**English**
- `BrowserRouter` manages routing using the browser's History API.
- The application's routing system is usually wrapped inside it.
- It helps handle URL changes and browser back/forward navigation.
- In production deployment, a server-side fallback configuration may be needed so that direct URL refresh works.

**বাংলা**
- `BrowserRouter` browser-এর History API ব্যবহার করে routing manage করে।
- Application-এর routing system সাধারণত এর মধ্যে wrap করা হয়।
- এটি URL change এবং browser back/forward navigation handle করতে সাহায্য করে।
- Production deployment-এ server-side fallback configuration প্রয়োজন হতে পারে, যাতে direct URL refresh কাজ করে।

**Example:**

```jsx
import { BrowserRouter } from "react-router-dom";
import App from "./App";

function Root() {
  return (
    <BrowserRouter>
      <App />
    </BrowserRouter>
  );
}
```

### 4.3 Routes and Route | Routes ও Route

**English**
- `Routes` organizes multiple route definitions.
- `Route` associates a component or element with a specific URL path.
- Example: show the Login component at `/login` and the Dashboard component at `/dashboard`.
- Keep routes organized separately to keep the application's page structure clear.

**বাংলা**
- `Routes` একাধিক route definition organize করে।
- `Route` নির্দিষ্ট URL path-এর সঙ্গে component বা element associate করে।
- উদাহরণ: `/login` route-এ Login component এবং `/dashboard` route-এ Dashboard component দেখানো যায়।
- Application-এর page structure পরিষ্কার রাখতে route আলাদা করে organize করা ভালো।

**Example:**

```jsx
import { Routes, Route } from "react-router-dom";

function App() {
  return (
    <Routes>
      <Route path="/" element={<Home />} />
      <Route path="/login" element={<Login />} />
      <Route path="/dashboard" element={<Dashboard />} />
    </Routes>
  );
}
```

### 4.4 Dynamic Routes and URL Parameters | ডাইনামিক রাউট ও URL প্যারামিটার

**English**
- A Dynamic Route lets you reuse the same component by changing a specific part of the URL.
- Example: in the `/products/:productId` route, `productId` is a dynamic parameter.
- The `useParams()` Hook accesses route parameters.
- Dynamic routing is used in product details, user profile and order details pages.

**বাংলা**
- Dynamic Route ব্যবহার করে URL-এর নির্দিষ্ট অংশ পরিবর্তন করে একই component reuse করা যায়।
- উদাহরণ: `/products/:productId` route-এ `productId` একটি dynamic parameter।
- `useParams()` Hook দিয়ে route parameter access করা যায়।
- Product details, user profile এবং order details page-এ dynamic routing ব্যবহার করা হয়।

**Example:**

```jsx
import { useParams } from "react-router-dom";

function ProductDetails() {
  const { productId } = useParams();

  return <h1>Product ID: {productId}</h1>;
}
```

### 4.5 Nested Routes and Layout | নেস্টেড রাউট ও লেআউট

**English**
- Nested Routes let you define child routes inside a parent route.
- You can keep the Dashboard's Sidebar and Navbar fixed while changing the child page.
- React Router's `Outlet` component renders the child route's content.
- This reduces repeated layout code and makes the route structure easier to maintain.

**বাংলা**
- Nested Routes ব্যবহার করে একটি parent route-এর ভেতরে child route define করা যায়।
- Dashboard-এর Sidebar এবং Navbar একই রেখে child page পরিবর্তন করা যায়।
- React Router-এর `Outlet` component child route-এর content render করে।
- এতে repeated layout code কমে এবং route structure maintain করা সহজ হয়।

**Example:**

```jsx
import { Outlet } from "react-router-dom";

function DashboardLayout() {
  return (
    <div>
      <Navbar />
      <Sidebar />

      <main>
        <Outlet />
      </main>
    </div>
  );
}
```

### 4.6 Protected Routes | প্রোটেক্টেড রাউট

**English**
- A Protected Route checks authentication or permission before entering a specific page.
- Example: if a user who isn't logged in tries to access `/dashboard`, redirect them to `/login`.
- Frontend route protection improves user experience, but it is not a security boundary.
- Real authorization must also be verified in the backend API.

**বাংলা**
- Protected Route ব্যবহার করে নির্দিষ্ট page-এ প্রবেশের আগে authentication বা permission check করা হয়।
- উদাহরণ: login না করা user `/dashboard` access করতে চাইলে তাকে `/login` page-এ redirect করা যায়।
- Frontend route protection user experience উন্নত করে, কিন্তু এটি security boundary নয়।
- প্রকৃত authorization অবশ্যই backend API-তেও verify করতে হবে।

**Example:**

```jsx
import { Navigate, Outlet } from "react-router-dom";

function ProtectedRoute({ user }) {
  if (!user) {
    return <Navigate to="/login" replace />;
  }

  return <Outlet />;
}
```

### 4.7 Navigation and Redirect | নেভিগেশন ও রিডাইরেক্ট

**English**
- The `Link` component enables route navigation without a page reload.
- The `useNavigate()` Hook enables programmatic navigation.
- Redirecting the user to the Dashboard after a successful login is a common use case.
- State or query parameters can be used during navigation as needed.

**বাংলা**
- `Link` component ব্যবহার করে page reload ছাড়াই route navigation করা যায়।
- `useNavigate()` Hook ব্যবহার করে programmatically navigation করা যায়।
- Login successful হলে user-কে Dashboard-এ redirect করা একটি সাধারণ use case।
- Navigation-এর সময় প্রয়োজন অনুযায়ী state বা query parameter ব্যবহার করা যায়।

**Example:**

```jsx
import { Link, useNavigate } from "react-router-dom";

function Login() {
  const navigate = useNavigate();

  function handleLogin() {
    // Login API call and verification
    navigate("/dashboard");
  }

  return (
    <div>
      <Link to="/register">Register</Link>
      <button onClick={handleLogin}>Login</button>
    </div>
  );
}
```

---

# 5. Node.js and Express Backend | Node.js ও Express ব্যাকএন্ড

### 5.1 What is Node.js? | Node.js কী?

**English**
- Node.js is a JavaScript runtime that lets you execute JavaScript outside the browser.
- It uses the V8 JavaScript engine.
- Node.js follows an event-driven, non-blocking I/O model.
- It is widely used to build API servers, real-time applications and backend services.

**বাংলা**
- Node.js হলো JavaScript runtime, যা browser-এর বাইরে JavaScript execute করতে দেয়।
- এটি V8 JavaScript engine ব্যবহার করে।
- Node.js event-driven এবং non-blocking I/O model অনুসরণ করে।
- API server, real-time application এবং backend service তৈরিতে এটি বহুল ব্যবহৃত হয়।

### 5.2 What is Express.js? | Express.js কী?

**English**
- Express.js is a lightweight web framework built on top of Node.js.
- It simplifies routing, middleware and HTTP request-response handling.
- You can create `GET`, `POST`, `PUT`, `PATCH` and `DELETE` endpoints.
- Express can be used to organize REST APIs and backend applications.

**বাংলা**
- Express.js হলো Node.js-এর উপর তৈরি একটি lightweight web framework।
- এটি routing, middleware এবং HTTP request-response handling সহজ করে।
- `GET`, `POST`, `PUT`, `PATCH` এবং `DELETE` endpoint তৈরি করা যায়।
- Express ব্যবহার করে REST API এবং backend application organize করা যায়।

**Basic Express Server:**

```javascript
const express = require("express");

const app = express();

app.use(express.json());

app.get("/", (req, res) => {
  res.json({
    message: "Server is running"
  });
});

app.listen(5000, () => {
  console.log("Server running on port 5000");
});
```

### 5.3 Project Structure | প্রজেক্ট স্ট্রাকচার

**English**
- Project structure divides the application's code into folders and files by responsibility.
- Folders such as `routes`, `controllers`, `services`, `models`, `middlewares` and `config` are commonly used.
- Routes receive requests, the Controller coordinates request-response, and the Service handles business logic.
- A clear structure makes the application easier to maintain, test and scale.

**বাংলা**
- Project Structure application-এর code-কে দায়িত্ব অনুযায়ী বিভিন্ন folder ও file-এ ভাগ করে।
- সাধারণত `routes`, `controllers`, `services`, `models`, `middlewares` এবং `config` folder ব্যবহার করা হয়।
- Routes request গ্রহণ করে, Controller request-response coordinate করে এবং Service business logic handle করে।
- পরিষ্কার structure application maintain, test এবং scale করা সহজ করে।

**Example:**

```text
src/
├── config/
│   └── database.js
├── controllers/
│   └── user.controller.js
├── middlewares/
│   ├── auth.middleware.js
│   └── error.middleware.js
├── models/
│   └── user.model.js
├── routes/
│   └── user.routes.js
├── services/
│   └── user.service.js
├── app.js
└── server.js
```

### 5.4 Routing | রাউটিং

**English**
- Routing determines which handler executes for a given HTTP method and URL.
- In Express, define routes with `app.get()` or `router.post()`.
- Related endpoints can be organized in a separate router file.
- Example: `/api/users` can handle user-related operations and `/api/products` product-related operations.

**বাংলা**
- Routing নির্ধারণ করে কোন HTTP method এবং URL-এর request কোন handler execute করবে।
- Express-এ `app.get()` অথবা `router.post()` ব্যবহার করে route define করা যায়।
- Related endpoints আলাদা router file-এ organize করা যায়।
- উদাহরণ: `/api/users` user-related operation এবং `/api/products` product-related operation handle করতে পারে।

**Example:**

```javascript
const express = require("express");
const router = express.Router();

router.get("/", getUsers);
router.post("/", createUser);
router.get("/:id", getUserById);

module.exports = router;
```

### 5.5 Middleware | মিডলওয়্যার

**English**
- Middleware is a function that executes within Express's request-response lifecycle.
- It can inspect or modify the request, send a response, or call `next()` to move to the next middleware.
- Middleware is used for authentication, authorization, logging, validation, CORS and error handling.
- Middleware order matters; a wrong order may cause requests not to be processed as expected.

**বাংলা**
- Middleware হলো function, যা Express-এর request-response lifecycle-এর মধ্যে execute হয়।
- এটি request inspect বা modify করতে পারে, response পাঠাতে পারে অথবা `next()` call করে পরবর্তী middleware-এ যেতে পারে।
- Authentication, authorization, logging, validation, CORS এবং error handling-এর জন্য middleware ব্যবহার করা হয়।
- Middleware-এর order গুরুত্বপূর্ণ; ভুল order হলে request expectedভাবে process নাও হতে পারে।

**Middleware Flow:**

```text
Client Request
      |
      v
   Middleware 1
      |
      v
   Middleware 2
      |
      v
    Router
      |
      v
  Controller
      |
      v
   Response
```

**Basic Custom Middleware:**

```javascript
function logger(req, res, next) {
  console.log(
    `${req.method} ${req.originalUrl}`
  );

  next();
}

app.use(logger);
```

**Here | এখানে:**

**English**
- `req` is the incoming request object.
- `res` is the response object.
- `next()` passes control to the next middleware or route handler.
- If you neither call `next()` nor send a response, the request may hang.

**বাংলা**
- `req` হলো incoming request object।
- `res` হলো response object।
- `next()` পরবর্তী middleware বা route handler-এ control পাঠায়।
- `next()` call না করলে এবং response না পাঠালে request hanging হতে পারে।

### 5.6 Types of Express Middleware | Express মিডলওয়্যারের ধরন

**1. Application-Level Middleware | অ্যাপ্লিকেশন-লেভেল মিডলওয়্যার**

**English**
- Used for requests to the whole application or a specific path.
- Registered with `app.use()`.
- Used for tasks like logging, JSON parsing and CORS configuration.

**বাংলা**
- পুরো application অথবা নির্দিষ্ট path-এর request-এর জন্য ব্যবহার করা হয়।
- `app.use()` দিয়ে register করা হয়।
- Logging, JSON parsing এবং CORS configuration-এর মতো কাজে ব্যবহৃত হয়।

```javascript
app.use(express.json());
app.use(logger);
```

**2. Router-Level Middleware | রাউটার-লেভেল মিডলওয়্যার**

**English**
- Applies middleware to a specific router or route group.
- Middleware can be given with `router.use()` or inside a route definition.
- Makes it easier to protect user-related or admin-related routes separately.

**বাংলা**
- নির্দিষ্ট router বা route group-এর জন্য middleware apply করা হয়।
- `router.use()` অথবা route definition-এর মধ্যে middleware দেওয়া যায়।
- User-related বা admin-related routes আলাদাভাবে protect করতে সুবিধা হয়।

```javascript
const router = express.Router();

router.use(authenticate);

router.get("/profile", getProfile);
router.get("/orders", getOrders);
```

**3. Built-in Middleware | বিল্ট-ইন মিডলওয়্যার**

**English**
- Express itself provides some middleware.
- `express.json()` parses JSON request bodies.
- `express.urlencoded()` parses URL-encoded request bodies.
- `express.static()` can be used to serve static files.

**বাংলা**
- Express নিজেই কিছু middleware provide করে।
- `express.json()` JSON request body parse করে।
- `express.urlencoded()` URL-encoded request body parse করে।
- `express.static()` static file serve করতে ব্যবহার করা যায়।

```javascript
app.use(express.json());
app.use(express.urlencoded({ extended: true }));
app.use(express.static("public"));
```

**4. Third-Party Middleware | থার্ড-পার্টি মিডলওয়্যার**

**English**
- Middleware installed from external packages.
- Examples include CORS, Helmet, Morgan and Multer.
- They make it easier to implement an application's common functionality.

**বাংলা**
- External package থেকে install করা middleware।
- CORS, Helmet, Morgan এবং Multer এর উদাহরণ।
- এগুলো application-এর common functionality implement করা সহজ করে।

```javascript
const cors = require("cors");
const helmet = require("helmet");
const morgan = require("morgan");

app.use(cors());
app.use(helmet());
app.use(morgan("dev"));
```

**5. Error-Handling Middleware | এরর-হ্যান্ডলিং মিডলওয়্যার**

**English**
- Special middleware is used to handle errors.
- It typically takes four parameters: `err`, `req`, `res`, `next`.
- It is registered at the end of the application so errors from earlier middleware or routes reach it.

**বাংলা**
- Error handle করার জন্য special middleware ব্যবহার করা হয়।
- এটি সাধারণত চারটি parameter গ্রহণ করে: `err`, `req`, `res`, `next`।
- Application-এর শেষে register করা হয়, যাতে আগের middleware বা route-এর error এখানে আসে।

```javascript
function errorHandler(err, req, res, next) {
  console.error(err);

  res.status(err.statusCode || 500).json({
    success: false,
    message: err.message || "Internal Server Error"
  });
}

app.use(errorHandler);
```

### 5.7 Controller and Service Layer | কন্ট্রোলার ও সার্ভিস লেয়ার

**English**
- The Controller is mainly responsible for receiving the HTTP request and sending the response.
- The Service Layer contains the application's core business logic.
- Database queries and persistence operations can be kept separate in a Repository or Data Access Layer.
- This separation improves code reuse, unit testing and maintainability.

**বাংলা**
- Controller মূলত HTTP request গ্রহণ করে এবং response পাঠানোর দায়িত্ব পালন করে।
- Service Layer application-এর core business logic contain করে।
- Database query এবং persistence operation Repository বা Data Access Layer-এ আলাদা রাখা যেতে পারে।
- এই separation code reuse, unit testing এবং maintainability উন্নত করে।

**Example:**

```javascript
// user.service.js
async function getAllUsers() {
  return await User.find();
}

module.exports = { getAllUsers };
```

```javascript
// user.controller.js
const userService = require("../services/user.service");

async function getUsers(req, res, next) {
  try {
    const users = await userService.getAllUsers();

    res.status(200).json({
      success: true,
      data: users
    });
  } catch (error) {
    next(error);
  }
}

module.exports = { getUsers };
```

### 5.8 Environment Variables | এনভায়রনমেন্ট ভ্যারিয়েবল

**English**
- Environment Variables keep application configuration separate from source code.
- Configuration like database URL, API keys and JWT secret is kept in environment variables.
- In Node.js, access them through `process.env`.
- Never commit secrets to a public Git repository; the `.env` file is usually placed in `.gitignore`.

**বাংলা**
- Environment Variables-এর মাধ্যমে application configuration source code থেকে আলাদা রাখা যায়।
- Database URL, API key এবং JWT secret-এর মতো configuration environment variable-এ রাখা হয়।
- Node.js-এ `process.env` দিয়ে environment variable access করা যায়।
- Secret কখনো public Git repository-তে commit করা উচিত নয়; `.env` file সাধারণত `.gitignore`-এ রাখা হয়।

**Example:**

```bash
npm install dotenv
```

```env
PORT=5000
DATABASE_URL=mongodb://localhost:27017/myapp
JWT_SECRET=your_long_random_secret
```

```javascript
require("dotenv").config();

const PORT = process.env.PORT || 5000;
```

### 5.9 Centralized Error Handling | সেন্ট্রালাইজড এরর হ্যান্ডলিং

**English**
- Centralized Error Handling handles errors from different parts of the application through one common middleware.
- When an error occurs in a Controller or Service, it can be forwarded to the centralized handler.
- Error responses should have a consistent status code, message and, as needed, an error code.
- Production responses should not expose database queries, stack traces or sensitive internal information.

**বাংলা**
- Centralized Error Handling application-এর বিভিন্ন জায়গার error একটি common middleware দিয়ে handle করতে সাহায্য করে।
- Controller বা Service-এ error তৈরি হলে তা centralized handler-এ পাঠানো যায়।
- Error response-এ consistent status code, message এবং প্রয়োজন অনুযায়ী error code দেওয়া উচিত।
- Production response-এ database query, stack trace বা sensitive internal information expose করা উচিত নয়।

**Custom Error Class:**

```javascript
class AppError extends Error {
  constructor(message, statusCode) {
    super(message);

    this.statusCode = statusCode;
    this.status = "fail";
    this.isOperational = true;
  }
}

module.exports = AppError;
```

**Using the Error:**

```javascript
const AppError = require("./utils/AppError");

app.get("/api/users/:id", async (req, res, next) => {
  try {
    const user = await User.findById(req.params.id);

    if (!user) {
      throw new AppError("User not found", 404);
    }

    res.json(user);
  } catch (error) {
    next(error);
  }
});
```

**Central Error Middleware:**

```javascript
function errorHandler(err, req, res, next) {
  const statusCode = err.statusCode || 500;

  res.status(statusCode).json({
    success: false,
    message:
      statusCode === 500
        ? "Internal Server Error"
        : err.message
  });
}

app.use(errorHandler);
```

### 5.10 Async/Await and Promise | Async/Await ও Promise

**English**
- A Promise represents the future result or failure of an asynchronous operation.
- An `async` function always returns a Promise, and `await` waits until the Promise resolves.
- async/await is used for tasks like database queries and external API calls.
- Handling asynchronous errors needs `try/catch` and proper error forwarding as per the framework.

**বাংলা**
- Promise asynchronous operation-এর future result বা failure represent করে।
- `async` function সবসময় একটি Promise return করে এবং `await` দিয়ে Promise resolve হওয়া পর্যন্ত অপেক্ষা করা যায়।
- Database query এবং external API call-এর মতো কাজ handle করতে async/await ব্যবহার করা হয়।
- Asynchronous error handle করার জন্য `try/catch` এবং framework অনুযায়ী proper error forwarding প্রয়োজন।

**Example:**

```javascript
async function getUser(id) {
  try {
    const user = await User.findById(id);
    return user;
  } catch (error) {
    throw error;
  }
}
```

### 5.11 Logging | লগিং

**English**
- Logging records information about the application's runtime behavior, requests and errors.
- `console.log()` is fine in development, but a structured logging library is better in production.
- Logs can include a request ID, timestamp, severity and relevant context.
- Never log passwords, access tokens or sensitive personal data.

**বাংলা**
- Logging application-এর runtime behavior, request এবং error সম্পর্কে information record করে।
- Development-এ `console.log()` ব্যবহার করা গেলেও production-এ structured logging library ব্যবহার করা ভালো।
- Log-এ request ID, timestamp, severity এবং relevant context রাখা যেতে পারে।
- Password, access token বা sensitive personal data log করা উচিত নয়।

---

# 6. Database Fundamentals | ডেটাবেস ফান্ডামেন্টালস

### 6.1 What is a Database? | ডেটাবেস কী?

**English**
- A database is a system for storing and managing structured or unstructured data.
- Information like users, products, orders and payments is kept in the database.
- A database helps retrieve, update, delete data and maintain consistency.
- It is important to choose the database type according to the application's business requirements.

**বাংলা**
- Database হলো structured বা unstructured data store এবং manage করার system।
- Application-এর user, product, order এবং payment-এর মতো information database-এ রাখা হয়।
- Database data retrieve, update, delete এবং consistency maintain করতে সাহায্য করে।
- Application-এর business requirements অনুযায়ী database type নির্বাচন করা গুরুত্বপূর্ণ।

### 6.2 SQL vs NoSQL | SQL বনাম NoSQL

**English**
- SQL databases use a relational structure and usually store data in tables, rows and columns.
- PostgreSQL and MySQL are popular relational databases.
- NoSQL databases use a flexible data model; MongoDB is an example of a document-oriented database.
- Choose a database by considering data relationships, consistency, query requirements and scalability.

**বাংলা**
- SQL database relational structure ব্যবহার করে এবং সাধারণত table, row ও column-এর মাধ্যমে data store করে।
- PostgreSQL এবং MySQL হলো popular relational database।
- NoSQL database flexible data model ব্যবহার করে; MongoDB document-oriented database-এর উদাহরণ।
- Data relationship, consistency, query requirement এবং scalability বিবেচনা করে database নির্বাচন করা উচিত।

### 6.3 Tables, Rows and Columns | টেবিল, রো ও কলাম

**English**
- In a relational database, a Table organizes the data of a specific entity.
- A Row represents an individual record and a Column represents a specific attribute.
- Example: in a `users` table, each row is a user and columns can be `id`, `name` and `email`.
- Clear entity and attribute design makes data easier to manage and query.

**বাংলা**
- Relational database-এ Table একটি নির্দিষ্ট entity-এর data organize করে।
- Row একটি individual record represent করে এবং Column নির্দিষ্ট attribute represent করে।
- উদাহরণ: `users` table-এ প্রতিটি row একজন user এবং column হতে পারে `id`, `name` ও `email`।
- পরিষ্কার entity এবং attribute design করলে data manage ও query করা সহজ হয়।

### 6.4 Primary Key and Foreign Key | প্রাইমারি কী ও ফরেন কী

**English**
- A Primary Key uniquely identifies each record in a table.
- A Foreign Key references another table's Primary Key to create a relationship.
- Example: the `orders.user_id` column can reference `users.id`.
- A Foreign Key helps maintain referential integrity and prevent invalid relationships.

**বাংলা**
- Primary Key একটি table-এর প্রতিটি record uniquely identify করে।
- Foreign Key অন্য table-এর Primary Key reference করে relationship তৈরি করে।
- উদাহরণ: `orders.user_id` column `users.id` reference করতে পারে।
- Foreign Key referential integrity maintain করতে এবং invalid relationship prevent করতে সাহায্য করে।

### 6.5 Database Relationships | ডেটাবেস রিলেশনশিপ

**English**
- In a One-to-One relationship, a record is related to one record in another table.
- In a One-to-Many relationship, a record can have multiple records in another table.
- In a Many-to-Many relationship, multiple records are related on both sides, and a junction table is usually used.
- Proper relationship design reduces duplicate data and unnecessary complexity.

**বাংলা**
- One-to-One relationship-এ একটি record অন্য table-এর একটি record-এর সঙ্গে সম্পর্কিত থাকে।
- One-to-Many relationship-এ একটি record-এর সঙ্গে অন্য table-এর একাধিক record থাকতে পারে।
- Many-to-Many relationship-এ দুই পাশেই multiple records সম্পর্কিত থাকে এবং সাধারণত junction table ব্যবহার করা হয়।
- সঠিক relationship design করলে duplicate data এবং unnecessary complexity কমানো যায়।

### 6.6 Database Normalization | ডেটাবেস নরমালাইজেশন

**English**
- Normalization is designing a relational database's data structure to reduce redundancy and update anomalies.
- In 1NF each field holds an atomic value and repeating groups are avoided.
- 2NF removes partial dependency, and 3NF removes transitive dependency.
- Normalization improves data consistency, though controlled denormalization is sometimes done for performance.

**বাংলা**
- Normalization হলো relational database-এর data structure এমনভাবে design করা, যাতে redundancy এবং update anomaly কমে।
- 1NF-এ প্রতিটি field atomic value রাখে এবং repeating group এড়ানো হয়।
- 2NF-এ partial dependency দূর করা হয়, আর 3NF-এ transitive dependency দূর করা হয়।
- Normalization data consistency উন্নত করে, তবে performance requirement অনুযায়ী কখনো controlled denormalization করা হয়।

### 6.7 CRUD Operations | CRUD অপারেশন

**English**
- CRUD stands for Create, Read, Update and Delete.
- In SQL, CRUD operations are done with `INSERT`, `SELECT`, `UPDATE` and `DELETE`.
- In API design, POST, GET, PUT/PATCH and DELETE methods are typically mapped to CRUD operations.
- CRUD operations are a fundamental requirement in almost every business application.

**বাংলা**
- CRUD-এর পূর্ণরূপ হলো Create, Read, Update এবং Delete।
- SQL-এ `INSERT`, `SELECT`, `UPDATE` এবং `DELETE` দিয়ে CRUD operation করা হয়।
- API design-এ সাধারণত POST, GET, PUT/PATCH এবং DELETE method CRUD operation-এর সঙ্গে map করা হয়।
- প্রায় প্রতিটি business application-এ CRUD operation একটি fundamental requirement।

**SQL Example:**

```sql
-- Create
INSERT INTO users (name, email)
VALUES ('Murad', 'murad@example.com');

-- Read
SELECT * FROM users;

-- Update
UPDATE users
SET name = 'Murad Hosen'
WHERE id = 1;

-- Delete
DELETE FROM users
WHERE id = 1;
```

### 6.8 Database Indexing | ডেটাবেস ইনডেক্সিং

**English**
- An index is a data structure in the database that helps find data in a specific column quickly.
- Indexes can be useful on frequently searched, filtered or joined columns.
- An index can improve read performance, but too many indexes increase write cost and storage cost.
- Create indexes by analyzing the query execution plan and the actual workload.

**বাংলা**
- Index হলো database-এর একটি data structure, যা নির্দিষ্ট column-এর data দ্রুত খুঁজে পেতে সাহায্য করে।
- Frequently searched, filtered বা joined column-এ index useful হতে পারে।
- Index read performance improve করতে পারে, কিন্তু অতিরিক্ত index write operation এবং storage cost বাড়ায়।
- Query execution plan এবং actual workload বিশ্লেষণ করে index তৈরি করা উচিত।

**SQL Example:**

```sql
CREATE INDEX idx_users_email
ON users(email);
```

### 6.9 Joins | জয়েন

**English**
- A JOIN retrieves related data from multiple relational tables together.
- `INNER JOIN` returns only matching records.
- `LEFT JOIN` returns all records from the left table and matching data from the right.
- `RIGHT JOIN` and `FULL OUTER JOIN` can be used for other relationship-based query needs.

**বাংলা**
- JOIN ব্যবহার করে একাধিক relational table-এর related data একসঙ্গে retrieve করা যায়।
- `INNER JOIN` শুধু matching record return করে।
- `LEFT JOIN` left table-এর সব record এবং matching right-side data return করে।
- `RIGHT JOIN` ও `FULL OUTER JOIN` অন্যান্য relationship-based query requirement পূরণে ব্যবহার করা যায়।

**SQL Example:**

```sql
SELECT
  users.name,
  orders.id AS order_id
FROM users
INNER JOIN orders
ON users.id = orders.user_id;
```

### 6.10 Transactions and ACID | ট্রানজাকশন ও ACID

**English**
- A transaction is the process of executing multiple database operations as one logical unit.
- Atomicity ensures the transaction either completes fully or rolls back.
- Consistency maintains database constraints, Isolation controls interaction between concurrent transactions, and Durability keeps committed data permanent.
- ACID properties are important in money transfer, order creation and payment-related operations.

**বাংলা**
- Transaction হলো একাধিক database operation-কে একটি logical unit হিসেবে execute করার process।
- Atomicity নিশ্চিত করে transaction সম্পূর্ণ হবে অথবা rollback হবে।
- Consistency database constraints বজায় রাখে, Isolation concurrent transaction-এর interaction control করে এবং Durability committed data স্থায়ী রাখে।
- Money transfer, order creation এবং payment-related operation-এ ACID properties গুরুত্বপূর্ণ।

**SQL Example:**

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 500
WHERE id = 1;

UPDATE accounts
SET balance = balance + 500
WHERE id = 2;

COMMIT;
```

If any operation fails, use `ROLLBACK` to cancel the transaction. / কোনো operation fail করলে `ROLLBACK` ব্যবহার করে transaction বাতিল করা যায়।

### 6.11 Database Migration | ডেটাবেস মাইগ্রেশন

**English**
- A Migration is a controlled, version-based change to the database schema.
- Migrations are used to add new tables, columns, indexes or constraints.
- Schema changes can be tracked with Prisma Migrate or other migration tools.
- In team development and production deployment, migrations keep the database structure consistent.

**বাংলা**
- Migration হলো database schema-এর controlled version-based পরিবর্তন।
- নতুন table, column, index অথবা constraint যোগ করার জন্য migration ব্যবহার করা হয়।
- Prisma Migrate বা অন্যান্য migration tool দিয়ে schema change track করা যায়।
- Team development ও production deployment-এ migration database structure consistent রাখতে সাহায্য করে।

### 6.12 MongoDB and Mongoose | MongoDB ও Mongoose

**English**
- MongoDB is a document-oriented NoSQL database that stores data as BSON documents.
- A Collection is a group of related documents, and a document is an individual record.
- Mongoose is an ODM for Node.js that provides schema, validation and model-based database interaction.
- Although MongoDB supports a flexible schema, application-level data validation and relationship design are important.

**বাংলা**
- MongoDB হলো document-oriented NoSQL database, যেখানে BSON document আকারে data store হয়।
- Collection হলো related document-এর group এবং document হলো একটি individual record।
- Mongoose Node.js-এর জন্য একটি ODM, যা schema, validation এবং model-based database interaction দেয়।
- MongoDB flexible schema support করলেও application-level data validation ও relationship design গুরুত্বপূর্ণ।

**Mongoose Example:**

```javascript
const mongoose = require("mongoose");

const userSchema = new mongoose.Schema({
  name: {
    type: String,
    required: true
  },
  email: {
    type: String,
    required: true,
    unique: true
  },
  role: {
    type: String,
    enum: ["USER", "ADMIN"],
    default: "USER"
  }
});

const User = mongoose.model("User", userSchema);

module.exports = User;
```

---

# 7. API Security and Reliability | API সিকিউরিটি ও রিলায়েবিলিটি

### 7.1 Input Validation | ইনপুট ভ্যালিডেশন

**English**
- Input Validation ensures data from the client follows the application's expected format and rules.
- Example: whether the email is valid, the password meets the minimum length and the quantity is positive.
- Backend validation can be done with Zod, Joi or express-validator.
- Frontend validation improves user experience, but backend validation is a must.

**বাংলা**
- Input Validation নিশ্চিত করে client থেকে আসা data application-এর expected format ও rules অনুসরণ করছে।
- উদাহরণ: email valid কি না, password minimum length পূরণ করছে কি না এবং quantity positive কি না।
- Zod, Joi বা express-validator দিয়ে backend validation করা যায়।
- Frontend validation user experience উন্নত করে, কিন্তু backend validation অবশ্যই করতে হবে।

**Zod Example:**

```bash
npm install zod
```

```javascript
const { z } = require("zod");

const userSchema = z.object({
  name: z.string().min(2),
  email: z.string().email(),
  password: z.string().min(8)
});

const result = userSchema.safeParse(req.body);

if (!result.success) {
  return res.status(400).json({
    success: false,
    errors: result.error.issues
  });
}
```

### 7.2 SQL Injection | SQL ইনজেকশন

**English**
- SQL Injection is an attack that manipulates a database query using malicious input.
- This risk can arise when user input is concatenated directly into an SQL query string.
- Parameterized queries and ORMs reduce the injection risk.
- Input validation and restricting database permissions are also important security practices.

**বাংলা**
- SQL Injection হলো malicious input ব্যবহার করে database query manipulate করার attack।
- User input সরাসরি SQL query string-এর সঙ্গে concatenate করলে এই ঝুঁকি তৈরি হতে পারে।
- Parameterized query এবং ORM ব্যবহার করে injection risk কমানো যায়।
- Input validation এবং database permission restriction-ও গুরুত্বপূর্ণ security practice।

**Unsafe Example:**

```javascript
const query =
  "SELECT * FROM users WHERE email = '" +
  req.body.email +
  "'";
```

**Safer Example:**

```javascript
const result = await db.query(
  "SELECT * FROM users WHERE email = $1",
  [req.body.email]
);
```

### 7.3 Cross-Site Scripting (XSS) | ক্রস-সাইট স্ক্রিপ্টিং

**English**
- In an XSS attack, the attacker tries to get malicious JavaScript executed in another user's browser.
- Rendering untrusted user input as HTML can create an XSS vulnerability.
- Output escaping, safe rendering and Content Security Policy reduce the risk.
- Sanitization may be needed when displaying user-generated content.

**বাংলা**
- XSS attack-এ attacker malicious JavaScript অন্য user-এর browser-এ execute করানোর চেষ্টা করে।
- Untrusted user input HTML হিসেবে render করলে XSS vulnerability তৈরি হতে পারে।
- Output escaping, safe rendering এবং Content Security Policy ব্যবহার করে ঝুঁকি কমানো যায়।
- User-generated content display করার সময় sanitization প্রয়োজন হতে পারে।

**React Example:**

```jsx
// React escapes text content by default
function Comment({ comment }) {
  return <p>{comment}</p>;
}
```

Avoid rendering untrusted content directly with `dangerouslySetInnerHTML` unless it is properly sanitized. / Untrusted content সরাসরি `dangerouslySetInnerHTML` দিয়ে render করা এড়িয়ে চলবে, যদি না proper sanitization করা হয়।

### 7.4 Cross-Site Request Forgery (CSRF) | ক্রস-সাইট রিকোয়েস্ট ফোর্জারি

**English**
- In a CSRF attack, an authenticated user's browser is used to send an unwanted request without their knowledge.
- CSRF risk arises because, with cookie-based authentication, the browser can send cookies automatically.
- Protection can be provided with CSRF tokens, SameSite cookie policy and Origin/Referer validation.
- CSRF protection must be designed according to the application's authentication method and cookie configuration.

**বাংলা**
- CSRF attack-এ authenticated user-এর browser ব্যবহার করে তার অজান্তে unwanted request পাঠানো হয়।
- Cookie-based authentication-এ browser automatically cookie পাঠাতে পারে বলে CSRF risk তৈরি হয়।
- CSRF token, SameSite cookie policy এবং Origin/Referer validation ব্যবহার করে protection দেওয়া যায়।
- Application-এর authentication method ও cookie configuration অনুযায়ী CSRF protection design করতে হয়।

### 7.5 Rate Limiting | রেট লিমিটিং

**English**
- Rate Limiting restricts how many requests a client can send within a specific time.
- It helps control brute-force login attempts and excessive API requests.
- In Express, rate-limiting middleware can implement IP-based or user-based limits.
- In distributed applications, Redis can be used as a shared rate-limit store.

**বাংলা**
- Rate Limiting নির্দিষ্ট সময়ের মধ্যে একজন client কতগুলো request পাঠাতে পারবে তা সীমাবদ্ধ করে।
- এটি brute-force login attempt এবং excessive API request control করতে সাহায্য করে।
- Express-এ rate-limiting middleware ব্যবহার করে IP বা user-based limit implement করা যায়।
- Distributed application-এ shared rate-limit store হিসেবে Redis ব্যবহার করা যেতে পারে।

**Example:**

```bash
npm install express-rate-limit
```

```javascript
const rateLimit = require("express-rate-limit");

const loginLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  limit: 5,
  message: {
    success: false,
    message: "Too many login attempts. Try again later."
  }
});

app.use("/api/auth/login", loginLimiter);
```

### 7.6 Helmet and Security Headers | Helmet ও সিকিউরিটি হেডার

**English**
- Helmet is Express middleware that helps configure various HTTP security headers.
- Security headers instruct the browser about content handling and security policy.
- Content Security Policy, frame protection and MIME sniffing protection are important examples.
- Using Helmet alone does not make an application fully secure; other security practices are also needed.

**বাংলা**
- Helmet হলো Express middleware, যা বিভিন্ন HTTP security header configure করতে সাহায্য করে।
- Security header browser-কে content handling ও security policy সম্পর্কে নির্দেশনা দেয়।
- Content Security Policy, frame protection এবং MIME sniffing protection এর গুরুত্বপূর্ণ উদাহরণ।
- Helmet ব্যবহার করলেই application সম্পূর্ণ secure হয় না; অন্যান্য security practice-ও প্রয়োজন।

**Example:**

```bash
npm install helmet
```

```javascript
const helmet = require("helmet");

app.use(helmet());
```

### 7.7 HTTPS and TLS | HTTPS ও TLS

**English**
- TLS encrypts data transmission over the network.
- HTTPS is the TLS-protected version of HTTP communication.
- A TLS certificate helps verify the server's identity and establish a secure connection.
- In production applications, HTTPS should be used to send login credentials, tokens and payment-related data.

**বাংলা**
- TLS network-এর মাধ্যমে data transmission encrypt করে।
- HTTPS হলো HTTP communication-এর TLS-protected version।
- TLS certificate server-এর identity verify করতে এবং secure connection establish করতে সাহায্য করে।
- Production application-এ login credential, token এবং payment-related data পাঠানোর জন্য HTTPS ব্যবহার করা উচিত।

### 7.8 Idempotency | আইডেমপোটেন্সি

**English**
- Idempotency means the final result stays the same even if the same operation is executed multiple times.
- GET, PUT and DELETE methods typically follow idempotent semantics; POST usually does not.
- In payment or booking APIs, an `Idempotency-Key` can prevent duplicate operations caused by duplicate requests.
- It is important that if a client retries the same request after a network timeout, the server does not re-execute the same logical operation.

**বাংলা**
- Idempotency মানে একই operation একাধিকবার execute হলেও final result একই থাকা।
- GET, PUT এবং DELETE method সাধারণত idempotent semantics অনুসরণ করে; POST সাধারণত করে না।
- Payment বা booking API-তে `Idempotency-Key` ব্যবহার করে duplicate request-এর কারণে duplicate operation prevent করা যায়।
- Network timeout হলে client একই request retry করলেও server যেন একই logical operation পুনরায় execute না করে, সেটি নিশ্চিত করা গুরুত্বপূর্ণ।

**Example:**

```http
POST /api/payments
Idempotency-Key: payment-unique-123
Content-Type: application/json
```

The key can be stored in the database with a unique constraint. If the same key arrives again, return the previous result instead of creating a new payment. / Backend-এ key database-এ unique constraint দিয়ে store করা যায়। একই key আবার এলে নতুন payment তৈরি না করে আগের result return করতে হবে।

### 7.9 API Error Handling | API এরর হ্যান্ডলিং

**English**
- Consistent API error responses help the client easily understand why a request failed.
- Along with the HTTP status code, a machine-readable error code and a useful message can be given.
- Validation errors, authentication errors and server errors should be handled separately.
- Production responses should not reveal internal stack traces or sensitive implementation details.

**বাংলা**
- API error response consistent হলে client সহজে বুঝতে পারে request কেন fail করেছে।
- HTTP status code-এর পাশাপাশি machine-readable error code ও useful message দেওয়া যায়।
- Validation error, authentication error এবং server error আলাদাভাবে handle করা উচিত।
- Production response-এ internal stack trace বা sensitive implementation detail প্রকাশ করা উচিত নয়।

**Example Response:**

```json
{
  "success": false,
  "message": "Validation failed",
  "errors": [
    {
      "field": "email",
      "message": "Invalid email address"
    }
  ]
}
```

---

# 8. API Integration and Data Fetching | API ইন্টিগ্রেশন ও ডেটা ফেচিং

### 8.1 Frontend–Backend Integration | ফ্রন্টএন্ড–ব্যাকএন্ড ইন্টিগ্রেশন

**English**
- The frontend handles the user interface and interaction, while the backend handles business logic and data processing.
- The frontend calls the backend API through HTTP requests.
- The backend validates the request, performs database operations as needed and sends a response.
- With a consistent API contract, frontend and backend teams can work independently.

**বাংলা**
- Frontend user interface এবং interaction handle করে, আর backend business logic ও data processing handle করে।
- Frontend HTTP request-এর মাধ্যমে backend API call করে।
- Backend request validate করে প্রয়োজন অনুযায়ী database operation execute করে response পাঠায়।
- API contract consistent হলে frontend ও backend team আলাদাভাবে কাজ করতে পারে।

### 8.2 Fetch API | Fetch API

**English**
- The Fetch API is the browser's built-in interface for sending HTTP requests.
- `fetch()` returns a Promise, so responses can be handled with async/await.
- The response status and body must be checked separately.
- In the Fetch API, HTTP error statuses such as 404 or 500 usually do not reject the Promise, so checking `response.ok` is essential.

**বাংলা**
- Fetch API browser-এর built-in interface, যা HTTP request পাঠাতে ব্যবহার করা হয়।
- `fetch()` একটি Promise return করে, তাই async/await দিয়ে response handle করা যায়।
- Response-এর status এবং body আলাদাভাবে check করতে হয়।
- Fetch API-তে HTTP error status, যেমন 404 বা 500, সাধারণত Promise reject করে না; তাই `response.ok` check করা জরুরি।

**Example:**

```javascript
async function getUsers() {
  const response = await fetch("/api/users");

  if (!response.ok) {
    throw new Error("Failed to fetch users");
  }

  return await response.json();
}
```

### 8.3 Axios | Axios

**English**
- Axios is a popular HTTP client library usable in both the browser and Node.js.
- It supports request configuration, headers, timeouts and interceptors.
- Response data is accessed directly from `response.data`.
- A centralized API client can manage a common base URL and authentication header.

**বাংলা**
- Axios হলো একটি popular HTTP client library, যা browser এবং Node.js-এ ব্যবহার করা যায়।
- এটি request configuration, headers, timeout এবং interceptors support করে।
- Axios response data সরাসরি `response.data` থেকে access করা যায়।
- Centralized API client তৈরি করে common base URL ও authentication header manage করা যায়।

**Example:**

```bash
npm install axios
```

```javascript
import axios from "axios";

const api = axios.create({
  baseURL: "http://localhost:5000/api",
  timeout: 10000
});

export default api;
```

### 8.4 API Interceptors | API ইন্টারসেপ্টর

**English**
- An Interceptor lets you run custom logic before or after a request or response is processed.
- A request interceptor can add a common Authorization header.
- A response interceptor can implement common error handling or a token refresh flow.
- Interceptors reduce duplicate code, but infinite refresh loops and concurrent requests must be handled carefully.

**বাংলা**
- Interceptor request অথবা response process হওয়ার আগে বা পরে custom logic execute করতে সাহায্য করে।
- Request interceptor দিয়ে common Authorization header যোগ করা যায়।
- Response interceptor দিয়ে common error handling বা token refresh flow implement করা যায়।
- Interceptor ব্যবহার করলে duplicate code কমে, তবে infinite refresh loop ও concurrent request carefully handle করতে হয়।

**Request Interceptor Example:**

```javascript
api.interceptors.request.use(
  (config) => {
    const token = localStorage.getItem("accessToken");

    if (token) {
      config.headers.Authorization = `Bearer ${token}`;
    }

    return config;
  },
  (error) => Promise.reject(error)
);
```

**Note:**
- **English:** For highly sensitive tokens, consider an appropriately configured `HttpOnly`, `Secure` cookie-based strategy instead of `localStorage`. If you use cookie-based authentication, you must also design CSRF protection.
- **বাংলা:** Highly sensitive token-এর ক্ষেত্রে `localStorage`-এর পরিবর্তে appropriately configured `HttpOnly`, `Secure` cookie-based strategy বিবেচনা করা উচিত। Cookie-based authentication ব্যবহার করলে CSRF protection-ও design করতে হবে।

### 8.5 Loading, Error and Empty States | লোডিং, এরর ও এম্পটি স্টেট

**English**
- While an API request is running, the Loading State tells the user that data is loading.
- If the request fails, an Error State should be shown so the user knows the operation did not complete.
- If the request succeeds but there is no data, an Empty State should be shown.
- Handling these three states improves the application's user experience.

**বাংলা**
- API request চলার সময় Loading State user-কে জানায় যে data load হচ্ছে।
- Request fail করলে Error State দেখানো উচিত, যাতে user বুঝতে পারে operation সম্পন্ন হয়নি।
- Request successful হলেও data না থাকলে Empty State দেখানো প্রয়োজন।
- এই তিনটি state handle করলে application-এর user experience উন্নত হয়।

### 8.6 Pagination | পেজিনেশন

**English**
- Pagination splits a large dataset into small pages.
- Offset-based pagination uses `page` and `limit`.
- Cursor-based pagination can be useful for large or frequently changing datasets.
- Pagination logic must be kept consistent in both backend and frontend.

**বাংলা**
- Pagination বড় dataset-কে ছোট ছোট page-এ ভাগ করে পাঠায়।
- Offset-based pagination-এ `page` এবং `limit` ব্যবহার করা হয়।
- Cursor-based pagination বড় বা frequently changing dataset-এর ক্ষেত্রে সুবিধাজনক হতে পারে।
- Backend এবং frontend উভয় জায়গায় pagination logic consistent রাখা প্রয়োজন।

**Example:**

```http
GET /api/products?page=1&limit=10
```

### 8.7 Search, Filtering and Sorting | সার্চ, ফিল্টারিং ও সর্টিং

**English**
- Search finds data by a specific keyword.
- Filtering limits data by criteria such as category, status, price or date.
- Sorting arranges data in ascending or descending order.
- For large datasets, running these operations on the backend is generally more effective.

**বাংলা**
- Search ব্যবহার করে নির্দিষ্ট keyword অনুযায়ী data খুঁজে বের করা হয়।
- Filtering category, status, price বা date-এর মতো criteria অনুযায়ী data সীমাবদ্ধ করে।
- Sorting data ascending বা descending order-এ সাজায়।
- বড় dataset-এর ক্ষেত্রে এই operation backend-এ execute করা সাধারণত বেশি কার্যকর।

**Example:**

```http
GET /api/products?search=phone&category=electronics&sort=price_asc
```

### 8.8 Debouncing | ডিবাউন্সিং

**English**
- Debouncing is a technique that executes a function after user input has stopped for a specific time.
- In a search input, debounce can be used instead of calling the API on every keystroke.
- This reduces unnecessary requests and keeps server load under control.
- Example: call the search API 300 milliseconds after the user last types.

**বাংলা**
- Debouncing হলো নির্দিষ্ট সময় user input বন্ধ রাখার পর একটি function execute করার technique।
- Search input-এ প্রতিটি keystroke-এর জন্য API call না করে debounce ব্যবহার করা যায়।
- এতে unnecessary request কমে এবং server load নিয়ন্ত্রণে থাকে।
- উদাহরণ: user শেষবার টাইপ করার ৩০০ মিলিসেকেন্ড পরে search API call করা।

**React Example:**

```jsx
import { useEffect, useState } from "react";

function SearchBox() {
  const [search, setSearch] = useState("");

  useEffect(() => {
    const timer = setTimeout(() => {
      if (search.trim()) {
        console.log("Search API:", search);
      }
    }, 300);

    return () => clearTimeout(timer);
  }, [search]);

  return (
    <input
      value={search}
      onChange={(e) => setSearch(e.target.value)}
      placeholder="Search products..."
    />
  );
}
```

---

# 9. Complete Practical Example: JWT Authentication with Express Middleware | সম্পূর্ণ প্র্যাকটিক্যাল উদাহরণ: Express Middleware-সহ JWT Authentication

**English:** This example shows Register, Login, JWT generation, Authentication Middleware and a Protected Route together.

**বাংলা:** এই example-এ Register, Login, JWT generation, Authentication Middleware এবং Protected Route একসঙ্গে দেখানো হয়েছে।

### 9.1 Install Dependencies | ডিপেন্ডেন্সি ইনস্টল

```bash
npm install express jsonwebtoken bcryptjs dotenv
```

### 9.2 Environment Variables | এনভায়রনমেন্ট ভ্যারিয়েবল

```env
PORT=5000
JWT_SECRET=your_long_random_secret
```

### 9.3 Authentication Middleware | অথেন্টিকেশন মিডলওয়্যার

- **English:** The middleware's job is to verify the token before entering a protected route.
- **বাংলা:** Middleware-এর কাজ হলো protected route-এ প্রবেশের আগে token verify করা।

```javascript
const jwt = require("jsonwebtoken");

function authenticate(req, res, next) {
  try {
    const authHeader = req.headers.authorization;

    if (!authHeader || !authHeader.startsWith("Bearer ")) {
      return res.status(401).json({
        success: false,
        message: "Access token required"
      });
    }

    const token = authHeader.split(" ")[1];

    const decoded = jwt.verify(
      token,
      process.env.JWT_SECRET
    );

    req.user = decoded;

    next();
  } catch (error) {
    return res.status(401).json({
      success: false,
      message: "Invalid or expired token"
    });
  }
}

module.exports = authenticate;
```

### 9.4 Authorization Middleware | অথোরাইজেশন মিডলওয়্যার

- **English:** Authentication verifies the user's identity. Authorization checks the user's permission.
- **বাংলা:** Authentication user-এর identity verify করে। Authorization user-এর permission check করে।

```javascript
function authorize(...roles) {
  return (req, res, next) => {
    if (!req.user || !roles.includes(req.user.role)) {
      return res.status(403).json({
        success: false,
        message: "Forbidden: Insufficient permission"
      });
    }

    next();
  };
}

module.exports = authorize;
```

### 9.5 Login Route and JWT Generation | লগইন রাউট ও JWT জেনারেশন

```javascript
const express = require("express");
const bcrypt = require("bcryptjs");
const jwt = require("jsonwebtoken");

const router = express.Router();

// Example only: replace with actual database lookup
const users = [];

router.post("/login", async (req, res) => {
  try {
    const { email, password } = req.body;

    const user = users.find(u => u.email === email);

    if (!user) {
      return res.status(401).json({
        success: false,
        message: "Invalid credentials"
      });
    }

    const isMatch = await bcrypt.compare(
      password,
      user.password
    );

    if (!isMatch) {
      return res.status(401).json({
        success: false,
        message: "Invalid credentials"
      });
    }

    const token = jwt.sign(
      {
        userId: user.id,
        role: user.role
      },
      process.env.JWT_SECRET,
      { expiresIn: "15m" }
    );

    res.json({
      success: true,
      accessToken: token
    });
  } catch (error) {
    res.status(500).json({
      success: false,
      message: "Internal Server Error"
    });
  }
});

module.exports = router;
```

### 9.6 Protected Route | প্রোটেক্টেড রাউট

```javascript
const authenticate = require("./middlewares/auth.middleware");
const authorize = require("./middlewares/authorize.middleware");

app.get(
  "/api/profile",
  authenticate,
  (req, res) => {
    res.json({
      success: true,
      user: req.user
    });
  }
);

app.get(
  "/api/admin",
  authenticate,
  authorize("ADMIN"),
  (req, res) => {
    res.json({
      success: true,
      message: "Welcome Admin"
    });
  }
);
```

### 9.7 Complete Request Flow | সম্পূর্ণ রিকোয়েস্ট ফ্লো

```text
User Login
    |
    v
POST /api/auth/login
    |
    v
Verify Email and Password
    |
    v
Generate JWT
    |
    v
Send Token to Client
    |
    v
Client Requests Protected API
    |
    v
Authorization: Bearer <token>
    |
    v
Authentication Middleware
    |
    v
Verify JWT Signature and Expiration
    |
    v
Attach Decoded User to req.user
    |
    v
Authorization Middleware
    |
    v
Check User Role / Permission
    |
    v
Controller Executes
    |
    v
Response
```

**Important | গুরুত্বপূর্ণ:**

- **English:** This example is for learning purposes. A production application must implement an actual database, registration flow, duplicate email validation, secure token storage, refresh-token rotation, logout/revocation and proper centralized error handling.
- **বাংলা:** এই example learning purpose-এর জন্য। Production application-এ actual database, registration flow, duplicate email validation, secure token storage, refresh-token rotation, logout/revocation এবং proper centralized error handling implement করতে হবে।

---
