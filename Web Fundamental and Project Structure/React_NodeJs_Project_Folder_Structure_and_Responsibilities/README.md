# Full-Stack Development Interview Preparation
## React.js + Node.js + Express.js + MongoDB
### Project Folder Structure & Responsibilities

---

# 1. Complete Full-Stack Project Structure

A typical MERN Stack project can be organized into two main parts:

1. **Frontend:** React.js – Handles UI and user interactions.
2. **Backend:** Node.js + Express.js – Handles APIs, business logic, authentication, and database operations.

### Recommended Folder Structure

```text
my-fullstack-project/
│
├── client/                         # React Frontend
│   ├── public/
│   │
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── layouts/
│   │   ├── routes/
│   │   ├── hooks/
│   │   ├── context/
│   │   ├── services/
│   │   ├── utils/
│   │   ├── constants/
│   │   ├── App.jsx
│   │   └── main.jsx
│   │
│   ├── .env
│   ├── package.json
│   └── vite.config.js
│
├── server/                         # Node.js Backend
│   ├── src/
│   │   ├── config/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── controllers/
│   │   ├── services/
│   │   ├── middlewares/
│   │   ├── validators/
│   │   ├── utils/
│   │   ├── constants/
│   │   ├── app.js
│   │   └── server.js
│   │
│   ├── .env
│   └── package.json
│
├── .gitignore
└── README.md
```

---

# 2. Frontend Folder Structure (React.js)

Frontend-এর মূল দায়িত্ব হলো User Interface তৈরি করা, user interaction handle করা এবং backend API-এর সঙ্গে communication করা।

## 2.1 public/

**English:**

The public folder contains static files that can be served directly without being imported into the application. Examples include favicon, robots.txt, and static assets.

**বাংলা:**

এই folder-এ static files রাখা হয়, যেগুলো সরাসরি browser-এ serve করা যায়। যেমন favicon, robots.txt এবং অন্যান্য static files।

## 2.2 assets/

**English:**

The assets folder stores images, icons, fonts, and other resources used by React components. These assets are usually imported into components.

**বাংলা:**

এই folder-এ project-এর image, icon, font এবং অন্যান্য design resources রাখা হয়। এগুলো React component-এর মধ্যে ব্যবহার করা হয়।

## 2.3 components/

**English:**

Components are reusable UI building blocks. Examples include Navbar, Footer, Button, Modal, Card, and LoadingSpinner. They help avoid code duplication.

**বাংলা:**

Components হলো reusable UI elements। যেমন Navbar, Footer, Button, Modal এবং Card। একই UI বারবার তৈরি না করে component reuse করা যায়।

## 2.4 pages/

**English:**

The pages folder contains complete page-level components. Each page represents a particular route or screen, such as Home, Login, Register, Dashboard, and Profile.

**বাংলা:**

এই folder-এ সম্পূর্ণ page-level component রাখা হয়। যেমন Home, Login, Register, Dashboard এবং Profile। প্রতিটি page সাধারণত একটি route-এর সঙ্গে সম্পর্কিত।

## 2.5 layouts/

**English:**

Layouts define the common structure shared across multiple pages. For example, a DashboardLayout can contain a Sidebar, Navbar, and Footer while rendering different dashboard pages.

**বাংলা:**

Layouts একাধিক page-এর common structure নির্ধারণ করে। যেমন DashboardLayout-এর মধ্যে Sidebar ও Navbar থাকবে, কিন্তু ভিতরের page content পরিবর্তিত হবে।

## 2.6 routes/

**English:**

The routes folder manages application navigation and route definitions. It connects URLs with page components and can also handle protected routes.

**বাংলা:**

এই folder-এ application-এর routing configuration রাখা হয়। কোন URL-এ কোন page দেখাবে এবং কোন route protected হবে, তা নির্ধারণ করা হয়।

## 2.7 hooks/

**English:**

