# Full-Stack Web Development — Learning Notes (Part 2)

এই README-তে Real-World Full-Stack Project Development-এর গুরুত্বপূর্ণ বিষয়গুলো আলোচনা করা হয়েছে। এখানে File Management, Payment, Architecture, Testing, Deployment, Scalability এবং Project-Level Engineering Concepts অন্তর্ভুক্ত রয়েছে।

---

# 9. File and Media Management

### 9.1 File Upload

- File Upload-এর মাধ্যমে user application-এ image, document, video বা অন্য file পাঠাতে পারে।
- Frontend-এ সাধারণত `multipart/form-data` ব্যবহার করে file backend-এ পাঠানো হয়।
- Backend file type, size এবং user permission validate করে।
- File storage হিসেবে local storage, cloud storage অথবা object storage ব্যবহার করা যায়।

### 9.2 Multer

- Multer হলো Express middleware, যা `multipart/form-data` request handle করতে সাহায্য করে।
- এটি uploaded file-এর information এবং file content access করার সুবিধা দেয়।
- Local disk storage অথবা memory storage configure করা যায়।
- File size limit, MIME type validation এবং secure filename handling implement করা জরুরি।

### 9.3 Cloudinary

- Cloudinary হলো cloud-based media management service।
- Image এবং video upload, transformation, optimization ও delivery-এর জন্য এটি ব্যবহার করা যায়।
- Backend থেকে Cloudinary API call করে uploaded media-এর URL database-এ save করা যায়।
- Production application-এ API secret frontend-এ না রেখে backend environment variable-এ রাখা উচিত।

### 9.4 Object Storage

- Object Storage হলো file ও media-এর মতো unstructured data store করার system।
- AWS S3, Cloudflare R2 এবং Google Cloud Storage এর উদাহরণ।
- Database-এ সাধারণত file binary না রেখে file URL, storage key এবং metadata রাখা হয়।
- বড় application-এ scalable file storage এবং delivery-এর জন্য object storage কার্যকর।

### 9.5 Local Storage vs Cloud Storage

- Local Storage বলতে application server-এর filesystem-এ file রাখা বোঝায়।
- Cloud Storage file-কে external storage service-এ রাখে, যা আলাদা করে scale ও manage করা যায়।
- Local file storage ছোট project বা development-এর জন্য সহজ হলেও multiple server instance-এর ক্ষেত্রে সমস্যা তৈরি করতে পারে।
- Production environment-এ cloud বা object storage সাধারণত বেশি scalable solution।

### 9.6 Image Optimization

- Image Optimization image-এর file size কমিয়ে loading performance উন্নত করে।
- WebP বা AVIF-এর মতো modern image format ব্যবহার করা যায়।
- Responsive image এবং appropriate dimensions ব্যবহার করলে অপ্রয়োজনীয় বড় image download হয় না।
- Lazy Loading ব্যবহার করে viewport-এর বাইরে থাকা image পরে load করা যায়।

### 9.7 Signed URL

- Signed URL হলো নির্দিষ্ট permission এবং expiration time-সহ তৈরি করা temporary URL।
- এটি private file access বা direct upload-এর ক্ষেত্রে ব্যবহার করা যায়।
- Server authorized user verify করে signed URL generate করতে পারে।
- Expired URL আর access করা যাবে না, ফলে private resource-এর access control উন্নত হয়।

---

# 10. Payment and Transaction Management

### 10.1 Payment Gateway

- Payment Gateway হলো application এবং payment provider-এর মধ্যে payment communication-এর ব্যবস্থা।
- Stripe, SSLCommerz এবং bKash-এর মতো provider payment integration support করে।
- Frontend payment initiate করতে পারে, কিন্তু final payment verification backend-এ করতে হয়।
- Payment status এবং transaction reference database-এ store করা গুরুত্বপূর্ণ।

### 10.2 Payment Lifecycle

