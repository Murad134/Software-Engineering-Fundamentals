# Database Normalization: 1NF → 2NF → 3NF

## E-commerce Marketplace System

# 1. Database Normalization কী?

Database Normalization হলো Database-এর Data-কে একাধিক Related Table-এ Organize করার একটি Process, যার মাধ্যমে Data Redundancy কমানো এবং Data Integrity বজায় রাখা যায়।

এর মূল উদ্দেশ্য:

1. Data Redundancy কমানো।
2. Update Anomaly প্রতিরোধ করা।
3. Insert Anomaly প্রতিরোধ করা।
4. Delete Anomaly প্রতিরোধ করা।
5. Data Consistency বজায় রাখা।
6. Database Maintenance সহজ করা।

## 1.1 Normalization করার নিয়ম

প্রতিটি Table-এর ক্ষেত্রে নিচের ধারাবাহিকতা অনুসরণ করব:

```text
Initial Table
     |
     v
Check 1NF
     |
     v
1NF Pass?
     |
     v
Check 2NF
     |
     +--------------------+
     |                    |
   Pass                 Fail
     |                    |
     v                    v
Check 3NF           Remove Partial
     |              Dependency
     |                    |
     |                    v
     |                   2NF
     |                    |
     +--------------------+
              |
              v
         Check 3NF
              |
         +----+----+
         |         |
       Pass      Fail
         |         |
         |         v
         |    Remove Transitive
         |      Dependency
         |         |
         |         v
         |        3NF
         |         |
         +----+----+
              |
              v
       Final Normalized Table
```

**মনে রাখবে:** 1NF Pass করার পর 2NF Check করতে হবে। 2NF Pass করার পরেই 3NF Check করতে হবে।

---

# 2. প্রয়োজনীয় কিছু ধারণা

## 2.1 Functional Dependency

একটি Attribute-এর Value দিয়ে অন্য Attribute-এর Value নির্ধারণ করা গেলে তাকে Functional Dependency বলে।

Example:

```text
user_id → name, email
```

এখানে `user_id` দিয়ে একজন User-এর Name এবং Email নির্ধারণ করা যায়।

## 2.2 Candidate Key

যে Minimal Attribute বা Attribute-এর Combination দিয়ে Table-এর প্রতিটি Row Uniqueভাবে শনাক্ত করা যায়, তাকে Candidate Key বলে।

Example:

```text
user_id
email
```

যদি দুটিই Unique হয়, তাহলে দুটিই Candidate Key হতে পারে।

## 2.3 Partial Dependency

যখন কোনো Non-key Attribute একটি Composite Candidate Key-এর সম্পূর্ণ অংশের পরিবর্তে শুধু একটি অংশের ওপর নির্ভর করে, তখন তাকে Partial Dependency বলে।

Example:

```text
Composite Key = (cart_id, product_id)

product_id → product_name
```

এখানে `product_name` সম্পূর্ণ Composite Key-এর ওপর নির্ভরশীল নয়। শুধু `product_id`-এর ওপর নির্ভরশীল।

এটি Partial Dependency।

**2NF-এর জন্য Partial Dependency দূর করতে হবে।**

## 2.4 Transitive Dependency

যখন কোনো Non-key Attribute অন্য একটি Non-key Attribute-এর মাধ্যমে Primary Key-এর ওপর নির্ভরশীল হয়, তখন তাকে Transitive Dependency বলে।

Example:

```text
product_id → seller_id

seller_id → seller_name
```

তাহলে:

```text
product_id
     |
     v
  seller_id
     |
     v
 seller_name
```

এটি Transitive Dependency।

**3NF-এর জন্য Transitive Dependency দূর করতে হবে।**

---

# 3. Initial Database: ৬টি Table

আমাদের প্রাথমিক Database-এ নিচের ৬টি Table বিবেচনা করব:

1. `users`
2. `products`
3. `inventory`
4. `cart_items`
5. `order_items`
6. `payments`

এই Table-গুলোতে ইচ্ছাকৃতভাবে কিছু Redundant Attribute রাখা হয়েছে, যাতে Normalization-এর সময় Partial এবং Transitive Dependency বোঝা যায়।

**Note:** `carts` এবং `orders` হলো Parent Entity। এগুলো Final Database Design-এ অবশ্যই থাকবে। Initial Table-এর সংখ্যা ৬টি রাখার জন্য এগুলোকে আলাদা Normalization Example হিসেবে নিচ্ছি না।

---

# 4. Table 1: users

এই Table-এ Customer, Seller এবং Admin-এর Account Information সংরক্ষণ করা হবে।

## Initial Table

