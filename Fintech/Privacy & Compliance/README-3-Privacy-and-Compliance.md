# FinTech Engineering: Privacy & Compliance

A practical guide to protecting personal and financial information, supporting compliance processes, and making important financial actions traceable.

> **Scope:** This README expands privacy, data minimization, access control, retention, masking, PII, safe logging, compliance, KYC, AML, auditability, application logs vs audit logs, reconciliation, project controls, and the release checklist from the source material.

## 1. Privacy in FinTech

Privacy is about handling user information appropriately throughout its lifecycle: collection, use, storage, access, sharing, retention, and deletion or archival.

Financial applications may process personal information, identity documents, account information, and transaction history. Privacy controls help prevent:

- Unauthorized access.
- Collection of data that is not needed.
- Unnecessary exposure through APIs or user interfaces.
- Improper retention.
- Accidental leakage through logs, analytics, backups, or support tools.

Privacy is not achieved by encryption alone. It also depends on authorization, data minimization, retention rules, masking, and operational discipline.

## 2. Encryption for privacy

Sensitive information may include:

- Personal information.
- Financial information.
- Identity information and KYC documents.
- Account data.

Protect it using appropriate combinations of:

- Encryption in transit, such as HTTPS/TLS.
- Encryption at rest for databases, files, and backups where appropriate.
- Access control so only authorized components and people can access the data.
- Secure storage and backup practices.
- Key management, including restricted access and controlled rotation.

Encryption does not remove the need for authorization. An application that decrypts information for every user and returns it without checking ownership is still exposing private data.

## 3. Data minimization

Data minimization means **collecting, processing, and returning only the information necessary for a legitimate purpose**.

### Bad approach

```text
Collect everything
       |
       v
Store everything
       |
       v
Expose everything
```

This increases the amount of sensitive data that can be leaked or misused.

### Better approach

```text
Business requirement
       |
       v
Identify required data
       |
       v
Collect the minimum necessary
       |
       v
Store it securely
       |
       v
Use it only when required
```

### API response example

A payment confirmation screen may only need:

```json
{
  "transactionId": "TXN-1001",
  "amount": 1000,
  "status": "SUCCESS"
}
```

It normally has no reason to return the customer's national ID, full phone number, full address, password, or internal database fields.

Design API response DTOs deliberately. Avoid serializing an entire database entity and hoping that the frontend ignores fields it does not need.

## 4. Access control and privacy

Privacy depends heavily on authorization.

- User A may view User A's own transactions if the product permits it.
- User A must not view User B's transactions without an authorized basis.
- Support and administrative users should receive only the access required for their duties.

Check access on the server for every protected resource. Do not rely on hidden frontend buttons or client-side checks. Apply least privilege: grant only the minimum permissions needed for a role or service.

```text
User A -> Own transactions -> Allowed
User A -> User B's transactions -> Denied
```

This is both a security requirement and a privacy protection.

## 5. Data retention

Data should not automatically be stored forever. A retention policy defines:

1. What data is stored?
2. Why is it stored?
3. How long must it be retained?
4. Who may access it?
5. When and how is it deleted or archived?

Financial records may have legally, contractually, or operationally required retention periods. Developers should follow the applicable organizational and regulatory requirements rather than choosing arbitrary deletion periods.

Retention design should cover primary databases, logs, backups, document storage, and exported reports. Deletion from a primary table does not necessarily remove copies in backups or other systems.

## 6. Data masking

Data masking hides part of a sensitive value while preserving enough information for a user or support staff member to recognize it.

Examples:

```text
Full phone:   01712345678
Masked phone: 017****5678

Full ID:      123456789012
Masked ID:    ********9012
```

Masking can be useful in:

- User interfaces.
- Logs.
- Support tools.
- Reports.
- Monitoring dashboards.

Masking is not the same as encryption. It is a presentation or data-handling technique that reduces exposure. A masked value may still be sensitive, especially when combined with other information.

## 7. PII and financial data

PII means **Personally Identifiable Information**: information that can identify a person directly or in combination with other data.

Examples from the source material include:

- Name.
- Phone number.
- Email address.
- Address.
- National ID.

Financial applications may also process highly sensitive financial information, such as account details and transaction history.

PII and financial information can appear in many places:

- Database records.
- API responses.
- Application logs.
- Backups.
- Analytics.
- Error messages.
- Support tools.

Create an inventory of where sensitive data is stored and transmitted. Apply access restrictions and retention rules to each location.

## 8. Sensitive data in logs

Logs are useful for debugging and monitoring, but they can become a data-leak channel.