Custom Hooks contain reusable stateful logic. For example, useAuth, useFetch, and useDebounce. They help separate reusable logic from UI components.

**বাংলা:**

Custom Hooks-এ reusable React logic রাখা হয়। যেমন useAuth, useFetch এবং useDebounce। এতে component-এর ভিতরের logic আলাদা করে reuse করা যায়।

## 2.8 context/

**English:**

The Context folder manages shared application state using React Context API. For example, authentication information, logged-in user data, and theme settings can be shared across components.

**বাংলা:**

Context API ব্যবহার করে application-এর shared state manage করা হয়। যেমন logged-in user information, authentication state এবং theme settings বিভিন্ন component-এ ব্যবহার করা যায়।

## 2.9 services/

**English:**

The services folder contains API communication logic. For example, authService.js can handle login and registration API requests, while productService.js handles product-related requests.

**বাংলা:**

এই folder-এ backend API-এর সঙ্গে communication করার logic থাকে। যেমন authService login/register API এবং productService product-related API request handle করে।

## 2.10 utils/

**English:**

The utils folder contains reusable helper functions that are not specific to a particular UI component. Examples include date formatting, currency formatting, and data transformation.

**বাংলা:**

এখানে reusable helper functions রাখা হয়। যেমন date format, currency format এবং data transformation। এগুলো application-এর বিভিন্ন জায়গায় ব্যবহার করা যায়।

## 2.11 constants/

**English:**

The constants folder stores fixed values used throughout the application. Examples include API endpoints, user roles, status values, and configuration constants.

**বাংলা:**

এই folder-এ application-এর fixed values রাখা হয়। যেমন API endpoint, user role, status এবং অন্যান্য constant value।

## 2.12 App.jsx

**English:**

App.jsx is the main application component. It usually connects the routing system, global providers, and application-level layouts.

**বাংলা:**

App.jsx হলো React application-এর মূল component। এখানে সাধারণত routing, Context Provider এবং application-level layout connect করা হয়।

## 2.13 main.jsx

**English:**

main.jsx is the entry point of a Vite React application. It mounts the root React component into the HTML document using createRoot.

**বাংলা:**

main.jsx হলো Vite React application-এর entry point। এখানে createRoot ব্যবহার করে React application-কে HTML-এর root element-এর সঙ্গে connect করা হয়।

---

# 3. Backend Folder Structure (Node.js + Express.js)

Backend-এর মূল দায়িত্ব হলো API তৈরি করা, business logic execute করা, authentication ও authorization manage করা এবং database-এর সঙ্গে communication করা।

## 3.1 config/

**English:**

The config folder contains application configuration and initialization logic. Examples include MongoDB connection, environment configuration, and third-party service setup.

**বাংলা:**

এই folder-এ application-এর configuration রাখা হয়। যেমন MongoDB connection, environment configuration এবং third-party service setup।

## 3.2 models/

**English:**

Models define the structure of database documents using Mongoose schemas. They specify fields, data types, validation rules, and relationships or references.

**বাংলা:**

Models-এ database document-এর structure নির্ধারণ করা হয়। Mongoose Schema দিয়ে field, data type, validation এবং reference define করা হয়।

## 3.3 routes/

**English:**

Routes define API endpoints and map incoming HTTP requests to their corresponding controllers. They can also attach middleware for authentication and authorization.

**বাংলা:**

Routes-এ API endpoint define করা হয় এবং request অনুযায়ী controller নির্বাচন করা হয়। এখানে authentication ও authorization middleware-ও ব্যবহার করা যায়।

## 3.4 controllers/

**English:**

Controllers handle incoming requests and outgoing responses. They extract request data, call the required service or business logic, and return appropriate HTTP status codes.

**বাংলা:**

Controllers client-এর request গ্রহণ করে এবং response পাঠায়। Request থেকে data নিয়ে প্রয়োজনীয় service call করে এবং উপযুক্ত HTTP status code return করে।