- একটি payment সাধারণত `PENDING`, `PROCESSING`, `SUCCEEDED` অথবা `FAILED` status-এর মধ্য দিয়ে যেতে পারে।
- User payment initiate করলে application প্রথমে pending transaction তৈরি করতে পারে।
- Payment provider-এর confirmation পাওয়ার পর backend transaction status update করে।
- Payment status transition-এর জন্য clear business rules এবং validation থাকা জরুরি।

### 10.3 Server-Side Payment Verification

- Frontend থেকে payment successful message পেলেই order confirmed করা নিরাপদ নয়।
- Backend payment provider-এর server-side API বা signed webhook-এর মাধ্যমে payment verify করে।
- Amount, currency, transaction ID এবং order reference মিলিয়ে দেখা উচিত।
- Verification successful হলেই application payment status `SUCCEEDED` করতে পারে।

### 10.4 Webhooks

- Webhook হলো external service থেকে application-এর server-এ পাঠানো event notification।
- Payment provider payment success, failure অথবা refund-এর মতো event webhook-এর মাধ্যমে জানাতে পারে।
- Backend webhook signature verify করে event process করে।
- Webhook duplicate delivery হতে পারে, তাই idempotency এবং event processing state maintain করা জরুরি।

### 10.5 Idempotent Payment Processing

- Payment request retry হলে একই payment একাধিকবার process হওয়ার ঝুঁকি থাকে।
- Idempotency Key ব্যবহার করে একই logical request-এর জন্য duplicate transaction prevent করা যায়।
- Server key এবং request result store করে, যাতে duplicate request এলে আগের result return করা যায়।
- Payment, order creation এবং wallet operation-এর মতো critical workflow-এ এটি গুরুত্বপূর্ণ।

### 10.6 Refund Management

- Refund হলো successful payment-এর সম্পূর্ণ বা আংশিক অর্থ customer-কে ফেরত দেওয়া।
- Refund request তৈরি করার আগে original transaction এবং refund eligibility verify করতে হয়।
- Refund-এর নিজস্ব status থাকতে পারে, যেমন `PENDING`, `PROCESSING`, `SUCCEEDED` এবং `FAILED`।
- Refund history ও provider reference সংরক্ষণ করলে financial reconciliation সহজ হয়।

### 10.7 Wallet and Ledger System

- Wallet system user-এর available balance এবং financial activity manage করে।
- Ledger হলো প্রতিটি financial transaction-এর record রাখার ব্যবস্থা।
- প্রতিটি transaction-এ debit ও credit entry রাখা হলে financial history trace করা যায়।
- Balance update এবং ledger entry একই database transaction-এর মধ্যে execute করা গুরুত্বপূর্ণ।

### 10.8 Database Transaction in Payment

- Payment-related operation-এ একাধিক database change একসঙ্গে execute করতে হতে পারে।
- উদাহরণ: payment success হলে order status update এবং transaction record save করা।
- ACID transaction ব্যবহার করে related database operation atomic রাখা যায়।
- External payment gateway-এর operation database transaction-এর বাইরে ঘটে, তাই webhook ও reconciliation flow আলাদাভাবে design করতে হয়।

---

# 11. Application Architecture

### 11.1 Monolithic Architecture

- Monolithic Architecture-এ application-এর বিভিন্ন feature একটি single deployable application-এর মধ্যে থাকে।
- User, Product, Order এবং Payment module একই codebase-এ থাকতে পারে।
- ছোট ও medium application-এর জন্য এটি সহজে develop, test এবং deploy করা যায়।
- Application বড় হলে module coupling এবং independent scaling কঠিন হতে পারে।

### 11.2 Layered Architecture

- Layered Architecture-এ application-কে responsibility অনুযায়ী বিভিন্ন layer-এ ভাগ করা হয়।
- সাধারণ layer হলো Presentation, Controller, Service এবং Data Access Layer।
- প্রতিটি layer নির্দিষ্ট responsibility পালন করে এবং অন্য layer-এর সঙ্গে defined interface-এর মাধ্যমে communicate করে।
- Separation of concerns maintainability এবং testability উন্নত করে।