| User ID | Name | Email | Password Hash | Role | Status |
|---|---|---|---|---|---|
| U001 | Murad | murad@gmail.com | hash001 | CUSTOMER | ACTIVE |
| U002 | Rahim | rahim@gmail.com | hash002 | SELLER | ACTIVE |
| U003 | Karim | karim@gmail.com | hash003 | CUSTOMER | ACTIVE |

## Step 1: 1NF Check

**1NF-এর নিয়ম:**

- প্রতিটি Cell-এ Atomic Value থাকতে হবে।
- একটি Cell-এর মধ্যে একাধিক Value রাখা যাবে না।
- প্রতিটি Row Uniqueভাবে শনাক্ত করতে হবে।

**যাচাই:**

- User ID একটি Single Value।
- Name একটি Single Value।
- Email একটি Single Value।
- Password Hash একটি Single Value।
- Role এবং Status আলাদা Column-এ রয়েছে।

<badge color="success">1NF Pass</badge>

এই Table 1NF মেনে চলে।

## Step 2: 2NF Check

**Primary Key:**

```text
user_id
```

**Candidate Keys:**

```text
user_id
email
```

**Functional Dependencies:**

```text
user_id → name, email, password_hash, role, status

email → user_id, name, password_hash, role, status
```

**যাচাই:**

- Primary Key Single Attribute-এর।
- Candidate Key-গুলোও Single Attribute-এর।
- কোনো Composite Candidate Key নেই।
- তাই Partial Dependency নেই।

<badge color="success">2NF Pass</badge>

এখন 3NF Check করব।

## Step 3: 3NF Check

**Functional Dependency:**

```text
user_id → name, email, password_hash, role, status
```

এখানে কোনো Non-key Attribute অন্য কোনো Non-key Attribute-এর মাধ্যমে Primary Key-এর ওপর নির্ভরশীল নয়।

তাই Transitive Dependency নেই।

<badge color="success">3NF Pass</badge>

**Final Table: users**

| User ID | Name | Email | Password Hash | Role | Status |
|---|---|---|---|---|---|
| U001 | Murad | murad@gmail.com | hash001 | CUSTOMER | ACTIVE |
| U002 | Rahim | rahim@gmail.com | hash002 | SELLER | ACTIVE |
| U003 | Karim | karim@gmail.com | hash003 | CUSTOMER | ACTIVE |

**Final Decision:** `users` Table 1NF, 2NF এবং 3NF মেনে চলে। তাই এই Table ভাঙার প্রয়োজন নেই।

---

# 5. Table 2: products

এই Table-এ Product Information এবং Seller Information সংরক্ষণ করা হবে।

## Initial Table

| Product ID | Seller ID | Seller Name | Product Name | Description | Price |
|---|---|---|---|---|---:|
| P001 | U002 | Rahim | Laptop | HP Laptop | 70000 |
| P002 | U002 | Rahim | Mouse | Wireless Mouse | 1500 |
| P003 | U004 | Hasan | Keyboard | Mechanical Keyboard | 3000 |

## Step 1: 1NF Check

**যাচাই:**

- Product ID একটি Single Value।
- Seller ID একটি Single Value।
- Seller Name একটি Single Value।
- Product Name এবং Description আলাদা Column-এ রয়েছে।
- Price একটি Numeric Value।

<badge color="success">1NF Pass</badge>

এই Table 1NF মেনে চলে।

## Step 2: 2NF Check

**Primary Key:**

```text
product_id
```

**Candidate Key:**

```text
product_id
```

**Functional Dependency:**

```text
product_id → seller_id, seller_name,
             product_name, description, price
```

**যাচাই:**

- Primary Key Single Attribute-এর।
- কোনো Composite Candidate Key নেই।
- তাই Partial Dependency নেই।

<badge color="success">2NF Pass</badge>

এখন 3NF Check করব।

## Step 3: 3NF Check

এখানে Seller-এর Name Product Table-এ রাখা হয়েছে।

**Functional Dependencies:**

```text
product_id → seller_id

seller_id → seller_name
```

তাহলে:

```text
product_id
     |
     v
  seller_id
     |
     v
 seller_name
```

Seller Name সরাসরি Product-এর Primary Key-এর ওপর নির্ভরশীল নয়। এটি `seller_id`-এর ওপর নির্ভরশীল।

এটি Transitive Dependency।

<badge color="danger">3NF Fail</badge>

## Step 3.1: 3NF-এ Convert করা

**ধাপ ১: Seller Information আলাদা করা**

Seller-এর তথ্য `users` Table-এ রয়েছে।

তাই Product Table-এ Seller Name পুনরায় রাখার প্রয়োজন নেই।

