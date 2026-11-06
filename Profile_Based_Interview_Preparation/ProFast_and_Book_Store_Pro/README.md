# Software Engineering Interview Preparation
## Part 2: ProFast & Book Store Pro

---

# 4. ProFast — E-Commerce & Delivery Platform

## A. Project & Business Logic

### 1. Explain your ProFast project.

**English Answer:**

ProFast is a parcel delivery management platform with three main roles: User, Admin, and Rider. Users can book parcels, admins manage delivery operations, and riders handle deliveries. I developed it using React, Node.js, Express, MongoDB, and Stripe.

**বাংলা ব্যাখ্যা:**

ProFast একটি Parcel Delivery Management Platform। এখানে User parcel booking করে, Admin delivery operations manage করে এবং Rider parcel deliver করে। React, Node.js, Express, MongoDB ও Stripe ব্যবহার করে project তৈরি করেছি।

### 2. What are the roles in your application?

**English Answer:**

There are three main roles: User, Admin, and Rider. Users book and track parcels, Admins manage users and delivery operations, and Riders handle parcel pickup and delivery. Each role has different permissions.

**বাংলা ব্যাখ্যা:**

আমার application-এ তিনটি role রয়েছে: User, Admin এবং Rider। User parcel book ও track করে, Admin delivery operations manage করে এবং Rider parcel pickup ও delivery করে।

### 3. How does the parcel booking process work?

**English Answer:**

First, the user provides parcel details, sender information, and receiver information. The backend validates the data and calculates the delivery charge. After successful booking and required payment confirmation, the parcel is saved with a unique tracking ID.

**বাংলা ব্যাখ্যা:**

প্রথমে User parcel, sender এবং receiver-এর তথ্য দেয়। Backend তথ্যগুলো validate করে delivery charge calculate করে। Booking এবং প্রয়োজনীয় payment confirmation সম্পন্ন হলে unique tracking ID-সহ parcel সংরক্ষণ করা হয়।

### 4. Explain the complete parcel delivery lifecycle.

**English Answer:**

The lifecycle starts with parcel booking and confirmation. Then the parcel moves through pickup, warehouse processing, rider assignment, and delivery. Finally, the receiver confirms delivery using an OTP, and the parcel status becomes Delivered.

**বাংলা ব্যাখ্যা:**

Parcel booking ও confirmation দিয়ে delivery lifecycle শুরু হয়। এরপর pickup, warehouse processing, rider assignment এবং delivery সম্পন্ন হয়। শেষে receiver OTP দিয়ে delivery confirm করে এবং status Delivered হয়।

### 5. How does real-time parcel tracking work?

**English Answer:**

Each parcel has a unique tracking ID that identifies its delivery record. Whenever the parcel status changes, the backend updates its tracking information. The frontend fetches the latest status to show the delivery progress.

**বাংলা ব্যাখ্যা:**

প্রতিটি parcel-এর একটি unique tracking ID থাকে। Parcel-এর status পরিবর্তন হলে backend tracking information update করে। Frontend latest status fetch করে User-কে delivery progress দেখায়।

### 6. How did you implement OTP-based delivery confirmation?

**English Answer:**

An OTP is generated for the delivery confirmation process and associated with the relevant parcel. The receiver provides the OTP, and the backend verifies it before confirming delivery. OTP expiration and attempt limits should also be enforced.

**বাংলা ব্যাখ্যা:**

Delivery confirmation-এর জন্য একটি OTP তৈরি করে নির্দিষ্ট parcel-এর সঙ্গে associate করা হয়। Receiver OTP দিলে backend সেটি verify করে delivery confirm করে। নিরাপত্তার জন্য OTP expiration ও attempt limit রাখা উচিত।

### 7. What happens if an OTP is incorrect?

**English Answer:**

The backend rejects the confirmation request and returns an appropriate validation error. The parcel status must remain unchanged. Repeated incorrect attempts should be limited to prevent brute-force attacks.

**বাংলা ব্যাখ্যা:**

OTP ভুল হলে backend request reject করবে এবং error response দেবে। Parcel-এর status পরিবর্তন হবে না। বারবার ভুল OTP দেওয়ার ক্ষেত্রে attempt limit রাখা উচিত।

### 8. How does warehouse handoff work?

**English Answer:**