### 11.3 MVC Architecture

- MVC-এর পূর্ণরূপ Model, View এবং Controller।
- Model data ও business-related structure represent করে।
- View user interface represent করে, আর Controller request এবং application flow coordinate করে।
- MVC application code organize করতে সাহায্য করে, যদিও real-world project-এ Service Layer-এর মতো অতিরিক্ত layer-ও ব্যবহার করা হয়।

### 11.4 Clean Architecture

- Clean Architecture application-এর core business logic-কে external framework এবং infrastructure থেকে আলাদা রাখে।
- Business rules যেন database বা web framework-এর উপর সরাসরি নির্ভর না করে, সেটি এর একটি গুরুত্বপূর্ণ লক্ষ্য।
- Dependency Rule অনুযায়ী outer layer inner layer-এর উপর depend করতে পারে, উল্টোটা নয়।
- বড় application-এ business logic test ও maintain করার সুবিধা দিতে পারে।

### 11.5 Microservices Architecture

- Microservices Architecture-এ application-কে ছোট এবং independently deployable service-এ ভাগ করা হয়।
- প্রতিটি service নির্দিষ্ট business capability handle করে, যেমন Auth, Order, Payment বা Notification।
- Service-গুলো HTTP API, message broker অথবা event-driven communication-এর মাধ্যমে interact করতে পারে।
- Independent scaling ও deployment সুবিধা থাকলেও distributed system-এর complexity বাড়ে।

### 11.6 API Gateway

- API Gateway client এবং backend services-এর মধ্যে একটি entry point হিসেবে কাজ করে।
- এটি routing, authentication, rate limiting এবং request aggregation handle করতে পারে।
- Client সরাসরি অনেক service-এর সঙ্গে communicate না করে gateway-এর মাধ্যমে request পাঠাতে পারে।
- Microservices architecture-এ gateway client-side complexity কমাতে সাহায্য করে।

### 11.7 Service-to-Service Communication

- Microservices একে অপরের সঙ্গে synchronous অথবা asynchronous communication করতে পারে।
- HTTP বা gRPC synchronous communication-এর উদাহরণ।
- Kafka বা RabbitMQ message-based asynchronous communication support করে।
- Service failure, timeout, retry এবং duplicate message handle করার জন্য communication strategy design করা জরুরি।

### 11.8 Message Queue

- Message Queue producer এবং consumer-এর মধ্যে asynchronous communication enable করে।
- Producer message publish করে এবং consumer পরে সেটি process করে।
- Email notification, background report generation এবং order processing-এর মতো কাজে এটি ব্যবহার করা যায়।
- RabbitMQ এবং Amazon SQS হলো message queue service-এর উদাহরণ।

### 11.9 Event-Driven Architecture

- Event-Driven Architecture-এ system-এর component-গুলো event publish ও consume করে communicate করে।
- উদাহরণ: `OrderPlaced` event তৈরি হলে Notification Service customer-কে email পাঠাতে পারে।
- Producer এবং consumer loosely coupled থাকতে পারে।
- Event ordering, duplicate delivery, retry এবং failure recovery design করা গুরুত্বপূর্ণ।

### 11.10 Docker

- Docker application এবং তার dependencies-কে container-এর মধ্যে package করতে সাহায্য করে।
- Container application-কে different environment-এ consistentভাবে run করতে সাহায্য করে।
- `Dockerfile` দিয়ে image তৈরি করা হয় এবং image থেকে container run করা যায়।
- Development, testing এবং deployment workflow consistent রাখতে Docker ব্যবহার করা হয়।

### 11.11 Docker Compose

- Docker Compose দিয়ে একাধিক container-based service একসঙ্গে configure ও run করা যায়।
- একটি project-এ frontend, backend এবং database service define করা সম্ভব।
- `docker-compose.yml` file-এ ports, environment variables, volumes এবং dependencies configure করা যায়।
- Local development-এ complete application environment চালু করতে এটি খুব useful।