### Bad example

```javascript
console.log(user);
console.log(password);
console.log(nid);
console.log(cardNumber);
```

This may expose credentials, identity information, or payment details to anyone with log access.

### Better example

```text
Transaction ID: TXN-1001
User ID: USER-101
Status: SUCCESS
Amount: 1000
```

Log enough information to investigate system behavior without exposing secrets or unnecessary personal data. Sensitive fields should be excluded or masked according to the organization's logging policy.

Never log passwords, OTPs, access tokens, private keys, or other secrets. Review error messages, tracing systems, analytics events, and support exports too; sensitive information can leak outside ordinary application logs.

## 9. Compliance

Compliance connects technical controls with applicable:

- Laws.
- Regulations.
- Standards.
- Internal policies.
- Contracts.

Security protects the system. Privacy protects personal data. Transaction safety protects financial correctness. Compliance asks whether the organization is meeting the requirements that apply to its product, business model, location, and partners—and whether it can demonstrate that it does so.

The source material gives a conceptual overview, not a jurisdiction-specific legal checklist. Actual requirements must be confirmed with the organization's compliance/legal specialists and the relevant regulator or authoritative guidance. Do not assume that one generic checklist applies to every FinTech product or country.

## 10. Security vs privacy vs transaction safety vs compliance

| Area | Main question |
|---|---|
| Security | How do we protect the system and accounts? |
| Privacy | How do we protect personal information? |
| Transaction safety | How do we preserve financial correctness? |
| Compliance | Are we meeting applicable requirements and keeping evidence? |

These areas are connected. For example, a transfer must be authenticated and authorized, financially correct, recorded for audit, and handled according to the applicable requirements.

## 11. KYC — Know Your Customer

KYC means **Know Your Customer**. It generally involves identifying and verifying customers according to applicable requirements.

A simplified flow:

```text
User
  |
  v
Personal information
  |
  v
Identity document
  |
  v
Verification
  |
  v
Risk assessment
  |
  v
Account activation decision
```

Software may support document collection, verification-provider integration, status tracking, risk review, and evidence storage. The exact information and checks depend on the product and applicable rules.

Protect identity documents carefully. Restrict who can view them, avoid placing document contents in logs, and apply the relevant retention policy.

## 12. AML — Anti-Money Laundering

AML controls help an organization detect and prevent suspicious financial activity.

A simplified example:

```text
Multiple accounts
       |
       v
Many transactions
       |
       v
Unusual pattern
       |
       v
Risk detection
       |
       v
Investigation
```

Software systems may support:

- Transaction monitoring.
- Risk scoring.
- Suspicious activity detection.
- Case management.
- Audit trails.

A monitoring alert is not automatically proof of wrongdoing. The system should support review, investigation, and appropriate decisions by authorized personnel. Exact obligations and reporting processes depend on applicable rules and the organization's role.

## 13. Auditability

A FinTech system should be able to answer:

- Who performed the action?
- What action was performed?
- When did it happen?
- Which resource changed?
- What changed?
- What was the result?

Example audit event:

```text
User:      USER-101
Action:    CHANGE_PHONE
Resource:  USER-101
Result:    SUCCESS
Time:      2026-11-09
```

A useful audit record should be sufficiently detailed to support investigation without unnecessarily copying sensitive data. Protect audit records from unauthorized modification and access. Use reliable timestamps and identifiers so events can be correlated across services.

## 14. Application logs vs audit logs

These logs serve different purposes.

| Application logs | Audit logs |
|---|---|
| Help with debugging and operations | Record important business and security actions |
| Capture errors, performance, and system behavior | Capture who did what, when, to which resource, and with what result |
| Used for monitoring and troubleshooting | Used for investigation, accountability, and compliance evidence |

Examples of audit-worthy actions include financial transfers, account changes, permission changes, security-sensitive actions, and administrative operations.

Application logs and audit logs may be stored in different systems and have different access and retention rules. Do not treat ordinary debug logs as a complete audit trail.

## 15. Reconciliation

Reconciliation compares financial records between systems, such as the FinTech application's database and a payment provider.

Example:

```text
Your database:       ৳100,000
Payment provider:     ৳99,000
                     ----------
Mismatch:              ৳1,000
```

The difference must be detected and investigated. Possible causes include:

- Failed transactions.
- Duplicate transactions.
- Missing webhooks.
- Delayed webhooks.
- Refunds.
- Partial processing.
- Provider failures.

Reconciliation is an important operational control because two systems may disagree even when each system appears healthy. Keep a traceable record of the mismatch, investigation, and resolution.

