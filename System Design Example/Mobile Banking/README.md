# Database Normalization: 1NF → 2NF → 3NF

## Mobile Financial Service (MFS) System

# 1. Database Normalization কী?

Database Normalization হলো Database-এর Data-কে সঠিকভাবে একাধিক সম্পর্কযুক্ত Table-এ সাজানোর একটি প্রক্রিয়া।

এর প্রধান উদ্দেশ্য:

1. Duplicate Data কমানো।
2. Data Inconsistency প্রতিরোধ করা।
3. Insert, Update এবং Delete Anomaly প্রতিরোধ করা।
4. Data Integrity বজায় রাখা।
5. Database Structure পরিষ্কার ও Maintainable করা।

এই Document-এ আমরা MFS System-এর প্রাথমিক ৬টি Table Normalize করব।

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
     |                  2NF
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

**মনে রাখবে:** 2NF Pass করার আগে 3NF Check করা যাবে না। কারণ 3NF মেনে চলার পূর্বশর্ত হলো Table-কে 2NF মেনে চলতে হবে।

---

# 2. প্রয়োজনীয় কিছু ধারণা

## 2.1 Functional Dependency কী?

একটি Attribute-এর Value দিয়ে অন্য Attribute-এর Value নির্ধারণ করা গেলে তাকে Functional Dependency বলে।

Example:

```text
user_id → phone, name
```

এখানে `user_id` দিয়ে একজন User-এর Phone এবং Name নির্ধারণ করা যায়।

## 2.2 Candidate Key কী?

যে Minimal Attribute বা Attribute-এর Combination দিয়ে একটি Table-এর প্রতিটি Row Uniqueভাবে শনাক্ত করা যায়, তাকে Candidate Key বলে।

Example:

```text
user_id
phone
```

যদি দুটিই Unique হয়, তাহলে দুটিই Candidate Key হতে পারে।

## 2.3 Partial Dependency কী?

যখন কোনো Non-key Attribute একটি Composite Candidate Key-এর সম্পূর্ণ অংশের পরিবর্তে শুধু একটি অংশের ওপর নির্ভর করে, তখন তাকে Partial Dependency বলে।

Example:

```text
Composite Key = (transaction_id, account_id)

account_id → account_code
```

এখানে `account_code` সম্পূর্ণ Composite Key-এর ওপর নির্ভরশীল নয়। শুধু `account_id`-এর ওপর নির্ভরশীল।

এটি Partial Dependency।

**2NF-এর জন্য Partial Dependency দূর করতে হবে।**

## 2.4 Transitive Dependency কী?

যখন কোনো Non-key Attribute অন্য একটি Non-key Attribute-এর মাধ্যমে Primary Key-এর ওপর নির্ভরশীল হয়, তখন তাকে Transitive Dependency বলে।

Example:

```text
transaction_id → sender_account_id

sender_account_id → sender_phone
```

তাহলে:

```text
transaction_id
      |
      v
sender_account_id
      |
      v
sender_phone
```

এটি Transitive Dependency।

**3NF-এর জন্য Transitive Dependency দূর করতে হবে।**

---

# 3. Initial Database: ৬টি Table

আমাদের প্রাথমিক Database-এ নিচের ৬টি Table বিবেচনা করব:

1. `users`
2. `wallet_accounts`
3. `transactions`
4. `ledger_entries`
5. `recharge_orders`
6. `packages`

এই Table-গুলোতে ইচ্ছাকৃতভাবে কিছু Redundant Attribute রাখা হয়েছে, যাতে Normalization-এর সময় Partial এবং Transitive Dependency বোঝা যায়।

---

# 4. Table 1: users

এই Table-এ User-এর Account এবং KYC সম্পর্কিত তথ্য সংরক্ষণ করা হবে।

## Initial Table

| User ID | Name | Phone | Password Hash | KYC Provider | KYC Reference | KYC Status |
|---|---|---|---|---|---|---|
| U001 | Murad Hosen | 01711111111 | hash_001 | NID Provider | KYC001 | VERIFIED |
| U002 | Rahim Ahmed | 01722222222 | hash_002 | NID Provider | KYC002 | PENDING |
| U003 | Karim Hasan | 01733333333 | hash_003 | NID Provider | KYC003 | VERIFIED |

## Step 1: 1NF Check

**1NF-এর নিয়ম:**

- প্রতিটি Cell-এ Atomic Value থাকতে হবে।
- একটি Cell-এর মধ্যে একাধিক Value রাখা যাবে না।
- প্রতিটি Row-কে Uniqueভাবে শনাক্ত করা যেতে হবে।

**যাচাই:**

- User ID একটি Single Value।
- Name একটি Single Value।
- Phone একটি Single Value।
- KYC Reference এবং KYC Status আলাদা Column-এ রয়েছে।
- প্রতিটি User-এর Unique ID রয়েছে।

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
phone
```

ধরে নিচ্ছি Phone Number Unique।

**Functional Dependencies:**

```text
user_id → name, phone, password_hash,
          kyc_provider, kyc_reference, kyc_status

phone → user_id, name, password_hash,
        kyc_provider, kyc_reference, kyc_status