### 11.12 Redis and Caching

- Redis হলো in-memory data store, যা caching এবং অন্যান্য data structure-based operation-এর জন্য ব্যবহার করা হয়।
- Frequently accessed data cache করলে database-এর repeated query কমানো যায়।
- Cache expiration বা TTL নির্ধারণ করে data কতক্ষণ cache-এ থাকবে তা control করা যায়।
- Cache invalidation এবং stale data handling সঠিকভাবে design করা গুরুত্বপূর্ণ।

---

# 12. Testing and Debugging

### 12.1 Unit Testing

- Unit Testing application-এর ছোট individual function বা component test করে।
- একটি function expected input পেলে expected output দেয় কি না তা যাচাই করা হয়।
- Jest এবং Vitest JavaScript ecosystem-এর popular testing tools।
- Unit test business logic-এর bug দ্রুত identify করতে সাহায্য করে।

### 12.2 Integration Testing

- Integration Testing একাধিক component বা module একসঙ্গে সঠিকভাবে কাজ করছে কি না তা যাচাই করে।
- উদাহরণ: API endpoint database-এর সঙ্গে correctly communicate করছে কি না।
- Test database এবং mock external service ব্যবহার করে integration test করা যায়।
- এটি individual unit test-এর বাইরে component interaction-এর সমস্যা ধরতে সাহায্য করে।

### 12.3 End-to-End Testing

- End-to-End Testing application-এর complete user workflow test করে।
- উদাহরণ: user login করবে, product select করবে এবং order place করবে।
- Playwright ও Cypress browser-based E2E testing-এর জন্য ব্যবহার করা যায়।
- E2E test user-এর perspective থেকে application-এর overall behavior verify করে।

### 12.4 API Testing

- API Testing endpoint-এর request এবং response behavior verify করে।
- HTTP method, status code, response body এবং validation behavior test করা হয়।
- Postman দিয়ে manual API testing এবং automated test collection তৈরি করা যায়।
- Authentication, authorization এবং error scenario-ও test করা উচিত।

### 12.5 Mocking

- Mocking ব্যবহার করে real dependency-এর পরিবর্তে controlled fake implementation ব্যবহার করা হয়।
- Unit test-এ database, payment gateway বা external API mock করা যেতে পারে।
- এতে test দ্রুত এবং predictable হয়।
- তবে integration test-এ actual component interaction test করাও জরুরি।

### 12.6 Debugging

- Debugging হলো application-এর bug বা unexpected behavior-এর কারণ খুঁজে বের করার process।
- Browser DevTools, Node.js debugger এবং IDE debugger ব্যবহার করা যায়।
- Error message, stack trace এবং network request inspect করে problem isolate করা যায়।
- অনুমান করে code পরিবর্তন না করে reproducible test case তৈরি করে root cause খুঁজে বের করা ভালো।

### 12.7 Logging and Monitoring

- Logging application-এর runtime event ও error record করে।
- Monitoring application-এর availability, performance এবং resource usage observe করে।
- Structured logs এবং request ID ব্যবহার করলে distributed request trace করা সহজ হয়।
- Production issue identify করতে logs, metrics এবং alerts একসঙ্গে কাজে লাগে।

---

# 13. Deployment and DevOps

### 13.1 Git and GitHub

- Git হলো distributed version control system, যা source code-এর change track করে।
- GitHub Git repository host করে এবং collaboration-এর সুবিধা দেয়।
- `commit`, `branch`, `merge` এবং `pull request` team development-এর গুরুত্বপূর্ণ concept।
- Meaningful commit message এবং ছোট logical commit maintain করা ভালো practice।

### 13.2 Environment Configuration