**Final Table: products**

| Product ID | Seller ID | Product Name | Description | Price |
|---|---|---|---|---:|
| P001 | U002 | Laptop | HP Laptop | 70000 |
| P002 | U002 | Mouse | Wireless Mouse | 1500 |
| P003 | U004 | Keyboard | Mechanical Keyboard | 3000 |

**Functional Dependency:**

```text
product_id → seller_id, product_name,
             description, price
```

**Relationship:**

```text
users
  |
  | id
  v
products
```

একজন Seller একাধিক Product Manage করতে পারে।

**Final Decision:** Seller Name-এর Transitive Dependency দূর করা হয়েছে। এখন `products` Table 3NF মেনে চলে।

---

# 6. Table 3: inventory

এই Table-এ প্রতিটি Product-এর Available এবং Reserved Stock সংরক্ষণ করা হবে।

## Initial Table

| Product ID | Product Name | Available Qty | Reserved Qty | Updated At |
|---|---|---:|---:|---|
| P001 | Laptop | 10 | 2 | 2026-11-13 |
| P002 | Mouse | 50 | 5 | 2026-11-13 |
| P003 | Keyboard | 20 | 3 | 2026-11-13 |

## Step 1: 1NF Check

**যাচাই:**

- Product ID একটি Single Value।
- Product Name একটি Single Value।
- Available Quantity এবং Reserved Quantity আলাদা Column-এ রয়েছে।
- প্রতিটি Product-এর Stock আলাদাভাবে সংরক্ষিত।

<badge color="success">1NF Pass</badge>

এই Table 1NF মেনে চলে।

## Step 2: 2NF Check

**Primary Key:**

```text
product_id
```

**Functional Dependency:**

```text
product_id → product_name, available_qty,
             reserved_qty, updated_at
```

**যাচাই:**

- Primary Key Single Attribute-এর।
- কোনো Composite Candidate Key নেই।
- তাই Partial Dependency নেই।

<badge color="success">2NF Pass</badge>

এখন 3NF Check করব।

## Step 3: 3NF Check

এখানে Product Name Inventory Table-এ পুনরায় রাখা হয়েছে।

**Functional Dependencies:**

```text
product_id → product_name

product_id → available_qty, reserved_qty
```

এখানে Product Name সরাসরি `product_id`-এর ওপর নির্ভরশীল।

অন্য কোনো Non-key Attribute-এর মাধ্যমে নির্ভরশীল নয়।

তবে Product Name ইতিমধ্যে `products` Table-এ রয়েছে। একই তথ্য Inventory Table-এ রাখলে Update Anomaly তৈরি হতে পারে।

এটি একটি Redundancy সমস্যা। Inventory Table-এর জন্য Product Name প্রয়োজন নেই।

<badge color="success">3NF Pass*</badge>

**3NF-এর দৃষ্টিতে:** যদি `product_id`-ই Candidate Key হয়, তাহলে Product Name-এর Dependency সরাসরি Key-এর ওপর। তাই এটি Transitive Dependency নয়।

তবে Database Design পরিষ্কার রাখতে Product Name সরিয়ে দেব।

## Step 3.1: Final Table: inventory

| Product ID | Available Qty | Reserved Qty | Updated At |
|---|---:|---:|---|
| P001 | 10 | 2 | 2026-11-13 |
| P002 | 50 | 5 | 2026-11-13 |
| P003 | 20 | 3 | 2026-11-13 |

**Functional Dependency:**

```text
product_id → available_qty, reserved_qty, updated_at
```

**Relationship:**

```text
products
   |
   | product_id
   v
inventory
```

এই Design-এ প্রতিটি Product-এর একটি Inventory Record থাকবে।

**Final Decision:** `inventory` Table 3NF মেনে চলে। Product Name সরিয়ে Redundant Data কমানো হয়েছে।

**Business Rule:**

```sql
CHECK (available_qty >= 0),
CHECK (reserved_qty >= 0)
```

Stock Reserve করার সময় শুধু CHECK Constraint যথেষ্ট নয়। Atomic Update অথবা Row Lock ব্যবহার করতে হবে।

---

# 7. Table 4: cart_items

এই Table-এ একটি Cart-এর মধ্যে কোন Product কত Quantity রয়েছে তা সংরক্ষণ করা হবে।

## Initial Table

| Cart ID | Product ID | Product Name | Current Price | Quantity |
|---|---|---|---:|---:|
| C001 | P001 | Laptop | 70000 | 1 |
| C001 | P002 | Mouse | 1500 | 2 |
| C002 | P001 | Laptop | 70000 | 1 |
| C002 | P003 | Keyboard | 3000 | 1 |