Warehouse handoff is the process of transferring a parcel from one delivery stage or responsible person to another. The system should record the parcel status, responsible user, and handoff time. This improves traceability and accountability.

**বাংলা ব্যাখ্যা:**

Warehouse handoff হলো একটি parcel এক ব্যক্তি বা delivery stage থেকে অন্য ব্যক্তির কাছে transfer করা। System-এ parcel status, responsible person এবং handoff time সংরক্ষণ করা উচিত।

### 9. How do admins assign riders?

**English Answer:**

An admin selects an available rider and assigns a parcel or delivery task. The backend verifies the admin's permission and checks the rider's availability. After successful assignment, the parcel and rider information are updated.

**বাংলা ব্যাখ্যা:**

Admin available rider নির্বাচন করে parcel assign করে। Backend admin-এর permission এবং rider-এর availability check করে। এরপর parcel ও rider-এর information update করা হয়।

### 10. How do you calculate delivery charges?

**English Answer:**

Delivery charges can be calculated based on parcel weight, size, delivery location, and delivery type. The backend should calculate the final charge using predefined business rules. The client should never be trusted to determine the final payable amount.

**বাংলা ব্যাখ্যা:**

Parcel-এর weight, size, location এবং delivery type অনুযায়ী delivery charge নির্ধারণ করা যায়। Backend business rules অনুসারে final charge calculate করবে। Client-এর পাঠানো amount সরাসরি বিশ্বাস করা উচিত নয়।

---

## B. Backend & Security

### 11. How did you implement role-based authorization?

**English Answer:**

I use role-based middleware to control access to protected backend routes. After authentication, the backend checks the user's role and verifies the required permission. Unauthorized requests are rejected with appropriate HTTP status codes.

**বাংলা ব্যাখ্যা:**

Protected backend route-গুলোতে role-based middleware ব্যবহার করি। Authentication-এর পর backend user-এর role check করে। Permission না থাকলে request reject করা হয়।

### 12. How do you prevent a rider from accessing admin APIs?

**English Answer:**

I verify the user's authentication token and role on the backend. Admin routes require the Admin or appropriate privileged role. A rider cannot access them simply by changing frontend URLs or UI elements.

**বাংলা ব্যাখ্যা:**

Backend-এ token verify করার পর user-এর role check করি। Admin API access করার জন্য প্রয়োজনীয় admin permission থাকতে হবে। শুধু frontend URL পরিবর্তন করে Rider যেন access না পায়, সেটি backend enforce করে।

### 13. How do you validate incoming API requests?

**English Answer:**

I validate required fields, data types, formats, and business rules on the backend. Invalid input should be rejected before database operations. Server-side validation is essential even when frontend validation exists.

**বাংলা ব্যাখ্যা:**

Backend-এ required field, data type, format এবং business rules validate করি। Invalid data হলে database operation-এর আগেই request reject করা উচিত। Frontend validation থাকলেও backend validation অবশ্যই প্রয়োজন।

### 14. How do you handle duplicate parcel booking requests?

**English Answer:**

I would use an idempotency mechanism for booking requests. The client sends a unique idempotency key, and the backend stores the result associated with that key. Repeated requests with the same key return the original result instead of creating duplicate bookings.

**বাংলা ব্যাখ্যা:**

Duplicate booking ঠেকাতে Idempotency Key ব্যবহার করা যায়। Client একটি unique key পাঠাবে এবং backend সেই key-এর result সংরক্ষণ করবে। একই key দিয়ে আবার request এলে নতুন booking না করে আগের result ফেরত দেবে।

### 15. How would you prevent unauthorized delivery confirmation?

**English Answer:**

The backend should verify the user's role, assigned parcel, and OTP before confirming delivery. OTP should be linked to the correct parcel and have an expiration time. The status transition must be validated on the server.

**বাংলা ব্যাখ্যা:**

Delivery confirmation-এর আগে backend user-এর role, assigned parcel এবং OTP verify করবে। OTP নির্দিষ্ট parcel-এর সঙ্গে যুক্ত থাকতে হবে এবং মেয়াদ থাকতে হবে। Server-এ valid status transition check করতে হবে।

### 16. How would you handle concurrent parcel status updates?

**English Answer:**

I would use atomic database updates or optimistic concurrency control. The backend should verify the current status before applying a transition. Transactions or version checks can prevent conflicting updates.

**বাংলা ব্যাখ্যা:**