```

**যাচাই:**

- Primary Key Single Attribute-এর।
- Candidate Key-গুলোও Single Attribute-এর।
- কোনো Composite Candidate Key নেই।
- তাই Partial Dependency নেই।

<badge color="success">2NF Pass</badge>

এখন 3NF Check করব।

## Step 3: 3NF Check

এখানে সমস্যা হলো User এবং KYC Verification-এর তথ্য একই Table-এ রাখা হয়েছে।

**Functional Dependencies:**

```text
user_id → kyc_reference

kyc_reference → kyc_provider, kyc_status
```

তাহলে:

```text
user_id
   |
   v
kyc_reference
   |
   v
kyc_provider, kyc_status
```

এখানে KYC Provider এবং KYC Status সরাসরি User-এর মূল তথ্য নয়। এগুলো KYC Verification Record-এর তথ্য।

এটি Transitive Dependency।

<badge color="danger">3NF Fail</badge>

তাই Transitive Dependency দূর করে Table-কে 3NF-এ Convert করতে হবে।

## Step 3.1: 3NF-এ Convert করা

**ধাপ ১: User Information রাখা**

`users` Table-এ শুধু User-এর Account Information রাখব।

### Final Table: users

| User ID | Name | Phone | Password Hash | Status |
|---|---|---|---|---|
| U001 | Murad Hosen | 01711111111 | hash_001 | ACTIVE |
| U002 | Rahim Ahmed | 01722222222 | hash_002 | ACTIVE |
| U003 | Karim Hasan | 01733333333 | hash_003 | ACTIVE |

**Functional Dependency:**

```text
user_id → name, phone, password_hash, status
```

**ধাপ ২: KYC Information আলাদা করা**

### New Table: kyc_records

| KYC ID | User ID | Provider | KYC Reference | KYC Status |
|---|---|---|---|---|
| K001 | U001 | NID Provider | KYC001 | VERIFIED |
| K002 | U002 | NID Provider | KYC002 | PENDING |
| K003 | U003 | NID Provider | KYC003 | VERIFIED |

**Functional Dependency:**

```text
kyc_id → user_id, provider, kyc_reference, kyc_status
```

**Relationship:**

```text
users
  |
  | user_id
  v
kyc_records
```

একজন User-এর একাধিক KYC Verification Attempt থাকতে পারে।

**Final Decision:**

User এবং KYC Information আলাদা করা হয়েছে। এখন দুটি Table-ই 3NF মেনে চলে।

**মনে রাখবে:** KYC আলাদা করা শুধু Normalization-এর জন্য নয়; KYC-এর নিজস্ব Lifecycle এবং Verification History থাকার কারণেও এটি আলাদা Entity।

---

# 5. Table 2: wallet_accounts

এই Table-এ User-এর Wallet এবং Balance সম্পর্কিত তথ্য সংরক্ষণ করা হবে।

## Initial Table

| Account ID | User ID | User Name | Phone | Account Code | Currency | Balance |
|---|---|---|---|---|---|---|
| W001 | U001 | Murad Hosen | 01711111111 | WAL001 | BDT | 100000 |
| W002 | U002 | Rahim Ahmed | 01722222222 | WAL002 | BDT | 50000 |
| W003 | U003 | Karim Hasan | 01733333333 | WAL003 | BDT | 80000 |

এখানে Balance Minor Unit-এ রাখা হয়েছে। যেমন 100000 অর্থ 1000.00 BDT।

## Step 1: 1NF Check

**যাচাই:**

- প্রতিটি Cell-এ একটি Atomic Value রয়েছে।
- Balance একটি Numeric Value।
- প্রতিটি Wallet-এর Unique Account ID রয়েছে।
- কোনো Repeating Group নেই।

<badge color="success">1NF Pass</badge>

এই Table 1NF মেনে চলে।

## Step 2: 2NF Check

**Primary Key:**

```text
account_id
```

**Candidate Keys:**

```text
account_id
account_code
```

**Functional Dependencies:**

```text
account_id → user_id, user_name, phone,
             account_code, currency, balance

account_code → account_id, user_id, user_name,
               phone, currency, balance
```

**যাচাই:**

- সব Candidate Key Single Attribute-এর।
- কোনো Composite Candidate Key নেই।
- তাই Partial Dependency নেই।

<badge color="success">2NF Pass</badge>

এখন 3NF Check করব।

## Step 3: 3NF Check

এখানে User-এর তথ্য Wallet Table-এ পুনরায় রাখা হয়েছে।

**Functional Dependencies:**

```text
account_id → user_id

user_id → user_name, phone
```

তাহলে:

```text
account_id
     |
     v
   user_id
     |
     v
