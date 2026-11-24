# Interview Questions & Answers (বাংলায় বুঝে বলার মতো)

## Q1. API কী? (What is an API?)

API-এর পূর্ণরূপ হলো Application Programming Interface।
API হলো এমন একটি interface, যার মাধ্যমে দুইটি software application একে অপরের সঙ্গে communication করতে পারে।
একটি software অন্য software-এর functionality অথবা data API-এর মাধ্যমে ব্যবহার করতে পারে।
ধরো, একটি React application থেকে তুমি Backend-এর কাছে বইয়ের data চাও।
React সরাসরি Database access না করে API-এর মাধ্যমে Backend-এর কাছে request পাঠায়।
Backend request process করে প্রয়োজন অনুযায়ী Database থেকে data retrieve করে।
তারপর Backend API-এর মাধ্যমে Client-কে response পাঠায়।
এই response সাধারণত JSON format-এ পাঠানো হয়।
API ব্যবহার করলে Frontend ও Backend আলাদাভাবে develop করা যায়।
এটি software integration, maintainability এবং code organization সহজ করে।
তাই modern software development-এ API খুবই গুরুত্বপূর্ণ।

## Q2. REST কী? (What is REST?)

REST-এর পূর্ণরূপ হলো Representational State Transfer।
REST হলো একটি Software Architectural Style, যা network-based application design করার জন্য কিছু constraints নির্ধারণ করে।
REST মূলত Client এবং Server-এর মধ্যে communication কীভাবে design করা উচিত তা নির্দেশ করে।
REST architecture-এ data বা functionality-কে Resource হিসেবে বিবেচনা করা হয়।
যেমন User, Book, Product অথবা Order একটি Resource হতে পারে।
এই Resource-গুলোকে সাধারণত URL বা URI দিয়ে identify করা হয়।
REST সাধারণত HTTP protocol এবং HTTP methods ব্যবহার করে Resource-এর সঙ্গে interaction করে।
REST-এর গুরুত্বপূর্ণ principles-এর মধ্যে Client-Server, Statelessness এবং Uniform Interface রয়েছে।
REST নিজে কোনো programming language, framework অথবা database নয়।
এটি API design করার একটি architectural approach।
REST অনুসরণ করে API design করলে communication consistent এবং maintainable হতে পারে।

## Q3. REST API কী? (What is a REST API?)

REST API হলো এমন একটি API, যেটি REST architectural constraints অনুসরণ করে design করা হয়।
এটি সাধারণত HTTP-এর মাধ্যমে Client এবং Server-এর মধ্যে communication করে।
REST API-তে data বা functionality-কে Resource হিসেবে represent করা হয়।
Resource-গুলোকে URL বা URI দিয়ে identify করা হয়।
Resource-এর সঙ্গে interaction করার জন্য GET, POST, PUT, PATCH এবং DELETE-এর মতো HTTP methods ব্যবহার করা হয়।
যেমন GET /api/books দিয়ে books retrieve করা যায়।
POST /api/books দিয়ে নতুন book create করা যায়।
REST API-তে data exchange করার জন্য সাধারণত JSON format ব্যবহার করা হয়।
REST API-তে Statelessness একটি গুরুত্বপূর্ণ principle।
এতে Frontend এবং Backend আলাদাভাবে develop ও maintain করা যায়।
তাই Web Application, Mobile Application এবং বিভিন্ন software system-এর মধ্যে communication-এর জন্য REST API ব্যাপকভাবে ব্যবহৃত হয়।

## Q4. REST API কীভাবে কাজ করে? (How does a REST API work?)

REST API Client এবং Server-এর মধ্যে request ও response-এর মাধ্যমে কাজ করে।
প্রথমে Client, যেমন React Frontend, একটি HTTP request পাঠায়।
Request-এ HTTP method, endpoint, headers এবং প্রয়োজন অনুযায়ী body থাকতে পারে।
Backend request receive করে এবং validation ও authentication check করতে পারে।
এরপর Backend প্রয়োজনীয় business logic execute করে।
Business logic অনুযায়ী Backend Database-এর সঙ্গে communication করে।
Database থেকে প্রয়োজনীয় data retrieve, create, update অথবা delete করা হয়।
Backend process শেষে HTTP status code এবং response body তৈরি করে।
Response সাধারণত JSON format-এ Client-এর কাছে পাঠানো হয়।
Frontend response গ্রহণ করে প্রয়োজন অনুযায়ী UI update করে।
এইভাবে Client, API, Backend এবং Database-এর মধ্যে data flow সম্পন্ন হয়।

