# When to Use PostgreSQL, MySQL, and MongoDB?

### 1. PostgreSQL
- **English:** Use when your application requires complex relationships, advanced SQL queries, strong data consistency, and reliable transactions.
- **বাংলা:** যখন অ্যাপ্লিকেশনে জটিল টেবিলের সম্পর্ক, উন্নত SQL Query, ডেটার সঠিকতা এবং নির্ভরযোগ্য Transaction প্রয়োজন হয়, তখন PostgreSQL ব্যবহার করা হয়।
- **Examples:** Banking Systems, Train Ticket Booking Systems, Financial Applications.

### 2. MySQL
- **English:** Use when your application needs a simple, reliable relational database for traditional web applications and e-commerce platforms.
- **বাংলা:** যখন সাধারণ Web Application, Website বা E-commerce Platform-এর জন্য সহজ ও নির্ভরযোগ্য Relational Database প্রয়োজন হয়, তখন MySQL ব্যবহার করা হয়।
- **Examples:** WordPress Websites, Blogs, Content Management Systems.

### 3. MongoDB
- **English:** Use when your application requires flexible schemas, document-based data storage, and frequently changing or nested data structures.
- **বাংলা:** যখন অ্যাপ্লিকেশনে Flexible Schema, Document-based Data Storage এবং পরিবর্তনশীল বা Nested Data Structure প্রয়োজন হয়, তখন MongoDB ব্যবহার করা হয়।
- **Examples:** Chat Applications, Real-time Messaging Systems, Content Management Systems.


# What is Flexible Schema?

## Definition

Flexible Schema means the database does not require every document to follow exactly the same structure. You can add, remove, or modify fields without requiring every document to have identical fields.

Flexible Schema বলতে বোঝায়, Database-এ প্রতিটি Document-এর Structure একই রকম হওয়া বাধ্যতামূলক নয়। প্রয়োজন অনুযায়ী নতুন Field যোগ করা, বাদ দেওয়া বা পরিবর্তন করা যায়।

## Example: MongoDB

Suppose you have a `users` collection in MongoDB.

### Document 1
```json
{
  "name": "Murad",
  "email": "murad@gmail.com"
}
```

### Document 2
```json
{
  "name": "Rahim",
  "email": "rahim@gmail.com",
  "age": 25,
  "address": "Dhaka"
}
```

---

# SQL & Backend Engineering Interview Preparation
A practical interview preparation guide covering SQL fundamentals, JOINs, query optimization, database indexes, duplicate records, REST API optimization, microservice failure handling, and backend troubleshooting.

**Database:** PostgreSQL
**Level:** Beginner to Intermediate
**Purpose:** Junior / Entry-Level Backend Engineer Interview Preparation

---

# Table of Contents