user_name, phone
```

এখানে User Name এবং Phone সরাসরি Wallet-এর Primary Key-এর ওপর নির্ভরশীল নয়। এগুলো `user_id`-এর ওপর নির্ভরশীল।

এটি Transitive Dependency।

<badge color="danger">3NF Fail</badge>

## Step 3.1: 3NF-এ Convert করা

**ধাপ ১: User Information সরানো**

User-এর Name এবং Phone ইতিমধ্যে `users` Table-এ রয়েছে।

তাই Wallet Table-এ এগুলো পুনরায় রাখার প্রয়োজন নেই।

### Final Table: wallet_accounts

| Account ID | User ID | Account Code | Account Type | Currency | Balance | Status |
|---|---|---|---|---|---:|---|
| W001 | U001 | WAL001 | USER | BDT | 100000 | ACTIVE |
| W002 | U002 | WAL002 | USER | BDT | 50000 | ACTIVE |
| W003 | U003 | WAL003 | USER | BDT | 80000 | ACTIVE |

**Functional Dependency:**

```text
account_id → user_id, account_code,
             account_type, currency,
             balance, status
```

**Relationship:**

```text
users
  |
  | user_id
  v
wallet_accounts
```

একজন User-এর একাধিক Currency অথবা Wallet Account থাকতে পারে।

**Final Decision:**

User-এর Transitive Dependency দূর করা হয়েছে। এখন `wallet_accounts` Table 3NF মেনে চলে।

**অতিরিক্ত Design Note:**

বাস্তব MFS System-এ `balance` একটি Cached Balance বা Account Balance Projection হিসেবে ব্যবহার করা যেতে পারে। Financial Transaction-এর Authoritative Record হবে `ledger_entries`। Wallet Balance এবং Ledger-এর Consistency Transaction-এর মাধ্যমে বজায় রাখতে হবে।

---

# 6. Table 3: transactions

এই Table-এ Send Money, Cash In, Cash Out, Recharge এবং অন্যান্য Financial Transaction-এর তথ্য সংরক্ষণ করা হবে।

## Initial Table

| Transaction ID | Sender Account | Sender Phone | Receiver Account | Receiver Phone | Amount | Fee | Status |
|---|---|---|---|---|---:|---:|---|
| T001 | W001 | 01711111111 | W002 | 01722222222 | 50000 | 500 | SUCCESS |
| T002 | W002 | 01722222222 | W003 | 01733333333 | 20000 | 200 | SUCCESS |
| T003 | W001 | 01711111111 | W003 | 01733333333 | 10000 | 100 | PENDING |

## Step 1: 1NF Check

**যাচাই:**

- Transaction ID একটি Single Value।
- Sender Account এবং Receiver Account আলাদা Column-এ রয়েছে।
- Amount এবং Fee Numeric Value।
- প্রতিটি Transaction-এর Unique ID রয়েছে।

<badge color="success">1NF Pass</badge>

এই Table 1NF মেনে চলে।

## Step 2: 2NF Check

**Primary Key:**

```text
transaction_id
```

**Candidate Key:**

```text
transaction_id
```

**Functional Dependency:**

```text
transaction_id → sender_account, sender_phone,
                 receiver_account, receiver_phone,
                 amount, fee, status
```

**যাচাই:**

- Primary Key Single Attribute-এর।
- কোনো Composite Candidate Key নেই।
- তাই Partial Dependency নেই।

<badge color="success">2NF Pass</badge>

এখন 3NF Check করব।

## Step 3: 3NF Check

এখানে Sender এবং Receiver-এর Phone Number Transaction Table-এ রাখা হয়েছে।

**Functional Dependencies:**

```text
transaction_id → sender_account

sender_account → sender_phone
```

একইভাবে:

```text
transaction_id → receiver_account

receiver_account → receiver_phone
```

তাহলে:

```text
transaction_id
       |
       v
sender_account
       |
       v
sender_phone
```

এবং:

```text
transaction_id
       |
       v
receiver_account
       |
       v
receiver_phone
```

Sender এবং Receiver-এর Phone Number Wallet Account-এর মাধ্যমে পাওয়া যায়।

এটি Transitive Dependency।

<badge color="danger">3NF Fail</badge>

## Step 3.1: 3NF-এ Convert করা

**ধাপ ১: Account Information সরানো**

Sender এবং Receiver-এর Phone Number `users` Table থেকে এবং Account-এর তথ্য `wallet_accounts` Table থেকে পাওয়া যাবে।

তাই Transaction Table-এ Phone Number রাখব না।

**ধাপ ২: Transaction Type যোগ করা**

একটি MFS System-এ বিভিন্ন ধরনের Transaction হতে পারে:

- SEND_MONEY
- CASH_IN
- CASH_OUT
- MOBILE_RECHARGE
- PACKAGE_PURCHASE

তাই Transaction-এর ধরন আলাদাভাবে সংরক্ষণ করব।

### Final Table: transactions

| Transaction ID | Sender Account | Receiver Account | Type | Amount | Fee | Status |
|---|---|---|---|---:|---:|---|
| T001 | W001 | W002 | SEND_MONEY | 50000 | 500 | SUCCESS |
| T002 | W002 | W003 | SEND_MONEY | 20000 | 200 | SUCCESS |
| T003 | W001 | W003 | SEND_MONEY | 10000 | 100 | PENDING |

**Functional Dependency:**

```text
transaction_id → sender_account_id,
                 receiver_account_id,
                 transaction_type,
                 amount, fee, status