## Q5. HTTP Methods কী? (What are HTTP Methods?)

HTTP Methods হলো HTTP request-এর বিভিন্ন method, যা Client-এর intended action নির্দেশ করে।
REST API-তে Resource-এর সঙ্গে interaction করার জন্য HTTP methods ব্যবহার করা হয়।
GET method ব্যবহার করে Server থেকে data retrieve করা হয়।
POST method ব্যবহার করে সাধারণত নতুন Resource তৈরি করা হয় অথবা কোনো operation initiate করা হয়।
PUT method সাধারণত Resource-এর সম্পূর্ণ representation replace বা update করার জন্য ব্যবহৃত হয়।
PATCH method Resource-এর নির্দিষ্ট অংশ update করার জন্য ব্যবহৃত হয়।
DELETE method Resource delete করার জন্য ব্যবহৃত হয়।
যেমন GET /api/books দিয়ে books retrieve করা যায়।
POST /api/books দিয়ে নতুন book create করা যায়।
এই methods-গুলো REST API-তে CRUD operation implement করতে সাহায্য করে।
HTTP methods সঠিকভাবে ব্যবহার করলে API design আরও consistent ও understandable হয়।

## Q6. REST-এর Statelessness কী? (What is Statelessness?)

Statelessness হলো REST-এর একটি গুরুত্বপূর্ণ architectural constraint।
Statelessness মানে Server প্রতিটি Client request process করার জন্য পূর্ববর্তী request-এর session state-এর উপর নির্ভর করবে না।
প্রতিটি request process করার জন্য প্রয়োজনীয় context request-এর মধ্যে থাকতে হবে।
ধরো, একজন authenticated user একটি protected API access করতে চায়।
Client request-এর সঙ্গে authentication token পাঠাতে পারে।
Backend token verify করে user-এর identity এবং প্রয়োজনীয় claims সম্পর্কে information পেতে পারে।
Server আগের request-এর authentication state মনে রাখার উপর নির্ভর না করেও request process করতে পারে।
Stateless architecture-এ Server-এর session-related dependency কমানো যায়।
এটি horizontal scaling সহজ করতে সাহায্য করতে পারে।
তবে Statelessness মানে Server কোনো data store করবে না, এমন নয়।
Server Database, cache এবং অন্যান্য persistent data ব্যবহার করতে পারে, কিন্তু REST-এর Stateless constraint অনুযায়ী Client session state-এর উপর নির্ভর করা উচিত নয়।

## Q7. JWT কী? (What is JWT?)

JWT-এর পূর্ণরূপ হলো JSON Web Token।
JWT হলো একটি compact token format, যা বিভিন্ন system-এর মধ্যে claims বা information transfer করতে ব্যবহৃত হয়।
Web Application-এ JWT সাধারণত Authentication এবং Authorization-related workflow-এ ব্যবহৃত হয়।
User successful login করলে Backend একটি signed JWT তৈরি করতে পারে।
Token-এর মধ্যে User ID, Role এবং Expiration Time-এর মতো claims থাকতে পারে।
Client পরবর্তী protected API request-এর সঙ্গে token পাঠাতে পারে।
Backend token-এর signature এবং claims verify করে token-এর validity যাচাই করে।
Valid token হলে Backend request process করতে পারে।
JWT-এর তিনটি প্রধান অংশ হলো Header, Payload এবং Signature।
JWT সাধারণত Stateless Authentication System implement করার জন্য ব্যবহার করা হয়।
তবে JWT নিজে authentication system নয়; এটি authentication workflow-এ ব্যবহৃত একটি token format।

## Q8. JWT-এর তিনটি Parts কী? (What are the three parts of JWT?)

JWT-এর তিনটি অংশ হলো Header, Payload এবং Signature।
Header হলো JWT-এর প্রথম অংশ, যেখানে token-এর metadata থাকে।
Header-এ signing algorithm এবং token type-এর মতো information থাকতে পারে।
Payload হলো JWT-এর দ্বিতীয় অংশ, যেখানে Claims বা information থাকে।
Payload-এ User ID, Role, Issued At এবং Expiration Time-এর মতো claims থাকতে পারে।
Signature হলো JWT-এর তৃতীয় অংশ, যা token-এর integrity এবং authenticity verify করতে সাহায্য করে।
Signature তৈরির জন্য signing algorithm এবং প্রয়োজনীয় cryptographic key ব্যবহার করা হয়।
যদি কেউ Header অথবা Payload পরিবর্তন করে, তাহলে আগের signature সাধারণত আর valid থাকবে না।
Backend token verify করার সময় signature এবং প্রয়োজনীয় claims validate করে।
JWT-এর Header এবং Payload সাধারণত Base64URL encoded, encrypted নয়।
তাই JWT Payload-এ Password অথবা Sensitive Information রাখা উচিত নয়।