## 3.5 services/

**English:**

Services contain business logic and application operations. They handle tasks such as calculating delivery charges, processing orders, and coordinating database operations.

**বাংলা:**

Services-এ মূল business logic থাকে। যেমন delivery charge calculation, order processing এবং database operation পরিচালনা করা।

## 3.6 middlewares/

**English:**

Middleware functions execute during the request-response lifecycle. They are commonly used for JWT verification, role checking, request logging, and error handling.

**বাংলা:**

Middleware request ও response-এর মাঝখানে execute হয়। JWT verification, role checking, request logging এবং error handling-এর জন্য ব্যবহার করা হয়।

## 3.7 validators/

**English:**

The validators folder contains request validation rules. It checks whether incoming data follows the expected format and business requirements before processing.

**বাংলা:**

এই folder-এ request validation rules থাকে। Client থেকে আসা data সঠিক format ও business requirements অনুসরণ করছে কি না তা check করে।

## 3.8 utils/

**English:**

The utils folder contains reusable backend helper functions. Examples include token generation, password hashing helpers, and response formatting utilities.

**বাংলা:**

এখানে backend-এর reusable helper functions রাখা হয়। যেমন token generation, password hashing helper এবং response formatting।

## 3.9 constants/

**English:**

The constants folder stores predefined backend values such as user roles, order statuses, error codes, and application settings.

**বাংলা:**

এখানে predefined backend values রাখা হয়। যেমন user role, order status, error code এবং application settings।

## 3.10 app.js

**English:**

app.js initializes the Express application. It registers middleware, configures routes, and sets up centralized error handling. It exports the configured application.

**বাংলা:**

app.js-এ Express application initialize করা হয়। এখানে middleware, routes এবং centralized error handling configure করা হয়। সাধারণত configured app export করা হয়।

## 3.11 server.js

**English:**

server.js is the backend entry point. It connects to the database, starts the HTTP server, and listens on the configured port.

**বাংলা:**

server.js হলো backend-এর entry point। এখানে database connection তৈরি করে HTTP server start করা হয় এবং নির্দিষ্ট port-এ application চালু করা হয়।

---

# 4. Most Important: Routes vs Controllers vs Services vs Models

এই চারটি বিষয় interview-তে খুবই গুরুত্বপূর্ণ।

| Layer | Responsibility |
|---|---|
| Routes | Which endpoint handles the request? |
| Controllers | How to handle HTTP request and response? |
| Services | What business logic should execute? |
| Models | How is data structured and stored? |

### Example: Create a Parcel API

**Route:**

```javascript
router.post(
  "/",
  verifyToken,
  authorizeRole("user"),
  parcelController.createParcel
);
```

**Controller:**

```javascript
const createParcel = async (req, res, next) => {
  try {
    const parcel = await parcelService.createParcel(
      req.user.id,
      req.body
    );

    res.status(201).json({
      success: true,
      data: parcel
    });
  } catch (error) {
    next(error);
  }
};
```

**Service:**

```javascript
const createParcel = async (userId, data) => {
  const parcel = await Parcel.create({
    ...data,
    userId,
    status: "pending"
  });

  return parcel;
};
```

**Model:**

```javascript
const parcelSchema = new mongoose.Schema({
  userId: {
    type: mongoose.Schema.Types.ObjectId,
    required: true,
    ref: "User"
  },

  status: {
    type: String,
    default: "pending"
  },

  trackingId: {
    type: String,
    required: true,
    unique: true
  }
});

const Parcel = mongoose.model("Parcel", parcelSchema);
```

### Interview Question: Explain the difference between Routes, Controllers, Services, and Models.

**English Answer:**

Routes define API endpoints and connect requests to controllers. Controllers handle HTTP requests and responses, while services contain business logic. Models define the database structure and interact with stored data.

**বাংলা ব্যাখ্যা:**