**Composite Primary Key:**

```text
(cart_id, product_id)
```

## Step 1: 1NF Check

**যাচাই:**

- Cart ID একটি Single Value।
- Product ID একটি Single Value।
- Product Name একটি Single Value।
- Price এবং Quantity আলাদা Column-এ রয়েছে।
- প্রতিটি Row একটি Cart-এর একটি Product নির্দেশ করে।

<badge color="success">1NF Pass</badge>

এই Table 1NF মেনে চলে।

## Step 2: 2NF Check

**Primary Key:**

```text
(cart_id, product_id)
```

**Functional Dependencies:**

```text
(cart_id, product_id) → quantity
```

কিন্তু:

```text
product_id → product_name, current_price
```

এখানে Composite Key:

```text
(cart_id, product_id)
```

কিন্তু `product_name` এবং `current_price` শুধু `product_id`-এর ওপর নির্ভরশীল।

সম্পূর্ণ Composite Key-এর ওপর নির্ভরশীল নয়।

এটি Partial Dependency।

<badge color="danger">2NF Fail</badge>

তাই প্রথমে Partial Dependency দূর করতে হবে।

## Step 2.1: 2NF-এ Convert করা

**ধাপ ১: Product Information আলাদা করা**

Product Name এবং Current Price ইতিমধ্যে `products` Table-এ রয়েছে।

তাই Cart Items Table থেকে এগুলো সরিয়ে দেব।

**Final Table: products**

| Product ID | Product Name | Current Price |
|---|---|---:|
| P001 | Laptop | 70000 |
| P002 | Mouse | 1500 |
| P003 | Keyboard | 3000 |

**ধাপ ২: Cart Items Table Update করা**

### cart_items_2nf

| Cart ID | Product ID | Quantity |
|---|---|---:|
| C001 | P001 | 1 |
| C001 | P002 | 2 |
| C002 | P001 | 1 |
| C002 | P003 | 1 |

**Composite Primary Key:**

```text
(cart_id, product_id)
```

**Functional Dependency:**

```text
(cart_id, product_id) → quantity
```

এখন Quantity সম্পূর্ণ Composite Key-এর ওপর নির্ভরশীল।

<badge color="success">2NF Pass</badge>

এখন 3NF Check করব।

## Step 3: 3NF Check

**Functional Dependency:**

```text
(cart_id, product_id) → quantity
```

এখানে কোনো Non-key Attribute অন্য Non-key Attribute-এর ওপর নির্ভরশীল নয়।

তাই Transitive Dependency নেই।

<badge color="success">3NF Pass</badge>

**Final Decision:** `cart_items` Table 3NF মেনে চলে।

**Final Table: cart_items**

| Cart ID | Product ID | Quantity | Added At |
|---|---|---:|---|
| C001 | P001 | 1 | 2026-11-13 |
| C001 | P002 | 2 | 2026-11-13 |
| C002 | P001 | 1 | 2026-11-13 |
| C002 | P003 | 1 | 2026-11-13 |

**Important Note:** Cart-এর Price Authoritative নয়। Checkout-এর সময় Backend-কে `products` Table থেকে Current Price পুনরায় পড়তে হবে।

---

# 8. Table 5: order_items

এই Table-এ একটি Order-এর মধ্যে কোন Product কত Quantity কেনা হয়েছে এবং কেনার সময় Price কত ছিল তা সংরক্ষণ করা হবে।

## Initial Table

| Order ID | Product ID | Product Name Snapshot | Seller ID | Seller Name | Unit Price Snapshot | Quantity |
|---|---|---|---|---|---:|---:|
| O001 | P001 | Laptop | U002 | Rahim | 70000 | 1 |
| O001 | P002 | Mouse | U002 | Rahim | 1500 | 2 |
| O002 | P003 | Keyboard | U004 | Hasan | 3000 | 1 |

**Composite Primary Key:**

```text
(order_id, product_id)
```

## Step 1: 1NF Check

**যাচাই:**

- Order ID একটি Single Value।
- Product ID একটি Single Value।
- Product Name Snapshot একটি Single Value।
- Seller Information আলাদা Column-এ রয়েছে।
- Quantity এবং Price আলাদা Column-এ রয়েছে।
- প্রতিটি Row একটি Order-এর একটি Product নির্দেশ করে।

<badge color="success">1NF Pass</badge>

এই Table 1NF মেনে চলে।

## Step 2: 2NF Check

**Primary Key:**

```text
(order_id, product_id)
```

**Functional Dependencies:**

```text
(order_id, product_id)
    → product_name_snapshot,
      seller_id,
      seller_name,
      unit_price_snapshot,
      quantity
```

