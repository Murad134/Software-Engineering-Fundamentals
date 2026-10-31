# Web Fundamentals & React — Interview Preparation

This section covers important **Web Fundamentals, HTTP, Networking, REST API, React.js, Hooks, Component Lifecycle, Performance Optimization, and Caching** concepts for Junior Software Engineer interviews and viva preparation.

প্রতিটি প্রশ্নের উত্তর English ও বাংলা—দুই ভাষায় দেওয়া হয়েছে, যাতে technical concepts বোঝা এবং interview-তে explain করা সহজ হয়।

---

# 5. Web Fundamentals

## 102. What happens when you enter a URL in a browser?

**English:**

When I enter a URL, the browser first resolves the domain using DNS. Then it establishes a connection with the server, sends an HTTP request, and receives the response to render the webpage.

**বাংলা:**

প্রথমে DNS দিয়ে domain-এর IP বের হয়। এরপর server-এর সাথে connection করে HTTP request পাঠায় এবং response নিয়ে webpage render করে।

---

## 103. What is HTTP?

**English:**

HTTP stands for HyperText Transfer Protocol. It is a communication protocol used to transfer data between a client, such as a browser, and a web server.

**বাংলা:**

HTTP হলো client ও server-এর মধ্যে data আদান-প্রদানের protocol।

---

## 104. HTTP vs HTTPS?

**English:**

HTTP sends data without encryption, while HTTPS encrypts the communication using TLS/SSL. So HTTPS is more secure, especially for sensitive information.

**বাংলা:**

HTTP encrypted নয়, কিন্তু HTTPS TLS encryption ব্যবহার করে। তাই password বা sensitive data-এর জন্য HTTPS বেশি secure।

---

## 105. What is DNS?

**English:**

DNS stands for Domain Name System. It converts human-readable domain names like `google.com` into IP addresses that computers can use.

**বাংলা:**

DNS domain name-কে IP address-এ convert করে, যাতে browser server-কে খুঁজে পায়।

---

## 106. What is an IP Address?

**English:**

An IP address is a unique address used to identify a device or server on a network. For example, IPv4 looks like `192.168.1.1`.

**বাংলা:**

Network-এর মধ্যে কোনো device বা server-কে identify করার জন্য IP address ব্যবহার করা হয়।

---

## 107. TCP vs UDP?

**English:**

TCP is connection-oriented and provides reliable, ordered delivery. UDP is connectionless and faster but does not guarantee delivery or order.

**বাংলা:**

TCP reliable কিন্তু তুলনামূলক slower; UDP faster কিন্তু delivery guarantee করে না।

**Viva Shortcut:**

| TCP | UDP |
|---|---|
| Connection-oriented | Connectionless |
| Reliable delivery | No delivery guarantee |
| Maintains packet order | No guaranteed packet order |
| Retransmits lost packets | Does not automatically retransmit lost packets |

**Remember:**

- TCP → Reliable
- UDP → Faster, lower overhead

---

## 108. What is a Port?

**English:**

A port is a logical endpoint used to identify a specific service or application on a device. For example, HTTP commonly uses port 80 and HTTPS uses 443.

**বাংলা:**

একটি computer/server-এ কোন service-এর সাথে communication হবে, সেটা identify করতে port ব্যবহার হয়।

---

## 109. What is a Request?

**English:**

A request is a message sent by the client to the server asking for a resource or an operation. It can contain a method, URL, headers, and body.

**বাংলা:**

Client server-এর কাছে কোনো data বা operation চাইলে সেটাই request।

---

## 110. What is a Response?

**English:**

A response is the message returned by the server after processing a client request. It usually contains a status code, headers, and sometimes a response body.

**বাংলা:**

Server request process করার পর client-কে যে result পাঠায় সেটাই response।

---

## 111. What are HTTP Headers?

**English:**

HTTP headers provide additional information about a request or response. For example, `Content-Type`, `Authorization`, and `Cookie`.

**বাংলা:**

Headers request/response সম্পর্কে extra information বহন করে, যেমন authentication বা content type।

---

## 112. What is a Cookie?

**English:**

A cookie is a small piece of data stored by the browser and associated with a website. It is commonly used for sessions, authentication, and user preferences.

**বাংলা:**

Cookie browser-এ ছোট data store করে, যা session, authentication বা preferences-এর জন্য ব্যবহার করা হয়।

---

## 113. Cookie vs Local Storage?

**English:**