Routes API endpoint define করে। Controllers request ও response handle করে। Services business logic execute করে এবং Models database-এর data structure ও database interaction manage করে।

---

# 5. Complete Request-Response Lifecycle

Interview-তে এই flow বোঝাতে পারলে তোমার backend architecture সম্পর্কে ভালো ধারণা প্রকাশ পাবে।

```text
             React Frontend
                   |
                   |
             HTTP Request
                   |
                   v
             Express Server
                   |
                   v
                Routes
                   |
                   v
              Middleware
          (Authentication)
                   |
                   v
              Controller
                   |
                   v
                Service
                   |
                   v
                 Model
                   |
                   v
               MongoDB
                   |
                   v
             Service Result
                   |
                   v
               Controller
                   |
                   v
             HTTP Response
                   |
                   v
             React Frontend
```

### Interview Question: Explain how a request travels from React to MongoDB.

**English Answer:**

First, React sends an HTTP request to the Express backend using an API service. Express routes match the endpoint and execute the required middleware. The controller calls the service, which performs business logic and interacts with the MongoDB model. Finally, the backend returns a JSON response to React.

**বাংলা ব্যাখ্যা:**

প্রথমে React API service-এর মাধ্যমে Express backend-এ HTTP request পাঠায়। Route request match করে এবং middleware authentication check করে। Controller থেকে Service call হয়, Service Model-এর মাধ্যমে MongoDB-এর সঙ্গে কাজ করে। সবশেষে JSON response frontend-এ ফেরত আসে।

---

# 6. Important React.js Interview Questions

### 1. What is React.js?

**English Answer:**

React is a JavaScript library for building user interfaces. It uses a component-based architecture to create reusable UI elements. It also uses a declarative approach to update the interface based on application state.

**বাংলা ব্যাখ্যা:**

React হলো JavaScript library, যা User Interface তৈরি করতে ব্যবহৃত হয়। এটি component-based architecture ব্যবহার করে। State পরিবর্তন হলে প্রয়োজন অনুযায়ী UI update করে।

### 2. What is a Component?

**English Answer:**

A component is a reusable and independent piece of UI. It can receive data through props and manage its own state. React applications are built by combining multiple components.

**বাংলা ব্যাখ্যা:**

Component হলো UI-এর reusable অংশ। এটি Props-এর মাধ্যমে data গ্রহণ করতে পারে এবং নিজের State manage করতে পারে। একাধিক component দিয়ে React application তৈরি হয়।

### 3. What is the difference between Props and State?

**English Answer:**

Props are read-only data passed from a parent component to a child component. State is data managed inside a component or through a state-management mechanism. Changing state can trigger a re-render.

**বাংলা ব্যাখ্যা:**

Props হলো parent component থেকে child component-এ পাঠানো data। State হলো component-এর নিজস্ব পরিবর্তনশীল data। State পরিবর্তন হলে component আবার render হতে পারে।

### 4. What is useState?

**English Answer:**

useState is a React Hook used to add state to functional components. It returns the current state value and a setter function. Calling the setter schedules a re-render with the updated state.

**বাংলা ব্যাখ্যা:**

useState হলো React Hook, যা functional component-এ state manage করতে ব্যবহৃত হয়। এটি current state এবং update করার function return করে।

### 5. What is useEffect?

**English Answer:**

useEffect is a React Hook used to synchronize components with external systems. Common use cases include fetching data, subscriptions, and event listeners. Its dependency array controls when the effect runs.

**বাংলা ব্যাখ্যা:**

useEffect external system-এর সঙ্গে component synchronize করতে ব্যবহৃত হয়। যেমন data fetching, subscription এবং event listener। Dependency array অনুযায়ী effect execute হয়।

### 6. What is React Router?

**English Answer:**

React Router is a routing library used for navigation between different pages in a React application. It allows client-side navigation without requiring a full page reload for every route change.

**বাংলা ব্যাখ্যা:**