কিন্তু:

```text
product_id → seller_id
```

এখানে `seller_id` শুধু `product_id`-এর ওপর নির্ভরশীল।

সম্পূর্ণ Composite Key-এর ওপর নয়।

তাই এটি Partial Dependency।

<badge color="danger">2NF Fail</badge>

তবে এখানে একটি গুরুত্বপূর্ণ বিষয় আছে।

`product_name_snapshot` এবং `unit_price_snapshot` সাধারণ Current Product Information নয়। এগুলো Order তৈরির সময়কার Historical Snapshot।

তাই এগুলো `order_items` Table-এ রাখা হবে।

## Step 2.1: 2NF-এ Convert করা

**ধাপ ১: Current Product Information সরানো**

Seller ID Product-এর মাধ্যমে পাওয়া যাবে।

তাই `seller_id` সরিয়ে দেব।

**ধাপ ২: Seller Name সরানো**

Seller Name ইতিমধ্যে `users` Table-এ রয়েছে। এটি আলাদাভাবে রাখার প্রয়োজন নেই।

### Remaining Table: order_items_2nf

| Order ID | Product ID | Product Name Snapshot | Unit Price Snapshot | Quantity |
|---|---|---|---:|---:|
| O001 | P001 | Laptop | 70000 | 1 |
| O001 | P002 | Mouse | 1500 | 2 |
| O002 | P003 | Keyboard | 3000 | 1 |

**Composite Primary Key:**

```text
(order_id, product_id)
```

**Functional Dependency:**

```text
(order_id, product_id)
    → product_name_snapshot,
      unit_price_snapshot,
      quantity
```

এই Design-এ Order Item-এর Name এবং Price Snapshot পুরো Order Line-এর Historical Attribute হিসেবে সংরক্ষিত হচ্ছে।

<badge color="success">2NF Pass</badge>

এখন 3NF Check করব।

## Step 3: 3NF Check

**Functional Dependency:**

```text
(order_id, product_id)
    → product_name_snapshot,
      unit_price_snapshot,
      quantity
```

এখানে কোনো Non-key Attribute অন্য কোনো Non-key Attribute-এর মাধ্যমে নির্ভরশীল নয়।

তাই Transitive Dependency নেই।

<badge color="success">3NF Pass</badge>

**Final Table: order_items**

| Order ID | Product ID | Product Name Snapshot | Unit Price Snapshot | Quantity |
|---|---|---|---:|---:|
| O001 | P001 | Laptop | 70000 | 1 |
| O001 | P002 | Mouse | 1500 | 2 |
| O002 | P003 | Keyboard | 3000 | 1 |

**Final Decision:** `order_items` Table 3NF মেনে চলে।

**Important Business Rule:**

Product-এর Current Name অথবা Price পরবর্তীতে পরিবর্তন হলেও পুরোনো Order-এর Snapshot পরিবর্তন করা যাবে না।

এটি Historical Data Preservation-এর জন্য ইচ্ছাকৃত Denormalization।

---

# 9. Table 6: payments

এই Table-এ Order-এর Payment Attempt এবং Payment Gateway সম্পর্কিত তথ্য সংরক্ষণ করা হবে।

## Initial Table

| Payment ID | Order ID | Customer ID | Customer Email | Amount | Provider | Gateway Reference | Status |
|---|---|---|---|---:|---|---|---|
| PAY001 | O001 | U001 | murad@gmail.com | 73000 | SSLCommerz | REF001 | SUCCESS |
| PAY002 | O002 | U002 | rahim@gmail.com | 3000 | bKash | REF002 | FAILED |
| PAY003 | O002 | U002 | rahim@gmail.com | 3000 | Nagad | REF003 | SUCCESS |

## Step 1: 1NF Check

**যাচাই:**

- Payment ID একটি Single Value।
- Order ID একটি Single Value।
- Customer Email একটি Single Value।
- Amount একটি Numeric Value।
- প্রতিটি Payment Attempt আলাদা Row-তে রয়েছে।

<badge color="success">1NF Pass</badge>

এই Table 1NF মেনে চলে।

## Step 2: 2NF Check

**Primary Key:**

```text
payment_id
```

**Candidate Key:**

```text
payment_id
```

**Functional Dependency:**

```text
payment_id → order_id, customer_id,
             customer_email, amount,
             provider, gateway_reference, status
```

**যাচাই:**

- Primary Key Single Attribute-এর।
- কোনো Composite Candidate Key নেই।
- তাই Partial Dependency নেই।

<badge color="success">2NF Pass</badge>

এখন 3NF Check করব।

## Step 3: 3NF Check