```

**Final Decision:**

Sender এবং Receiver-এর Phone Number-এর Transitive Dependency দূর করা হয়েছে।

এখন `transactions` Table 3NF মেনে চলে।

**গুরুত্বপূর্ণ Design Note:**

Cash In, Cash Out এবং Mobile Recharge-এর মতো Transaction-এ Sender বা Receiver-এর Account সবসময় Customer Wallet নাও হতে পারে। তাই বাস্তব Schema-তে প্রয়োজন অনুযায়ী Nullable Account Reference, System Account এবং Transaction Subtype ব্যবহার করতে হবে। Cash In/Out-এর Agent Account-ও Ledger-এর মাধ্যমে সংযুক্ত হতে পারে।

---

# 7. Table 4: ledger_entries

এই Table-এ প্রতিটি Financial Transaction-এর Debit এবং Credit Entry সংরক্ষণ করা হবে।

MFS System-এর সবচেয়ে গুরুত্বপূর্ণ অংশগুলোর একটি হলো Double-entry Ledger।

প্রতিটি Financial Transaction-এর জন্য Debit এবং Credit Entry তৈরি করতে হবে।

## Initial Table

ধরি, প্রতিটি Transaction-এ একটি Account সর্বোচ্চ একবার Ledger Entry তৈরি করতে পারবে।

**Composite Primary Key:**

```text
(transaction_id, account_id)
```

## Initial Table

| Transaction ID | Account ID | Account Code | Account Type | Entry Type | Amount |
|---|---|---|---|---|---:|
| T001 | W001 | WAL001 | USER | DEBIT | 50000 |
| T001 | W002 | WAL002 | USER | CREDIT | 50000 |
| T002 | W002 | WAL002 | USER | DEBIT | 20000 |
| T002 | W003 | WAL003 | USER | CREDIT | 20000 |

## Step 1: 1NF Check

**যাচাই:**

- প্রতিটি Cell-এ Atomic Value রয়েছে।
- প্রতিটি Row একটি Ledger Entry প্রকাশ করে।
- একই Transaction-এর Debit এবং Credit আলাদা Row-তে রাখা হয়েছে।
- Composite Primary Key দিয়ে প্রতিটি Row শনাক্ত করা যায়।

<badge color="success">1NF Pass</badge>

এই Table 1NF মেনে চলে।

## Step 2: 2NF Check

**Primary Key:**

```text
(transaction_id, account_id)
```

**Functional Dependencies:**

```text
(transaction_id, account_id)
    → account_code, account_type, entry_type, amount
```

কিন্তু এখানে:

```text
account_id → account_code, account_type
```

অর্থাৎ:

```text
Composite Key:
(transaction_id, account_id)

Partial Dependency:
account_id → account_code, account_type
```

`account_code` এবং `account_type` সম্পূর্ণ Composite Key-এর ওপর নির্ভরশীল নয়।

শুধু `account_id`-এর ওপর নির্ভরশীল।

এটি Partial Dependency।

<badge color="danger">2NF Fail</badge>

তাই প্রথমে Partial Dependency দূর করে Table-কে 2NF-এ Convert করতে হবে।

## Step 2.1: 2NF-এ Convert করা

**ধাপ ১: Account Information আলাদা করা**

`account_code` এবং `account_type` ইতিমধ্যে `wallet_accounts` Table-এ রাখা উচিত।

তাই Ledger Table থেকে এই Column-গুলো সরিয়ে দেব।

### Final Table: wallet_accounts

| Account ID | Account Code | Account Type | Currency |
|---|---|---|---|
| W001 | WAL001 | USER | BDT |
| W002 | WAL002 | USER | BDT |
| W003 | WAL003 | USER | BDT |

### Remaining Table: ledger_entries_2nf

| Transaction ID | Account ID | Entry Type | Amount |
|---|---|---|---:|
| T001 | W001 | DEBIT | 50000 |
| T001 | W002 | CREDIT | 50000 |
| T002 | W002 | DEBIT | 20000 |
| T002 | W003 | CREDIT | 20000 |

**Composite Primary Key:**

```text
(transaction_id, account_id)
```

**Functional Dependency:**

```text
(transaction_id, account_id)
    → entry_type, amount
```

এখন প্রতিটি Non-key Attribute সম্পূর্ণ Composite Key-এর ওপর নির্ভরশীল।

<badge color="success">2NF Pass</badge>

এখন 3NF Check করব।

## Step 3: 3NF Check

**Functional Dependency:**

```text
(transaction_id, account_id)
    → entry_type, amount
```

এখানে কোনো Non-key Attribute অন্য Non-key Attribute-এর ওপর নির্ভরশীল নয়।

অর্থাৎ Transitive Dependency নেই।

<badge color="success">3NF Pass</badge>

**Final Decision:**

Partial Dependency দূর করার পর `ledger_entries` Table 3NF মেনে চলে।

**অতিরিক্ত Design Note:**

এই উদাহরণে একটি Transaction-এ একটি Account-এর জন্য একটি Entry ধরে Composite Key ব্যবহার করা হয়েছে।

বাস্তব Double-entry Ledger-এ একই Account-এ এক Transaction-এর অধীনে একাধিক Ledger Line প্রয়োজন হতে পারে। সে ক্ষেত্রে নিচের মতো Schema ব্যবহার করা ভালো:

```text
ledger_entries
-------------------------------
id              PK
transaction_id  FK
account_id      FK
entry_no
entry_type
amount_minor
created_at