React Router দিয়ে React application-এর বিভিন্ন page-এর মধ্যে navigation করা যায়। সাধারণত প্রতিবার route পরিবর্তনের জন্য সম্পূর্ণ page reload করতে হয় না।

### 7. What is a Protected Route?

**English Answer:**

A Protected Route restricts access to specific pages based on authentication or authorization. It checks whether the user is logged in and has the required permission. Unauthorized users are redirected or shown an access-denied page.

**বাংলা ব্যাখ্যা:**

Protected Route নির্দিষ্ট page access নিয়ন্ত্রণ করে। User login করেছে কি না এবং প্রয়োজনীয় permission আছে কি না check করে। Unauthorized হলে redirect বা access denied দেখায়।

### 8. What is Context API?

**English Answer:**

Context API is a built-in React feature for sharing data across components without passing props through every intermediate component. It is useful for global state such as authentication and themes.

**বাংলা ব্যাখ্যা:**

Context API দিয়ে একাধিক component-এর মধ্যে shared data পাঠানো যায়, প্রতিটি intermediate component-এ props pass করতে হয় না। Authentication ও theme management-এ এটি ব্যবহার করা যায়।

### 9. What is the Virtual DOM?

**English Answer:**

The Virtual DOM is a lightweight in-memory representation of the UI. React uses it to determine what changes are needed and updates the actual DOM accordingly. This helps manage UI updates efficiently.

**বাংলা ব্যাখ্যা:**

Virtual DOM হলো UI-এর একটি lightweight in-memory representation। React UI-এর পরিবর্তন নির্ধারণ করে প্রয়োজন অনুযায়ী actual DOM update করে।

### 10. What is React Query?

**English Answer:**

TanStack Query, formerly known as React Query, is a library for managing asynchronous server state. It provides caching, background refetching, loading states, and error handling. It reduces the need to manually manage API data.

**বাংলা ব্যাখ্যা:**

React Query বা TanStack Query server-side data manage করতে ব্যবহৃত হয়। এটি caching, background refetching, loading এবং error handling সহজ করে।

---

# 7. Important Node.js & Express.js Interview Questions

### 1. What is Node.js?

**English Answer:**

Node.js is a JavaScript runtime built on Chrome's V8 engine. It allows JavaScript to execute outside the browser. It is commonly used for building backend services and APIs.

**বাংলা ব্যাখ্যা:**

Node.js হলো JavaScript runtime, যা Chrome-এর V8 engine ব্যবহার করে। এর মাধ্যমে browser-এর বাইরে JavaScript execute করা যায়। Backend ও API development-এ এটি ব্যবহৃত হয়।

### 2. What is Express.js?

**English Answer:**

Express.js is a lightweight web framework built on Node.js. It simplifies routing, middleware management, and HTTP request handling. It is commonly used to build REST APIs.

**বাংলা ব্যাখ্যা:**

Express.js হলো Node.js-এর একটি lightweight web framework। এটি routing, middleware এবং HTTP request handle করা সহজ করে।

### 3. What is Middleware?

**English Answer:**

Middleware is a function that runs during the request-response lifecycle. It can access the request and response objects and call next() to pass control to the next middleware. It is commonly used for authentication, logging, and validation.

**বাংলা ব্যাখ্যা:**

Middleware হলো request ও response-এর মাঝখানে execute হওয়া function। এটি request check করে পরবর্তী middleware-এ control পাঠাতে পারে। Authentication, logging ও validation-এ ব্যবহার হয়।

### 4. What is the difference between Node.js and Express.js?

**English Answer:**

Node.js is a JavaScript runtime environment that executes JavaScript outside the browser. Express.js is a framework built on Node.js that simplifies server and API development. Express uses Node.js capabilities.

**বাংলা ব্যাখ্যা:**

Node.js হলো JavaScript runtime environment। Express.js হলো Node.js-এর উপর তৈরি framework, যা server ও API তৈরি সহজ করে।