Cookies are automatically sent with matching HTTP requests, while localStorage is accessed through JavaScript and is not automatically sent to the server.

**বাংলা:**

Cookie request-এর সাথে automatically server-এ যেতে পারে, কিন্তু localStorage-এর data JavaScript দিয়ে manually access করতে হয়।

| Cookie | Local Storage |
|---|---|
| Automatically sent with matching requests | Not automatically sent to the server |
| Can use HttpOnly and Secure flags | Accessible through JavaScript |
| Has configurable expiration | Persists until cleared or removed |
| Commonly used for sessions and authentication | Commonly used for client-side storage |

---

## 114. What is CORS?

**English:**

CORS stands for Cross-Origin Resource Sharing. It is a browser security mechanism that controls whether a web application can request resources from a different origin.

**বাংলা:**

Frontend ও backend আলাদা origin হলে browser request block করতে পারে। CORS policy দিয়ে কোন origin request করতে পারবে সেটা control করা হয়।

---

## 115. What is REST?

**English:**

REST is an architectural style for designing web APIs. It uses resources, standard HTTP methods, stateless communication, and commonly JSON for data exchange.

**বাংলা:**

REST হলো scalable web API design করার architectural style, যেখানে resource ও HTTP methods ব্যবহার করা হয়।

---

## 116. REST vs SOAP?

**English:**

REST is an architectural style and is generally lightweight and commonly uses JSON. SOAP is a protocol that uses XML and has more formal standards and built-in enterprise features.

**বাংলা:**

REST তুলনামূলক lightweight এবং JSON-based; SOAP XML-based এবং বেশি strict/standardized।

| REST | SOAP |
|---|---|
| Architectural style | Communication protocol |
| Commonly uses JSON | Uses XML |
| Generally lightweight | More structured and standardized |
| Uses HTTP methods | Can work over different transport protocols |

---

## 117. What is JSON?

**English:**

JSON stands for JavaScript Object Notation. It is a lightweight text-based format commonly used to exchange structured data between client and server.

**বাংলা:**

Client ও server-এর মধ্যে structured data আদান-প্রদানের জন্য JSON খুব common format।

---

## 118. What is an API?

**English:**

API stands for Application Programming Interface. It provides a defined way for different software components to communicate with each other.

**বাংলা:**

API হলো এমন একটি interface যার মাধ্যমে দুইটি software system একে অপরের সাথে communicate করে।

---

## 119. What is a REST API?

**English:**

A REST API is an API designed according to REST principles. It uses resources and HTTP methods such as GET, POST, PUT/PATCH, and DELETE.

**বাংলা:**

REST principles follow করে তৈরি API-কে REST API বলা হয়।

---

## 120. What are HTTP Methods?

**English:**

Common HTTP methods are GET, POST, PUT, PATCH, and DELETE. They are used for operations such as retrieving, creating, updating, and deleting resources.

**বাংলা:**

- GET → Read
- POST → Create
- PUT/PATCH → Update
- DELETE → Delete

---

## 121. What does Status Code 200 mean?

**English:**

`200 OK` means the request was successfully processed by the server.

**বাংলা:**

Request সফলভাবে process হয়েছে।

---

## 122. What does Status Code 201 mean?

**English:**

`201 Created` means the request was successful and a new resource was created.

**বাংলা:**

নতুন resource সফলভাবে তৈরি হয়েছে।

---

## 123. What does Status Code 400 mean?

**English:**

`400 Bad Request` means the server cannot process the request because the request is invalid or malformed.

**বাংলা:**

Client-এর request-এ invalid data বা ভুল format থাকলে 400 আসে।

---

## 124. What does Status Code 401 mean?

**English:**

`401 Unauthorized` usually means the client has not provided valid authentication credentials.

**বাংলা:**

Valid authentication না থাকলে, যেমন missing বা invalid token হলে 401 আসতে পারে।

---

## 125. What does Status Code 403 mean?

**English:**

`403 Forbidden` means the client is authenticated or identified, but does not have permission to access the resource.

**বাংলা:**

User authenticated হলেও required permission না থাকলে 403 হয়।

**Remember:**

- 401 → Authentication problem
- 403 → Authorization/permission problem

---

## 126. What does Status Code 404 mean?

**English:**

`404 Not Found` means the requested resource or endpoint could not be found.

**বাংলা:**

যে resource বা API endpoint চাওয়া হয়েছে সেটা পাওয়া যায়নি।

---

## 127. What does Status Code 409 mean?

**English:**

