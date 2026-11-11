# Software Engineering Viva & Interview Preparation

A detailed collection of important Software Engineering Viva and
Interview Questions with easy-to-understand English answers and Bangla
explanations.

This README is designed for **Entry-Level Software Engineers, Junior
Backend Developers, and Full-Stack Developer Candidates**. Each answer
is expanded to help candidates understand the concept and explain it
confidently during technical interviews.

------------------------------------------------------------------------

## Table of Contents

1.  [Personal Introduction](#1-personal-introduction)
2.  [HPC Lab Project & Microservices](#2-hpc-lab-project--microservices)
3.  [Authentication & Authorization](#3-authentication--authorization)
4.  [API & Backend Fundamentals](#4-api--backend-fundamentals)
5.  [React Fundamentals](#5-react-fundamentals)
6.  [Database Fundamentals](#6-database-fundamentals)
7.  [Docker & Containerization](#7-docker--containerization)
8.  [Other Projects](#8-other-projects)
9.  [Internship & Software Development
    Process](#9-internship--software-development-process)
10. [Git & Version Control](#10-git--version-control)
11. [Object-Oriented Programming](#11-object-oriented-programming)
12. [Computer Science Fundamentals](#12-computer-science-fundamentals)

------------------------------------------------------------------------

## 1. Personal Introduction

### 1. Tell me about yourself.

**English:**

I'm Md Murad Hosen, a CSE graduate with a strong interest in software
engineering and full-stack development. I have worked with technologies
such as React, Node.js, Express, MongoDB, Firebase, and REST APIs. I
enjoy solving problems and building practical software applications. I
am especially interested in improving my backend development and
software engineering skills.

**বাংলা:**

আমি Md Murad Hosen, একজন CSE graduate এবং Software Engineering ও
Full-Stack Development-এ আগ্রহী। React, Node.js, Express, MongoDB,
Firebase এবং REST API নিয়ে কাজ করার অভিজ্ঞতা রয়েছে। আমি practical
software application তৈরি করতে এবং problem-solving করতে পছন্দ করি। বিশেষ
করে backend development ও software engineering skill আরও উন্নত করতে চাই।

------------------------------------------------------------------------

## 2. HPC Lab Project & Microservices

### 2. Explain your HPC Lab project.

**English:**

My HPC Lab is a web-based research lab management system built using the
MERN stack. It helps manage departments, researchers, publications,
students, projects, and other laboratory information. The system
includes an admin panel where authorized users can manage different
types of information. It also uses role-based access to control what
each type of user can do.

**বাংলা:**

আমার HPC Lab একটি web-based Research Lab Management System, যা MERN
stack ব্যবহার করে তৈরি করা হয়েছে। এখানে department, researcher,
publication, student এবং project-এর তথ্য manage করা যায়। System-এ একটি
admin panel রয়েছে, যেখান থেকে authorized user-রা বিভিন্ন information
manage করতে পারে। Role-based access-এর মাধ্যমে কোন user কী কাজ করতে
পারবে, সেটিও নিয়ন্ত্রণ করা হয়।

### 3. Why did you use microservices?

**English:**

I used microservices to divide the application into smaller and
independent services. For example, authentication, academic, research,
and content-related responsibilities can be handled by separate
services. This separation makes the application easier to maintain
because changes in one service do not always require changes in other
services. It also allows services to be deployed and scaled
independently when needed.

**বাংলা:**

Application-টিকে ছোট এবং independent service-এ ভাগ করার জন্য
microservices ব্যবহার করেছি। যেমন authentication, academic, research এবং
content-related কাজ আলাদা service দিয়ে পরিচালনা করা যায়। এতে একটি
service-এ পরিবর্তন করলে অন্য service-এ সবসময় পরিবর্তন করতে হয় না। পাশাপাশি
প্রয়োজন অনুযায়ী প্রতিটি service আলাদাভাবে deploy এবং scale করা যায়।

### 4. What is a microservice?

**English:**

A microservice is a small and independent part of an application that
handles a specific business responsibility. Each service focuses on a
particular function instead of handling the entire application.
Different services communicate with each other through network-based
communication, commonly using APIs. This architecture helps teams
develop, maintain, deploy, and scale services independently.

**বাংলা:**

Microservice হলো application-এর একটি ছোট এবং independent অংশ, যা নির্দিষ্ট
business responsibility handle করে। প্রতিটি service application-এর একটি
নির্দিষ্ট কাজের উপর focus করে। বিভিন্ন service সাধারণত API-এর মাধ্যমে
network ব্যবহার করে একে অপরের সাথে communicate করে। এতে service আলাদাভাবে
develop, maintain, deploy এবং scale করা সহজ হয়।

### 5. What is an API Gateway?

**English:**

An API Gateway is a single entry point between clients and backend
services in a microservices architecture. Instead of communicating
directly with multiple services, the frontend sends its requests to the
gateway. The gateway identifies the requested resource and forwards the
request to the appropriate service. It can also be used to handle common
tasks such as authentication, routing, and request management.

**বাংলা:**

API Gateway হলো microservices architecture-এ client এবং backend
services-এর মাঝখানের একটি single entry point। Frontend-কে আলাদাভাবে
প্রতিটি service-এর সাথে communicate করতে হয় না; request প্রথমে Gateway-তে
পাঠায়। Gateway request অনুযায়ী সঠিক service-এ সেটি forward করে।
Authentication, routing এবং request management-এর মতো common কাজও
Gateway handle করতে পারে।

### 6. How does your API Gateway communicate with services?

**English:**

The frontend sends an HTTP request to the API Gateway instead of calling
each microservice directly. The gateway checks the request path and
identifies which service should handle it. It then forwards the request
to that service using HTTP communication. For example, a request to
`/users` can be forwarded to the Auth Service.


#### API Gateway - 
সঠিক service-এ request পাঠায় মূলত Routing (Path-Based Routing) এবং Routing Configuration ব্যবহার করে।

সহজভাবে বললে, API Gateway incoming request-এর URL বা HTTP method দেখে বুঝতে পারে কোন service-এ request পাঠাতে হবে।

**বাংলা:**

Frontend সরাসরি প্রতিটি microservice-এ request না পাঠিয়ে প্রথমে API
Gateway-তে HTTP request পাঠায়। Gateway request-এর path দেখে কোন service
কাজটি handle করবে তা নির্ধারণ করে। এরপর HTTP communication ব্যবহার করে
request-টি নির্দিষ্ট service-এ forward করে। যেমন `/users` endpoint-এর
request Auth Service-এ পাঠানো যেতে পারে।

------------------------------------------------------------------------

## 3. Authentication & Authorization

### 7. What is JWT?

**English:**

JWT stands for JSON Web Token. It is a compact token format used to
transfer information between parties as a JSON object. In web
applications, JWT is commonly used to represent a user's identity after
successful login. The server can verify the token to check whether the
request is associated with a valid user.

**বাংলা:**

JWT-এর পূর্ণরূপ হলো JSON Web Token। এটি JSON format-এ information transfer
করার একটি compact token format। Web application-এ সাধারণত successful
login-এর পরে user-এর identity represent করার জন্য JWT ব্যবহার করা হয়।
Server token verify করে request-টি valid user-এর কাছ থেকে এসেছে কি না তা
যাচাই করতে পারে।

### 8. How does JWT authentication work?

**English:**

First, the user submits login credentials, such as an email and
password. The server verifies those credentials and generates a JWT if
they are valid. The client sends that token with subsequent requests,
usually through an Authorization header. The server verifies the token
before allowing access to protected resources.

**বাংলা:**

প্রথমে user email এবং password-এর মতো login credentials পাঠায়। Server
credentials verify করে সঠিক হলে একটি JWT generate করে। পরবর্তী
request-গুলোর সাথে client সাধারণত Authorization header-এর মাধ্যমে token
পাঠায়। Server protected resource-এ access দেওয়ার আগে token verify করে।

### 9. What is the difference between Authentication and Authorization?

**English:**

Authentication means verifying the identity of a user; in simple words,
it answers the question, "Who are you?" Authorization determines what an
authenticated user is allowed to access or perform. For example, logging
in with valid credentials is authentication. Checking whether that user
has permission to access an admin dashboard is authorization.

**বাংলা:**

Authentication-এর কাজ হলো user-এর identity verify করা, অর্থাৎ "আপনি কে?"
তা নিশ্চিত করা। Authorization নির্ধারণ করে authenticated user কোন resource
access করতে পারবে বা কী কাজ করতে পারবে। সঠিক email ও password দিয়ে login
করা হলো Authentication। User admin dashboard access করতে পারবে কি না
যাচাই করা হলো Authorization।

### 10. What is RBAC?

**English:**

RBAC stands for Role-Based Access Control. It is an authorization
approach where permissions are assigned to roles instead of assigning
every permission separately to each user. Users receive permissions
based on the roles assigned to them. For example, an Admin may create,
update, and delete data, while a normal User may only view it.

**বাংলা:**

RBAC-এর পূর্ণরূপ হলো Role-Based Access Control। এখানে প্রত্যেক user-কে
আলাদাভাবে permission না দিয়ে role অনুযায়ী permission দেওয়া হয়। User যে
role পায়, সেই role-এর permission অনুযায়ী কাজ করতে পারে। যেমন Admin data
create, update ও delete করতে পারে, কিন্তু সাধারণ User শুধু data দেখতে পারে।

### 11. Explain your 3-tier RBAC.

**English:**

My system has three roles: User, Admin, and Super Admin. A User mainly
has permission to view available information, while an Admin can manage
content through CRUD operations. The Super Admin has higher-level
administrative permissions, including the ability to manage admins. This
structure helps organize access according to each user's responsibility.

**বাংলা:**

আমার system-এ তিনটি role রয়েছে: User, Admin এবং Super Admin। User মূলত
information view করতে পারে, আর Admin CRUD operation-এর মাধ্যমে content
manage করতে পারে। Super Admin-এর সবচেয়ে বেশি administrative permission
থাকে এবং সে Admin management-ও করতে পারে। এতে user-এর responsibility
অনুযায়ী access control করা সহজ হয়।

### 12. Why did you use separate databases for microservices?

**English:**

In the database-per-service approach, each microservice owns and manages
its own data. This reduces direct dependency between services because
one service does not need to access another service's database directly.
Each service can change its data structure and scale its database
according to its own requirements. It also supports independent
development and maintenance of services.

**বাংলা:**

Database-per-service approach-এ প্রতিটি microservice নিজের data নিজেই
manage করে। এতে একটি service-কে অন্য service-এর database সরাসরি access
করতে হয় না, ফলে dependency কমে যায়। প্রয়োজন অনুযায়ী প্রতিটি service নিজের
database structure পরিবর্তন এবং scale করতে পারে। এতে service
independently develop ও maintain করা সহজ হয়।

------------------------------------------------------------------------

## 4. API & Backend Fundamentals

### 13. What is a REST API?

**English:**

REST stands for Representational State Transfer and is an architectural
style for designing web APIs. It organizes application data as resources
that can be accessed through URLs. REST APIs commonly use HTTP methods
such as GET, POST, PUT, PATCH, and DELETE to perform operations. They
are widely used for communication between frontend applications and
backend servers.

**বাংলা:**

REST-এর পূর্ণরূপ Representational State Transfer। এটি web API design করার
একটি architectural style, যেখানে data-কে resource হিসেবে বিবেচনা করা হয়
এবং URL-এর মাধ্যমে access করা যায়। REST API-তে GET, POST, PUT, PATCH এবং
DELETE-এর মতো HTTP method ব্যবহার করা হয়। Frontend ও backend-এর মধ্যে
communication করার জন্য এটি বহুল ব্যবহৃত।

### 14. What is the difference between GET, POST, PUT, PATCH, and DELETE?

**English:**

HTTP methods define what action the client wants to perform on a
resource. GET retrieves data, while POST is commonly used to create a
new resource. PUT replaces an existing resource, whereas PATCH updates
only selected fields of a resource. DELETE removes a resource from the
system.

**বাংলা:**

HTTP method দিয়ে client resource-এর উপর কী ধরনের operation করতে চায় তা
বোঝানো হয়। GET দিয়ে data নেওয়া হয় এবং POST দিয়ে সাধারণত নতুন data তৈরি
করা হয়। PUT পুরো resource replace করে, আর PATCH resource-এর নির্দিষ্ট কিছু
field update করে। DELETE দিয়ে resource মুছে ফেলা হয়।

  Method   Purpose
  -------- -----------------------------
  GET      Retrieve data
  POST     Create a resource
  PUT      Replace a resource
  PATCH    Partially update a resource
  DELETE   Remove a resource

### 15. What are HTTP status codes?

**English:**

HTTP status codes are returned by a server to describe the result of a
client's request. They help the client understand whether the request
was successful or whether an error occurred. For example, 200 means the
request was successful, while 404 means the requested resource was not
found. Status codes are grouped into categories such as success, client
error, and server error.

**বাংলা:**

HTTP status code server response-এর মাধ্যমে request-এর result বোঝায়। এর
সাহায্যে client বুঝতে পারে request সফল হয়েছে নাকি কোনো error হয়েছে। যেমন
200 মানে request সফল, আর 404 মানে requested resource পাওয়া যায়নি। Status
code সাধারণত success, client error এবং server error---এই ধরনের
category-তে ভাগ করা হয়।

  Code   Meaning
  ------ -----------------------
  200    OK
  201    Created
  400    Bad Request
  401    Unauthorized
  403    Forbidden
  404    Not Found
  500    Internal Server Error

### 16. What is middleware in Express.js?

**English:**

Middleware is a function that runs during the request-response cycle of
an Express application. It has access to the request object, response
object, and the `next()` function. Middleware can perform tasks such as
authentication, input validation, logging, and error handling. After
completing its work, it can pass control to the next middleware or send
a response.

**বাংলা:**

Express.js-এ middleware হলো এমন একটি function, যা request এবং
response-এর মাঝখানে execute হয়। এটি request object, response object এবং
`next()` function access করতে পারে। Authentication, input validation,
logging এবং error handling-এর মতো কাজ middleware দিয়ে করা যায়। কাজ শেষ
হলে এটি `next()` call করে পরবর্তী middleware-তে control পাঠাতে পারে অথবা
response দিতে পারে।

### 17. How does the Express request-response flow work?

**English:**

When a client sends a request, it first enters the Express application.
The request may pass through several middleware functions for tasks such
as logging, authentication, and validation. After that, it reaches the
matching route and controller, where the main business logic is
executed. Finally, the server sends an appropriate response to the
client.

**বাংলা:**

Client request পাঠালে সেটি প্রথমে Express application-এ প্রবেশ করে। এরপর
logging, authentication এবং validation-এর মতো কাজের জন্য একাধিক
middleware-এর মধ্য দিয়ে যেতে পারে। তারপর request matching route ও
controller-এ পৌঁছায়, যেখানে মূল business logic execute হয়। সবশেষে server
client-কে উপযুক্ত response পাঠায়।

### 18. What is Node.js?

**English:**

Node.js is a JavaScript runtime environment built on Chrome's V8
JavaScript engine. It allows developers to execute JavaScript outside a
web browser. It is commonly used to build backend applications, APIs,
and network-based services. Node.js provides built-in modules and an
ecosystem of packages that help developers build server-side
applications.

**বাংলা:**

Node.js হলো Chrome-এর V8 JavaScript engine-এর উপর তৈরি একটি JavaScript
runtime environment। এর মাধ্যমে browser-এর বাইরে JavaScript code execute
করা যায়। এটি backend application, API এবং network-based service তৈরি
করতে ব্যবহার করা হয়। Node.js-এর built-in module এবং package ecosystem
backend development সহজ করে।

### 19. Why is Node.js used for backend development?

**English:**

Node.js is useful for I/O-intensive applications because it supports
non-blocking asynchronous operations. This allows the application to
handle other work while waiting for operations such as database queries
or file access to complete. It also allows developers to use JavaScript
on both the frontend and backend. Its large package ecosystem provides
many tools for building APIs and server-side applications.

**বাংলা:**

Node.js I/O-intensive application-এর জন্য উপযোগী, কারণ এটি non-blocking
asynchronous operation support করে। Database query বা file access-এর মতো
কাজের জন্য অপেক্ষা করার সময় application অন্য কাজও করতে পারে। Frontend ও
backend উভয় জায়গায় JavaScript ব্যবহার করা যায়। এর বড় package ecosystem
API এবং server-side application তৈরি করতে সাহায্য করে।

------------------------------------------------------------------------

## 5. React Fundamentals

### 20. What is React?

**English:**

React is a JavaScript library used to build user interfaces, especially
for web applications. It allows developers to divide a user interface
into small, reusable components. Components can receive data and render
the UI based on that data. This component-based approach makes
applications easier to organize, maintain, and extend.

**বাংলা:**

React হলো user interface তৈরি করার জন্য ব্যবহৃত একটি JavaScript library।
এটি UI-কে ছোট ছোট reusable component-এ ভাগ করতে সাহায্য করে। Component
data গ্রহণ করে সেই অনুযায়ী UI render করতে পারে। এই component-based
approach application organize, maintain এবং extend করা সহজ করে।

### 21. What is the difference between Props and State?

**English:**

Props are data passed from a parent component to a child component. A
component receives props and uses them to display or process
information; it should not directly modify them. State is data managed
inside a component that can change over time. When state changes, React
can render the component again to reflect the updated data.

**বাংলা:**

Props হলো parent component থেকে child component-এ পাঠানো data। Child
component props ব্যবহার করতে পারে, কিন্তু সরাসরি props পরিবর্তন করা উচিত নয়।
State হলো component-এর নিজের manage করা data, যা সময়ের সাথে পরিবর্তন হতে
পারে। State পরিবর্তন হলে React component-টি আবার render করতে পারে।

### 22. What is `useState`?

**English:**

`useState` is a React Hook that allows functional components to store
and manage state. It returns two values: the current state and a
function used to update that state. When the state update function is
called, React schedules a re-render so the UI can display the latest
value. It is commonly used for forms, counters, toggles, and other
interactive features.

**বাংলা:**

`useState` হলো React Hook, যা functional component-এর মধ্যে state তৈরি ও
manage করতে সাহায্য করে। এটি দুটি value দেয়: বর্তমান state এবং state update
করার function। Update function call করলে React component re-render করে
updated value UI-তে দেখাতে পারে। Form, counter, toggle এবং interactive
feature তৈরিতে এটি ব্যবহার করা হয়।

### 23. What is `useEffect`?

**English:**

`useEffect` is a React Hook used to handle side effects in functional
components. Side effects include tasks such as fetching data from an
API, setting up subscriptions, or interacting with external systems. It
runs after React has rendered the component, depending on its dependency
array. A cleanup function can be returned to clean up subscriptions or
other resources when necessary.

**বাংলা:**

`useEffect` হলো React Hook, যা functional component-এর side effect
handle করতে ব্যবহৃত হয়। API থেকে data fetch করা, subscription setup করা
এবং external system-এর সাথে কাজ করা side effect-এর উদাহরণ। Dependency
array-এর উপর নির্ভর করে component render হওয়ার পরে এটি execute হয়। প্রয়োজন
হলে cleanup function ব্যবহার করে subscription বা resource cleanup করা
যায়।

### 24. What is a component in React?

**English:**

A component is a reusable building block of a React application. It
represents a specific part of the user interface and can contain its own
logic and presentation. Components can receive information through props
and manage changing information through state. Examples include Navbar,
Footer, LoginForm, and ProductCard.

**বাংলা:**

React component হলো application-এর reusable building block। এটি UI-এর
একটি নির্দিষ্ট অংশ represent করে এবং নিজের logic ও presentation রাখতে
পারে। Component props-এর মাধ্যমে data গ্রহণ করতে পারে এবং state-এর মাধ্যমে
পরিবর্তনশীল data manage করতে পারে। Navbar, Footer, LoginForm এবং
ProductCard হলো component-এর উদাহরণ।

### 25. What is the React Virtual DOM?

**English:**

The Virtual DOM is a lightweight, in-memory representation of the real
DOM. When the application state changes, React creates an updated UI
representation and compares it with the previous one. React then
determines which parts of the real DOM need to be updated. This process
helps React manage UI updates efficiently.

**বাংলা:**

Virtual DOM হলো real DOM-এর একটি lightweight in-memory representation।
Application-এর state পরিবর্তন হলে React updated UI representation তৈরি
করে এবং আগের representation-এর সাথে compare করে। এরপর real DOM-এর কোন
অংশ update করা প্রয়োজন তা নির্ধারণ করে। এভাবে React UI update manage করে।

------------------------------------------------------------------------

## 6. Database Fundamentals

### 26. What is MongoDB?

**English:**

MongoDB is a NoSQL, document-oriented database. It stores data in BSON
documents, which have a JSON-like structure, rather than storing
everything in traditional relational tables. Documents are organized
into collections. Its flexible document structure is useful when
application data does not always follow a fixed table structure.

**বাংলা:**

MongoDB হলো একটি NoSQL document-oriented database। এটি traditional
relational table-এর পরিবর্তে JSON-এর মতো structure-যুক্ত BSON document-এ
data store করে। একাধিক document collection-এর মধ্যে organize করা হয়।
Application-এর data structure সবসময় fixed না হলে MongoDB-এর flexible
structure কাজে লাগে।

### 27. What is the difference between MongoDB and SQL databases?

**English:**

SQL databases store data in structured tables consisting of rows and
columns. They commonly use relationships and SQL queries to work with
data. MongoDB stores data in flexible documents grouped into
collections. SQL databases are commonly used for relational data, while
MongoDB can be useful when document structures need flexibility.

**বাংলা:**

SQL database-এ data row ও column-যুক্ত structured table-এ store হয় এবং
relationship ব্যবহার করা হয়। Data query করার জন্য SQL language ব্যবহার করা
হয়। MongoDB-তে data flexible document আকারে collection-এর মধ্যে store হয়।
Relational data manage করার ক্ষেত্রে SQL এবং flexible document
structure-এর ক্ষেত্রে MongoDB ব্যবহার করা যেতে পারে।

### 28. What is a database index?

**English:**

A database index is a data structure that helps the database find
records more efficiently. Without a suitable index, the database may
need to scan many records to find the requested data. Indexes can
improve read and search performance for frequently queried fields.
However, they require additional storage and can increase the work
needed during insert, update, and delete operations.

**বাংলা:**

Database index হলো এমন একটি data structure, যা database-কে দ্রুত record
খুঁজে পেতে সাহায্য করে। উপযুক্ত index না থাকলে data খুঁজতে database-কে অনেক
record scan করতে হতে পারে। Frequently searched field-এ index ব্যবহার করলে
read ও search performance উন্নত হতে পারে। তবে index অতিরিক্ত storage নেয়
এবং insert, update ও delete operation-এর সময় অতিরিক্ত কাজ তৈরি করে।

### 29. What is normalization?

**English:**

Normalization is the process of organizing relational database tables to
reduce unnecessary data duplication. It divides data into related tables
and defines relationships between them. This helps improve data
consistency and reduces common insert, update, and delete anomalies.
Normalization is commonly explained through forms such as 1NF, 2NF, and
3NF.

**বাংলা:**

Normalization হলো relational database-এর table এমনভাবে organize করার
process, যাতে অপ্রয়োজনীয় duplicate data কমে। এর মাধ্যমে data বিভিন্ন
related table-এ ভাগ করা হয় এবং তাদের মধ্যে relationship তৈরি করা হয়। এতে
data consistency বাড়ে এবং insert, update ও delete করার সময় common সমস্যা
কমে। Normalization সাধারণত 1NF, 2NF এবং 3NF দিয়ে ব্যাখ্যা করা হয়।

### 30. What is a Primary Key and Foreign Key?

**English:**

A primary key is a column or combination of columns that uniquely
identifies each record in a database table. A primary key value must be
unique and cannot be null. A foreign key is a column or set of columns
that refers to a key in another table. Foreign keys help establish
relationships and maintain referential integrity between tables.

**বাংলা:**

Primary Key হলো একটি column বা একাধিক column-এর combination, যা table-এর
প্রতিটি record-কে uniquely identify করে। Primary Key-এর value unique হতে
হয় এবং null হতে পারে না। Foreign Key হলো এমন column, যা অন্য table-এর
key-কে reference করে। এর মাধ্যমে table-এর মধ্যে relationship তৈরি এবং
referential integrity বজায় রাখা যায়।

### 31. What is a database transaction?

**English:**

A database transaction is a group of operations treated as one logical
unit of work. A transaction should either complete successfully or be
rolled back if it fails, so partial changes are not left behind.
Transactions are commonly explained using the ACID properties:
Atomicity, Consistency, Isolation, and Durability. For example,
transferring money between two accounts should debit one account and
credit the other as one logical operation.

**বাংলা:**

Database transaction হলো একাধিক database operation-কে একটি logical unit
হিসেবে execute করার process। Transaction সফল হলে সব operation complete
হবে, আর failure হলে প্রয়োজন অনুযায়ী পরিবর্তন rollback করা হবে।
Transaction-এর গুরুত্বপূর্ণ বৈশিষ্ট্যগুলো ACID নামে পরিচিত: Atomicity,
Consistency, Isolation এবং Durability। যেমন এক account থেকে অন্য
account-এ টাকা পাঠানোর সময় debit ও credit operation একসাথে সম্পন্ন হওয়া
প্রয়োজন।

------------------------------------------------------------------------

## 7. Docker & Containerization

### 32. What is Docker?

**English:**

Docker is a containerization platform used to package applications and
their required dependencies into containers. A container provides an
isolated environment in which an application can run. This helps reduce
environment-related differences between development, testing, and
production systems. Docker makes it easier to build, distribute, and run
applications consistently.

**বাংলা:**

Docker হলো একটি containerization platform, যা application এবং তার
প্রয়োজনীয় dependencies একসাথে container-এর মধ্যে package করে। Container
application চালানোর জন্য একটি isolated environment দেয়। এতে development,
testing এবং production environment-এর মধ্যে পার্থক্যজনিত সমস্যা কমে। Docker
application build, distribute এবং consistentভাবে run করা সহজ করে।

### 33. Why did you use Docker in your HPC project?

**English:**

I used Docker to containerize the backend services of my HPC Lab
project. It helped provide a consistent environment for running the
services and their dependencies. Since the project uses multiple
services, containers made it easier to run and manage those services
separately. Docker also helps make the application environment more
consistent during development and deployment.

**বাংলা:**

আমার HPC Lab project-এর backend service-গুলো containerize করার জন্য Docker
ব্যবহার করেছি। এতে service এবং তাদের dependencies একই ধরনের environment-এ
run করা যায়। Project-এ একাধিক service থাকায় container ব্যবহার করে
service-গুলো আলাদাভাবে run ও manage করা সহজ হয়েছে। Development এবং
deployment-এর সময়ও consistent environment বজায় রাখতে Docker সাহায্য করে।

### 34. What is Docker Compose?

**English:**

Docker Compose is a tool for defining and running multi-container Docker
applications. It uses a YAML configuration file, commonly named
`compose.yaml` or `docker-compose.yml`, to describe services and their
settings. With a single command, developers can start or stop multiple
related containers. It is especially useful for applications that
require several services, such as a backend API and a database.

**বাংলা:**

Docker Compose হলো একাধিক Docker container define এবং run করার tool। এটি
YAML configuration file ব্যবহার করে service এবং তাদের settings নির্ধারণ
করে। একটি command ব্যবহার করে একাধিক related container একসাথে start বা
stop করা যায়। Backend API এবং database-এর মতো একাধিক service প্রয়োজন হয়
এমন application-এর জন্য এটি উপকারী।

------------------------------------------------------------------------

## 8. Other Projects

### 35. Explain your ProFast project.

**English:**

ProFast is a parcel delivery management application built using the MERN
stack. It supports different activities related to users, parcels,
riders, delivery status, payments, and tracking. Users can manage
parcel-related operations and follow the delivery progress. The
application helps organize the parcel delivery workflow in one system.

**বাংলা:**

ProFast হলো MERN stack ব্যবহার করে তৈরি একটি parcel delivery management
application। এখানে user, parcel, rider, delivery status, payment এবং
tracking-সংক্রান্ত কাজ করা যায়। User parcel-related operation manage করতে
পারে এবং delivery progress দেখতে পারে। একটি system-এর মধ্যে parcel
delivery workflow organize করাই এর মূল উদ্দেশ্য।

### 36. How does OTP verification work?

**English:**

OTP stands for One-Time Password and is a temporary code used to verify
a user or an action. The system generates a code and sends it to the
user's registered phone number or email address. The user submits the
received code, and the backend checks whether it matches the generated
code and is still valid. If the verification succeeds, the system allows
the related operation to continue.

**বাংলা:**

OTP-এর পূর্ণরূপ One-Time Password। এটি user বা কোনো নির্দিষ্ট action verify
করার জন্য ব্যবহৃত temporary code। System একটি code generate করে user-এর
registered phone number বা email-এ পাঠায়। User code submit করলে backend
সেটি সঠিক এবং valid আছে কি না যাচাই করে; verification সফল হলে পরবর্তী
operation চালু হয়।

### 37. How does parcel tracking work?

**English:**

Each parcel is assigned a unique tracking ID when it is created. The
system stores the parcel's information and updates its delivery status
as it moves through different stages. Users can use the tracking ID to
request the latest status of their parcel. The application retrieves the
updated information from the backend and displays it to the user.

**বাংলা:**

প্রতিটি parcel তৈরি হওয়ার সময় একটি unique tracking ID দেওয়া হয়। Parcel
delivery-এর বিভিন্ন stage অতিক্রম করার সাথে সাথে system তার delivery
status update করে। User tracking ID ব্যবহার করে parcel-এর সর্বশেষ status
জানতে পারে। Backend থেকে updated information নিয়ে application সেটি
user-কে দেখায়।

### 38. Explain your Book Store Pro project.

**English:**

Book Store Pro is an e-commerce application designed for browsing and
purchasing books online. Users can explore available books, add items to
a cart, and place orders. The application includes user authentication,
product management, cart and order management, and online payment
features. It provides a platform where customers can purchase books and
administrators can manage products.

**বাংলা:**

Book Store Pro হলো online-এ book browse এবং purchase করার জন্য তৈরি একটি
e-commerce application। User available book দেখতে পারে, cart-এ add করতে
পারে এবং order করতে পারে। এতে user authentication, product management,
cart ও order management এবং online payment feature রয়েছে। Customer book
purchase করতে পারে এবং administrator product manage করতে পারে।

### 39. How does SSLCommerz payment integration work?

**English:**

The payment process starts when the backend creates a payment session
with SSLCommerz using the required order and transaction information.
The user is then redirected to the payment gateway to complete the
payment. After the payment attempt, SSLCommerz sends the result to the
configured backend callback or notification endpoint. The backend
validates the payment result and updates the related order status.

**বাংলা:**

Payment process শুরু হয় যখন backend order ও transaction information ব্যবহার
করে SSLCommerz-এর সাথে payment session তৈরি করে। এরপর user payment
complete করার জন্য payment gateway-তে যায়। Payment attempt-এর পরে
SSLCommerz configured backend callback বা notification endpoint-এ result
পাঠায়। Backend payment result validate করে এবং সংশ্লিষ্ট order-এর status
update করে।

### 40. Why did you use React Query?

**English:**

I used React Query to manage server state in the frontend application.
It provides tools for fetching data, caching responses, and managing
loading and error states. It can also refetch data when configured
conditions are met, which helps keep the UI updated. As a result, I do
not need to manually manage every API-related state in the component.

**বাংলা:**

Frontend application-এ server state manage করার জন্য React Query ব্যবহার
করেছি। এটি API থেকে data fetch, response cache এবং loading ও error state
manage করতে সাহায্য করে। Configuration অনুযায়ী প্রয়োজন হলে এটি data আবার
fetch করতে পারে, ফলে UI updated রাখা সহজ হয়। এতে component-এর মধ্যে
প্রতিটি API-related state manually manage করতে হয় না।

------------------------------------------------------------------------

## 9. Internship & Software Development Process

### 41. Tell me about your internship at Sheba.xyz.

**English:**

I worked as a Software Development Intern at Sheba.xyz in a SaaS
environment. During my internship, I gained exposure to the Software
Development Life Cycle and the overall software development process. I
also worked with concepts such as requirement analysis, documentation,
and UI/UX. This experience helped me understand how software projects
are planned and managed in a professional environment.

**বাংলা:**

আমি Sheba.xyz-এ SaaS environment-এ Software Development Intern হিসেবে
কাজ করেছি। Internship চলাকালে Software Development Life Cycle এবং
software development process সম্পর্কে practical ধারণা পেয়েছি। এছাড়া
requirement analysis, documentation এবং UI/UX-এর মতো বিষয় নিয়ে কাজ
করেছি। এই experience professional environment-এ software project কীভাবে
plan ও manage করা হয় তা বুঝতে সাহায্য করেছে।

### 42. What exactly was your contribution?

**English:**

My contribution included understanding business requirements and
analyzing what the software needed to achieve. I prepared and worked
with documentation such as BRD, PRD, and SRS to organize requirements. I
also collaborated with the team and participated in software
development-related activities. These responsibilities helped me
understand the connection between business needs and technical
implementation.

**বাংলা:**

আমার কাজের মধ্যে business requirement বোঝা এবং software-এর প্রয়োজনীয়তা
analyze করা অন্তর্ভুক্ত ছিল। Requirement organize করার জন্য BRD, PRD এবং
SRS-এর মতো documentation নিয়ে কাজ করেছি। এছাড়া team-এর সাথে
collaboration করেছি এবং software development-related activity-তে অংশ
নিয়েছি। এর মাধ্যমে business requirement ও technical implementation-এর
মধ্যে সম্পর্ক বুঝতে পেরেছি।

### 43. What are BRD, PRD, and SRS?

**English:**

BRD stands for Business Requirements Document and describes the business
goals and needs of a project. PRD stands for Product Requirements
Document and explains the product's features, behavior, and expected
user experience. SRS stands for Software Requirements Specification and
describes the software's functional and non-functional requirements in
detail. These documents help stakeholders and developers maintain a
shared understanding of the project.

**বাংলা:**

BRD-এর পূর্ণরূপ Business Requirements Document, যেখানে project-এর business
goal ও প্রয়োজনীয়তা লেখা থাকে। PRD-এর পূর্ণরূপ Product Requirements Document,
যেখানে product-এর feature, behavior এবং expected user experience বর্ণনা
করা হয়। SRS-এর পূর্ণরূপ Software Requirements Specification, যেখানে
software-এর functional ও non-functional requirement বিস্তারিতভাবে লেখা
হয়। এই document-গুলো stakeholder এবং developer-দের মধ্যে project সম্পর্কে
একই ধারণা তৈরি করতে সাহায্য করে।

### 44. What is SDLC?

**English:**

SDLC stands for Software Development Life Cycle. It is a structured
process used to plan, develop, test, deploy, and maintain software.
Common stages include planning, requirement analysis, design,
development, testing, deployment, and maintenance. Following SDLC helps
teams organize their work and manage software development
systematically.

**বাংলা:**

SDLC-এর পূর্ণরূপ Software Development Life Cycle। এটি software plan,
develop, test, deploy এবং maintain করার একটি structured process। এর
common stage হলো planning, requirement analysis, design, development,
testing, deployment এবং maintenance। SDLC follow করলে software
development-এর কাজ systematicভাবে organize ও manage করা যায়।

------------------------------------------------------------------------

## 10. Git & Version Control

### 45. How do you work with Git?

**English:**

I use Git as a version control system to track code changes and support
collaboration. I usually create a separate branch when working on a new
feature or bug fix. After making changes, I review and commit them with
meaningful commit messages, then push the branch to the remote
repository. I can create a pull request so that the changes can be
reviewed before merging.

**বাংলা:**

Code change track এবং team collaboration-এর জন্য Git version control
system হিসেবে ব্যবহার করি। নতুন feature বা bug fix নিয়ে কাজ করার সময়
সাধারণত আলাদা branch তৈরি করি। কাজ শেষ হলে পরিবর্তন review করে meaningful
commit message দিয়ে commit করি এবং remote repository-তে push করি। এরপর
merge করার আগে code review-এর জন্য pull request তৈরি করতে পারি।

### 46. What is the difference between Git Merge and Rebase?

**English:**

Git merge combines the changes from one branch into another branch. It
can create a merge commit that preserves the history of how the branches
came together. Git rebase moves commits onto a new base commit and
creates a more linear project history. Both are used to integrate
changes, but they organize commit history differently.

**বাংলা:**

Git merge একটি branch-এর পরিবর্তন অন্য branch-এর সাথে combine করে। Merge
করার সময় merge commit তৈরি হতে পারে, যা branch-গুলোর integration history
ধরে রাখে। Git rebase commit-গুলোকে নতুন base commit-এর উপর পুনরায় বসিয়ে
তুলনামূলক linear history তৈরি করে। দুটিই branch-এর পরিবর্তন integrate করতে
ব্যবহৃত হয়, তবে commit history আলাদাভাবে organize করে।

### 47. What is a Pull Request?

**English:**

A pull request is a request to merge changes from one branch into
another branch in a shared repository. It gives team members an
opportunity to review the code before it becomes part of the target
branch. Reviewers can discuss the implementation, suggest improvements,
and request changes. After the required checks and approvals, the
changes can be merged.

**বাংলা:**

Pull Request হলো shared repository-তে একটি branch-এর পরিবর্তন অন্য
branch-এ merge করার request। এর মাধ্যমে target branch-এ code যুক্ত হওয়ার
আগে team member-রা code review করতে পারে। Reviewer-রা implementation
নিয়ে আলোচনা, improvement suggestion এবং change request দিতে পারে।
প্রয়োজনীয় check ও approval সম্পন্ন হলে code merge করা যায়।

### 48. What is a Git branch?

**English:**

A branch is an independent line of development in Git. It allows
developers to work on a feature or bug fix without directly changing the
main branch. Multiple developers can work on separate branches and
integrate their changes later. This makes collaboration and code
management safer and more organized.

**বাংলা:**

Git branch হলো development-এর একটি independent line। এর মাধ্যমে developer
সরাসরি main branch পরিবর্তন না করে আলাদা branch-এ feature বা bug fix নিয়ে
কাজ করতে পারে। একাধিক developer আলাদা branch-এ কাজ করে পরে তাদের পরিবর্তন
integrate করতে পারে। এতে team collaboration এবং code management আরও
organized হয়।

------------------------------------------------------------------------

## 11. Object-Oriented Programming

### 49. Explain the four main principles of OOP.

**English:**

The four main principles of Object-Oriented Programming are
Encapsulation, Abstraction, Inheritance, and Polymorphism. Encapsulation
keeps data and related methods together while controlling access to
internal data. Abstraction hides unnecessary implementation details, and
Inheritance allows a class to reuse properties and behaviors from
another class. Polymorphism allows the same interface or method call to
produce different behavior depending on the object.

**বাংলা:**

Object-Oriented Programming-এর চারটি মূল principle হলো Encapsulation,
Abstraction, Inheritance এবং Polymorphism। Encapsulation data ও related
method একসাথে রাখে এবং internal data access control করে। Abstraction
অপ্রয়োজনীয় implementation detail hide করে, আর Inheritance একটি class-কে
অন্য class-এর property ও behavior reuse করতে সাহায্য করে। Polymorphism-এর
মাধ্যমে একই interface বা method call বিভিন্ন object-এর ক্ষেত্রে ভিন্ন
behavior দেখাতে পারে।

  -----------------------------------------------------------------------
  Principle               Meaning                 Simple Explanation
  ----------------------- ----------------------- -----------------------
  Encapsulation           Data hiding and         Data ও method একসাথে
                          protection              রাখা এবং access control
                                                  করা

  Abstraction             Hiding implementation   প্রয়োজনীয় বিষয় দেখানো,
                          details                 internal complexity
                                                  hide করা

  Inheritance             Reusing properties and  Parent class-এর feature
                          behavior                child class-এ reuse করা

  Polymorphism            One interface,          একই method বিভিন্নভাবে
                          different behavior      কাজ করতে পারে
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 12. Computer Science Fundamentals

### 50. What is the difference between Stack and Heap memory?

**English:**

Stack and Heap are two areas of memory used by programs for different
purposes. The stack commonly stores function call information and local
variables, and its memory is typically managed automatically as
functions are called and return. The heap is used for dynamically
allocated objects and data whose lifetime may extend beyond a single
function call. The exact allocation and cleanup behavior depends on the
programming language and its runtime.

**বাংলা:**

Stack এবং Heap হলো program-এর memory-এর দুটি আলাদা area, যেগুলো ভিন্ন কাজে
ব্যবহৃত হয়। Stack-এ সাধারণত function call-এর information এবং local
variable রাখা হয়; function call ও return-এর সাথে এর memory সাধারণত
automatically manage হয়। Heap-এ dynamically allocated object ও data রাখা
হয়, যেগুলোর lifetime একটি function-এর বাইরেও থাকতে পারে। Memory
allocation ও cleanup-এর সঠিক নিয়ম programming language এবং runtime-এর
উপর নির্ভর করে।

------------------------------------------------------------------------

## Interview Preparation Tips

-   Understand the concept before memorizing an answer.
-   Try to explain each topic in your own words using simple English.
-   Connect theoretical answers with examples from your own projects.
-   For project-related questions, explain the problem, your
    responsibility, the technologies used, and the result.
-   If you do not know an answer, be honest and explain what you
    understand instead of guessing.
-   Practice speaking each answer aloud so that you can explain it
    clearly during a viva or technical interview.