### 5. What is the Event Loop?

**English Answer:**

The Event Loop is a mechanism in Node.js that coordinates asynchronous operations and callback execution. It allows Node.js to handle I/O operations without blocking the main JavaScript thread. This supports efficient concurrent request handling.

**বাংলা ব্যাখ্যা:**

Event Loop Node.js-এর asynchronous operation পরিচালনা করে। এটি I/O operation-এর জন্য main JavaScript thread block না করে অন্যান্য কাজ চালাতে সাহায্য করে।

### 6. What is the difference between Synchronous and Asynchronous programming?

**English Answer:**

Synchronous operations execute sequentially and may block further execution until completion. Asynchronous operations allow the program to continue while waiting for an operation to finish. Node.js commonly uses asynchronous I/O.

**বাংলা ব্যাখ্যা:**

Synchronous operation একটির পর একটি execute হয় এবং অপেক্ষার সময় execution block হতে পারে। Asynchronous operation অপেক্ষা করার সময় অন্য কাজ চালাতে পারে।

### 7. What is the difference between Authentication and Authorization?

**English Answer:**

Authentication verifies who the user is, while authorization determines what the authenticated user is allowed to do. For example, login verifies identity, and RBAC controls access to admin operations.

**বাংলা ব্যাখ্যা:**

Authentication যাচাই করে user কে। Authorization নির্ধারণ করে user কী কী কাজ করতে পারবে। Login হলো Authentication এবং Admin permission check হলো Authorization।

### 8. What is JWT?

**English Answer:**

JWT stands for JSON Web Token. It is a compact, digitally signed token commonly used to carry authentication claims between a client and server. The server verifies its signature and validates its claims before granting access.

**বাংলা ব্যাখ্যা:**

JWT-এর পূর্ণরূপ JSON Web Token। এটি client ও server-এর মধ্যে authentication information বহন করতে ব্যবহৃত হয়। Server token-এর signature ও claims verify করে।

### 9. What is bcrypt?

**English Answer:**

bcrypt is a password-hashing algorithm used to securely store passwords. It uses a salt and a configurable work factor to make brute-force attacks more expensive. Passwords should never be stored in plain text.

**বাংলা ব্যাখ্যা:**

bcrypt হলো password hashing algorithm। এটি salt ব্যবহার করে password hash তৈরি করে। Database-এ কখনো plain-text password রাখা উচিত নয়।

### 10. What is CORS?

**English Answer:**

CORS stands for Cross-Origin Resource Sharing. It is a browser security mechanism that controls whether a web application from one origin can access resources from another origin. The server configures the allowed origins and methods.

**বাংলা ব্যাখ্যা:**

CORS-এর পূর্ণরূপ Cross-Origin Resource Sharing। এটি browser-কে নিয়ন্ত্রণ করতে সাহায্য করে কোন origin অন্য origin-এর API access করতে পারবে।

---

# 8. MongoDB & Mongoose Interview Questions

### 1. What is MongoDB?

**English Answer:**

MongoDB is a NoSQL document-oriented database. It stores data in BSON documents within collections. It supports flexible document structures and horizontal scaling features.

**বাংলা ব্যাখ্যা:**

MongoDB হলো NoSQL document-oriented database। এখানে BSON document আকারে data collection-এর মধ্যে রাখা হয়। Flexible data structure support করে।

### 2. What is Mongoose?

**English Answer:**

Mongoose is an Object Data Modeling (ODM) library for MongoDB and Node.js. It provides schemas, models, validation, and middleware. It makes database interaction more structured.

**বাংলা ব্যাখ্যা:**

Mongoose হলো MongoDB ও Node.js-এর জন্য ODM library। এটি Schema, Model, Validation এবং Middleware support করে। Database operation structured করতে সাহায্য করে।

### 3. What is the difference between Collection and Document?

**English Answer:**