`409 Conflict` means the request conflicts with the current state of the resource. A common example is trying to create a user with an email that already exists.

**বাংলা:**

Existing data-এর সাথে conflict হলে 409 হতে পারে, যেমন duplicate email।

---

## 128. What does Status Code 500 mean?

**English:**

`500 Internal Server Error` means an unexpected error occurred on the server while processing the request.

**বাংলা:**

Server-side unexpected error হলে সাধারণত 500 status code দেওয়া হয়।

---

# 6. React — High Probability

## 129. What is React?

**English:**

React is a JavaScript library for building user interfaces, especially component-based and interactive web applications.

**বাংলা:**

React হলো JavaScript library, যেটা reusable component দিয়ে interactive UI তৈরি করতে ব্যবহার করা হয়।

---

## 130. Why React?

**English:**

I use React because it provides reusable components, efficient UI updates, a strong ecosystem, and makes large frontend applications easier to maintain.

**বাংলা:**

Reusable component, efficient rendering এবং বড় application maintain করা সহজ—এই কারণে React ব্যবহার করি।

---

## 131. What is a Component?

**English:**

A component is an independent and reusable piece of UI in React. It can have its own logic, state, and presentation.

**বাংলা:**

Component হলো UI-এর reusable অংশ, যেমন Navbar, Button, Card বা Dashboard।

---

## 132. Functional vs Class Component?

**English:**

Functional components are JavaScript functions and use Hooks for state and lifecycle features. Class components use ES6 classes and lifecycle methods.

**বাংলা:**

Modern React-এ functional component বেশি ব্যবহৃত হয়, কারণ Hooks দিয়ে state ও lifecycle handle করা যায়।

---

## 133. What are Props?

**English:**

Props are read-only data passed from a parent component to a child component. They allow components to communicate and become reusable.

**বাংলা:**

Parent থেকে child component-এ data পাঠানোর জন্য props ব্যবহার করি।

---

## 134. What is State?

**English:**

State is data managed by a component that can change over time. When state changes, React can re-render the component.

**বাংলা:**

Component-এর পরিবর্তনশীল internal data হলো state। State change হলে UI update হতে পারে।

---

## 135. Props vs State?

**English:**

Props are passed from a parent and are read-only for the receiving component. State is managed by the component itself and can change.

**বাংলা:**

Props আসে parent থেকে; State component নিজে manage করে এবং পরিবর্তন করতে পারে।

| Props | State |
|---|---|
| Passed from parent | Managed by component |
| Read-only for child | Updated using state setter |
| Used to pass data | Used to manage changing data |

---

## 136. What is `useState()`?

**English:**

`useState()` is a React Hook used to add state to functional components. It returns the current state value and a function to update it.

**বাংলা:**

Functional component-এ state তৈরি ও update করার জন্য `useState()` ব্যবহার করি।

---

## 137. What is `useEffect()`?

**English:**

`useEffect()` is a Hook used to perform side effects in a component, such as API calls, subscriptions, or interacting with external systems.

**বাংলা:**

API call, event listener বা অন্য side effect handle করার জন্য `useEffect()` ব্যবহার করা হয়।

---

## 138. What is a Dependency Array?

**English:**

The dependency array tells React when an effect should run again based on changes to its dependencies.

**বাংলা:**

কোন value change হলে `useEffect()` আবার run করবে, dependency array সেটা নির্ধারণ করে।

---

## 139. What happens if the Dependency Array is Empty?

**English:**

With an empty dependency array `[]`, the effect runs after the component's initial render, and does not re-run because of state or prop changes.

**বাংলা:**

`[]` দিলে সাধারণভাবে component-এর initial render-এর পর effect একবার run করে।

---

## 140. What is Conditional Rendering?

**English:**

Conditional rendering means displaying different UI based on a condition.

**বাংলা:**

Condition অনুযায়ী আলাদা UI দেখানোকে conditional rendering বলে। যেমন user login করলে Dashboard, না করলে Login page।

---

## 141. What is List Rendering?

**English:**

List rendering means rendering multiple UI elements from an array, commonly using JavaScript's `map()` method.

**বাংলা:**

Array-এর data থেকে multiple component বা element তৈরি করাকে list rendering বলে।

---

## 142. Why do we need `key` in React Lists?

**English:**

A key gives each list item a stable identity. React uses it to efficiently determine which items changed, were added, or removed.

**বাংলা:**

List-এর কোন item change হয়েছে সেটা efficiently track করার জন্য unique/stable `key` দরকার।

---