UNIQUE(transaction_id, entry_no)
```

এখানে `id` Single-column Primary Key হওয়ায় Partial Dependency-এর উদাহরণটি আর প্রযোজ্য হবে না। তবে Account-এর তথ্য Ledger Table-এ পুনরায় রাখা যাবে না।

**সবচেয়ে গুরুত্বপূর্ণ Business Rule:**

```text
Total Debit = Total Credit
```

প্রতিটি Posted Financial Transaction-এর ক্ষেত্রে একই Currency-তে মোট Debit এবং Credit সমান হতে হবে।

---

# 8. Table 5: recharge_orders

এই Table-এ Mobile Recharge-এর বিস্তারিত তথ্য সংরক্ষণ করা হবে।

## Initial Table

| Recharge ID | Transaction ID | User Name | Mobile Number | Operator Name | Package Name | Amount | Provider Reference | Status |
|---|---|---|---|---|---|---:|---|---|
| R001 | T101 | Murad Hosen | 01711111111 | Grameenphone | Internet 5GB | 148 | REF001 | SUCCESS |
| R002 | T102 | Rahim Ahmed | 01822222222 | Robi | Internet 3GB | 98 | REF002 | PENDING |
| R003 | T103 | Karim Hasan | 01733333333 | Grameenphone | Internet 5GB | 148 | REF003 | FAILED |

## Step 1: 1NF Check

**যাচাই:**

- Recharge ID একটি Single Value।
- Mobile Number একটি Single Value।
- Operator Name এবং Package Name আলাদা Column-এ রয়েছে।
- প্রতিটি Recharge-এর Unique ID রয়েছে।

<badge color="success">1NF Pass</badge>

এই Table 1NF মেনে চলে।

## Step 2: 2NF Check

**Primary Key:**

```text
recharge_id
```

**Candidate Keys:**

```text
recharge_id
provider_reference
```

ধরে নিচ্ছি প্রতিটি Provider Reference Unique।

**Functional Dependencies:**

```text
recharge_id → transaction_id, user_name,
              mobile_number, operator_name,
              package_name, amount,
              provider_reference, status
```

**যাচাই:**

- Primary Key Single Attribute-এর।
- Candidate Key-ও Single Attribute-এর।
- কোনো Composite Candidate Key নেই।
- তাই Partial Dependency নেই।

<badge color="success">2NF Pass</badge>

এখন 3NF Check করব।

## Step 3: 3NF Check

এখানে Recharge-এর মধ্যে User, Operator এবং Package-এর তথ্য পুনরায় রাখা হয়েছে।

**Functional Dependencies:**

```text
recharge_id → transaction_id

transaction_id → user_id

user_id → user_name
```

একইভাবে:

```text
recharge_id → package_id

package_id → package_name, operator_id
```

এবং:

```text
operator_id → operator_name
```

তাহলে:

```text
recharge_id
     |
     v
package_id
     |
     v
package_name, operator_id
     |
     v
operator_name
```

এখানে Package Name এবং Operator Name সরাসরি Recharge-এর Key-এর ওপর নির্ভরশীল নয়।

এটি Transitive Dependency।

<badge color="danger">3NF Fail</badge>

## Step 3.1: 3NF-এ Convert করা

**ধাপ ১: User Information সরানো**

User Name এবং Phone ইতিমধ্যে `users` Table-এ রয়েছে।

তাই Recharge Table-এ User Name রাখার প্রয়োজন নেই।

**ধাপ ২: Operator Information আলাদা করা**

Operator-এর তথ্য আলাদা `operators` Table-এ রাখব।

### New Table: operators

| Operator ID | Operator Code | Operator Name |
|---|---|---|
| OP001 | GP | Grameenphone |
| OP002 | ROBI | Robi |
| OP003 | BL | Banglalink |
| OP004 | AIRTEL | Airtel |

**Functional Dependency:**

```text
operator_id → operator_code, operator_name
```

**ধাপ ৩: Package Information আলাদা করা**

Package-এর তথ্য আলাদা `packages` Table-এ রাখব।

### New Table: packages

| Package ID | Operator ID | Package Code | Package Name | Validity | Price |
|---|---|---|---|---|---:|
| P001 | OP001 | GP5GB | Internet 5GB | 7 Days | 148 |
| P002 | OP002 | ROBI3GB | Internet 3GB | 7 Days | 98 |
| P003 | OP001 | GP10GB | Internet 10GB | 30 Days | 298 |

**Functional Dependency:**

```text
package_id → operator_id, package_code,
             package_name, validity, price
```

**ধাপ ৪: Recharge Table Update করা**

### Final Table: recharge_orders

| Recharge ID | Transaction ID | Package ID | Mobile Number | Amount | Provider Reference | Status |
|---|---|---|---|---:|---|---|
| R001 | T101 | P001 | 01711111111 | 148 | REF001 | SUCCESS |
| R002 | T102 | P002 | 01822222222 | 98 | REF002 | PENDING |
| R003 | T103 | P001 | 01733333333 | 148 | REF003 | FAILED |

**Functional Dependency:**

```text
recharge_id → transaction_id, package_id,
              mobile_number, amount,
              provider_reference, status