## 16. Outbox Pattern and reliable records

When a business change must notify another service, publishing an event after committing a database update can fail. The Outbox Pattern writes the business change and an event record in the same database transaction. A worker later publishes the event.

This improves reliability between database changes and asynchronous event processing. It does not eliminate the need for retries, idempotent consumers, monitoring, and reconciliation.

## 17. Security and compliance release checklist

Use this checklist as an engineering review aid. It is not a substitute for a formal compliance assessment.

### Authentication

- Is authentication required where appropriate?
- Are sessions and tokens secure?
- Is MFA appropriate for the action?

### Authorization

- Can users access only their permitted resources?
- Are administrative APIs protected?
- Are permissions checked server-side?

### Transaction safety

- Is the operation atomic?
- Can concurrent requests create incorrect balances?
- Is idempotency required?
- Are ledger entries balanced and traceable?

### API security

- Is input validated?
- Is rate limiting implemented where needed?
- Are error responses safe?

### Data privacy

- Is sensitive data protected?
- Are unnecessary fields excluded from responses?
- Are sensitive values masked where appropriate?
- Is access restricted?

### Logging and audit

- Are passwords, tokens, and secrets excluded from logs?
- Are sensitive fields masked?
- Are important business and security events auditable?
- Are audit records protected?

### External services

- Are webhooks authenticated and validated?
- Are webhook events idempotent?
- Is reconciliation available?

### Compliance

- Which requirements apply to this product and jurisdiction?
- Which records must be retained, and for how long?
- What audit evidence is required?
- Who is responsible for reviewing alerts and exceptions?

## 18. Practical project: Mini FinTech Wallet System

Build a small wallet application to practise the controls.

### Suggested stack

- Frontend: React or Next.js.
- Backend: Node.js and Express.js.
- Database: PostgreSQL.

### Features

- User registration and login.
- Wallet and balance view.
- Deposit, withdrawal, and transfer.
- Transaction history.
- Identity verification status (simulated for learning).
- Audit records.
- Secure logging and masked data.
- Simulated suspicious-activity alerts.
- A fake payment-provider webhook and reconciliation report.

### Suggested database entities

```text
users
-----
id
name
email
phone
created_at

wallets
-------
id
user_id
currency
balance
version
created_at

transactions
------------
id
reference
sender_wallet_id
receiver_wallet_id
amount
currency
status
idempotency_key
created_at

ledger_entries
--------------
id
transaction_id
wallet_id
entry_type
amount
created_at

audit_logs
----------
id
user_id
action
resource_type
resource_id
metadata
created_at

outbox_events
-------------
id
event_type
payload
status
created_at
```

Treat this as a learning schema, not a complete production data model. Add constraints, indexes, relationships, retention rules, and access controls based on the requirements you choose.

## 19. Suggested learning order

1. Understand the difference between security, privacy, transaction safety, and compliance.
2. Implement authentication and authorization.
3. Learn encryption, hashing, and secure secret handling.
4. Add data minimization, masking, and safe logging.
5. Design audit events for sensitive actions.
6. Learn the purpose of KYC and AML workflows.
7. Implement webhook verification and reconciliation.
8. Review retention requirements and document which rules apply to the project.
9. Run security and privacy tests before release.

## 20. Interview questions

1. What is FinTech compliance?
2. What is the difference between security and privacy?
3. What is data minimization?
4. What does PII mean? Give examples.
5. Why should sensitive information not be logged?
6. What is data masking?
7. What is a data-retention policy?
8. How does authorization help protect privacy?
9. What is KYC?
10. What is AML?
11. What is an audit log?
12. What is the difference between application logs and audit logs?
13. Why is auditability important in financial systems?
14. What is reconciliation?
15. Why might your database and a payment provider show different totals?
16. What is the Outbox Pattern, and what problem does it address?
17. How would you decide which compliance requirements apply to a FinTech feature?

## 21. Final mental model

When developing a financial feature, ask:

```text
What data do we actually need?
       |
Who is allowed to access it?
       |
How is it protected in transit and at rest?
       |
What must be masked or excluded from logs?
       |
What actions must be auditable?
       |
How long must records be retained?
       |
Which KYC/AML or other requirements apply?
       |
How will mismatches and exceptions be investigated?
       |
Can the organization demonstrate that controls are working?
```

**Takeaway:** A FinTech feature is not complete simply because it works. It must protect personal data, preserve financial correctness, provide traceable evidence, and satisfy the requirements that actually apply to the organization.