## 143. What is Lifting State Up?

**English:**

Lifting state up means moving shared state to the closest common parent so that multiple child components can access and update it.

**বাংলা:**

দুই বা তার বেশি child-এর একই state দরকার হলে state-কে common parent-এ নিয়ে আসাকে lifting state up বলে।

---

## 144. What is Context API?

**English:**

Context API allows data to be shared across components without manually passing props through every level of the component tree.

**বাংলা:**

অনেকগুলো component-এর মধ্যে common data share করতে Context API ব্যবহার করা যায়, prop drilling কমে।

---

## 145. Context API vs Props?

**English:**

Props are suitable for direct parent-to-child data passing. Context is useful when data needs to be accessed by many components at different levels.

**বাংলা:**

Simple parent-child data-এর জন্য props ভালো; deeply shared data-এর জন্য Context useful।

---

## 146. What is a Controlled Component?

**English:**

A controlled component is a form element whose value is controlled by React state.

**বাংলা:**

Input-এর value যদি React state দিয়ে control করি, সেটাকে controlled component বলে।

**Example:**

```jsx
<input
  value={email}
  onChange={(e) => setEmail(e.target.value)}
/>
```

---

## 147. What is an Uncontrolled Component?

**English:**

An uncontrolled component stores its form value in the DOM instead of React state, commonly accessed using a ref.

**বাংলা:**

Input-এর value React state-এর বদলে DOM নিজে manage করলে সেটা uncontrolled component।

---

## 148. What is React Virtual DOM?

**English:**

The Virtual DOM is an in-memory representation of the UI. React compares the new and previous representations and updates the necessary parts of the real DOM.

**বাংলা:**

React UI-এর একটি virtual representation রাখে এবং changes compare করে প্রয়োজনীয় DOM অংশ update করে।

---

## 149. What causes a React Component to Re-render?

**English:**

A component can re-render when its state changes, its props change, or its parent re-renders. Context changes can also cause consumers to re-render.

**বাংলা:**

State/props/context change বা parent re-render হলে component আবার render হতে পারে।

---

## 150. How do you Optimize React Performance?

**English:**

I optimize React performance by reducing unnecessary re-renders, using proper keys, lazy loading, memoization when needed, efficient API calls, and client-side caching.

**বাংলা:**

Unnecessary re-render কমানো, lazy loading, proper caching, efficient API call এবং প্রয়োজন অনুযায়ী memoization ব্যবহার করি।

---

## 151. What is Lazy Loading?

**English:**

Lazy loading means loading a component or resource only when it is needed instead of loading everything initially. In React, `React.lazy()` with `Suspense` can be used for component-level lazy loading.

**বাংলা:**

সব component শুরুতেই load না করে প্রয়োজনের সময় load করাকে lazy loading বলে। এতে initial bundle size কমে এবং loading performance improve হয়।

---

## 152. How did you use Caching in your Projects?

এটা তোমার জন্য **খুব গুরুত্বপূর্ণ**, কারণ interviewer যদি ProFast project-এর কথা ধরে, শুধু definition দিলে হবে না—**তুমি কীভাবে implement করেছো** সেটা বলতে হবে।

### Viva Answer

**English:**

"In my project, I used client-side caching to avoid unnecessary API requests. After fetching data, the client could reuse cached data instead of requesting the same data again, which improved the user experience and reduced server requests."

**বাংলা:**

"আমার project-এ unnecessary API request কমানোর জন্য client-side caching ব্যবহার করেছি। একবার data fetch করার পর cached data reuse করা যায়, ফলে একই data বারবার server থেকে আনতে হয় না এবং application faster feel করে।"

### If the interviewer asks: Which library did you use?

যদি তুমি **TanStack Query / React Query** ব্যবহার করে থাকো:

**English:**

"I used TanStack Query for server-state management and caching. It caches query results and can reuse fresh cached data based on the query configuration, reducing unnecessary API calls."

**বাংলা:**

"Server state manage এবং cache করার জন্য TanStack Query ব্যবহার করেছি। Query result cache করে রাখে এবং configuration অনুযায়ী cached data reuse করে, ফলে unnecessary API call কমে।"

**Important:** যে library বা caching technique বাস্তবে implement করোনি, interview-তে সেটি ব্যবহার করেছ বলে দাবি করবে না।





# Interview Preparation — Web Fundamentals, React & Backend

This section covers important **Node.js, Express.js, Authentication, Authorization, Web Fundamentals, React, C/C++, Concurrency, and Load Balancing** concepts for Junior Software Engineer interviews and viva preparation.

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