```

**Relationship:**

```text
operators
    |
    | operator_id
    v
 packages
    |
    | package_id
    v
recharge_orders
```

**Final Decision:**

User, Operator এবং Package-এর Transitive Dependency দূর করা হয়েছে।

এখন `operators`, `packages` এবং `recharge_orders` Table 3NF মেনে চলে।

**অতিরিক্ত Design Note:**

`recharge_orders.amount` হলো Recharge করার সময় Customer-এর কাছ থেকে গৃহীত Amount-এর Snapshot। পরবর্তীতে Package-এর Price পরিবর্তন হলেও পুরোনো Recharge-এর Amount পরিবর্তন করা যাবে না।

---

# 9. Table 6: packages

এই Table-এ Mobile Operator-এর বিভিন্ন Recharge Package-এর তথ্য সংরক্ষণ করা হবে।

## Initial Table

ধরে নিচ্ছি একটি Operator-এর অধীনে Package Code Unique।

**Composite Candidate Key:**

```text
(operator_id, package_code)
```

## Initial Table

| Operator ID | Operator Name | Package Code | Package Name | Validity | Price |
|---|---|---|---|---|---:|
| OP001 | Grameenphone | GP5GB | Internet 5GB | 7 Days | 148 |
| OP001 | Grameenphone | GP10GB | Internet 10GB | 30 Days | 298 |
| OP002 | Robi | ROBI3GB | Internet 3GB | 7 Days | 98 |
| OP002 | Robi | ROBI8GB | Internet 8GB | 30 Days | 248 |

## Step 1: 1NF Check

**যাচাই:**

- প্রতিটি Cell-এ Atomic Value রয়েছে।
- Package Name এবং Validity আলাদা Column-এ রয়েছে।
- প্রতিটি Operator-এর Package Code আলাদাভাবে সংরক্ষিত।
- Composite Candidate Key দিয়ে প্রতিটি Package শনাক্ত করা যায়।

<badge color="success">1NF Pass</badge>

এই Table 1NF মেনে চলে।

## Step 2: 2NF Check

**Primary Key:**

```text
(operator_id, package_code)
```

**Candidate Key:**

```text
(operator_id, package_code)
```

**Functional Dependencies:**

```text
(operator_id, package_code)
    → package_name, validity, price
```

কিন্তু:

```text
operator_id → operator_name
```

এখানে Composite Candidate Key:

```text
(operator_id, package_code)
```

কিন্তু `operator_name` শুধু `operator_id`-এর ওপর নির্ভরশীল।

সম্পূর্ণ Composite Key-এর ওপর নির্ভরশীল নয়।

এটি Partial Dependency।

<badge color="danger">2NF Fail</badge>

তাই প্রথমে Partial Dependency দূর করে Table-কে 2NF-এ Convert করতে হবে।

## Step 2.1: 2NF-এ Convert করা

**ধাপ ১: Operator Information আলাদা করা**

Operator-এর Name আলাদা Table-এ রাখব।

### New Table: operators

| Operator ID | Operator Name |
|---|---|
| OP001 | Grameenphone |
| OP002 | Robi |

**Functional Dependency:**

```text
operator_id → operator_name
```

### Remaining Table: packages_2nf

| Operator ID | Package Code | Package Name | Validity | Price |
|---|---|---|---|---:|
| OP001 | GP5GB | Internet 5GB | 7 Days | 148 |
| OP001 | GP10GB | Internet 10GB | 30 Days | 298 |
| OP002 | ROBI3GB | Internet 3GB | 7 Days | 98 |
| OP002 | ROBI8GB | Internet 8GB | 30 Days | 248 |

**Composite Candidate Key:**

```text
(operator_id, package_code)
```

**Functional Dependency:**

```text
(operator_id, package_code)
    → package_name, validity, price
```

এখন সব Non-key Attribute সম্পূর্ণ Composite Key-এর ওপর নির্ভরশীল।

<badge color="success">2NF Pass</badge>

এখন 3NF Check করব।

## Step 3: 3NF Check

দুটি Table পরীক্ষা করব।

**Table A: operators**

```text
operator_id → operator_name
```

Operator Name সরাসরি Primary Key-এর ওপর নির্ভরশীল।

অন্য কোনো Non-key Attribute-এর মাধ্যমে নির্ভরশীল নয়।

**Table B: packages**

```text
(operator_id, package_code)
    → package_name, validity, price