## Q9. Firebase কী? (What is Firebase?)

Firebase হলো Google-এর একটি application development platform।
Firebase বিভিন্ন Backend-related service প্রদান করে, যা application development সহজ করতে সাহায্য করে।
Firebase-এর একটি গুরুত্বপূর্ণ service হলো Firebase Authentication।
Firebase Authentication ব্যবহার করে Email and Password, Google Sign-In এবং অন্যান্য supported authentication method implement করা যায়।
Firebase Firestore এবং Firebase Realtime Database data store করার জন্য ব্যবহার করা যায়।
Firebase Storage ব্যবহার করে file এবং image store করা যায়।
Firebase Hosting ব্যবহার করে Web Application host করা যায়।
Firebase Authentication ব্যবহার করলে Developer-কে অনেক authentication-related functionality নিজে implement করতে হয় না।
Login successful হলে Firebase Authentication একটি Firebase ID Token প্রদান করে।
Backend Firebase Admin SDK ব্যবহার করে এই ID Token verify করতে পারে।
তাই Firebase ছোট থেকে বড় বিভিন্ন application-এর development-এ authentication এবং অন্যান্য service implement করতে সাহায্য করে।

## Q10. Postman কী? (What is Postman?)

Postman হলো API development এবং API testing-এর একটি platform/tool।
Postman ব্যবহার করে Frontend তৈরি করার আগেও Backend API test করা যায়।
Postman-এর মাধ্যমে বিভিন্ন HTTP method ব্যবহার করে request পাঠানো যায়।
যেমন GET, POST, PUT, PATCH এবং DELETE request test করা যায়।
Request-এর URL, Headers, Query Parameters এবং Body configure করা যায়।
Postman দিয়ে API-এর response body, status code এবং response time দেখা যায়।
Authentication-related API-ও Postman দিয়ে test করা যায়।
যেমন Bearer Token অথবা অন্যান্য supported authentication method ব্যবহার করে protected API test করা যায়।
Postman Collections-এর মাধ্যমে API request organize এবং reuse করা যায়।
Postman-এর test ও automation capabilities ব্যবহার করে API testing workflow তৈরি করা যায়।
তাই Backend Developer এবং QA Engineer-দের জন্য Postman একটি গুরুত্বপূর্ণ tool।

## Q11. MongoDB কী? (What is MongoDB?)

MongoDB হলো একটি NoSQL document-oriented database।
MongoDB-তে data সাধারণত BSON format-এ Document হিসেবে store করা হয়।
MongoDB traditional relational database-এর মতো Row এবং Column-based table structure ব্যবহার করে না।
এখানে Database-এর মধ্যে Collection থাকে এবং Collection-এর মধ্যে Document থাকে।
একটি Document-এ বিভিন্ন Field এবং Value থাকতে পারে।
যেমন একটি Book Document-এর মধ্যে title, author, price এবং category থাকতে পারে।
MongoDB-এর document structure flexible, তবে schema validation implement করা যায়।
Nested data এবং document-oriented data model MongoDB-তে সহজে represent করা যায়।
MongoDB-তে data retrieve, insert, update এবং delete করার জন্য MongoDB Query API ব্যবহার করা হয়।
Application-এর data model এবং query pattern-এর সঙ্গে উপযুক্ত হলে MongoDB ব্যবহার করা যায়।
তাই Document-oriented application development-এ MongoDB একটি জনপ্রিয় database।

## Q12. PostgreSQL কী? (What is PostgreSQL?)