## 155. Is Node.js Single-threaded?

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

# 9. Quick Revision — Important Concepts

| Concept | One-line Answer |
|---|---|
| Node.js | JavaScript runtime for server-side applications |
| Event Loop | Handles asynchronous operations without blocking |
| Middleware | Function between request and response |
| `next()` | Passes control to next middleware |
| Authentication | Who are you? |
| Authorization | What can you do? |
| JWT | Token format commonly used for stateless authentication |
| JWT Parts | Header + Payload + Signature |
| RBAC | Access control based on roles |
| Access Token | Short-lived API credential |
| Refresh Token | Used to get a new access token |
| Firebase Auth | Managed authentication service |
| JWT vs Firebase | JWT = Token format, Firebase = Authentication service |

---

# 10. Most Important Topics for Viva

প্রথমে নিচের প্রশ্নগুলো ভালোভাবে প্রস্তুত করবে:

### Node.js + Express

1. What is Node.js?
2. Is Node.js single-threaded?
3. What is the Event Loop?
4. Synchronous vs Asynchronous?
5. Callback vs Promise?
6. What is Middleware?
7. How does Express Middleware work?
8. Controller vs Service Layer?
9. What is `next()`?
10. How do you handle errors in Express?

### Authentication & Authorization

1. Authentication vs Authorization?
2. What is JWT?
3. Why did you use JWT?
4. What are the three parts of JWT?
5. How does JWT authentication work?
6. Where should JWT be stored?
7. Access Token vs Refresh Token?
8. What is RBAC?
9. Explain your 3-tier RBAC.
10. JWT vs Firebase Authentication?

---

# 11. Web Fundamentals

## 102. What happens when you enter a URL in a browser?

**English:**

When I enter a URL, the browser first resolves the domain using DNS. Then it establishes a connection with the server, sends an HTTP request, and receives the response to render the webpage.

**বাংলা:**

প্রথমে DNS দিয়ে domain-এর IP বের হয়। এরপর server-এর সাথে connection করে HTTP request পাঠায় এবং response নিয়ে webpage render করে।

---

## 103. What is HTTP?

**English:**

HTTP stands for HyperText Transfer Protocol. It is a communication protocol used to transfer data between a client, such as a browser, and a web server.

**বাংলা:**

HTTP হলো client ও server-এর মধ্যে data আদান-প্রদানের protocol।

---

## 104. HTTP vs HTTPS?

**English:**

HTTP sends data without encryption, while HTTPS encrypts the communication using TLS/SSL. So HTTPS is more secure, especially for sensitive information.

**বাংলা:**

HTTP encrypted নয়, কিন্তু HTTPS TLS encryption ব্যবহার করে। তাই password বা sensitive data-এর জন্য HTTPS বেশি secure।

---

## 105. What is DNS?

**English:**

DNS stands for Domain Name System. It converts human-readable domain names like `google.com` into IP addresses that computers can use.

**বাংলা:**

DNS domain name-কে IP address-এ convert করে, যাতে browser server-কে খুঁজে পায়।

---

## 106. What is an IP Address?

**English:**

An IP address is a unique address used to identify a device or server on a network. For example, IPv4 looks like `192.168.1.1`.

**বাংলা:**

Network-এর মধ্যে কোনো device বা server-কে identify করার জন্য IP address ব্যবহার করা হয়।

---

## 107. TCP vs UDP?

**English:**

TCP is connection-oriented and provides reliable, ordered delivery. UDP is connectionless and faster but does not guarantee delivery or order.

**বাংলা:**

TCP reliable কিন্তু তুলনামূলক slower; UDP faster কিন্তু delivery guarantee করে না।

**Viva Shortcut:**

- TCP → Reliable
- UDP → Fast

---

## 108. What is a Port?

**English:**

A port is a logical endpoint used to identify a specific service or application on a device. For example, HTTP commonly uses port 80 and HTTPS uses 443.

**বাংলা:**

একটি computer/server-এ কোন service-এর সাথে communication হবে, সেটা identify করতে port ব্যবহার হয়।

---

## 109. What is a Request?

**English:**

A request is a message sent by the client to the server asking for a resource or an operation. It can contain a method, URL, headers, and body.

**বাংলা:**

Client server-এর কাছে কোনো data বা operation চাইলে সেটাই request।

---

## 110. What is a Response?

**English:**