```

সব Non-key Attribute সম্পূর্ণ Composite Key-এর ওপর নির্ভরশীল।

এখানে কোনো Transitive Dependency নেই।

<badge color="success">3NF Pass</badge>

**Final Decision:**

Partial Dependency দূর করার পর `operators` এবং `packages` দুটি Table-ই 3NF মেনে চলে।

---

# 10. ছয়টি Table-এর Final Normalization Summary

| Initial Table | 1NF | 2NF | 3NF | Final Action |
|---|---|---|---|---|
| `users` | Pass | Pass | Fail | KYC Information আলাদা করা |
| `wallet_accounts` | Pass | Pass | Fail | User Information আলাদা করা |
| `transactions` | Pass | Pass | Fail | Sender/Receiver Information আলাদা করা |
| `ledger_entries` | Pass | Fail | 2NF করার পর Pass | Partial Dependency দূর করা |
| `recharge_orders` | Pass | Pass | Fail | User, Operator ও Package Information আলাদা করা |
| `packages` | Pass | Fail | 2NF করার পর Pass | Operator Information আলাদা করা |

---

# 11. Final Normalized Database Tables

প্রাথমিক ৬টি Table Normalize করার পর নিচের Table-গুলো পাওয়া যাবে।

| Table | কাজ |
|---|---|
| `users` | User Account Information |
| `kyc_records` | KYC Verification History |
| `wallet_accounts` | User, Agent ও System Wallet |
| `transactions` | Financial Transaction Information |
| `ledger_entries` | Double-entry Debit/Credit Records |
| `operators` | Mobile Operator Information |
| `packages` | Operator Package Information |
| `recharge_orders` | Mobile Recharge Order |

এগুলো হলো নির্বাচিত ৬টি Initial Table-এর Normalization থেকে পাওয়া মূল Table।

## 11.1 বাস্তব MFS System-এর Additional Tables

বাস্তব Project-এর অন্যান্য Business Requirement পূরণ করার জন্য আরও কিছু Table প্রয়োজন হবে।

| Table | কাজ |
|---|---|
| `agents` | Agent Profile |
| `refunds` | Refund Request ও Processing |
| `idempotency_keys` | Duplicate API Request প্রতিরোধ |
| `payment_events` | External Provider Event History |
| `fee_rules` | Transaction Fee Configuration |
| `transaction_limits` | KYC Level অনুযায়ী Transaction Limit |
| `otp_verifications` | OTP Verification |
| `outbox_events` | Reliable Event Publishing |
| `audit_logs` | Administrative Audit History |
| `disputes` | Transaction Dispute |
| `notifications` | Notification Delivery Status |

**গুরুত্বপূর্ণ:** এই Additional Table-গুলো সবগুলো Normalization-এর বাধ্যতামূলক ফলাফল নয়। এগুলো MFS System-এর Business Requirement, Security এবং Reliability-এর জন্য প্রয়োজন।

---

# 12. Final Database Relationship

```text
                         users
                           |
             +-------------+-------------+
             |             |             |
             v             v             v
       wallet_accounts  kyc_records   agents
             |
             |
             v
        transactions
             |
       +-----+------------------+
       |                        |
       v                        v
   ledger_entries          recharge_orders
                                |
                                v
                             packages
                                |
                                v
                             operators

        transactions
             |
       +-----+-----------------+
       |           |           |
       v           v           v
    refunds    disputes   outbox_events

        transactions
             |
             v
      idempotency_keys
```

**Relationship Note:**

- একজন User-এর একাধিক Wallet Account থাকতে পারে।
- একজন User-এর একাধিক KYC Verification Attempt থাকতে পারে।
- একটি Wallet Account-এর একাধিক Ledger Entry থাকতে পারে।
- একটি Transaction-এর একাধিক Ledger Entry থাকতে পারে।
- একটি Transaction-এর একটি Recharge Order থাকতে পারে।
- একটি Operator-এর একাধিক Package থাকতে পারে।
- একটি Transaction-এর একাধিক Refund অথবা Dispute থাকতে পারে।

---

# 13. Normalization-এর গুরুত্বপূর্ণ Rules

| Normal Form | কী Check করতে হবে? | সমস্যা থাকলে কী করতে হবে? |
|---|---|---|
| 1NF | Atomic Value আছে কি না | Repeating Group ও Multiple Value আলাদা করতে হবে |
| 2NF | Partial Dependency আছে কি না | Partial Dependency অনুযায়ী Decompose করতে হবে |
| 3NF | Transitive Dependency আছে কি না | Non-key Attribute-এর Dependency আলাদা করতে হবে |

## মনে রাখার সহজ নিয়ম

**1NF:**

একটি Cell-এ একটি Value।

**2NF:**

একটি Non-key Attribute সম্পূর্ণ Candidate Key-এর ওপর নির্ভর করবে।

**3NF:**

একটি Non-key Attribute অন্য Non-key Attribute-এর মাধ্যমে নির্ভরশীল হবে না।

---

# 14. MFS System-এর জন্য বিশেষ Database Design Considerations

Normalization করার পাশাপাশি Financial System-এর কিছু বিশেষ বিষয় মাথায় রাখতে হবে।

## 14.1 Double-entry Ledger

প্রতিটি Posted Transaction-এর ক্ষেত্রে:

```text
Total Debit = Total Credit
```

উদাহরণ:

Customer A, Customer B-কে 500 BDT Send Money করলেন।

| Account | Entry Type | Amount |
|---|---|---:|
| Customer A | DEBIT | 50000 |
| Customer B | CREDIT | 50000 |

এখানে Amount Minor Unit-এ রাখা হয়েছে।

## 14.2 Wallet Balance

`wallet_accounts.available_balance_minor` হলো বর্তমান Balance-এর একটি Projection।

মূল Financial History থাকবে `ledger_entries` Table-এ।

Balance Update এবং Ledger Entry Insert একই Database Transaction-এর মধ্যে করতে হবে।

## 14.3 Idempotency

একই Request একাধিকবার আসলেও Duplicate Transaction তৈরি করা যাবে না।

```text
(user_id, idempotency_key)
```

এই Combination-এর ওপর UNIQUE Constraint ব্যবহার করা যেতে পারে।

একই Key দিয়ে ভিন্ন Request পাঠানো হলে Request Hash যাচাই করতে হবে।

## 14.4 External Provider Timeout

Recharge Provider Timeout হলে সরাসরি FAILED করা যাবে না।

```text
PENDING
   |
   v