এখানে Customer ID এবং Customer Email Payment Table-এ রাখা হয়েছে।

**Functional Dependencies:**

```text
payment_id → order_id

order_id → customer_id

customer_id → customer_email
```

তাহলে:

```text
payment_id
    |
    v
 order_id
    |
    v
 customer_id
    |
    v
customer_email
```

এখানে Customer Email সরাসরি Payment ID-এর ওপর নির্ভরশীল নয়।

এটি Transitive Dependency।

<badge color="danger">3NF Fail</badge>

## Step 3.1: 3NF-এ Convert করা

**ধাপ ১: Customer Information সরানো**

Customer-এর তথ্য `users` Table-এ রয়েছে।

Payment Table-এ Customer Email পুনরায় রাখার প্রয়োজন নেই।

**ধাপ ২: Payment-এর সঙ্গে Order Reference রাখা**

### Final Table: payments

| Payment ID | Order ID | Amount | Provider | Gateway Reference | Status |
|---|---|---:|---|---|---|
| PAY001 | O001 | 73000 | SSLCommerz | REF001 | SUCCESS |
| PAY002 | O002 | 3000 | bKash | REF002 | FAILED |
| PAY003 | O002 | 3000 | Nagad | REF003 | SUCCESS |

**Functional Dependency:**

```text
payment_id → order_id, amount,
             provider, gateway_reference, status
```

**Relationship:**

```text
orders
   |
   | order_id
   v
payments
```

একটি Order-এর একাধিক Payment Attempt থাকতে পারে।

**Final Decision:** Customer Email-এর Transitive Dependency দূর করা হয়েছে। এখন `payments` Table 3NF মেনে চলে।

**Important Business Rule:**

একটি Payment Failed হলে অন্য Payment Attempt করা যেতে পারে। কিন্তু একই Order একাধিকবার Fulfill করা যাবে না।

একইভাবে Payment Gateway Timeout হলে সরাসরি FAILED করা যাবে না। Payment Status যাচাই না হওয়া পর্যন্ত `PENDING` অথবা `UNKNOWN` রাখা উচিত।

---

# 10. ছয়টি Table-এর Final Normalization Summary

| Initial Table | 1NF | 2NF | 3NF | Final Action |
|---|---|---|---|---|
| `users` | Pass | Pass | Pass | কোনো Decomposition প্রয়োজন নেই |
| `products` | Pass | Pass | Fail | Seller Name সরানো |
| `inventory` | Pass | Pass | Pass | Product Name সরানো |
| `cart_items` | Pass | Fail | 2NF করার পর Pass | Product Information সরানো |
| `order_items` | Pass | Fail | 2NF করার পর Pass | Seller Information সরানো |
| `payments` | Pass | Pass | Fail | Customer Information সরানো |

**Note:** `inventory`-তে Product Name রাখা হলে সেটি Key-এর ওপর সরাসরি নির্ভরশীল হতে পারে। তাই শুধু 3NF-এর কারণে সেটি ভাঙতে হবে এমন নয়। তবে Product Information-এর একটিমাত্র Source of Truth রাখার জন্য Product Name সরানো উত্তম Design।

---

# 11. Final Normalized Database Tables

প্রাথমিক ৬টি Table Normalize করার পর নিচের মূল Table-গুলো পাওয়া যাবে।

| Table | কাজ |
|---|---|
| `users` | Customer, Seller ও Admin Information |
| `products` | Product Information |
| `inventory` | Product Stock Information |
| `carts` | Customer Cart |
| `cart_items` | Cart-এর Product ও Quantity |
| `orders` | Order Information ও Financial Total |
| `order_items` | Order-এর Product ও Historical Price Snapshot |
| `payments` | Payment Attempts |

## 11.1 Additional Business Tables

বাস্তব E-commerce System-এর Business Requirements পূরণের জন্য আরও কিছু Table প্রয়োজন হবে।

| Table | কাজ |
|---|---|
| `coupons` | Coupon ও Discount Rules |
| `coupon_redemptions` | Coupon Usage History |
| `stock_reservations` | Temporary Stock Reservation |
| `stock_reservation_items` | Reserved Product ও Quantity |
| `payment_webhook_events` | Gateway Webhook Event History |
| `outbox_events` | Reliable Event Publishing |
| `shipments` | Delivery ও Tracking Information |

**মনে রাখবে:** Additional Table-গুলো সব Normalization-এর সরাসরি ফলাফল নয়। এগুলো Business Requirement, Lifecycle Management এবং System Reliability-এর জন্য প্রয়োজন।

---

# 12. Final Database Relationship