A response is the message returned by the server after processing a client request. It usually contains a status code, headers, and sometimes a response body.

**বাংলা:**

Server request process করার পর client-কে যে result পাঠায় সেটাই response।

---

## 111. What are HTTP Headers?

**English:**

HTTP headers provide additional information about a request or response. For example, `Content-Type`, `Authorization`, and `Cookie`.

**বাংলা:**

Headers request/response সম্পর্কে extra information বহন করে, যেমন authentication বা content type।

---

## 112. What is a Cookie?

**English:**

A cookie is a small piece of data stored by the browser and associated with a website. It is commonly used for sessions, authentication, and user preferences.

**বাংলা:**

Cookie browser-এ ছোট data store করে, যা session, authentication বা preferences-এর জন্য ব্যবহার করা হয়।

---

## 113. Cookie vs Local Storage?

**English:**

Cookies are automatically sent with matching HTTP requests, while localStorage is accessed through JavaScript and is not automatically sent to the server.

**বাংলা:**

Cookie request-এর সাথে automatically server-এ যেতে পারে, কিন্তু localStorage-এর data JavaScript দিয়ে manually access করতে হয়।

---

## 114. What is CORS?

**English:**

CORS stands for Cross-Origin Resource Sharing. It is a browser security mechanism that controls whether a web application can request resources from a different origin.

**বাংলা:**

Frontend ও backend আলাদা origin হলে browser request block করতে পারে। CORS policy দিয়ে কোন origin request করতে পারবে সেটা control করা হয়।

---

## 115. What is REST?

**English:**

REST is an architectural style for designing web APIs. It uses resources, standard HTTP methods, stateless communication, and commonly JSON for data exchange.

**বাংলা:**

REST হলো scalable web API design করার architectural style, যেখানে resource ও HTTP methods ব্যবহার করা হয়।

---

## 116. REST vs SOAP?

**English:**

REST is an architectural style and is generally lightweight and commonly uses JSON. SOAP is a protocol that uses XML and has more formal standards and built-in enterprise features.

**বাংলা:**

REST তুলনামূলক lightweight এবং JSON-based; SOAP XML-based এবং বেশি strict/standardized।

---

## 117. What is JSON?

**English:**

JSON stands for JavaScript Object Notation. It is a lightweight text-based format commonly used to exchange structured data between client and server.

**বাংলা:**

Client ও server-এর মধ্যে structured data আদান-প্রদানের জন্য JSON খুব common format।

---

## 118. What is an API?

**English:**

API stands for Application Programming Interface. It provides a defined way for different software components to communicate with each other.

**বাংলা:**

API হলো এমন একটি interface যার মাধ্যমে দুইটি software system একে অপরের সাথে communicate করে।

---

## 119. What is a REST API?

**English:**

A REST API is an API designed according to REST principles. It uses resources and HTTP methods such as GET, POST, PUT/PATCH, and DELETE.

**বাংলা:**

REST principles follow করে তৈরি API-কে REST API বলা হয়।

---

## 120. What are HTTP Methods?

**English:**

Common HTTP methods are GET, POST, PUT, PATCH, and DELETE. They are used for operations such as retrieving, creating, updating, and deleting resources.

**বাংলা:**

- GET → Read
- POST → Create
- PUT/PATCH → Update
- DELETE → Delete

---

## 121. What does Status Code 200 mean?

**English:**

`200 OK` means the request was successfully processed by the server.

**বাংলা:**

Request সফলভাবে process হয়েছে।

---

## 122. What does Status Code 201 mean?

**English:**

`201 Created` means the request was successful and a new resource was created.

**বাংলা:**

নতুন resource সফলভাবে তৈরি হয়েছে।

---

## 123. What does Status Code 400 mean?

**English:**

`400 Bad Request` means the server cannot process the request because the request is invalid or malformed.

**বাংলা:**

Client-এর request-এ invalid data বা ভুল format থাকলে 400 আসে।

---

## 124. What does Status Code 401 mean?

**English:**

`401 Unauthorized` usually means the client has not provided valid authentication credentials.

**বাংলা:**

Valid authentication না থাকলে, যেমন missing বা invalid token হলে 401 আসতে পারে।

---

## 125. What does Status Code 403 mean?

**English:**

`403 Forbidden` means the client is authenticated or identified, but does not have permission to access the resource.

**বাংলা:**

User authenticated হলেও required permission না থাকলে 403 হয়।

**Remember:**

- 401 → Authentication problem
- 403 → Authorization/permission problem

---