- Application-এর development, testing এবং production environment-এর configuration আলাদা হতে পারে।
- Database URL, API endpoint এবং secret environment variable দিয়ে manage করা যায়।
- Production secret কখনো source code বা public repository-তে রাখা উচিত নয়।
- Environment-specific configuration deployment error কমাতে সাহায্য করে।

### 13.3 Build Process

- Build process source code-কে deployment-এর উপযোগী format-এ transform করে।
- Frontend build-এর সময় JavaScript, CSS এবং asset optimize করা হতে পারে।
- React বা Next.js application-এ production build generate করে deploy করা হয়।
- Build failure হলে dependency, configuration এবং compile error check করতে হয়।

### 13.4 CI/CD

- CI (Continuous Integration) code change-এর পর automated build ও test চালাতে সাহায্য করে।
- CD (Continuous Delivery/Deployment) validated application deploy করার workflow automate করে।
- GitHub Actions-এর মাধ্যমে build, test এবং deployment pipeline তৈরি করা যায়।
- CI/CD manual deployment effort কমায় এবং deployment consistency উন্নত করে।

### 13.5 Frontend Deployment

- Frontend application Vercel, Netlify বা static hosting platform-এ deploy করা যায়।
- Deployment-এর আগে production build এবং environment configuration verify করতে হয়।
- SPA routing ব্যবহার করলে direct URL access-এর জন্য hosting fallback configuration প্রয়োজন হতে পারে।
- Deployment-এর পরে live application-এর route, API connection এবং asset loading test করা উচিত।

### 13.6 Backend Deployment

- Backend application server বা cloud platform-এ deploy করা হয়।
- Production environment-এ port, environment variable, database connection এবং CORS configure করতে হয়।
- Application health check endpoint দিয়ে service healthy আছে কি না verify করা যায়।
- Logs ও monitoring configure করলে production issue identify করা সহজ হয়।

### 13.7 Database Deployment and Migration

- Production database development database থেকে আলাদা environment-এ রাখা উচিত।
- Schema change migration-এর মাধ্যমে version control করা যায়।
- Deployment-এর সময় migration execution order এবং backward compatibility বিবেচনা করা জরুরি।
- Production migration-এর আগে backup এবং rollback strategy পরিকল্পনা করা ভালো।

### 13.8 Domain and DNS

- Domain হলো website-এর human-readable address, যেমন `example.com`।
- DNS domain name-কে সংশ্লিষ্ট IP address বা hosting target-এর সঙ্গে resolve করে।
- A, AAAA এবং CNAME হলো commonly used DNS record type।
- Domain, DNS এবং SSL configuration সঠিক না হলে website access বা HTTPS connection সমস্যা হতে পারে।

### 13.9 Reverse Proxy

- Reverse Proxy client request গ্রহণ করে এবং প্রয়োজনীয় backend server-এ forward করে।
- এটি load balancing, TLS termination এবং request routing করতে পারে।
- Nginx একটি popular reverse proxy server।
- Multiple backend instance-এর সামনে reverse proxy ব্যবহার করলে traffic management সহজ হয়।

---

# 14. Advanced Real-World Concepts

### 14.1 WebSocket

- WebSocket client এবং server-এর মধ্যে persistent, bidirectional communication তৈরি করে।
- HTTP request-response model-এর মতো প্রতিবার নতুন request না পাঠিয়ে connection open রাখা যায়।
- Live chat, notification এবং collaborative application-এ WebSocket ব্যবহার করা হয়।
- Connection lifecycle, authentication এবং reconnection logic implement করা জরুরি।

### 14.2 WebRTC

- WebRTC browser ও device-এর মধ্যে real-time audio, video এবং data communication enable করে।
- Video calling, voice calling এবং peer-to-peer data sharing-এ এটি ব্যবহার করা যায়।
- Connection establish করার জন্য signaling, ICE এবং STUN/TURN-এর মতো concept গুরুত্বপূর্ণ।
- WebRTC media communication-এর জন্য ব্যবহৃত হয়, আর signaling mechanism আলাদাভাবে implement করতে হয়।