```text
                         users
                           |
                +----------+----------+
                |                     |
                v                     v
             products               carts
                |                     |
          +-----+-----+               |
          |           |               v
          v           v           cart_items
       inventory   order_items       |
                      ^              |
                      |              |
                      +---- products |
                                     |
users                                |
  |                                  |
  v                                  |
orders <-----------------------------+
  |
  +-------------------+
  |                   |
  v                   v
order_items         payments
                        |
                        v
                payment_webhook_events

orders
  |
  +----------------------+
  |                      |
  v                      v
stock_reservations   shipments
  |
  v
stock_reservation_items

orders
  |
  v
coupon_redemptions
  |
  v
coupons

orders
  |
  v
outbox_events
```

## 12.1 Important Relationships

| Relationship | Cardinality |
|---|---|
| User → Products (Seller) | 1:N |
| User → Carts | 1:N over time |
| Cart → Cart Items | 1:N |
| Product → Cart Items | 1:N |
| Product → Inventory | 1:1 |
| User → Orders | 1:N |
| Order → Order Items | 1:N |
| Product → Order Items | 1:N |
| Order → Payments | 1:N |
| Order → Stock Reservation | 1:0..1 or 1:1, depending on lifecycle design |
| Stock Reservation → Reservation Items | 1:N |
| Order → Shipments | 1:N when split shipping is supported |
| Coupon → Coupon Redemptions | 1:N |

---

# 13. Normalization-এর পাশাপাশি গুরুত্বপূর্ণ Database Rules

Normalization করলেই একটি E-commerce System সম্পূর্ণ Reliable হবে না। Stock, Payment এবং Order-এর Consistency নিশ্চিত করার জন্য আরও কিছু Database Rules প্রয়োজন।

## 13.1 Prevent Overselling

ধরো, একটি Product-এর Available Stock 10।

একই সময়ে দুটি Checkout Request এসেছে:

```text
Request A = 7 Items

Request B = 5 Items
```

দুটি Request-ই যদি একই প্রাথমিক Stock থেকে Quantity Reserve করে, তাহলে মোট 12 Items Reserve হয়ে যেতে পারে।

এটি Prevent করতে Atomic Update ব্যবহার করা যায়।

```sql
UPDATE inventory
SET
    available_qty = available_qty - 7,
    reserved_qty = reserved_qty + 7,
    updated_at = NOW()
WHERE
    product_id = 'PRODUCT_ID'
    AND available_qty >= 7;
```

Affected Rows যদি 1 হয়, তাহলে Stock Reservation সফল।

Affected Rows যদি 0 হয়, তাহলে পর্যাপ্ত Stock নেই অথবা Product-এর Inventory Record পাওয়া যায়নি।

## 13.2 Idempotency

একই Checkout Request একাধিকবার পাঠানো হলেও Duplicate Order তৈরি করা যাবে না।

```sql
ALTER TABLE orders
ADD CONSTRAINT uq_orders_user_idempotency
UNIQUE (user_id, idempotency_key);
```

একই Key দিয়ে Request Retry হলে আগের Order-এর Result ফেরত দিতে হবে।

একই Key দিয়ে ভিন্ন Payload এলে Request Hash যাচাই করে Conflict দিতে হবে।

## 13.3 Payment Webhook Deduplication

একই Payment Webhook একাধিকবার আসতে পারে।

```sql
ALTER TABLE payment_webhook_events
ADD CONSTRAINT uq_provider_event
UNIQUE (provider, event_id);
```

এর ফলে একই Provider Event Duplicateভাবে Insert করা যাবে না।

## 13.4 Stock Reservation Expiration

Stock Reservation-এর Lifecycle:

```text
       ACTIVE
          |
    +-----+------+
    |            |
    v            v
 CONFIRMED     EXPIRED
                 |
                 v
              RELEASED
```

বাস্তব Design-এ `EXPIRED` এবং `RELEASED`-কে আলাদা Event বা Status হিসেবে রাখার প্রয়োজন Business Workflow অনুযায়ী নির্ধারণ করতে হবে।

Expired Reservation Release করার সময়:

```text
available_qty = available_qty + reserved_qty_to_release

reserved_qty = reserved_qty - reserved_qty_to_release
```

এই পরিবর্তন Transaction-এর মধ্যে করতে হবে, যাতে একই Reservation একাধিকবার Release না হয়।

---

# 14. Interview-এর জন্য গুরুত্বপূর্ণ প্রশ্ন

### Q1. কেন `users` এবং `orders` আলাদা Table-এ রাখা হয়?

একজন User একাধিক Order করতে পারে। তাই User Information `users` Table-এ এবং Order Information `orders` Table-এ রাখা হয়। `orders.user_id` Foreign Key হিসেবে কাজ করে।