## 126. What does Status Code 404 mean?

**English:**

`404 Not Found` means the requested resource or endpoint could not be found.

**বাংলা:**

যে resource বা API endpoint চাওয়া হয়েছে সেটা পাওয়া যায়নি।

---

## 127. What does Status Code 409 mean?

**English:**

`409 Conflict` means the request conflicts with the current state of the resource. A common example is trying to create a user with an email that already exists.

**বাংলা:**

Existing data-এর সাথে conflict হলে 409 হতে পারে, যেমন duplicate email।

---

## 128. What does Status Code 500 mean?

**English:**

`500 Internal Server Error` means an unexpected error occurred on the server while processing the request.

**বাংলা:**

Server-side unexpected error হলে সাধারণত 500 status code দেওয়া হয়।

---

# 12. React — High Probability

## 129. What is React?

**English:**

React is a JavaScript library for building user interfaces, especially component-based and interactive web applications.

**বাংলা:**

React হলো JavaScript library, যেটা reusable component দিয়ে interactive UI তৈরি করতে ব্যবহার করা হয়।

---

## 130. Why React?

**English:**

I use React because it provides reusable components, efficient UI updates, a strong ecosystem, and makes large frontend applications easier to maintain.

**বাংলা:**

Reusable component, efficient rendering এবং বড় application maintain করা সহজ—এই কারণে React ব্যবহার করি।

---

## 131. What is a Component?

**English:**

A component is an independent and reusable piece of UI in React. It can have its own logic, state, and presentation.

**বাংলা:**

Component হলো UI-এর reusable অংশ, যেমন Navbar, Button, Card বা Dashboard।

---

## 132. Functional vs Class Component?

**English:**

Functional components are JavaScript functions and use Hooks for state and lifecycle features. Class components use ES6 classes and lifecycle methods.

**বাংলা:**

Modern React-এ functional component বেশি ব্যবহৃত হয়, কারণ Hooks দিয়ে state ও lifecycle handle করা যায়।

---

## 133. What are Props?

**English:**

Props are read-only data passed from a parent component to a child component. They allow components to communicate and become reusable.

**বাংলা:**

Parent থেকে child component-এ data পাঠানোর জন্য props ব্যবহার করি।

---

## 134. What is State?

**English:**

State is data managed by a component that can change over time. When state changes, React can re-render the component.

**বাংলা:**

Component-এর পরিবর্তনশীল internal data হলো state। State change হলে UI update হতে পারে।

---

## 135. Props vs State?

**English:**

Props are passed from a parent and are read-only for the receiving component. State is managed by the component itself and can change.

**বাংলা:**

Props আসে parent থেকে; State component নিজে manage করে এবং পরিবর্তন করতে পারে।

---

## 136. What is `useState()`?

**English:**

`useState()` is a React Hook used to add state to functional components. It returns the current state value and a function to update it.

**বাংলা:**

Functional component-এ state তৈরি ও update করার জন্য `useState()` ব্যবহার করি।

---

## 137. What is `useEffect()`?

**English:**

`useEffect()` is a Hook used to perform side effects in a component, such as API calls, subscriptions, or interacting with external systems.

**বাংলা:**

API call, event listener বা অন্য side effect handle করার জন্য `useEffect()` ব্যবহার করা হয়।

---

## 138. What is a Dependency Array?

**English:**

The dependency array tells React when an effect should run again based on changes to its dependencies.

**বাংলা:**

কোন value change হলে `useEffect()` আবার run করবে, dependency array সেটা নির্ধারণ করে।

---

## 139. What happens if the Dependency Array is Empty?

**English:**

With an empty dependency array `[]`, the effect runs after the component's initial render, and does not re-run because of state or prop changes.

**বাংলা:**

`[]` দিলে সাধারণভাবে component-এর initial render-এর পর effect একবার run করে।

---

## 140. What is Conditional Rendering?

**English:**

Conditional rendering means displaying different UI based on a condition.

**বাংলা:**

Condition অনুযায়ী আলাদা UI দেখানোকে conditional rendering বলে। যেমন user login করলে Dashboard, না করলে Login page।

---

## 141. What is List Rendering?

**English:**

List rendering means rendering multiple UI elements from an array, commonly using JavaScript's `map()` method.

**বাংলা:**

Array-এর data থেকে multiple component বা element তৈরি করাকে list rendering বলে।

---

## 142. Why do we need `key` in React Lists?

**English:**

A key gives each list item a stable identity. React uses it to efficiently determine which items changed, were added, or removed.