1. [SQL JOINs](https://chatgpt.com/c/6aee1195-0968-83ee-8898-dd4f76bb71b0#1-sql-joins)
2. [Difference Between INNER JOIN, LEFT JOIN, and RIGHT JOIN](https://chatgpt.com/c/6aee1195-0968-83ee-8898-dd4f76bb71b0#2-difference-between-inner-join-left-join-and-right-join)
3. [SQL JOIN Problem-Solving Patterns](https://chatgpt.com/c/6aee1195-0968-83ee-8898-dd4f76bb71b0#3-sql-join-problem-solving-patterns)
4. [GROUP BY vs ORDER BY](https://chatgpt.com/c/6aee1195-0968-83ee-8898-dd4f76bb71b0#4-group-by-vs-order-by)
5. [GROUP BY vs HAVING](https://chatgpt.com/c/6aee1195-0968-83ee-8898-dd4f76bb71b0#5-group-by-vs-having)
6. [WHERE vs HAVING](https://chatgpt.com/c/6aee1195-0968-83ee-8898-dd4f76bb71b0#6-where-vs-having)
7. [SQL Indexes](https://chatgpt.com/c/6aee1195-0968-83ee-8898-dd4f76bb71b0#7-sql-indexes)
8. [Find and Remove Duplicate Records](https://chatgpt.com/c/6aee1195-0968-83ee-8898-dd4f76bb71b0#8-find-and-remove-duplicate-records)
9. [Delete Top 100 Highest-Paid Employees](https://chatgpt.com/c/6aee1195-0968-83ee-8898-dd4f76bb71b0#9-delete-top-100-highest-paid-employees)
10. [Troubleshoot High CPU and Memory Usage](https://chatgpt.com/c/6aee1195-0968-83ee-8898-dd4f76bb71b0#10-troubleshoot-high-cpu-and-memory-usage)
11. [Optimize a Slow REST API](https://chatgpt.com/c/6aee1195-0968-83ee-8898-dd4f76bb71b0#11-optimize-a-slow-rest-api)
12. [Handle Microservice Failure](https://chatgpt.com/c/6aee1195-0968-83ee-8898-dd4f76bb71b0#12-handle-microservice-failure)
13. [Optimize Slow SQL Queries](https://chatgpt.com/c/6aee1195-0968-83ee-8898-dd4f76bb71b0#13-optimize-slow-sql-queries)
14. [Quick Interview Revision](https://chatgpt.com/c/6aee1195-0968-83ee-8898-dd4f76bb71b0#14-quick-interview-revision)

---

# 1. SQL JOINs
A `JOIN` is used to combine rows from two or more tables based on a related column between them.

## Sample Tables
**Customer**

CUSTOMER_IDCUSTOMER_NAME1Rahim2Karim3Hasan4Sakib5Rakib**Orders**

ORDER_IDCUSTOMER_IDAMOUNT10115000102230001031200010454000
## Types of SQL JOIN

### 1. INNER JOIN
**Definition:** Returns only matching records from both tables.

**Syntax:**

```
SELECT columns
FROM table1
INNER JOIN table2
    ON table1.common_column = table2.common_column;
```
**Example:** Find customers who have placed orders.

```
SELECT
    c.CUSTOMER_ID,
    c.CUSTOMER_NAME,
    o.ORDER_ID,
    o.AMOUNT
FROM Customer AS c
INNER JOIN Orders AS o
    ON c.CUSTOMER_ID = o.CUSTOMER_ID;
```
**Output:**

CUSTOMER_NAMEORDER_IDAMOUNTRahim1015000Karim1023000Rahim1032000Rakib1044000**Key Point:** Only matching records are returned.

### 2. LEFT JOIN (LEFT OUTER JOIN)
**Definition:** Returns all records from the left table and matching records from the right table. If no match exists, right-table columns contain `NULL`.

**Syntax:**

```
SELECT columns
FROM table1
LEFT JOIN table2
    ON table1.common_column = table2.common_column;
```
**Example:** Find all customers with their order information, including customers who have never placed an order.

```
SELECT
    c.CUSTOMER_ID,
    c.CUSTOMER_NAME,
    o.ORDER_ID,
    o.AMOUNT
FROM Customer AS c
LEFT JOIN Orders AS o
    ON c.CUSTOMER_ID = o.CUSTOMER_ID;
```
**Output:**

CUSTOMER_NAMEORDER_IDAMOUNTRahim1015000Rahim1032000Karim1023000HasanNULLNULLSakibNULLNULLRakib1044000**Key Point:** All customers are returned, whether they have orders or not.

### 3. RIGHT JOIN (RIGHT OUTER JOIN)
**Definition:** Returns all records from the right table and matching records from the left table. If no match exists, left-table columns contain `NULL`.

**Syntax:**

```
SELECT columns
FROM table1
RIGHT JOIN table2
    ON table1.common_column = table2.common_column;
```
**Example:**

```
SELECT
    c.CUSTOMER_NAME,
    o.ORDER_ID,
    o.AMOUNT
FROM Customer AS c
RIGHT JOIN Orders AS o
    ON c.CUSTOMER_ID = o.CUSTOMER_ID;
```
**Key Point:** All records from the right table (`Orders`) are returned.

### 4. FULL OUTER JOIN
**Definition:** Returns all records from both tables. Matching records are combined, while unmatched records contain `NULL` for the missing side.

**Syntax:**

```
SELECT columns
FROM table1
FULL OUTER JOIN table2
    ON table1.common_column = table2.common_column;
```
**Example:**

```
SELECT
    c.CUSTOMER_NAME,
    o.ORDER_ID,
    o.AMOUNT
FROM Customer AS c
FULL OUTER JOIN Orders AS o
    ON c.CUSTOMER_ID = o.CUSTOMER_ID;
```
**Key Point:** All records from both tables are included.

### 5. CROSS JOIN
**Definition:** Returns the Cartesian product of two tables. Every row from the first table is combined with every row from the second table.

**Syntax:**

```
SELECT columns
FROM table1
CROSS JOIN table2;
```
**Example:**

```
SELECT
    c.CUSTOMER_NAME,
    o.ORDER_ID
FROM Customer AS c
CROSS JOIN Orders AS o;
```
If the first table has 5 rows and the second table has 4 rows:

`5 Ã— 4 = 20 rows`

**Key Point:** No `ON` condition is required.

### 6. SELF JOIN
**Definition:** A table is joined with itself to compare rows within the same table.

**Example:** Find employees and their managers.

```
SELECT
    e.EMPLOYEE_NAME AS Employee,
    m.EMPLOYEE_NAME AS Manager
FROM Employee AS e
LEFT JOIN Employee AS m
    ON e.MANAGER_ID = m.EMPLOYEE_ID;
```
**Key Point:** Useful for hierarchical relationships.

---

# 2. Difference Between INNER JOIN, LEFT JOIN, and RIGHT JOIN
JOIN TypeReturned RecordsINNER JOINOnly matching records from both tablesLEFT JOINAll left-table records + matching right-table recordsRIGHT JOINAll right-table records + matching left-table recordsFULL OUTER JOINAll records from both tablesCROSS JOINEvery possible combinationSELF JOINJoins a table with itself**Easy Way to Remember:**

- `INNER JOIN` â†’ Only matching records.
- `LEFT JOIN` â†’ Keep everything from the left table.
- `RIGHT JOIN` â†’ Keep everything from the right table.
- `FULL OUTER JOIN` â†’ Keep everything from both tables.
- `CROSS JOIN` â†’ Every possible combination.
- `SELF JOIN` â†’ Join a table with itself.

---

# 3. SQL JOIN Problem-Solving Patterns
The most important skill in JOIN problems is understanding **which records you need to keep**.

## How to Choose the Right JOIN
RequirementJOIN to ConsiderOnly matching records from both tablesINNER JOINAll records from the left tableLEFT JOINAll records from the right tableRIGHT JOINAll records from both tablesFULL OUTER JOINRecords without a matchLEFT JOIN + IS NULL
## Example 1 â€” Find Customers Who Have Never Placed an Order
**Question:** Find all customers who have not placed any orders.

**How to Think:**

1. We need all customers, including those without orders.
2. Keep every record from the `Customer` table.
3. Use `LEFT JOIN`.
4. Unmatched orders will contain `NULL`.
5. Filter using `WHERE o.ORDER_ID IS NULL`.
**Answer:**

```
SELECT
    c.CUSTOMER_ID,
    c.CUSTOMER_NAME
FROM Customer AS c
LEFT JOIN Orders AS o
    ON c.CUSTOMER_ID = o.CUSTOMER_ID
WHERE o.ORDER_ID IS NULL;
```
**Output:**

CUSTOMER_IDCUSTOMER_NAME3Hasan4Sakib**Pattern:** `LEFT JOIN` + `IS NULL`

## Example 2 â€” Find Customers Who Have Placed at Least One Order
**Question:** Find customers who have placed at least one order.

**How to Think:**

1. We only need customers who have matching orders.
2. Use `INNER JOIN`.
3. Use `DISTINCT` because one customer may place multiple orders.
**Answer:**

```
SELECT DISTINCT
    c.CUSTOMER_ID,
    c.CUSTOMER_NAME
FROM Customer AS c
INNER JOIN Orders AS o
    ON c.CUSTOMER_ID = o.CUSTOMER_ID;
```
**Pattern:** `INNER JOIN` + `DISTINCT`

## Example 3 â€” Find All Customers, Including Those Without Orders
**Question:** Display all customers and their order information.

**Answer:**

```
SELECT
    c.CUSTOMER_ID,
    c.CUSTOMER_NAME,
    o.ORDER_ID,
    o.AMOUNT
FROM Customer AS c
LEFT JOIN Orders AS o
    ON c.CUSTOMER_ID = o.CUSTOMER_ID;
```
**Pattern:** `LEFT JOIN`

## Example 4 â€” Find All Orders, Including Orders Without a Matching Customer
**Question:** Display every order, even if the related customer does not exist.

**Answer:**

```
SELECT
    o.ORDER_ID,
    o.CUSTOMER_ID,
    c.CUSTOMER_NAME,
    o.AMOUNT
FROM Orders AS o
LEFT JOIN Customer AS c
    ON o.CUSTOMER_ID = c.CUSTOMER_ID;
```
**Alternative:** Use `RIGHT JOIN` with `Customer` on the left and `Orders` on the right.

**Pattern:** Preserve all records from the Orders table.

## Example 5 â€” Display All Customers and All Orders
**Question:** Display all customers and all orders, including unmatched records.

**Answer:**

```
SELECT
    c.CUSTOMER_ID,
    c.CUSTOMER_NAME,
    o.ORDER_ID,
    o.AMOUNT
FROM Customer AS c
FULL OUTER JOIN Orders AS o
    ON c.CUSTOMER_ID = o.CUSTOMER_ID;
```
**Pattern:** `FULL OUTER JOIN`

## Quick JOIN Selection Guide
Question KeywordsHow to ThinkSQL PatternWho has placed orders?Only matching recordsINNER JOINWho has never placed orders?Keep unmatched customersLEFT JOIN + IS NULLAll customersKeep every customerLEFT JOINAll ordersKeep every orderOrders LEFT JOIN CustomerAll records from both tablesKeep everythingFULL OUTER JOIN
---

# 4. GROUP BY vs ORDER BY

## GROUP BY
**Definition:** `GROUP BY` is used to group rows that have the same values in specified columns.

It is commonly used with aggregate functions:

- `COUNT()`
- `SUM()`
- `AVG()`
- `MIN()`
- `MAX()`
**Example:** Count employees in each department.

```
SELECT
    DEPARTMENT_ID,
    COUNT(*) AS TOTAL_EMPLOYEES
FROM Employee
GROUP BY DEPARTMENT_ID;
```
**Purpose:** Organize rows into groups and calculate aggregate values.

## ORDER BY
**Definition:** `ORDER BY` is used to sort query results in ascending or descending order.

- `ASC` â†’ Ascending order (default).
- `DESC` â†’ Descending order.
**Example:** Sort employees by salary from highest to lowest.

```
SELECT *
FROM Employee
ORDER BY SALARY DESC;
```
**Purpose:** Sort the result.

## Difference Between GROUP BY and ORDER BY
GROUP BYORDER BYGroups rows with the same valuesSorts query resultsCommonly used with aggregate functionsUsed with columns or expressionsProduces grouped resultsDoes not group recordsExample: Count employees by departmentExample: Sort employees by salary**Easy Way to Remember:**

- `GROUP BY` â†’ Make groups.
- `ORDER BY` â†’ Sort results.

---

# 5. GROUP BY vs HAVING

## GROUP BY
Groups records based on one or more columns.

**Example:**

```
SELECT
    DEPARTMENT_ID,
    COUNT(*) AS TOTAL_EMPLOYEES
FROM Employee
GROUP BY DEPARTMENT_ID;
```

## HAVING
**Definition:** `HAVING` filters grouped results based on aggregate conditions.

**Example:** Find departments with more than 5 employees.

```
SELECT
    DEPARTMENT_ID,
    COUNT(*) AS TOTAL_EMPLOYEES
FROM Employee
GROUP BY DEPARTMENT_ID
HAVING COUNT(*) > 5;
```

## Difference Between GROUP BY and HAVING
GROUP BYHAVINGCreates groupsFilters groupsGroups rows by specified columnsApplies conditions to grouped resultsOften used with aggregate functionsCommonly filters aggregate results**Easy Way to Remember:**

- `GROUP BY` â†’ Create groups.
- `HAVING` â†’ Filter groups.

---

# 6. WHERE vs HAVING

## WHERE
**Definition:** `WHERE` filters individual rows before grouping and aggregation.

**Example:** Find employees whose salary is greater than 50,000.

```
SELECT *
FROM Employee
WHERE SALARY > 50000;
```

## HAVING
**Definition:** `HAVING` filters grouped results after `GROUP BY`.

**Example:** Find departments where the average salary is greater than 60,000.

```
SELECT
    DEPARTMENT_ID,
    AVG(SALARY) AS AVG_SALARY
FROM Employee
GROUP BY DEPARTMENT_ID
HAVING AVG(SALARY) > 60000;
```

## Difference Between WHERE and HAVING
WHEREHAVINGFilters individual rowsFilters groupsApplied before GROUP BYApplied after GROUP BYUsually used with normal column conditionsCommonly used with aggregate conditionsCannot normally use aggregate functions directlyCan use aggregate functions
## Using WHERE and HAVING Together
**Question:** Find departments where employees earn more than 30,000 and the department's average salary is greater than 60,000.

```
SELECT
    DEPARTMENT_ID,
    AVG(SALARY) AS AVG_SALARY
FROM Employee
WHERE SALARY > 30000
GROUP BY DEPARTMENT_ID
HAVING AVG(SALARY) > 60000;
```
**Simplified Logical Execution Order:**

1. `FROM`
2. `WHERE`
3. `GROUP BY`
4. `HAVING`
5. `SELECT`
6. `ORDER BY`
7. `LIMIT`
**Easy Way to Remember:**

- `WHERE` â†’ Filter rows.
- `HAVING` â†’ Filter groups.

---

# 7. SQL Indexes
**Definition:** An SQL index is a database structure that helps retrieve records faster without scanning the entire table in many cases.

It works similarly to an index in a book.

## Example

```
SELECT *
FROM Employee
WHERE EMAIL = 'rahim@gmail.com';
```
If the table contains millions of records, searching without an index may require a full table scan.

Create an index:

```
CREATE INDEX idx_employee_email
ON Employee(EMAIL);
```
Now the database can use the index to search for matching email values more efficiently.

## Types of SQL Indexes
Index TypeDescriptionPrimary Key IndexCreated automatically for a primary key in PostgreSQLUnique IndexPrevents duplicate values in indexed columnsComposite IndexCreated using multiple columnsB-Tree IndexDefault PostgreSQL index type; useful for equality and range searchesHash IndexUseful for equality comparisonsPartial IndexIndexes only rows satisfying a condition
## Composite Index Example

```
CREATE INDEX idx_employee_dept_salary
ON Employee(DEPARTMENT_ID, SALARY);
```
This index can help queries filtering by `DEPARTMENT_ID` and queries filtering by both `DEPARTMENT_ID` and `SALARY`.

## Advantages

1. Faster data retrieval.
2. Improves search performance.
3. Can improve JOIN performance.
4. Can help with sorting and filtering.

## Disadvantages

1. Require additional storage.
2. Can slow down `INSERT`, `UPDATE`, and `DELETE` operations.
3. Need maintenance as data changes.
**Interview Tip:** Indexes improve read performance but can add overhead to write operations. Create indexes based on actual query patterns.

---

# 8. Find and Remove Duplicate Records

## Find Duplicate Records
**Question:** Find duplicate email addresses in the Employee table.

```
SELECT
    EMAIL,
    COUNT(*) AS TOTAL
FROM Employee
GROUP BY EMAIL
HAVING COUNT(*) > 1;
```
**Explanation:**

1. `GROUP BY EMAIL` groups employees with the same email.
2. `COUNT(*)` counts records in each group.
3. `HAVING COUNT(*) > 1` returns only duplicate groups.

## Find Complete Duplicate Rows
Identify duplicate employees based on their name and email.

```
SELECT
    EMPLOYEE_NAME,
    EMAIL,
    COUNT(*) AS TOTAL
FROM Employee
GROUP BY
    EMPLOYEE_NAME,
    EMAIL
HAVING COUNT(*) > 1;
```

## Remove Duplicate Records
**Example:** Keep one record for each email address and delete the remaining duplicates.

```
WITH DuplicateEmployees AS (
    SELECT
        EMPLOYEE_ID,
        ROW_NUMBER() OVER (
            PARTITION BY EMAIL
            ORDER BY EMPLOYEE_ID
        ) AS row_num
    FROM Employee
)
DELETE FROM Employee
WHERE EMPLOYEE_ID IN (
    SELECT EMPLOYEE_ID
    FROM DuplicateEmployees
    WHERE row_num > 1
);
```
**Explanation:**

1. `PARTITION BY EMAIL` groups records with the same email.
2. `ROW_NUMBER()` assigns a number to each row in a group.
3. The first record gets `row_num = 1`.
4. Duplicate records get `row_num > 1`.
5. `DELETE` removes those duplicate records.
**Important:** This query keeps the record with the smallest `EMPLOYEE_ID` for each email. Run a SELECT preview and take a backup before deleting data. Decide how to handle `NULL` email values separately if they are allowed.

---

# 9. Delete Top 100 Highest-Paid Employees
**Question:** Delete the 100 employees who have the highest salaries.

## Step 1 â€” Preview Before Deleting
Always check which records will be deleted.

```
SELECT *
FROM Employee
ORDER BY
    SALARY DESC,
    EMPLOYEE_ID ASC
LIMIT 100;
```

## Step 2 â€” Delete Top 100 Employees

```
DELETE FROM Employee
WHERE EMPLOYEE_ID IN (
    SELECT EMPLOYEE_ID
    FROM Employee
    ORDER BY
        SALARY DESC,
        EMPLOYEE_ID ASC
    LIMIT 100
);
```
**Explanation:**

1. `ORDER BY SALARY DESC` sorts employees from highest salary to lowest.
2. `EMPLOYEE_ID ASC` provides a consistent tie-breaker.
3. `LIMIT 100` selects the first 100 employees.
4. `DELETE` removes those selected employees.
**Important:** This is PostgreSQL syntax. Run the preview first and use a transaction when appropriate. If fewer than 100 employees exist, all available employees will be selected.

---

# 10. Troubleshoot High CPU and Memory Usage
**Interview Question:** How would you troubleshoot high CPU and memory usage in a backend application?

## High CPU Usage
**Definition:** High CPU usage occurs when an application consumes excessive processing resources.

### Common Causes

1. Infinite loops or unnecessary iterations.
2. Inefficient algorithms.
3. Too many concurrent requests.
4. Expensive calculations.
5. Inefficient database operations.
6. Excessive background jobs.

### How to Troubleshoot

1. **Monitor CPU Usage:** Check CPU usage using `top`, `htop`, or monitoring dashboards.
2. **Identify the Process:** Find which application or service is consuming the most CPU.
3. **Check Application Logs:** Look for repeated errors or unusual request patterns.
4. **Profile the Application:** Identify CPU-intensive functions.
5. **Optimize Code:** Improve algorithms and remove unnecessary computations.
6. **Control Concurrency:** Limit excessive parallel tasks.
7. **Monitor Again:** Verify whether CPU usage has improved.
**Useful Linux Commands:**

```
top
htop
ps aux --sort=-%cpu | head
```

## High Memory Usage
**Definition:** High memory usage occurs when an application consumes excessive RAM.

### Common Causes

1. Memory leaks.
2. Loading large datasets into memory.
3. Unbounded caching.
4. Large objects remaining in memory.
5. Too many concurrent requests.
6. Inefficient resource management.

### How to Troubleshoot

1. Monitor memory usage.
2. Identify memory-consuming processes.
3. Check for memory leaks.
4. Analyze heap or memory profiles.
5. Use pagination or streaming for large datasets.
6. Set cache size limits.
7. Release unused resources.
8. Monitor memory after applying fixes.
**Useful Linux Commands:**

```
free -h
top
ps aux --sort=-%mem | head
```
**Interview Answer:**

"I would first monitor CPU and memory usage to identify the affected process. Then I would check application logs, profile the application, and investigate inefficient code, memory leaks, database operations, and concurrency issues. After identifying the root cause, I would optimize the application and monitor it again."

---

# 11. Optimize a Slow REST API
**Interview Question:** How would you improve the performance of a slow REST API?

**Definition:** REST API optimization means reducing response time, improving throughput, and using server resources efficiently.

## Common Causes

1. Slow SQL queries.
2. Too many database requests.
3. Missing database indexes.
4. Large response payloads.
5. No caching.
6. External API delays.
7. Inefficient application logic.
8. N+1 query problems.

## How to Optimize

### 1. Identify the Bottleneck
Measure API response time and identify whether the delay comes from the application, database, network, or external services.

### 2. Optimize Database Queries

- Use appropriate indexes.
- Avoid unnecessary queries.
- Fetch only required columns.
- Analyze slow SQL queries.

### 3. Implement Caching
Store frequently requested data in a cache such as Redis.

```
Client Request
      |
      v
Check Redis Cache
      |
      +---- Cache Hit ----> Return Cached Data
      |
      +---- Cache Miss ---> Query Database
                                  |
                                  v
                             Store in Cache
                                  |
                                  v
                             Return Response
```

### 4. Use Pagination
Avoid returning thousands of records in a single API response.

```
GET /api/products?page=1&limit=20
```

### 5. Optimize Response Payload
Return only the necessary fields instead of unnecessary data.

### 6. Use Asynchronous Processing
Move time-consuming tasks such as sending emails and generating reports to background jobs.

### 7. Monitor API Performance
Use monitoring and profiling tools to track response time, throughput, and error rates.

**Interview Answer:**

"First, I would measure API response time and identify the bottleneck. Then I would optimize database queries, add appropriate indexes, implement Redis caching, use pagination, reduce response payloads, and move time-consuming operations to background jobs. Finally, I would monitor the API to verify the improvement."

---

# 12. Handle Microservice Failure
**Interview Question:** How would you handle failure in a microservices architecture?

**Definition:** Microservice failure occurs when one or more services become unavailable or fail to respond correctly.

For example, an e-commerce application may have:

- User Service
- Order Service
- Payment Service
- Notification Service
If the Payment Service becomes unavailable, the Order Service may be affected.

## Common Causes

1. Network failure.
2. Service downtime.
3. Database connection failure.
4. High traffic.
5. Timeout errors.
6. Third-party API failure.

## How to Handle Microservice Failure

### 1. Timeout
Set a maximum waiting time for service-to-service requests.

```
Order Service
      |
      v
Payment Service
      |
      v
Response within timeout?
      |
      +---- Yes ----> Continue
      |
      +---- No -----> Handle Timeout
```

### 2. Retry Mechanism
Retry failed requests for temporary errors.

**Important:** Use limited retries and exponential backoff to avoid overwhelming an unhealthy service.

### 3. Circuit Breaker Pattern
Temporarily stop sending requests to a failing service.

**Three States:**

StateDescriptionCLOSEDRequests are allowedOPENRequests are blocked temporarilyHALF-OPENA limited number of requests are tested
### 4. Fallback Mechanism
Provide an alternative response when a service is unavailable.

Example:

If the Recommendation Service fails, return popular products instead of failing the entire application.

### 5. Message Queue
Use RabbitMQ or Kafka to process asynchronous tasks and reduce direct dependency between services.

### 6. Monitoring and Logging
Use centralized logging, metrics, and distributed tracing to identify failures across services.

### 7. Idempotency
Ensure that retrying an operation does not accidentally perform the same business action multiple times.

For example, a payment request should not charge a customer twice.

**Interview Answer:**

"In a microservices architecture, I would handle failures using timeouts, limited retries with exponential backoff, circuit breakers, and fallback mechanisms. I would also use message queues for asynchronous communication, implement idempotency for critical operations, and monitor services using centralized logging and distributed tracing."

---

# 13. Optimize Slow SQL Queries
**Interview Question:** How would you identify and optimize a slow SQL query?

**Definition:** SQL query optimization means improving query execution time and reducing unnecessary database resource consumption.

## Common Causes

1. Missing indexes.
2. Full table scans.
3. Selecting unnecessary columns.
4. Inefficient JOIN operations.
5. Too many nested queries.
6. N+1 query problems.
7. Retrieving too many records.
8. Inefficient sorting and grouping.

## How to Optimize

### 1. Identify Slow Queries
Use PostgreSQL's `EXPLAIN ANALYZE` to understand query execution.

```
EXPLAIN ANALYZE
SELECT *
FROM Employee
WHERE EMAIL = 'rahim@gmail.com';
```
This helps identify execution time, scan methods, and other execution details.

### 2. Create Appropriate Indexes
If a column is frequently used for filtering, an index may improve performance.

```
CREATE INDEX idx_employee_email
ON Employee(EMAIL);
```

### 3. Avoid SELECT *
Fetch only the columns you need.

**Not Recommended:**

```
SELECT *
FROM Employee;
```
**Better:**

```
SELECT
    EMPLOYEE_ID,
    EMPLOYEE_NAME,
    SALARY
FROM Employee;
```

### 4. Optimize JOIN Operations
Make sure JOIN conditions use appropriate columns and consider indexes on frequently joined columns.

```
SELECT
    e.EMPLOYEE_NAME,
    d.DEPARTMENT_NAME
FROM Employee AS e
INNER JOIN Department AS d
    ON e.DEPARTMENT_ID = d.DEPARTMENT_ID;
```

### 5. Use LIMIT and Pagination
Avoid retrieving unnecessary records.

```
SELECT *
FROM Employee
ORDER BY EMPLOYEE_ID
LIMIT 20;
```

### 6. Avoid Unnecessary Subqueries
Check whether a JOIN or another query structure can express the requirement more efficiently. Always compare execution plans.

### 7. Optimize GROUP BY and ORDER BY
Use appropriate indexes when they match the query pattern, and avoid sorting or grouping unnecessary data.

### 8. Check the Execution Plan Again
Run `EXPLAIN ANALYZE` after optimization and compare execution time and resource usage.

**Interview Answer:**

"First, I would identify the slow query using database monitoring and EXPLAIN ANALYZE. Then I would check for missing indexes, unnecessary columns, inefficient JOINs, full table scans, and unnecessary sorting. I would optimize the query and compare its execution plan before and after the changes."

---

# 14. Quick Interview Revision

## SQL Fundamentals
Interview QuestionKey AnswerWhat is INNER JOIN?Returns matching records from both tablesWhat is LEFT JOIN?Returns all left-table records and matching right-table recordsWhat is RIGHT JOIN?Returns all right-table records and matching left-table recordsWhat is FULL OUTER JOIN?Returns all records from both tablesWhat is CROSS JOIN?Returns Cartesian productWhat is SELF JOIN?Joins a table with itselfWhat is GROUP BY?Groups rows with the same valuesWhat is ORDER BY?Sorts query resultsWhat is HAVING?Filters grouped resultsWhat is WHERE?Filters individual rowsWhat is an SQL Index?A structure that can speed up data retrievalHow to find duplicates?`GROUP BY` + `HAVING COUNT(*) > 1`How to remove duplicates?`ROW_NUMBER()` + `DELETE`How to delete the highest-paid employees?`ORDER BY SALARY DESC` + `LIMIT`
## Backend Engineering Scenarios
Interview QuestionKey ConceptsHow do you troubleshoot high CPU usage?Monitoring, profiling, efficient algorithms, concurrencyHow do you troubleshoot high memory usage?Memory leaks, heap profiling, caching limitsHow do you optimize a slow REST API?Caching, pagination, indexes, async processingHow do you handle microservice failure?Timeout, retry, circuit breaker, fallbackHow do you optimize slow SQL queries?EXPLAIN ANALYZE, indexes, JOIN optimizationHow do you prevent duplicate payment requests?IdempotencyHow do you identify service failures?Logging, metrics, distributed tracing
---

# 15. Backend Interview Problem-Solving Strategy
Before writing an SQL query, ask yourself:

1. **What data do I need?** â€” Identify the required columns.
2. **Which table contains the data?** â€” Identify the main table.
3. **Do I need matching or unmatched records?** â€” Choose the correct JOIN.
4. **Do I need to filter individual rows?** â€” Use `WHERE`.
5. **Do I need to group records?** â€” Use `GROUP BY`.
6. **Do I need to filter grouped results?** â€” Use `HAVING`.
7. **Do I need to sort the results?** â€” Use `ORDER BY`.
8. **Do I need a limited number of records?** â€” Use `LIMIT`.
For backend troubleshooting, follow this structure:

1. **Identify the Problem** â€” Understand what is failing or slow.
2. **Find the Root Cause** â€” Use logs, monitoring, and profiling.
3. **Apply the Solution** â€” Choose an appropriate optimization or design pattern.
4. **Verify the Result** â€” Measure performance and confirm that the issue is resolved.

---

## Final Interview Preparation Advice
Don't memorize SQL queries or backend definitions only. Focus on understanding the problem, identifying the root cause, selecting the right solution, and explaining why that solution works.

Practice these topics with real database queries and scenarios from REST APIs and microservices.