### 14.3 Server-Sent Events (SSE)

- SSE server থেকে client-এর দিকে one-way real-time event stream পাঠাতে সাহায্য করে।
- Browser-এর `EventSource` API ব্যবহার করে SSE connection তৈরি করা যায়।
- Live notification, progress update এবং streaming status-এর মতো use case-এ এটি ব্যবহার করা যায়।
- WebSocket-এর মতো bidirectional communication প্রয়োজন না হলে SSE সহজ বিকল্প হতে পারে।

### 14.4 Background Jobs

- Background Job হলো এমন কাজ, যা user request-এর immediate response-এর বাইরে process করা হয়।
- Email sending, report generation এবং image processing এর উদাহরণ।
- Queue ও worker ব্যবহার করে background task process করা যায়।
- Retry, failure handling এবং job status tracking implement করা গুরুত্বপূর্ণ।

### 14.5 Caching Strategy

- Caching frequently accessed data temporary storage-এ রেখে response time কমাতে সাহায্য করে।
- Cache-aside pattern-এ application প্রথমে cache check করে, miss হলে database থেকে data এনে cache-এ রাখে।
- TTL নির্ধারণ করে cached data কতক্ষণ valid থাকবে তা control করা যায়।
- Cache invalidation না করলে stale বা outdated data return হতে পারে।

### 14.6 Database Locking

- Database Locking concurrent transaction-এর মধ্যে conflicting operation control করতে সাহায্য করে।
- Pessimistic Locking-এ data access-এর সময় lock নেওয়া হয়।
- Optimistic Locking-এ update করার সময় version বা condition check করে conflict detect করা হয়।
- Inventory, wallet এবং booking-এর মতো concurrent operation-এ locking গুরুত্বপূর্ণ।

### 14.7 Race Condition

- Race Condition ঘটে যখন একাধিক operation-এর result তাদের execution timing বা order-এর উপর নির্ভর করে।
- উদাহরণ: দুই user একই সময়ে শেষ available seat book করার চেষ্টা করলে duplicate booking হতে পারে।
- Database transaction, row-level locking এবং atomic update দিয়ে এই ধরনের সমস্যা prevent করা যায়।
- শুধু frontend validation দিয়ে concurrency problem solve করা যায় না।

### 14.8 Scalability

- Scalability হলো application-এর workload বাড়লেও performance বজায় রেখে system expand করার ক্ষমতা।
- Vertical Scaling-এ একটি server-এর CPU বা RAM বাড়ানো হয়।
- Horizontal Scaling-এ একাধিক server instance যোগ করা হয়।
- Database optimization, caching, load balancing এবং stateless service scalability উন্নত করতে সাহায্য করে।

### 14.9 Load Balancing

- Load Balancer incoming request একাধিক server instance-এর মধ্যে distribute করে।
- এটি traffic distribution এবং server availability improve করতে সাহায্য করে।
- Round Robin এবং Least Connections হলো common load-balancing strategy।
- Health check ব্যবহার করে unhealthy instance-এ traffic পাঠানো বন্ধ করা যায়।

### 14.10 Database Replication

- Replication-এর মাধ্যমে একটি database-এর data অন্য database server-এ copy বা synchronize করা হয়।
- Primary–Replica architecture-এ write operation primary server-এ এবং কিছু read operation replica-তে পাঠানো যেতে পারে।
- Read scalability এবং availability উন্নত করতে replication ব্যবহার করা যায়।
- Replication lag-এর কারণে replica-তে কিছু সময় stale data থাকতে পারে।

### 14.11 Database Sharding

- Sharding হলো বড় database-কে একাধিক independent partition বা shard-এ ভাগ করা।
- প্রতিটি shard dataset-এর একটি নির্দিষ্ট অংশ store করে।
- User ID বা geographic region-এর মতো shard key ব্যবহার করে data distribute করা যায়।
- Sharding scalability বাড়াতে পারে, তবে cross-shard query এবং transaction complexity তৈরি করে।