একই parcel-এ একাধিক request এলে atomic update বা optimistic concurrency control ব্যবহার করা যায়। Update করার আগে current status check করতে হবে। Version check বা transaction দিয়ে conflicting update প্রতিরোধ করা যায়।

---

## C. Performance

### 17. What is Lazy Loading?

**English Answer:**

Lazy Loading means loading resources only when they are needed. In React, components or routes can be loaded dynamically instead of loading everything initially. It reduces the initial bundle size and can improve page loading performance.

**বাংলা ব্যাখ্যা:**

Lazy Loading হলো প্রয়োজন হওয়ার সময় resource load করা। React-এ dynamic import দিয়ে component বা route পরে load করা যায়। এতে initial bundle size কমে এবং page loading দ্রুত হতে পারে।

### 18. What is Caching?

**English Answer:**

Caching stores frequently accessed data temporarily for faster retrieval. It reduces repeated database queries and network requests. Common caching solutions include browser caching, Redis, and application-level caching.

**বাংলা ব্যাখ্যা:**

Caching হলো frequently accessed data সাময়িকভাবে সংরক্ষণ করা। এতে বারবার database query বা network request করতে হয় না। Redis, browser cache এবং application-level cache এর উদাহরণ।

### 19. How does React Query work?

**English Answer:**

TanStack Query, formerly React Query, manages server state in React applications. It handles data fetching, caching, background refetching, and loading or error states. It reduces the need to manage these behaviors manually.

**বাংলা ব্যাখ্যা:**

React Query বা TanStack Query React application-এর server state manage করে। এটি data fetching, caching, background refetching এবং loading/error state handle করে।

### 20. What is the difference between client-side and server-side caching?

**English Answer:**

Client-side caching stores data in the browser or frontend application. Server-side caching stores frequently accessed data on the backend or a shared cache such as Redis. Client-side caching reduces network requests, while server-side caching can reduce database load.

**বাংলা ব্যাখ্যা:**

Client-side caching browser বা frontend-এ data রাখে। Server-side caching backend বা Redis-এর মতো shared cache-এ data রাখে। প্রথমটি network request কমায় এবং দ্বিতীয়টি database-এর ওপর চাপ কমাতে পারে।

### 21. How would you improve the performance of your application?

**English Answer:**

I would optimize database queries, add appropriate indexes, and implement pagination. On the frontend, I would use lazy loading and efficient state management. Caching and performance monitoring would help identify further improvements.

**বাংলা ব্যাখ্যা:**

Database query optimize, indexing এবং pagination ব্যবহার করব। Frontend-এ lazy loading ও efficient state management প্রয়োগ করব। প্রয়োজন অনুযায়ী caching ও performance monitoring ব্যবহার করব।

---

# 5. Book Store Pro Project

## A. Authentication

### 1. What is Firebase Authentication?

**English Answer:**

Firebase Authentication is a managed authentication service provided by Google Firebase. It supports methods such as email/password and social login. It helps developers implement user authentication without building the entire authentication system from scratch.

**বাংলা ব্যাখ্যা:**

Firebase Authentication হলো Google-এর একটি managed authentication service। এটি email/password এবং social login-এর মতো authentication method support করে। নিজেরা সম্পূর্ণ authentication system তৈরি না করেও এটি ব্যবহার করা যায়।

### 2. What is the difference between Firebase Authentication and JWT authentication?

**English Answer:**

Firebase Authentication is a managed identity service that handles user authentication. JWT is a token format used to represent signed claims. Firebase can issue ID tokens that are JWTs, so they are not direct alternatives.

**বাংলা ব্যাখ্যা:**

Firebase Authentication হলো একটি managed authentication service। JWT হলো signed token-এর একটি format। Firebase নিজেও JWT format-এর ID token দিতে পারে, তাই দুটি সম্পূর্ণ আলাদা বিকল্প নয়।

### 3. How did you implement student and librarian roles?

**English Answer:**

I used role information to distinguish students from librarians. Students can access normal book-related features, while librarians have additional management permissions. Role checks should be enforced on the backend, not only in the frontend.

**বাংলা ব্যাখ্যা:**

Student এবং Librarian-কে আলাদা করার জন্য role information ব্যবহার করেছি। Student সাধারণ book-related feature ব্যবহার করে এবং Librarian অতিরিক্ত management permission পায়। Backend-এ role verification করতে হয়।