A Collection is a group of MongoDB documents, similar to a table in relational databases. A Document is an individual record stored in BSON format, similar to a row. Documents can contain nested objects and arrays.

**বাংলা ব্যাখ্যা:**

Collection হলো একাধিক document-এর group, যা SQL-এর table-এর মতো। Document হলো একটি individual record, যা SQL-এর row-এর মতো।

### 4. What is the difference between Embedding and Referencing?

**English Answer:**

Embedding stores related data inside the same document. Referencing stores related data separately and connects documents using identifiers. Embedding is useful for closely related data, while referencing is useful for independently managed or frequently shared data.

**বাংলা ব্যাখ্যা:**

Embedding-এ related data একই document-এর মধ্যে রাখা হয়। Referencing-এ আলাদা document তৈরি করে ID-এর মাধ্যমে relationship রাখা হয়। Data access pattern অনুযায়ী সিদ্ধান্ত নিতে হয়।

### 5. What is Database Indexing?

**English Answer:**

An index is a data structure that improves query performance by helping MongoDB locate documents faster. Without a suitable index, MongoDB may perform a collection scan. However, indexes consume storage and add write overhead.

**বাংলা ব্যাখ্যা:**

Index query দ্রুত execute করতে সাহায্য করে। উপযুক্ত index না থাকলে MongoDB-কে অনেক document scan করতে হতে পারে। তবে index storage নেয় এবং write operation-এর overhead বাড়ায়।

---

# 9. Important Interview Scenarios

### 1. How does React communicate with Node.js?

**English Answer:**

React communicates with Node.js through HTTP requests using tools such as fetch or Axios. The Express backend processes the request and returns a response, usually in JSON format. React then updates the UI based on the response.

**বাংলা ব্যাখ্যা:**

React fetch বা Axios ব্যবহার করে Node.js backend-এ HTTP request পাঠায়। Express request process করে JSON response দেয়। React সেই response অনুযায়ী UI update করে।

### 2. What happens if the backend server goes down?

**English Answer:**

The frontend cannot successfully communicate with the backend while the server is unavailable. API requests may fail or time out. I would implement error handling, user-friendly messages, logging, and server monitoring.

**বাংলা ব্যাখ্যা:**

Backend server বন্ধ থাকলে frontend API request সফল হবে না। Request fail বা timeout হতে পারে। তাই error handling, logging এবং monitoring implement করা প্রয়োজন।

### 3. How do you prevent unauthorized users from accessing admin APIs?

**English Answer:**

First, I verify the user's authentication token. Then I check the user's role and permissions through authorization middleware. If the user does not have the required permission, the backend returns 403 Forbidden.

**বাংলা ব্যাখ্যা:**

প্রথমে authentication token verify করি। এরপর authorization middleware দিয়ে user-এর role ও permission check করি। Permission না থাকলে 403 Forbidden return করি।

### 4. What happens if two users update the same data simultaneously?

**English Answer:**

Concurrent updates can cause lost updates or inconsistent data if not handled carefully. I would consider atomic database operations, conditional updates, or optimistic concurrency control. The appropriate approach depends on the business requirements.

**বাংলা ব্যাখ্যা:**

দুইজন user একই data একসঙ্গে update করলে lost update বা inconsistency হতে পারে। Atomic operation, conditional update অথবা optimistic concurrency control ব্যবহার করা যায়।

### 5. How do you improve the performance of a MERN application?

**English Answer:**

On the frontend, I use code splitting, lazy loading, and optimized rendering. On the backend, I optimize database queries, add suitable indexes, and implement caching where appropriate. I also monitor application performance to identify bottlenecks.

**বাংলা ব্যাখ্যা:**

Frontend-এ lazy loading, code splitting এবং optimized rendering ব্যবহার করি। Backend-এ query optimization, indexing এবং প্রয়োজন অনুযায়ী caching ব্যবহার করি। Performance monitoring-ও গুরুত্বপূর্ণ।

### 6. Why should we separate frontend and backend?