UNKNOWN
   |
   v
PROVIDER STATUS CHECK
   |
   +---------+---------+
   |         |         |
 SUCCESS   FAILED    PENDING
```

Provider-এর Final Status যাচাই করার পর Transaction Update করতে হবে।

## 14.5 Ledger Immutability

Posted Ledger Entry সরাসরি UPDATE বা DELETE করা উচিত নয়।

ভুল Transaction সংশোধনের জন্য Reversal Entry তৈরি করতে হবে।

এতে Financial Audit Trail অক্ষত থাকে।

---

# 15. Interview-এর জন্য গুরুত্বপূর্ণ প্রশ্ন

### Q1. প্রথমে 1NF Check করা হয় কেন?

কারণ 2NF-এর পূর্বশর্ত হলো 1NF। তাই প্রথমে নিশ্চিত করতে হবে প্রতিটি Cell-এ Atomic Value রয়েছে।

### Q2. 2NF Check করার সময় কী দেখতে হয়?

Candidate Key এবং Functional Dependency দেখতে হয়। কোনো Non-key Attribute Composite Candidate Key-এর একটি অংশের ওপর নির্ভরশীল কি না পরীক্ষা করতে হয়।

### Q3. Primary Key Single Column হলে কি Partial Dependency হতে পারে?

Primary Key Single Column হলে সেই Key-এর ওপর Partial Dependency হতে পারে না। তবে অন্য কোনো Composite Candidate Key থাকলে সেটিও পরীক্ষা করতে হবে।

### Q4. 3NF Check করার সময় কী দেখতে হয়?

প্রথমে নিশ্চিত হতে হবে Table 2NF মেনে চলে। এরপর কোনো Non-key Attribute অন্য Non-key Attribute-এর ওপর নির্ভরশীল কি না পরীক্ষা করতে হবে।

### Q5. MFS System-এ Ledger কেন প্রয়োজন?

Ledger প্রতিটি Financial Transaction-এর Debit এবং Credit Record সংরক্ষণ করে। এর মাধ্যমে Financial History, Audit এবং Balance Reconciliation করা যায়।

### Q6. Wallet Balance এবং Ledger কি একই জিনিস?

না। Wallet Balance হলো বর্তমান Balance-এর একটি Projection। Ledger হলো Financial Transaction-এর মূল Record।

### Q7. একটি Transaction-এর একাধিক Ledger Entry কেন থাকে?

Double-entry Accounting অনুসারে প্রতিটি Financial Transaction-এ Debit এবং Credit Entry থাকতে হয়। তাই একটি Transaction-এর একাধিক Ledger Entry তৈরি হয়।

### Q8. Recharge Order এবং Transaction আলাদা রাখা হয় কেন?

Transaction হলো Financial Operation-এর মূল Record। Recharge Order হলো Mobile Recharge-এর Business-specific Information। তাদের Lifecycle এবং প্রয়োজনীয় Attribute আলাদা।

### Q9. একই Payment বা Recharge Request দুইবার এলে কীভাবে প্রতিরোধ করবে?

Idempotency Key, Request Hash এবং Database UNIQUE Constraint ব্যবহার করে Duplicate Operation প্রতিরোধ করতে হবে।

### Q10. সব Table কি Normalize করার জন্য ভাঙতে হয়?

না। কোনো Table যদি 1NF, 2NF এবং 3NF আগে থেকেই মেনে চলে, তাহলে সেটিকে ভাঙার প্রয়োজন নেই।

---

# 16. Final Learning Flow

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

**সবচেয়ে গুরুত্বপূর্ণ শিক্ষা:**

MFS System-এর Database Design করার সময় শুধু Table তৈরি করলেই হবে না। প্রথমে Business Requirements বুঝতে হবে। এরপর Entity, Attribute, Candidate Key এবং Functional Dependency শনাক্ত করতে হবে।

যেখানে Partial Dependency থাকবে, সেখানে 2NF Decomposition করতে হবে। এরপর যেখানে Transitive Dependency থাকবে, সেখানে 3NF Decomposition করতে হবে।

বিশেষ করে Financial System-এ Normalization-এর পাশাপাশি Double-entry Ledger, ACID Transaction, Concurrency Control, Idempotency এবং Audit Trail নিশ্চিত করতে হবে।

এভাবেই একটি Consistent, Reliable এবং Maintainable MFS Database Design তৈরি করা যায়।