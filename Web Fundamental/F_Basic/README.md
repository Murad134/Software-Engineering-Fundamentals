# Software Engineering Viva & Interview Preparation

A collection of 50+ important Software Engineering Viva and Interview Questions with concise English answers and Bangla explanations.

This repository is designed for **Entry-Level Software Engineers, Junior Backend Developers, and Full-Stack Developer Candidates** to prepare for technical interviews and project discussions.

---

## Table of Contents

1. [Personal Introduction](#1-personal-introduction)
2. [HPC Lab Project & Microservices](#2-hpc-lab-project--microservices)
3. [Authentication & Authorization](#3-authentication--authorization)
4. [API & Backend Fundamentals](#4-api--backend-fundamentals)
5. [React Fundamentals](#5-react-fundamentals)
6. [Database Fundamentals](#6-database-fundamentals)
7. [Docker & Containerization](#7-docker--containerization)
8. [Other Projects](#8-other-projects)
9. [Internship & Software Development Process](#9-internship--software-development-process)
10. [Git & Version Control](#10-git--version-control)
11. [Object-Oriented Programming](#11-object-oriented-programming)
12. [Computer Science Fundamentals](#12-computer-science-fundamentals)
13. [Top 10 Most Important Viva Questions](#top-10-most-important-viva-questions)

---

## 1. Personal Introduction

### 1. Tell me about yourself.

**English:**

I'm Md Murad Hosen, a CSE graduate with a strong interest in software engineering and full-stack development. I have experience with React, Node.js, Express, MongoDB, Firebase, and REST APIs.

**বাংলা:**

আমি CSE graduate এবং Software Engineering ও Full-Stack Development-এ interested। React, Node.js, Express, MongoDB, Firebase এবং REST API নিয়ে কাজ করেছি।

---

## 2. HPC Lab Project & Microservices

### 2. Explain your HPC Lab project.

**English:**

My HPC Lab is a web-based research lab management system built with MERN. It manages departments, researchers, publications, students, projects, and lab information with an admin panel and role-based access.

**বাংলা:**

এটি একটি Research Lab Management System, যেখানে department, researcher, publication, student ও project manage করা যায়। Admin panel এবং role-based access আছে।

### 3. Why did you use microservices?

**English:**

I used microservices to separate the application into independent services such as authentication, academic, research, and content services. This makes the system easier to maintain, scale, and deploy independently.

**বাংলা:**

বড় application-কে ছোট independent service-এ ভাগ করার জন্য microservices ব্যবহার করেছি। এতে আলাদা service সহজে maintain, scale এবং deploy করা যায়।

### 4. What is a microservice?

**English:**

A microservice is a small, independent service that handles a specific business responsibility. Multiple services communicate with each other through APIs.

**বাংলা:**

Microservice হলো application-এর ছোট independent অংশ, যেখানে প্রতিটি service নির্দিষ্ট একটি কাজ করে এবং API-এর মাধ্যমে communication করে।

### 5. What is an API Gateway?

**English:**

An API Gateway is the single entry point between the client and backend services. It receives requests and forwards them to the appropriate microservice.

**বাংলা:**

API Gateway হলো client এবং backend services-এর মাঝখানের single entry point। এটি request নিয়ে সঠিক service-এ forward করে।

### 6. How does your API Gateway communicate with services?

**English:**

The frontend sends requests to the API Gateway, and the gateway uses HTTP requests to communicate with the appropriate service. For example, `/users` goes to the Auth Service.

**বাংলা:**

Frontend প্রথমে Gateway-তে request পাঠায়। Gateway route দেখে HTTP request-এর মাধ্যমে Auth, Academic, Research বা Content Service-এ request forward করে।

---

## 3. Authentication & Authorization

### 7. What is JWT?

**English:**

JWT stands for JSON Web Token. It is a compact token used to securely transfer information and commonly used for authentication.

**বাংলা:**

JWT হলো একটি token-based authentication mechanism। Login করার পরে server/client এই token ব্যবহার করে user-এর identity verify করে।

### 8. How does JWT authentication work?

**English:**

After login, the server generates a JWT and sends it to the client. The client sends the token with future requests, and the server verifies it before allowing access.

**বাংলা:**

Login-এর পরে server JWT দেয়। পরবর্তী request-এ client token পাঠায় এবং server token verify করে user-কে access দেয়।

### 9. Authentication vs Authorization?

**English:**

Authentication means **who you are**, while authorization means **what you are allowed to do**. Login is authentication; checking whether you are an admin is authorization.

**বাংলা:**

Authentication মানে "আপনি কে?" আর Authorization মানে "আপনি কী করতে পারবেন?" Login হলো authentication, আর admin permission হলো authorization।

### 10. What is RBAC?

**English:**

RBAC stands for Role-Based Access Control. Instead of assigning permissions individually, permissions are assigned based on user roles.

**বাংলা:**

RBAC-এ user-এর role অনুযায়ী permission দেওয়া হয়। যেমন Admin edit করতে পারে, কিন্তু normal user শুধু view করতে পারে।

### 11. Explain your 3-tier RBAC.

**English:**

My system has three roles: **User, Admin, and Super Admin**. User has read access, Admin can manage content, and Super Admin has higher-level administrative control including admin management.

**বাংলা:**

আমার system-এ User, Admin এবং Super Admin—এই তিনটি role আছে। User view করে, Admin CRUD করতে পারে, আর Super Admin-এর highest administrative permission থাকে।

### 12. Why did you use separate databases for microservices?

**English:**

Each service owns its own data, which reduces dependency between services. It also allows services to scale, maintain, and change independently.

**বাংলা:**

প্রতিটি service-এর data আলাদা রাখলে serviceগুলোর dependency কমে যায়। ফলে independently scale ও maintain করা সহজ হয়।

---

## 4. API & Backend Fundamentals

### 13. What is REST API?

**English:**

REST is an architectural style for building web APIs using HTTP methods and resources. It is commonly used for communication between frontend and backend.

**বাংলা:**

REST API HTTP protocol এবং resource-based architecture ব্যবহার করে client ও server-এর মধ্যে communication করে।

### 14. GET vs POST vs PUT vs PATCH vs DELETE?

**English:**

- **GET:** Retrieves data.
- **POST:** Creates data.
- **PUT:** Replaces a resource.
- **PATCH:** Partially updates a resource.
- **DELETE:** Removes a resource.

**বাংলা:**

- GET = Data নেওয়া।
- POST = Data তৈরি করা।
- PUT = পুরো resource update করা।
- PATCH = আংশিক update করা।
- DELETE = Data delete করা।

### 15. What are HTTP status codes?

**English:**

HTTP status codes indicate the result of a request.

- **200:** OK
- **201:** Created
- **400:** Bad Request
- **401:** Unauthorized
- **403:** Forbidden
- **404:** Not Found
- **500:** Internal Server Error

shortCut -> (OCBUFNI) - 0,1,0,1,3,4,0 

**বাংলা:**

Status code request-এর result বোঝায়। যেমন 200 success, 201 created, 401 authentication problem, 403 permission problem এবং 404 resource not found।

### 16. What is middleware in Express?

**English:**

Middleware is a function that runs between the incoming request and the final response. It can handle authentication, logging, validation, and error handling.

**বাংলা:**

Middleware request এবং response-এর মাঝখানে কাজ করে। Authentication, validation, logging এবং error handling-এর জন্য এটি ব্যবহার করা হয়।

### 17. How does Express request-response flow work?

**English:**

A request enters Express and passes through middleware one by one. Then it reaches the route/controller, which processes the request and sends a response.

**বাংলা:**

Request প্রথমে middleware-এর মধ্য দিয়ে যায়, তারপর route/controller-এ পৌঁছায়। Controller কাজ শেষ করে response পাঠায়।

### 18. What is Node.js?

**English:**

Node.js is a JavaScript runtime built on Chrome's V8 engine. It allows us to run JavaScript outside the browser, especially for backend development.

**বাংলা:**

Node.js হলো V8 engine-এর উপর তৈরি JavaScript runtime। এর মাধ্যমে browser-এর বাইরে JavaScript দিয়ে backend তৈরি করা যায়।

### 19. Why is Node.js used for backend development?

**English:**

Node.js is lightweight, fast for I/O operations, and uses non-blocking asynchronous processing. It is also convenient because frontend and backend can use JavaScript.

**বাংলা:**

Node.js I/O-based application-এর জন্য efficient এবং asynchronous। Frontend ও backend দুটোতেই JavaScript ব্যবহার করা যায়—এটাও বড় সুবিধা।

---

## 5. React Fundamentals

### 20. What is React?

**English:**

React is a JavaScript library for building user interfaces. It uses reusable components to create dynamic and maintainable web applications.

**বাংলা:**

React হলো UI তৈরির JavaScript library। এটি reusable component ব্যবহার করে application development সহজ করে।

### 21. Props vs State?

**English:**

Props are data passed from a parent component to a child component. State is internal data managed by a component and can change over time.

**বাংলা:**

Props parent থেকে child-এ data পাঠায় এবং সাধারণত read-only। State component-এর নিজস্ব data, যা change হতে পারে।

### 22. What is `useState`?

**English:**

`useState` is a React Hook used to create and manage state inside a functional component.

**বাংলা:**

`useState` functional component-এর ভিতরে state তৈরি এবং update করার জন্য ব্যবহার করা হয়।

### 23. What is `useEffect`?

**English:**

`useEffect` is a React Hook used for side effects such as API calls, subscriptions, or updating external systems.

**বাংলা:**

`useEffect` API call, data fetching বা অন্য side effect handle করার জন্য ব্যবহার করা হয়।

### 24. What is a component in React?

**English:**

A component is a reusable building block of a React application. It contains UI logic and can receive data through props.

**বাংলা:**

Component হলো React application-এর reusable building block। যেমন Navbar, Footer, LoginForm আলাদা component হতে পারে।

### 25. What is React Virtual DOM?

**English:**

Virtual DOM is a lightweight representation of the real DOM. React compares changes in its rendered UI representation and updates the necessary parts of the real DOM.

**বাংলা:**

Virtual DOM হলো real DOM-এর lightweight representation। React change detect করে প্রয়োজনীয় অংশটুকুই update করে।

---

## 6. Database Fundamentals

### 26. What is MongoDB?

**English:**

MongoDB is a NoSQL document-oriented database. It stores data in flexible JSON-like BSON documents instead of traditional rows and tables.

**বাংলা:**

MongoDB একটি NoSQL database, যেখানে data table-row এর পরিবর্তে document আকারে store হয়।

### 27. MongoDB vs SQL?

**English:**

SQL databases use structured tables and relationships, while MongoDB uses flexible documents and collections. SQL is strong for relational data, while MongoDB is flexible for rapidly changing structures.

**বাংলা:**

SQL-এ table ও relationship-based structure থাকে। MongoDB document-based এবং বেশি flexible।

### 28. What is a database index?

**English:**

An index is a data structure that improves the speed of database queries. However, indexes require additional storage and can slightly slow down write operations.

**বাংলা:**

Index query দ্রুত করার জন্য ব্যবহার হয়। তবে এটি extra storage নেয় এবং write operation কিছুটা slower করতে পারে।

### 29. What is normalization?

**English:**

Normalization is the process of organizing database data to reduce redundancy and improve data consistency.

**বাংলা:**

Normalization-এর মাধ্যমে duplicate data কমানো এবং data consistency বাড়ানো হয়।

### 30. What is a primary key / foreign key?

**English:**

A primary key uniquely identifies a record in a table. A foreign key references a key from another table to create a relationship.

**বাংলা:**

Primary key একটি record-কে uniquely identify করে। Foreign key অন্য table-এর record-এর সাথে relationship তৈরি করে।

### 31. What is a transaction?

**English:**

A transaction is a group of database operations treated as one logical unit. Either all operations succeed or the changes are rolled back.

**বাংলা:**

Transaction-এ একাধিক database operation একসাথে একটি unit হিসেবে কাজ করে। সব সফল হবে, না হলে rollback হবে।

---

## 7. Docker & Containerization

### 32. What is Docker?

**English:**

Docker is a containerization platform that packages an application with its dependencies into a container. This makes the application environment consistent across systems.

**বাংলা:**

Docker application এবং তার dependencies একসাথে container-এর মধ্যে package করে। ফলে different machine-এ একই environment পাওয়া যায়।

### 33. Why did you use Docker in your HPC project?

**English:**

I used Docker to containerize the backend services and make the development and deployment environment consistent. It also makes running multiple services easier.

**বাংলা:**

Microservices এবং তাদের environment সহজে manage ও deploy করার জন্য Docker ব্যবহার করেছি। এতে সব service একই ধরনের environment-এ চলে।

### 34. What is Docker Compose?

**English:**

Docker Compose is a tool for defining and running multiple Docker containers using a configuration file. It is useful for multi-service applications.

**বাংলা:**

Docker Compose দিয়ে একটি configuration file-এর মাধ্যমে একাধিক container/service একসাথে run ও manage করা যায়।

---

## 8. Other Projects

### 35. Explain your ProFast project.

**English:**

ProFast is a parcel delivery management application built with the MERN stack. It manages users, parcels, riders, delivery status, payments, and tracking.

**বাংলা:**

ProFast একটি parcel delivery management system। এখানে user, parcel, rider, delivery status, payment এবং tracking manage করা যায়।

### 36. How does OTP verification work?

**English:**

The system generates a one-time code and sends it to the user's phone or email. The user submits the code, and the server verifies it before completing the operation.

**বাংলা:**

System একটি one-time code generate করে user-এর phone/email-এ পাঠায়। User code দিলে server সেটি verify করে।

### 37. How does parcel tracking work?

**English:**

Each parcel has a unique tracking ID. Whenever its delivery status changes, the system updates the parcel record, allowing the user to see the current status.

**বাংলা:**

প্রতিটি parcel-এর unique tracking ID থাকে। Delivery status পরিবর্তন হলে database update হয় এবং user current status দেখতে পারে।

### 38. Explain your Book Store Pro project.

**English:**

Book Store Pro is an e-commerce application for browsing and purchasing books. It includes product management, user authentication, cart/order management, and online payment.

**বাংলা:**

এটি একটি online book-selling application। User book browse, cart, order এবং payment করতে পারে এবং admin product manage করতে পারে।

### 39. How does SSLCommerz payment integration work?

**English:**

The backend creates a payment session with SSLCommerz and redirects the user to the payment gateway. After payment, SSLCommerz sends the result back to the backend, which validates the payment and updates the order.

**বাংলা:**

Backend SSLCommerz-এর মাধ্যমে payment session তৈরি করে এবং user payment gateway-তে যায়। Payment-এর পরে callback-এর মাধ্যমে result আসে। Backend payment validate করে order status update করে।

### 40. Why did you use React Query?

**English:**

I used React Query for server-state management, API fetching, caching, loading states, and automatic refetching. It reduces the need to manually manage API state.

**বাংলা:**

React Query API data fetching, caching, loading/error state এবং refetching সহজ করে। ফলে manually অনেক state manage করতে হয় না।

---

## 9. Internship & Software Development Process

### 41. Tell me about your internship at Sheba.xyz.

**English:**

I worked as a Software Development Intern at Sheba.xyz in a SaaS environment. I gained practical experience in SDLC, requirement analysis, documentation, UI/UX, and software development processes.

**বাংলা:**

Sheba.xyz-এ Software Development Intern হিসেবে কাজ করেছি। সেখানে SaaS environment, SDLC, requirement analysis, documentation এবং software development process সম্পর্কে practical experience পেয়েছি।

### 42. What exactly was your contribution?

**English:**

My contribution included requirement analysis, understanding business requirements, preparing documentation such as BRD, PRD and SRS, and collaborating with the team on software development activities.

**বাংলা:**

আমি requirement analysis, business requirement বোঝা, BRD/PRD/SRS documentation এবং development team-এর সাথে collaboration করেছি।

### 43. What are BRD, PRD and SRS?

**English:**

- **BRD:** Describes business requirements.
- **PRD:** Describes product requirements and features.
- **SRS:** Describes detailed software requirements and system behavior.

**বাংলা:**

- BRD = Business কী চায়।
- PRD = Product কী করবে।
- SRS = Software কীভাবে কাজ করবে তার detailed requirements।

### 44. What is SDLC?

**English:**

SDLC stands for Software Development Life Cycle. Its common stages are planning, requirement analysis, design, development, testing, deployment, and maintenance.

**বাংলা:**

SDLC হলো software development-এর complete lifecycle—planning থেকে শুরু করে requirement, development, testing, deployment এবং maintenance পর্যন্ত।

---

## 10. Git & Version Control

### 45. How do you work with Git?

**English:**

I use Git for version control and collaboration. My common workflow is creating a branch, making commits, pushing changes, and creating a pull request.

**বাংলা:**

Git দিয়ে code version control এবং team collaboration করি। সাধারণত branch তৈরি করে কাজ করি, commit/push করি এবং পরে pull request তৈরি করি।

### 46. Git merge vs rebase?

**English:**

Merge combines two branches and usually creates a merge commit. Rebase moves commits onto a new base and creates a cleaner linear history.

**বাংলা:**

Merge দুই branch combine করে এবং merge commit তৈরি হতে পারে। Rebase commit-গুলোকে নতুন base-এর উপর বসিয়ে cleaner history তৈরি করে।

### 47. What is a pull request?

**English:**

A pull request is a request to merge changes from one branch into another. It allows code review, discussion, testing, and approval before merging.

**বাংলা:**

Pull Request হলো এক branch-এর code অন্য branch-এ merge করার request। Merge করার আগে code review ও testing করা যায়।

### 48. What is a branch?

**English:**

A branch is an independent line of development in Git. It allows developers to work on features or fixes without directly affecting the main branch.

**বাংলা:**

Branch হলো Git-এর আলাদা development line। এতে main code নষ্ট না করে নতুন feature বা bug fix নিয়ে কাজ করা যায়।

---

## 11. Object-Oriented Programming

### 49. Explain OOP principles.

**English:**

The four main OOP principles are **Encapsulation, Abstraction, Inheritance, and Polymorphism**. They help organize code into reusable, maintainable, and flexible objects.

**বাংলা:**

OOP-এর চারটি মূল principle হলো Encapsulation, Abstraction, Inheritance এবং Polymorphism। এগুলো code reusable ও maintainable করতে সাহায্য করে।

**Quick Memory:**

| Principle | Meaning |
|---|---|
| Encapsulation | Data hide/protect |
| Abstraction | Complexity hide |
| Inheritance | Reuse properties and behavior |
| Polymorphism | Same interface, different behavior |

---

## 12. Computer Science Fundamentals

### 50. What is the difference between Stack and Heap?

**English:**

Stack stores function calls and local variables and is generally faster with automatic memory management. Heap stores dynamically allocated data and is managed according to the language/runtime.

**বাংলা:**

Stack-এ সাধারণত function call ও local variables থাকে এবং এটি দ্রুত। Heap-এ dynamically allocated data থাকে এবং memory management runtime/language অনুযায়ী হয়।

---