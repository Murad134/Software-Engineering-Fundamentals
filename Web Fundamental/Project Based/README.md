# Software Engineering Viva & Interview Preparation

# Project-Based Technical Interview Questions

This section covers project-related technical questions and answers for Entry-Level Software Engineer and Junior Backend Developer interviews.

The focus is on explaining real-world projects, architectural decisions, technologies, business logic, and technical challenges.

## Table of Contents

1. [HPC Lab — Most Important Project](#1-hpc-lab--most-important-project)
2. [HPC Lab Architecture & Microservices](#2-hpc-lab-architecture--microservices)
3. [HPC Lab Technical Follow-up Questions](#3-hpc-lab-technical-follow-up-questions)
4. [ProFast — Parcel Delivery Management System](#4-profast--parcel-delivery-management-system)
5. [Top 10 Most Important Project Viva Questions](#5-top-10-most-important-project-viva-questions)

---

# 1. HPC Lab — Most Important Project

## Project Overview

### 193. What is your HPC Lab project?

**English:**

My HPC Lab is a web-based lab management and research information platform. It manages researchers, departments, teams, publications, student projects, and other lab information.

**বাংলা:**

এটি একটি web-based lab management system, যেখানে lab-এর researchers, departments, teams, publications এবং student projects manage করা যায়।

### 194. Why did you build it?

**English:**

I built it to organize the lab's research and academic information in one centralized platform. It also reduces the dependency on manually maintaining scattered information.

**বাংলা:**

Lab-এর সব academic ও research information এক জায়গায় manage করার জন্য projectটি তৈরি করেছি। এতে scattered বা manually managed information-এর সমস্যা কমে।

### 195. What problem does it solve?

**English:**

It solves the problem of managing lab information, publications, research teams, and student projects through separate or manual systems. It provides a centralized and structured platform.

**বাংলা:**

আগে information আলাদা আলাদা জায়গায় manage করার সমস্যা ছিল। এই system সব information centralized এবং structured করে।

### 196. Who are the users?

**English:**

There are mainly two types of users: visitors and administrators. Visitors can view public lab information, while administrators can manage the content through the admin panel.

**বাংলা:**

মূলত visitor এবং administrator—এই দুই ধরনের user আছে। Visitor information দেখতে পারে, আর admin system-এর content manage করতে পারে।

### 197. What are the main features?

**English:**

The main features include lab information, research interests, departments, teams, publications, student projects, members, contact information, and an admin panel for CRUD operations.

**বাংলা:**

Main features হলো lab information, research, departments, teams, publications, projects, members, contact এবং admin CRUD operations।

### 198. What was your role?

**English:**

I was mainly responsible for the system design, frontend and backend development, database integration, authentication, API development, and deployment-related tasks.

**বাংলা:**

আমি frontend, backend, database, authentication, API development এবং deployment-এর গুরুত্বপূর্ণ অংশগুলোতে কাজ করেছি।

### 199. What technologies did you use?

**English:**

I used React.js and Tailwind CSS for the frontend, Node.js and Express.js for the backend, and MongoDB for the database. I also used Firebase Authentication and other supporting tools.

**বাংলা:**

Frontend-এ React ও Tailwind, backend-এ Node.js ও Express এবং database হিসেবে MongoDB ব্যবহার করেছি। Authentication-এর জন্য Firebase ব্যবহার করেছি।

### 200. Why did you choose React?

**English:**

I chose React because it provides reusable components and efficient UI updates. It is also suitable for building interactive single-page applications.

**বাংলা:**

React-এর reusable component এবং efficient UI update সুবিধার কারণে এটি ব্যবহার করেছি। Interactive SPA তৈরির জন্যও React ভালো।

### 201. Why Node.js?

**English:**

Node.js is lightweight and uses an event-driven, non-blocking architecture. It works well for API-based applications and allows me to use JavaScript across the stack.

**বাংলা:**

Node.js lightweight এবং non-blocking হওয়ায় API-based application-এর জন্য ভালো। একই JavaScript ecosystem frontend ও backend-এ ব্যবহার করা যায়।

### 202. Why MongoDB?

**English:**

MongoDB is flexible and document-oriented, which fits well with our dynamic lab data. It also integrates naturally with Node.js applications.

**বাংলা:**

Lab-এর data structure কিছুটা flexible হওয়ায় MongoDB-এর document-based model ভালো fit করেছে। Node.js-এর সাথেও এটি সহজে integrate করা যায়।

---

# 2. HPC Lab Architecture & Microservices

### 203. Why microservices?

**English:**

I introduced microservices to separate major business responsibilities into independent services. This improves service isolation, independent deployment, and scalability.

**বাংলা:**

Different business functionality আলাদা service-এ ভাগ করার জন্য microservices ব্যবহার করেছি। এতে service isolation, independent deployment এবং scaling সহজ হয়।

### 204. What is Microservices Architecture?

**English:**

Microservices architecture divides an application into small, independent services. Each service handles a specific business responsibility and can be developed and deployed independently.

**বাংলা:**

একটি বড় application-কে ছোট ছোট independent service-এ ভাগ করাই microservices architecture। প্রতিটি service নির্দিষ্ট business responsibility handle করে।

### 205. Microservices vs Monolithic Architecture?

**English:**

In a monolith, most functionality exists inside one application and is deployed together. In microservices, functionality is separated into independent services that can be deployed and scaled separately.

**বাংলা:**

Monolithic system-এ সব functionality এক application-এর মধ্যে থাকে। Microservices-এ functionality আলাদা service-এ ভাগ থাকে এবং আলাদাভাবে deploy বা scale করা যায়।

### 206. What services did you create?

**English:**

I separated the backend into an API Gateway, Auth Service, Content Service, Academic Service, Research Service, and Dashboard Service.

**বাংলা:**

আমার system-এ API Gateway-এর পাশাপাশি Auth, Content, Academic, Research এবং Dashboard Service ছিল।

### 207. What does Auth Service do?

**English:**

The Auth Service handles user-related operations, authentication-related information, roles, and authorization data. It also manages user access based on their roles.

**বাংলা:**

Auth Service user information, authentication এবং role-related operations handle করে। এটি user-এর access control-এর জন্যও গুরুত্বপূর্ণ।

### 208. What does Content Service do?

**English:**

The Content Service manages general lab information such as home content, lab information, professor information, images, footer, and contact-related content.

**বাংলা:**

Content Service lab-এর general content যেমন Home, About Lab, professor information, images, footer ইত্যাদি manage করে।

### 209. What does Academic Service do?

**English:**

The Academic Service manages departments, teams, student projects, thesis, and other academic information.

**বাংলা:**

Academic Service departments, teams এবং student projects/thesis-এর মতো academic data manage করে।

### 210. What does Research Service do?

**English:**

The Research Service manages research-related publications such as journals, conferences, and books.

**বাংলা:**

Research Service journals, conferences এবং books-এর মতো publication-related information manage করে।

### 211. What does Dashboard Service do?

**English:**

The Dashboard Service provides aggregated information required by the admin dashboard, such as counts and summary statistics from different parts of the system.

**বাংলা:**

Dashboard Service বিভিন্ন service-এর data থেকে প্রয়োজনীয় count এবং summary information নিয়ে admin dashboard-এ দেখায়।

### 212. What is API Gateway?

**English:**

An API Gateway is the single entry point between the frontend and backend services. It receives client requests and routes them to the appropriate microservice.

**বাংলা:**

API Gateway হলো frontend এবং backend services-এর মাঝের single entry point। এটি request গ্রহণ করে সঠিক service-এ পাঠায়।

### 213. Why did you introduce API Gateway?

**English:**

Without a gateway, the frontend would need to communicate directly with multiple services. The gateway simplifies client communication and centralizes routing, authentication, and error handling.

**বাংলা:**

Gateway না থাকলে frontend-কে অনেকগুলো service-এর সাথে directly communicate করতে হতো। Gateway routing, authentication এবং error handling centralized করে।

### 214. How does a request flow through your system?

**English:**

The frontend sends a request to the API Gateway. The gateway validates the request and routes it to the appropriate service, which processes it and sends the response back through the gateway.

**বাংলা:**

Frontend → API Gateway → appropriate microservice → database → response → API Gateway → frontend—এই flow-এ request যায়।

**Remember:**

`Frontend → Gateway → Service → Database → Service → Gateway → Frontend`

### 215. How does authentication work across services?

**English:**

The user authenticates through the authentication system and receives an identity token. The token is sent with requests, and the gateway or service verifies it before allowing protected operations.

**বাংলা:**

User authenticate করার পর token পায়। Protected request-এর সাথে token পাঠানো হয় এবং gateway/service token verify করে access দেয়।

### 216. How does authorization work across services?

**English:**

After authentication, the user's role is checked to determine what operations they are allowed to perform. For example, admin operations are restricted to users with the required role.

**বাংলা:**

Authentication-এর পরে user-এর role check করা হয়। যেমন admin-only operation শুধু authorized admin user করতে পারে।

### 217. Why separate databases?

**English:**

Database isolation reduces coupling between services. Each service can manage its own data and scale or modify its database independently.

**বাংলা:**

Separate database/service data isolation বাড়ায় এবং coupling কমায়। ফলে প্রতিটি service নিজের data independently manage ও scale করতে পারে।

> **Important:** যদি interviewer জিজ্ঞেস করে, "তুমি কি প্রতিটি service-এ সত্যিই আলাদা MongoDB database ব্যবহার করেছ?" — তোমার actual implementation অনুযায়ী উত্তর দেবে। Design আর implementation এক জিনিস নয়।

### 218. How do services communicate?

**English:**

The frontend communicates with the API Gateway, and the gateway forwards requests to the appropriate service through HTTP-based APIs.

**বাংলা:**

Frontend মূলত API Gateway-এর সাথে communicate করে এবং Gateway HTTP API-এর মাধ্যমে appropriate microservice-এ request forward করে।

---

# 3. HPC Lab Technical Follow-up Questions

### 219. What happens if one service is down?

**English:**

Only the functionality depending on that service may become unavailable, while other independent services can continue running. This is one advantage of service isolation.

**বাংলা:**

একটি service down হলে মূলত সেই service-এর dependent functionality affected হবে। অন্য independent services চালু থাকতে পারে।

### 220. How did Docker help?

**English:**

Docker helped me package each service with its dependencies into isolated containers. This makes the development and deployment environment more consistent.

**বাংলা:**

Docker প্রতিটি service ও তার dependencies-কে isolated container-এ package করতে সাহায্য করেছে। ফলে development এবং deployment environment consistent থাকে।

### 221. What is Docker Compose?

**English:**

Docker Compose is a tool for defining and running multiple containers as one application. It helps me start and manage the gateway and different services together.

**বাংলা:**

Docker Compose দিয়ে multiple container একসাথে configure ও run করা যায়। Microservices project locally manage করার জন্য এটি খুব useful।

### 222. How did you manage environment variables?

**English:**

I stored configuration such as database URLs, service URLs, ports, and authentication-related secrets in environment variables instead of hardcoding them.

**বাংলা:**

Database URL, service URL, port এবং secret-এর মতো configuration `.env` environment variables-এ রেখেছি, code-এর মধ্যে hardcode করিনি।

### 223. How did you handle errors?

**English:**

I used centralized error-handling middleware and meaningful HTTP status codes. The API Gateway also handles service communication failures and returns appropriate error responses.

**বাংলা:**

Centralized error-handling middleware এবং proper HTTP status code ব্যবহার করেছি। Service unavailable হলে gateway appropriate error response দেয়।

### 224. What was the hardest part of the project?

**English:**

The hardest part was separating the monolithic backend into independent services while maintaining authentication, routing, database connections, and frontend compatibility.

**বাংলা:**

সবচেয়ে challenging ছিল monolith থেকে microservices-এ migrate করা এবং একই সাথে authentication, routing, database ও frontend compatibility ঠিক রাখা।

### 225. What technical decision are you most proud of?

**English:**

I am most proud of separating the major business responsibilities into independent services behind an API Gateway. It made the architecture cleaner and easier to reason about.

**বাংলা:**

API Gateway-এর পিছনে business functionality আলাদা service-এ ভাগ করার decision নিয়ে আমি সবচেয়ে proud। এতে architecture বেশি organized হয়েছে।

### 226. If you rebuilt it, what would you improve?

**English:**

I would improve service observability, automated testing, centralized logging, CI/CD, and production-level monitoring. I would also improve fault tolerance and service-to-service communication.

**বাংলা:**

পুনরায় করলে automated testing, centralized logging, CI/CD, monitoring এবং fault tolerance আরও improve করতাম।

---

## Dangerous Follow-up: Scalability

### 227. You call your project scalable. What exactly makes it scalable?

**English:**

I consider it scalable because the services are independently deployable and can be scaled based on their individual workloads. Service isolation and database isolation also reduce dependencies between components.

**বাংলা:**

আমি scalable বলছি কারণ প্রতিটি service independently deploy এবং workload অনুযায়ী independently scale করা যায়। Service ও database isolation-এর কারণে এক অংশের load অন্য অংশকে সরাসরি বাধাগ্রস্ত করে না।

### 228. Does simply using microservices make an application scalable?

**English:**

No. Microservices alone do not guarantee scalability. Scalability comes from independent deployment, independent scaling, service isolation, proper database design, load balancing, caching, and infrastructure that can handle additional instances.

**বাংলা:**

না। শুধু microservices ব্যবহার করলেই scalable হয় না। Independent scaling, service isolation, proper database design, load balancing, caching এবং infrastructure capacity—এসব scalability তৈরি করে।

---

# 4. ProFast — Parcel Delivery Management System

## Project Overview

### 229. What is ProFast?

**English:**

ProFast is a parcel delivery management system that connects customers, riders, and administrators. It manages parcel booking, delivery, tracking, and payment-related operations.

**বাংলা:**

ProFast হলো একটি parcel delivery management system, যেখানে customer, rider এবং admin-এর delivery-related activities manage করা হয়।

### 230. What problem does it solve?

**English:**

It digitizes the parcel delivery process from booking to delivery. It helps manage parcels, riders, tracking, payments, and delivery status from one platform.

**বাংলা:**

Parcel booking থেকে delivery পর্যন্ত পুরো process digital করে। Parcel, rider, tracking, payment এবং delivery status এক জায়গায় manage করা যায়।

### 231. What are the user roles?

**English:**

The main roles are User, Rider, and Admin. Each role has different permissions and responsibilities.

**বাংলা:**

মূলত তিনটি role আছে—User, Rider এবং Admin। প্রত্যেক role-এর আলাদা permission ও responsibility রয়েছে।

### 232. What can a User do?

**English:**

A user can create a parcel delivery request, provide sender and receiver information, make payment, and track the parcel status.

**বাংলা:**

User parcel delivery request তৈরি করতে পারে, sender-receiver information দিতে পারে, payment করতে পারে এবং parcel track করতে পারে।

### 233. What can an Admin do?

**English:**

An admin can manage users, riders, parcels, delivery status, and other system operations. Admin also has higher-level control over the platform.

**বাংলা:**

Admin users, riders, parcels এবং delivery operations manage করতে পারে। অর্থাৎ system-এর overall management admin-এর হাতে থাকে।

### 234. What can a Rider do?

**English:**

A rider can view assigned parcels, update delivery status, collect or hand over parcels, and complete deliveries according to the workflow.

**বাংলা:**

Rider assigned parcel দেখতে পারে, delivery status update করতে পারে এবং workflow অনুযায়ী parcel collect ও deliver করতে পারে।

### 235. Explain the parcel delivery flow.

**English:**

First, the user creates a parcel request and completes payment if required. Then the parcel is assigned to a rider, moves through the delivery workflow, and finally reaches the receiver.

**বাংলা:**

User parcel request তৈরি করে → payment করে → parcel rider-এর কাছে assign হয় → delivery process-এর বিভিন্ন stage পার হয় → receiver-এর কাছে পৌঁছে যায়।

### 236. How does parcel tracking work?

**English:**

The parcel has a unique tracking identifier and its status is updated throughout the delivery process. The user can use the tracking information to see the current delivery state.

**বাংলা:**

প্রতিটি parcel-এর unique tracking information থাকে এবং delivery process-এর বিভিন্ন stage-এ status update হয়। User সেই information দিয়ে parcel-এর অবস্থান/status জানতে পারে।

### 237. How does OTP verification work?

**English:**

An OTP is generated for a specific verification step and is validated before completing the operation. If the OTP is incorrect or invalid, the operation is rejected.

**বাংলা:**

নির্দিষ্ট verification step-এর জন্য OTP generate হয়। Correct OTP verify হওয়ার পর operation complete হয়; ভুল হলে operation reject করা হয়।

### 238. Why do you need OTP?

**English:**

OTP provides an additional verification layer and helps confirm that the intended person is completing the delivery-related operation.

**বাংলা:**

OTP extra verification layer দেয় এবং নিশ্চিত করতে সাহায্য করে যে authorized person-ই operation complete করছে।

### 239. How does warehouse handoff work?

**English:**

When a parcel reaches a warehouse stage, its status is updated and responsibility can be transferred to the next responsible person or rider. This creates a clear handoff in the delivery workflow.

**বাংলা:**

Parcel warehouse stage-এ পৌঁছালে status update হয় এবং next responsible person/rider-এর কাছে handoff করা হয়। এতে delivery workflow clear থাকে।

### 240. How did you manage rider fees?

**English:**

Rider fees are calculated based on the delivery information and applicable delivery rules. The calculated amount is stored with the delivery information so it can be tracked.

**বাংলা:**

Delivery-related information এবং defined rules-এর ভিত্তিতে rider fee calculate করা হয়। Calculated fee delivery record-এর সাথে সংরক্ষণ করা হয়।

### 241. How did you implement route planning?

**English:**

Route planning is based on pickup and delivery locations. The system uses location information to determine an appropriate delivery route or sequence.

**বাংলা:**

Pickup এবং delivery location-এর information ব্যবহার করে route planning করা হয়, যাতে rider-এর delivery sequence efficient হয়।

> **Important:** যদি তোমার project-এ Google Maps/Map API ব্যবহার করা হয়ে থাকে, তখন সেটা specifically mention করবে। না হলে কোনো specific map API-এর নাম নিজে থেকে বলবে না।

### 242. What did you mean by Real-Time Tracking?

**English:**

By real-time tracking, I mean that the delivery status or location-related information can be updated during the delivery process and reflected to the user with minimal delay.

**বাংলা:**

Real-time tracking বলতে delivery চলাকালীন status/location-related information update হওয়া এবং user-এর কাছে relatively low delay-তে reflect করাকে বোঝাচ্ছি।

**Important:** যদি তোমার implementation-এ WebSocket/Socket.IO/GPS live location না থাকে, তাহলে বলবে না:

"The system continuously tracks the rider's GPS location in real time."

বরং status-based tracking বলবে।

### 243. How did you implement caching?

**English:**

Caching stores frequently accessed data temporarily so that repeated requests do not always need to access the database. This can reduce database load and improve response time.

**বাংলা:**

Frequently requested data temporaryভাবে cache-এ রাখা হয়, ফলে প্রতিবার database query করতে হয় না। এতে database load এবং response time কমতে পারে।

> যদি তোমার actual project-এ Redis না থাকে, তাহলে "I used Redis" বলবে না।

### 244. What is Lazy Loading?

**English:**

Lazy loading means loading a resource only when it is actually needed instead of loading everything initially.

**বাংলা:**

Lazy loading মানে প্রয়োজন হওয়ার আগে কোনো resource load না করা। প্রয়োজন হলে তখন load করা হয়।

### 245. Why did you use Lazy Loading?

**English:**

I used lazy loading to reduce the initial bundle size and improve the initial loading performance of the application.

**বাংলা:**

Initial bundle size কমানো এবং application-এর initial loading performance improve করার জন্য lazy loading ব্যবহার করেছি।

### 246. What payment gateway did you use?

**English:**

I used Stripe as the payment gateway. It handles the payment process securely while the application manages the related transaction information.

**বাংলা:**

Payment-এর জন্য Stripe ব্যবহার করেছি। Stripe payment processing handle করে এবং application transaction-related information manage করে।

### 247. How did you secure payment-related operations?

**English:**

I did not trust payment information directly from the client. Sensitive payment operations are handled through the payment gateway and verified on the server side before updating the order or parcel status.

**বাংলা:**

Client থেকে পাওয়া payment information সরাসরি trust করিনি। Payment gateway-এর মাধ্যমে payment process করেছি এবং server-side verification-এর পরে parcel/order status update করেছি।

---

# 5. Top 10 Most Important Project Viva Questions

For an Entry-Level Software Engineer interview, prioritize these questions, especially when the interviewer focuses on your main project.

| Priority | Question | Key Concept |
|---|---|---|
| 1 | What is your HPC Lab project? | Project Overview |
| 2 | Why did you use Microservices? | Architecture Decision |
| 3 | What is an API Gateway? | Request Routing |
| 4 | How does request flow work? | System Architecture |
| 5 | What services did you create? | Service Responsibilities |
| 6 | How does authentication work? | JWT / Firebase |
| 7 | Why separate databases? | Database Isolation |
| 8 | What was the hardest part? | Problem Solving |
| 9 | What happens if one service is down? | Fault Tolerance |
| 10 | What would you improve? | Engineering Mindset |

## ProFast: Important Questions

1. What is ProFast?
2. What problem does it solve?
3. What are the user roles?
4. Explain the parcel delivery flow.
5. How does parcel tracking work?
6. How does OTP verification work?
7. How does warehouse handoff work?
8. How did you secure payment-related operations?

---