**English Answer:**

Separating frontend and backend creates a clear separation of responsibilities. Both applications can be developed, tested, and deployed independently. It also makes collaboration and future maintenance easier.

**বাংলা ব্যাখ্যা:**

Frontend ও Backend আলাদা রাখলে responsibility পরিষ্কার থাকে। দুই অংশ independently develop, test এবং deploy করা যায়। Team collaboration ও maintenance সহজ হয়।

---

# 10. Important Technical Terms to Remember

| Term | Meaning |
|---|---|
| SPA | Single Page Application |
| DOM | Document Object Model |
| JSX | JavaScript XML |
| API | Application Programming Interface |
| REST | Representational State Transfer |
| CRUD | Create, Read, Update, Delete |
| JWT | JSON Web Token |
| ODM | Object Data Modeling |
| ORM | Object Relational Mapping |
| CORS | Cross-Origin Resource Sharing |
| MVC | Model View Controller |
| Middleware | Request-response processing function |
| HTTP | Hypertext Transfer Protocol |
| JSON | JavaScript Object Notation |
| BSON | Binary JSON |
| CI/CD | Continuous Integration / Continuous Delivery |

---

# 11. Final Interview Practice: Explain Your Full-Stack Project

### Question: Can you explain your project architecture?

**English Answer:**

I developed my application using React.js for the frontend and Node.js with Express.js for the backend. I organized the frontend into reusable components, pages, hooks, and services. On the backend, I followed a layered structure with routes, controllers, services, middlewares, and models. MongoDB was used to store application data.

**বাংলা ব্যাখ্যা:**

আমি Frontend-এর জন্য React.js এবং Backend-এর জন্য Node.js ও Express.js ব্যবহার করেছি। Frontend-এ reusable component, page, hooks এবং services ব্যবহার করেছি। Backend-এ Routes, Controllers, Services, Middleware ও Models আলাদা রেখেছি। Application-এর data MongoDB-তে সংরক্ষণ করেছি।

### Question: Why did you follow this folder structure?

**English Answer:**

I followed this structure to maintain separation of concerns and improve code reusability. Each folder has a specific responsibility, which makes the application easier to understand, test, debug, and maintain. It also makes future feature development easier.

**বাংলা ব্যাখ্যা:**

Code-এর responsibility আলাদা রাখা এবং reusability বাড়ানোর জন্য এই structure অনুসরণ করেছি। প্রতিটি folder-এর নির্দিষ্ট কাজ রয়েছে। এতে application বুঝতে, test করতে, debug করতে এবং maintain করতে সুবিধা হয়।

### Question: What is the biggest advantage of this architecture?

**English Answer:**

The biggest advantage is maintainability and separation of concerns. Changes in one layer can often be made without significantly affecting other layers. It also makes teamwork and testing more manageable.

**বাংলা ব্যাখ্যা:**

এই architecture-এর সবচেয়ে বড় সুবিধা হলো maintainability এবং separation of concerns। একটি layer-এর পরিবর্তন অন্য layer-কে অপ্রয়োজনীয়ভাবে প্রভাবিত করে না। Teamwork ও testing-ও সহজ হয়।

---

# Final Preparation Checklist

- [ ] Explain the complete MERN project structure.
- [ ] Explain the purpose of every important folder.
- [ ] Understand Components vs Pages.
- [ ] Understand Props vs State.
- [ ] Understand useState and useEffect.
- [ ] Understand Context API and React Router.
- [ ] Understand Routes vs Controllers vs Services vs Models.
- [ ] Understand Middleware and JWT authentication.
- [ ] Understand MongoDB and Mongoose.
- [ ] Explain the complete request-response lifecycle.
- [ ] Explain your actual project implementation.
- [ ] Practice explaining the project in English.

**Interview Tip:** Do not just memorize folder names. Explain three things for each folder: What does it contain? Why did you create it? How does it interact with other folders?