**বাংলা:**

List-এর কোন item change হয়েছে সেটা efficiently track করার জন্য unique/stable `key` দরকার।

---

## 143. What is Lifting State Up?

**English:**

Lifting state up means moving shared state to the closest common parent so that multiple child components can access and update it.

**বাংলা:**

দুই বা তার বেশি child-এর একই state দরকার হলে state-কে common parent-এ নিয়ে আসাকে lifting state up বলে।

---

## 144. What is Context API?

**English:**

Context API allows data to be shared across components without manually passing props through every level of the component tree.

**বাংলা:**

অনেকগুলো component-এর মধ্যে common data share করতে Context API ব্যবহার করা যায়, prop drilling কমে।

---

## 145. Context API vs Props?

**English:**

Props are suitable for direct parent-to-child data passing. Context is useful when data needs to be accessed by many components at different levels.

**বাংলা:**

Simple parent-child data-এর জন্য props ভালো; deeply shared data-এর জন্য Context useful।

---

## 146. What is a Controlled Component?

**English:**

A controlled component is a form element whose value is controlled by React state.

**বাংলা:**

Input-এর value যদি React state দিয়ে control করি, সেটাকে controlled component বলে।

**Example:**

```jsx
<input
  value={email}
  onChange={(e) => setEmail(e.target.value)}
/>
```

---

## 147. What is an Uncontrolled Component?

**English:**

An uncontrolled component stores its form value in the DOM instead of React state, commonly accessed using a ref.

**বাংলা:**

Input-এর value React state-এর বদলে DOM নিজে manage করলে সেটা uncontrolled component।

---

## 148. What is React Virtual DOM?

**English:**

The Virtual DOM is an in-memory representation of the UI. React compares the new and previous representations and updates the necessary parts of the real DOM.

**বাংলা:**

React UI-এর একটি virtual representation রাখে এবং changes compare করে প্রয়োজনীয় DOM অংশ update করে।

---

## 149. What causes a React Component to Re-render?

**English:**

A component can re-render when its state changes, its props change, or its parent re-renders. Context changes can also cause consumers to re-render.

**বাংলা:**

State/props/context change বা parent re-render হলে component আবার render হতে পারে।

---

## 150. How do you Optimize React Performance?

**English:**

I optimize React performance by reducing unnecessary re-renders, using proper keys, lazy loading, memoization when needed, efficient API calls, and client-side caching.

**বাংলা:**

Unnecessary re-render কমানো, lazy loading, proper caching, efficient API call এবং প্রয়োজন অনুযায়ী memoization ব্যবহার করি।

---

## 151. What is Lazy Loading?

**English:**

Lazy loading means loading a component or resource only when it is needed instead of loading everything initially. In React, `React.lazy()` with `Suspense` can be used for component-level lazy loading.

**বাংলা:**

সব component শুরুতেই load না করে প্রয়োজনের সময় load করাকে lazy loading বলে। এতে initial bundle size কমে এবং loading performance improve হয়।

---

## 152. How did you use Caching in your Projects?

এটা তোমার জন্য **খুব গুরুত্বপূর্ণ**, কারণ interviewer যদি ProFast project-এর কথা ধরে, শুধু definition দিলে হবে না—**তুমি কীভাবে implement করেছো** সেটা বলতে হবে।

### Viva Answer

**English:**

"In my project, I used client-side caching to avoid unnecessary API requests. After fetching data, the client could reuse cached data instead of requesting the same data again, which improved the user experience and reduced server requests."

**বাংলা:**

"আমার project-এ unnecessary API request কমানোর জন্য client-side caching ব্যবহার করেছি। একবার data fetch করার পর cached data reuse করা যায়, ফলে একই data বারবার server থেকে আনতে হয় না এবং application faster feel করে।"

### If the interviewer asks: Which library did you use?

যদি তুমি **TanStack Query / React Query** ব্যবহার করে থাকো:

**English:**

"I used TanStack Query for server-state management and caching. It caches query results and can reuse fresh cached data based on the query configuration, reducing unnecessary API calls."

**বাংলা:**

"Server state manage এবং cache করার জন্য TanStack Query ব্যবহার করেছি। Query result cache করে রাখে এবং configuration অনুযায়ী cached data reuse করে, ফলে unnecessary API call কমে।"

**Important:** যে library বা caching technique বাস্তবে implement করোনি, interview-তে সেটি ব্যবহার করেছ বলে দাবি করবে না।