### 4. How do you protect private routes?

**English Answer:**

I use route guards to check whether the user is authenticated before displaying protected pages. Role-based checks restrict access to specific sections. The backend must independently verify authorization for protected API operations.

**বাংলা ব্যাখ্যা:**

Private route-এ প্রবেশের আগে user authenticated কি না তা check করি। নির্দিষ্ট page-এর জন্য role check করা হয়। তবে backend API-তেও আলাদাভাবে authorization check করতে হবে।

### 5. How do you manage user sessions?

**English Answer:**

Firebase Authentication manages the user's authentication state. The application listens for authentication state changes and updates the UI accordingly. Protected backend requests should use verified authentication credentials.

**বাংলা ব্যাখ্যা:**

Firebase Authentication user-এর authentication state manage করে। Application authentication state পরিবর্তন হলে UI update করে। Protected backend request-এ valid authentication credentials পাঠাতে হয়।

---

## B. Database & Inventory

### 6. How did you design your database for books?

**English Answer:**

I designed the book records to store information such as title, author, category, description, and availability. User and book-related information should be organized according to their relationships. Proper indexing can improve search and filtering performance.

**বাংলা ব্যাখ্যা:**

Book record-এ title, author, category, description এবং availability-এর মতো information রাখা যায়। User ও book-related data তাদের relationship অনুযায়ী organize করতে হয়। Search দ্রুত করার জন্য indexing ব্যবহার করা যায়।

### 7. How do you distinguish between free and premium books?

**English Answer:**

I use a field such as `accessType` or `isPremium` to identify book access levels. Free books can be accessed directly, while premium books require verified purchase or subscription access. The backend must enforce these restrictions.

**বাংলা ব্যাখ্যা:**

Book free নাকি premium তা বোঝার জন্য `accessType` বা `isPremium` field ব্যবহার করা যায়। Free book সরাসরি access করা যায়, কিন্তু Premium book-এর জন্য verified payment বা subscription প্রয়োজন।

### 8. How do you manage book inventory?

**English Answer:**

I maintain inventory information such as total copies and available copies. When a book is borrowed or returned, the inventory is updated. Atomic updates or transactions help prevent incorrect inventory counts during concurrent operations.

**বাংলা ব্যাখ্যা:**

Book-এর total copies ও available copies সংরক্ষণ করি। Book borrow বা return হলে inventory update হয়। একসঙ্গে অনেক request এলে atomic update বা transaction ব্যবহার করে ভুল count প্রতিরোধ করা যায়।

### 9. What is the difference between Embedding and Referencing in MongoDB?

**English Answer:**

Embedding stores related documents inside a single document. Referencing stores related data separately and connects them using identifiers. Embedding is useful for closely related data, while referencing is useful for reusable or independently managed data.

**বাংলা ব্যাখ্যা:**

Embedding-এ related data একই document-এর মধ্যে রাখা হয়। Referencing-এ আলাদা document-এ data রেখে ID দিয়ে relationship তৈরি করা হয়। ছোট ও closely related data-এর জন্য Embedding এবং reusable data-এর জন্য Referencing উপযোগী।

### 10. How would you prevent users from downloading premium books without payment?

**English Answer:**

I would verify the user's purchase or subscription on the backend before providing access. Premium files should not be exposed through public URLs. Short-lived signed URLs can be generated after successful authorization.

**বাংলা ব্যাখ্যা:**

Premium book download করার আগে backend-এ user-এর payment বা subscription verify করব। Premium file public URL-এ রাখা উচিত নয়। Authorization সফল হলে short-lived signed URL দেওয়া যেতে পারে।

---

## C. Payment Gateway

### 11. What is a Payment Gateway?

**English Answer:**

A Payment Gateway is a service that securely processes online payment transactions. It connects an application with payment providers and financial institutions. It helps handle payment authorization and transaction processing.

**বাংলা ব্যাখ্যা:**

Payment Gateway হলো online payment process করার একটি service। এটি application-এর সঙ্গে payment provider ও financial institution-এর যোগাযোগ করায়। এর মাধ্যমে payment authorization ও transaction processing করা হয়।

### 12. How does SSLCommerz work?

**English Answer:**

SSLCommerz is a payment gateway used to process online transactions. The application initiates a payment session and redirects the customer to the payment interface. After payment, the provider sends transaction results through callbacks or notifications, which the backend must verify.