---

# 15. Project-Level Engineering Skills

### 15.1 Requirement Analysis

- Requirement Analysis হলো software তৈরি করার আগে system কী করবে তা বোঝার process।
- Functional Requirement system-এর feature এবং behavior describe করে।
- Non-Functional Requirement performance, security, scalability এবং reliability-এর মতো quality describe করে।
- Requirement পরিষ্কার না হলে development-এর সময় ভুল assumption এবং rework তৈরি হতে পারে।

### 15.2 BRD, PRD and SRS

- BRD (Business Requirements Document) business goals এবং high-level requirements describe করে।
- PRD (Product Requirements Document) product feature, user experience এবং expected behavior explain করে।
- SRS (Software Requirements Specification) system-এর functional ও non-functional requirements বিস্তারিতভাবে define করে।
- এই document-গুলো stakeholder, designer, developer এবং tester-এর মধ্যে shared understanding তৈরি করে।

### 15.3 Use Case and User Story

- Use Case describe করে কোনো actor system-এর সঙ্গে কীভাবে interact করে।
- User Story সাধারণত user-এর perspective থেকে feature requirement প্রকাশ করে।
- উদাহরণ: "As a customer, I want to track my parcel so that I can know its delivery status."
- Acceptance Criteria define করে feature কখন complete বা acceptable বলে বিবেচিত হবে।

### 15.4 Database Design

- Database Design-এর শুরুতে entity, attribute এবং তাদের relationship identify করতে হয়।
- ER Diagram entity এবং relationship-এর visual representation তৈরি করে।
- Primary Key, Foreign Key, constraints এবং normalization ব্যবহার করে data structure design করা হয়।
- Business rules এবং expected queries বিবেচনা করে database design করা উচিত।

### 15.5 API Design

- API Design-এর সময় resource, endpoint, HTTP method এবং request-response structure define করতে হয়।
- REST API-তে resource-oriented URL ব্যবহার করা হয়, যেমন `/users` এবং `/orders`।
- Validation, status code, pagination, filtering এবং error response আগে থেকেই পরিকল্পনা করা উচিত।
- Consistent API contract frontend ও backend integration সহজ করে।

### 15.6 System Design

- System Design হলো requirement অনুযায়ী application-এর overall architecture ও component interaction plan করা।
- এতে frontend, backend, database, cache, message queue এবং external service-এর ভূমিকা নির্ধারণ করা হয়।
- Functional requirement-এর পাশাপাশি scalability, reliability, security এবং performance বিবেচনা করতে হয়।
- ছোট problem থেকে শুরু করে ধীরে ধীরে bottleneck ও failure scenario identify করা ভালো approach।

### 15.7 Edge Case Handling

- Edge Case হলো এমন unusual বা boundary condition, যা সাধারণ workflow-এর বাইরে ঘটতে পারে।
- উদাহরণ: empty input, duplicate request, invalid ID, expired token এবং insufficient balance।
- Happy Path-এর পাশাপাশি failure scenario design ও test করা উচিত।
- Edge case handle করলে application production environment-এ বেশি reliable হয়।

### 15.8 Git Workflow

- Git Workflow team-এর মধ্যে code change manage করার shared process।
- Feature branch-এ নতুন কাজ করে Pull Request-এর মাধ্যমে main branch-এ merge করা যায়।
- Code review-এর মাধ্যমে bug, security issue এবং design problem identify করা সম্ভব।
- Conflict resolve, meaningful commit এবং branch management জানা team development-এর জন্য গুরুত্বপূর্ণ।

### 15.9 Code Review

- Code Review হলো অন্য developer-এর code change review করার process।
- এর মাধ্যমে code quality, readability, maintainability এবং potential bug যাচাই করা হয়।
- Review-এর সময় শুধু code কাজ করছে কি না নয়, বরং solution maintainable ও secure কি না তাও দেখতে হয়।
- Constructive feedback team learning এবং engineering standard উন্নত করে।