PostgreSQL হলো একটি Open Source Relational Database Management System বা RDBMS।
PostgreSQL-এ data সাধারণত Table, Row এবং Column-এর মাধ্যমে store করা হয়।
একটি Table-এ বিভিন্ন Column থাকে এবং প্রতিটি Row একটি Record represent করে।
PostgreSQL data query এবং manipulation করার জন্য SQL ব্যবহার করে।
SQL ব্যবহার করে data insert, retrieve, update এবং delete করা যায়।
PostgreSQL Primary Key, Foreign Key এবং বিভিন্ন Constraint support করে।
Foreign Key ব্যবহার করে বিভিন্ন Table-এর মধ্যে relationship establish করা যায়।
PostgreSQL Transaction এবং ACID-related properties support করে।
Complex query, JOIN, data integrity এবং relational data management-এর জন্য PostgreSQL ব্যবহার করা যায়।
Structured এবং relational data management-এর ক্ষেত্রে PostgreSQL একটি শক্তিশালী database।
তাই বিভিন্ন Web Application, Enterprise Application এবং transactional system-এ PostgreSQL ব্যবহৃত হয়।

## Q13. MongoDB এবং PostgreSQL-এর মধ্যে পার্থক্য কী?

MongoDB হলো একটি NoSQL Document-oriented database, আর PostgreSQL হলো একটি Relational Database Management System।
MongoDB-তে data Document এবং Collection-এর মাধ্যমে organize করা হয়।
PostgreSQL-এ data Table, Row এবং Column-এর মাধ্যমে organize করা হয়।
MongoDB সাধারণত BSON document ব্যবহার করে data store করে।
PostgreSQL relational data structure এবং SQL ব্যবহার করে data manage করে।
MongoDB-তে document structure flexible হতে পারে, তবে validation implement করা যায়।
PostgreSQL-এ schema, data type এবং constraint দিয়ে data structure define করা হয়।
MongoDB-তে relationships references অথবা embedded documents-এর মাধ্যমে represent করা যায়।
PostgreSQL-এ Foreign Key এবং JOIN ব্যবহার করে relational data manage করা যায়।
MongoDB document-oriented data model-এর জন্য উপযুক্ত হতে পারে।
PostgreSQL structured relational data, complex queries এবং relational integrity-এর জন্য উপযুক্ত হতে পারে।
Database নির্বাচন application-এর requirements, data model, query pattern এবং consistency needs-এর উপর নির্ভর করে।

## Q14. Authentication এবং Authorization-এর মধ্যে পার্থক্য কী?

Authentication হলো User-এর Identity verify করার process।
Authentication-এর মাধ্যমে Server বুঝতে পারে User কে।
যেমন Email এবং Password দিয়ে Login করা Authentication-এর একটি উদাহরণ।
Login successful হলে User authenticated হয়।
Authorization হলো User কোন Resource অথবা Action access করতে পারবে তা নির্ধারণ করার process।
যেমন একজন Admin User Management Dashboard access করতে পারে।
কিন্তু সাধারণ User হয়তো Admin Dashboard access করতে পারবে না।
একজন User authenticated হলেও তার সব Resource access করার permission থাকবে না।
Authentication Identity verify করে, আর Authorization Access Permission determine করে।
Authentication-এর ক্ষেত্রে Login এবং Token Verification গুরুত্বপূর্ণ।
Authorization-এর ক্ষেত্রে Role, Permission এবং Access Control গুরুত্বপূর্ণ।
তাই Secure Application তৈরির জন্য Authentication এবং Authorization দুটোই প্রয়োজন।

## Q15. 401 এবং 403 Status Code-এর মধ্যে পার্থক্য কী?

HTTP 401 এবং 403 দুটি Security-related status code।
401 Unauthorized status code সাধারণত Authentication missing অথবা invalid হলে ব্যবহার করা হয়।
যেমন কোনো Protected API access করতে প্রয়োজনীয় token না থাকলে 401 response পাওয়া যেতে পারে।
Invalid বা expired token-এর ক্ষেত্রেও API সাধারণত 401 response দিতে পারে।
403 Forbidden status code বোঝায় request বুঝতে পারলেও Server requested action allow করছে না।
যেমন একজন authenticated সাধারণ User Admin-only API access করতে চাইলে 403 পাওয়া যেতে পারে।
401-এর ক্ষেত্রে Authentication issue থাকে।
403-এর ক্ষেত্রে Authorization বা Permission issue থাকে।
401 response-এর মাধ্যমে Client-কে authentication করতে বা credentials ঠিক করতে বলা যেতে পারে।
403 response বোঝায় বর্তমান identity-এর জন্য requested access অনুমোদিত নয়।
তাই Authentication এবং Authorization issue handle করার জন্য 401 ও 403 আলাদাভাবে ব্যবহার করা হয়।