**বাংলা ব্যাখ্যা:**

SSLCommerz একটি online payment gateway। Application payment session তৈরি করে customer-কে payment interface-এ পাঠায়। Payment শেষে provider callback বা notification পাঠায়, যা backend-এ verify করতে হয়।

### 13. Explain the payment process in your project.

**English Answer:**

The user initiates a payment from the application. The backend creates a payment session with the gateway and receives the transaction result. After verifying the payment response, the backend updates the relevant order or booking status.

**বাংলা ব্যাখ্যা:**

User application থেকে payment শুরু করে। Backend payment gateway-এর সঙ্গে payment session তৈরি করে। Payment response verify করার পর backend order বা booking-এর status update করে।

### 14. What is a payment callback?

**English Answer:**

A payment callback is a notification sent by the payment provider to inform the application about a transaction result. The backend uses it to verify and update payment status. Callback data must be validated before trusting it.

**বাংলা ব্যাখ্যা:**

Payment callback হলো payment provider থেকে application-এ পাঠানো notification। এর মাধ্যমে payment success বা failure-এর তথ্য পাওয়া যায়। Callback data যাচাই না করে বিশ্বাস করা উচিত নয়।

### 15. What happens if payment succeeds but your database update fails?

**English Answer:**

The payment provider may have completed the transaction even though the local database update failed. I would use a verified callback, transaction-status validation, and retryable reconciliation process to recover the payment state. The system should avoid charging the customer again.

**বাংলা ব্যাখ্যা:**

Payment provider-এর কাছে payment successful হলেও database update fail করতে পারে। তখন verified callback, transaction status check এবং reconciliation process দিয়ে payment state ঠিক করতে হবে। Customer-কে আবার charge করা যাবে না।

### 16. How do you prevent duplicate transactions?

**English Answer:**

I use a unique transaction reference or idempotency key for each payment attempt. The backend checks whether the transaction has already been processed before updating the order. Database constraints can provide additional protection.

**বাংলা ব্যাখ্যা:**

প্রতিটি payment attempt-এর জন্য unique transaction reference বা idempotency key ব্যবহার করা যায়। Backend check করে transaction আগে process হয়েছে কি না। Database constraint দিয়েও duplicate transaction প্রতিরোধ করা যায়।

### 17. Why should payment status be verified on the backend?

**English Answer:**

Frontend responses can be manipulated by users, so they cannot be trusted as proof of payment. The backend must verify transaction information directly with the payment provider or through authenticated callbacks. Only then should it update the order status.

**বাংলা ব্যাখ্যা:**

Frontend-এর response user পরিবর্তন করতে পারে, তাই এটিকে payment-এর প্রমাণ হিসেবে বিশ্বাস করা যায় না। Backend-এ payment provider-এর মাধ্যমে transaction verify করতে হবে। এরপর order status update করতে হবে।

---

## D. Performance

### 18. What is React Query?

**English Answer:**

React Query, now called TanStack Query, is a library for managing server state. It provides caching, automatic refetching, loading states, and error handling. It makes data synchronization easier in React applications.

**বাংলা ব্যাখ্যা:**

React Query বা TanStack Query হলো server state management library। এটি caching, automatic refetching, loading এবং error handling করে। React application-এ server data manage করা সহজ হয়।

### 19. What is the difference between useQuery and useMutation?

**English Answer:**

`useQuery` is mainly used to fetch and read server data. `useMutation` is used to perform operations that change server data, such as creating, updating, or deleting records. Mutations can invalidate related queries to refresh cached data.

**বাংলা ব্যাখ্যা:**

`useQuery` সাধারণত server থেকে data fetch করার জন্য ব্যবহার করা হয়। `useMutation` দিয়ে create, update এবং delete-এর মতো operation করা হয়। Mutation সফল হলে related query invalidate করে data refresh করা যায়।

### 20. How does caching improve performance?

**English Answer:**

Caching stores previously fetched data so the application does not need to request it repeatedly. It reduces network traffic and improves response time. Cache invalidation is important to keep data consistent after updates.

**বাংলা ব্যাখ্যা:**

Caching আগে fetch করা data সংরক্ষণ করে রাখে। ফলে একই data বারবার server থেকে আনতে হয় না এবং response দ্রুত পাওয়া যায়। Data পরিবর্তন হলে cache invalidate করা গুরুত্বপূর্ণ।