### 15.10 Documentation

- Documentation application কীভাবে কাজ করে এবং কীভাবে ব্যবহার বা maintain করতে হয় তা explain করে।
- README-তে project overview, technology stack, setup instruction এবং API information রাখা যায়।
- API documentation-এ endpoint, method, parameters, authentication এবং response example উল্লেখ করা উচিত।
- ভালো documentation নতুন developer-এর onboarding এবং future maintenance সহজ করে।

### 15.11 Performance Optimization

- Performance Optimization application-এর response time এবং resource usage উন্নত করার process।
- Frontend-এ code splitting, lazy loading এবং image optimization ব্যবহার করা যায়।
- Backend-এ efficient query, indexing, caching এবং pagination performance improve করে।
- Optimization করার আগে measurement ও profiling করে bottleneck identify করা উচিত।

### 15.12 Maintainability and Clean Code

- Maintainable code এমনভাবে লেখা হয়, যাতে অন্য developer সহজে বুঝতে, update করতে এবং test করতে পারে।
- Meaningful naming, small functions এবং separation of concerns maintainability উন্নত করে।
- Duplicate logic কমিয়ে reusable function ও component তৈরি করা উচিত।
- Clean Code মানে শুধু কম code নয়; বরং readable, predictable এবং maintainable code।

---

# Final Interview Preparation Checklist

## Fundamentals
- [ ] Explain Client–Server Architecture.
- [ ] Explain HTTP and HTTPS.
- [ ] Explain Request–Response Lifecycle.
- [ ] Explain HTTP Methods and Status Codes.
- [ ] Explain CORS and Preflight Request.
- [ ] Explain Cookies and Sessions.

## Authentication and Security
- [ ] Authentication vs Authorization.
- [ ] Password Hashing.
- [ ] JWT Header, Payload and Signature.
- [ ] Access Token vs Refresh Token.
- [ ] RBAC.
- [ ] SQL Injection, XSS and CSRF.
- [ ] Rate Limiting and Idempotency.

## Frontend and Backend
- [ ] React Components, Props and State.
- [ ] React Hooks and useEffect.
- [ ] React Router and Protected Routes.
- [ ] Node.js Event Loop.
- [ ] Express Middleware.
- [ ] Controller and Service Layer.
- [ ] Centralized Error Handling.

## Database and Architecture
- [ ] SQL vs NoSQL.
- [ ] Primary Key and Foreign Key.
- [ ] Database Normalization.
- [ ] Indexing and Joins.
- [ ] ACID Properties.
- [ ] Monolithic vs Microservices.
- [ ] API Gateway and Message Queue.
- [ ] Docker and Docker Compose.

## Real-World Engineering
- [ ] Payment Verification and Webhooks.
- [ ] File Upload and Object Storage.
- [ ] Unit, Integration and E2E Testing.
- [ ] CI/CD and Deployment.
- [ ] WebSocket and WebRTC.
- [ ] Caching and Background Jobs.
- [ ] Race Condition and Database Locking.
- [ ] Requirement Analysis and System Design.

---

# Learning Strategy

1. প্রথমে প্রতিটি concept-এর basic definition বুঝবে।
2. এরপর একটি ছোট code example implement করবে।
3. তারপর নিজের project-এ concept-টি কোথায় ব্যবহার করা যায় তা identify করবে।
4. প্রতিটি topic-এর জন্য "Why do we use it?" এবং "What happens if we don't use it?" প্রশ্নের উত্তর তৈরি করবে।
5. সবশেষে নিজের ভাষায় concept-টি explain করার practice করবে।

**Remember:** শুধু definition মুখস্থ করলেই হবে না। একজন Software Engineer হিসেবে তোমাকে বুঝতে হবে একটি concept কেন ব্যবহার করা হয়, কীভাবে কাজ করে এবং real-world problem solve করতে কীভাবে সাহায্য করে।