### Q2. কেন `products` এবং `inventory` আলাদা রাখা হয়?

Product Table-এ Product-এর স্থায়ী বা তুলনামূলকভাবে স্থিতিশীল Information থাকে। Inventory Table-এ ঘন ঘন পরিবর্তিত Stock Information থাকে। আলাদা রাখলে Stock Management সহজ হয়।

### Q3. কেন `cart_items`-এ Composite Primary Key ব্যবহার করা হয়?

একটি Cart-এর মধ্যে একই Product-এর একাধিক Duplicate Row প্রতিরোধ করার জন্য `(cart_id, product_id)` Composite Primary Key ব্যবহার করা যায়।

### Q4. কেন `order_items`-এ Product Name এবং Price Snapshot রাখা হয়?

Order তৈরি হওয়ার সময়কার Product Name এবং Price সংরক্ষণ করার জন্য। পরবর্তীতে Product-এর Name বা Price পরিবর্তিত হলেও পুরোনো Order-এর তথ্য অপরিবর্তিত থাকবে।

### Q5. কেন `payments` আলাদা Table?

একটি Order-এর একাধিক Payment Attempt থাকতে পারে। তাই Order এবং Payment-এর মধ্যে One-to-Many Relationship রাখা হয়।

### Q6. কেন 2NF-এর আগে 3NF Check করা যাবে না?

কারণ 3NF-এর পূর্বশর্ত হলো 2NF। তাই প্রথমে Partial Dependency দূর করতে হবে, তারপর Transitive Dependency পরীক্ষা করতে হবে।

### Q7. Primary Key Single Column হলে কি Partial Dependency হতে পারে?

না, Single-column Candidate Key-এর ক্ষেত্রে Partial Dependency হয় না। তবে অন্য কোনো Composite Candidate Key থাকলে সেটিও পরীক্ষা করতে হবে।

### Q8. Order Item-এর Price Snapshot কি Data Redundancy?

হ্যাঁ, এটি বর্তমান Product Price-এর তুলনায় Duplicate Information। কিন্তু এটি ইচ্ছাকৃত Historical Snapshot। এর উদ্দেশ্য হলো Order তৈরির সময়কার Financial Information সংরক্ষণ করা।

### Q9. Normalization করলেই কি Overselling Prevent করা যায়?

না। Overselling প্রতিরোধ করতে Atomic Stock Update, Row Lock অথবা উপযুক্ত Transaction Isolation এবং Database Constraint ব্যবহার করতে হবে।

### Q10. Denormalization কখন ব্যবহার করা উচিত?

যখন বাস্তব Query Workload এবং Benchmark থেকে বোঝা যায় যে JOIN বা Aggregation Performance Bottleneck তৈরি করছে, তখন প্রয়োজন অনুযায়ী Denormalization বিবেচনা করা উচিত।

---

# 15. Final Learning Flow

```text
Initial Table
     |
     v
    1NF
     |
     v
    2NF
     |
     +----------------------+
     |                      |
    Pass                   Fail
     |                      |
     v                      v
    3NF              Remove Partial
     |                Dependency
     |                      |
     |                      v
     |                     2NF
     |                      |
     |                      v
     |                     3NF
     |                      |
     +----------+-----------+
                |
                v
        Check Transitive
          Dependency
                |
          +-----+-----+
          |           |
         Pass        Fail
          |           |
          |           v
          |     Remove Transitive
          |       Dependency
          |           |
          +-----+-----+
                |
                v
           Final 3NF
```

## সবচেয়ে গুরুত্বপূর্ণ শিক্ষা

E-commerce Database Design করার সময় প্রথমে Business Requirements বুঝতে হবে। এরপর Entity, Attribute, Primary Key, Candidate Key এবং Functional Dependency শনাক্ত করতে হবে।

- 1NF: প্রতিটি Cell-এ Atomic Value রাখতে হবে।
- 2NF: Partial Dependency দূর করতে হবে।
- 3NF: Transitive Dependency দূর করতে হবে।

তবে বাস্তব E-commerce System-এ Normalization-এর পাশাপাশি নিচের বিষয়গুলোও নিশ্চিত করতে হবে:

1. Atomic Stock Reservation।
2. Checkout Idempotency।
3. Payment Attempt Tracking।
4. Webhook Deduplication।
5. Stock Reservation Expiration।
6. Order-time Price Snapshot।
7. Transactional Outbox।
8. Reliable Order Fulfillment।

এভাবেই একটি Consistent, Scalable এবং Maintainable E-commerce Database Design তৈরি করা যায়।