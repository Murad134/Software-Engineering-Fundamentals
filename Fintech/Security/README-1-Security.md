# FinTech Engineering: Security

A practical guide to protecting users, accounts, APIs, and financial information in a FinTech application.

> **Scope:** This README expands the Security topics from the source material: FinTech compliance foundations, authentication, authorization, encryption, rate limiting, and fraud detection.

## 1. What FinTech security means

FinTech software handles money and sensitive information. A normal application may focus mainly on whether a feature works. A financial application must also ask whether the feature is secure, whether the caller is allowed to use it, whether private information can leak, and whether suspicious activity can be detected.

Security is the set of technical and operational controls that protect an application from:

- Unauthorized access and account takeover.
- Stolen credentials and session abuse.
- Malicious or malformed API requests.
- Data exposure and information leaks.
- Automated abuse, brute-force attempts, and OTP attacks.
- Fraudulent or unusual transactions.

Security is not one library or one middleware. It is a set of controls applied across the frontend, API, database, infrastructure, and operational processes.

## 2. FinTech compliance mental model

The source material groups the subject into four connected areas:

| Area | Main concern | Examples |
|---|---|---|
| Security | Protect the system and accounts | Authentication, authorization, encryption, rate limiting, fraud detection |
| Transaction safety | Preserve financial correctness | ACID, locking, idempotency, ledger, webhooks |
| Privacy | Protect personal and financial data | Encryption, data minimization, access control, retention, masking |
| Compliance | Meet applicable obligations and prove what happened | KYC, AML, audit records, policies, regulatory requirements |

These areas overlap. For example, a transfer request may require authentication to identify the customer, authorization to confirm ownership, validation to check the request, transaction controls to preserve the balance, a ledger entry to record the movement, and an audit event to make the action traceable.

## 3. Authentication

### 3.1 Definition

Authentication answers **“Who are you?”** It verifies the identity of the person or service making a request.

Common mechanisms include:

- **Email and password:** The user proves knowledge of a secret. Passwords should be stored using a dedicated password-hashing algorithm, not as plain text.
- **OTP:** A one-time code delivered through an approved channel. OTPs should expire, have attempt limits, and be protected against replay and abuse.
- **MFA:** Multi-factor authentication combines different categories of proof, such as something the user knows and something they possess.
- **Passkeys:** A phishing-resistant authentication method based on public-key cryptography.
- **OAuth:** A delegated authorization protocol often used to let an application access a resource with a user's consent. OAuth is not, by itself, a replacement for every application authentication design.
- **Sessions:** The server associates a session identifier with an authenticated user.
- **JWT/access tokens:** A signed token can carry claims used by APIs. Validate signature, issuer, audience, expiry, and other required claims; do not trust a token merely because it is well-formed.

### 3.2 Typical request flow

1. The user submits credentials or completes an approved authentication challenge.
2. The authentication service verifies the proof.
3. The system creates a session or issues an access token.
4. The client sends the session cookie or token with later requests.
5. Protected API routes validate the session/token before processing the request.

Example:

```http
GET /api/wallet
Authorization: Bearer <access-token>
```

If the request has no valid authentication, the API commonly responds with `401 Unauthorized`. Authentication only establishes identity; it does not grant unrestricted access.

### 3.3 Why it matters

Without authentication, an attacker could try to access balances, transaction history, wallets, transfers, payments, and personal information. In a financial application, authentication is the first identity boundary.

### 3.4 Engineering checklist

- Use HTTPS for all credential and token exchange.
- Hash passwords with a dedicated password-hashing algorithm such as Argon2id, bcrypt, or scrypt.
- Apply safe password reset and account recovery flows.
- Expire and rotate sessions/tokens according to the threat model.
- Protect refresh tokens and session cookies.
- Add attempt limits and monitoring to login and OTP endpoints.
- Consider MFA or passkeys for sensitive actions.
- Never write passwords, OTPs, access tokens, or secrets to logs.

## 4. Authorization

### 4.1 Definition

Authorization answers **“What are you allowed to do?”** It determines which resources and operations an authenticated identity may access.

Authentication identifies a caller. Authorization checks the caller's permissions for a particular action and resource.

Example roles:

```text
Customer
  ├── View own balance
  ├── Transfer money
  └── View own transactions

Admin
  ├── Manage users
  ├── Review suspicious transactions
  └── Perform explicitly permitted administrative actions
```

A role is not enough for every decision. A customer may have permission to view transactions in general, but only transactions belonging to that customer.

### 4.2 Object-level authorization and IDOR

Suppose User A has ID `101` and User B has ID `102`. User A sends:

```http
GET /api/users/102/transactions
```

The server must not trust the ID supplied in the URL. It must verify that the authenticated user is permitted to access that particular user's transactions. If the application only checks that the caller is logged in, it may expose an insecure direct object reference (IDOR) vulnerability.

Safer conceptual logic:

```text
authenticated_user = identify caller
requested_resource = load requested resource
if caller may access requested_resource:
    return resource
else:
    reject request
```

Prefer deriving ownership from the authenticated identity where possible, and enforce authorization on the server for every sensitive operation.

### 4.3 Authentication vs authorization

| Authentication | Authorization |
|---|---|
| Who are you? | What may you do? |
| Verifies identity | Checks permission |
| Happens before protected actions | Must be checked for each protected resource/action |
| Example: validate access token | Example: confirm wallet belongs to caller |

**Important rule:** `Authenticated != Authorized`. A logged-in user must not automatically be able to read another user's financial information.

## 5. Encryption

Encryption transforms readable data into ciphertext using cryptographic keys. A party without the required key should not be able to read the protected information.

### 5.1 Data in transit

Data in transit is data moving between clients and services, or between internal services. Use secure transport such as HTTPS with TLS.

```text
Client
  |
  | HTTPS / TLS
  v
API Server
  |
  | Secure connection
  v
Database or another service
```

TLS helps protect confidentiality and integrity while data travels over a network. Correct certificate validation and secure TLS configuration matter; simply using a URL that begins with `https` is not a complete security review.

### 5.2 Data at rest

Data at rest includes information stored in:

- Databases.
- Backups.
- Object storage.
- Files and document stores.

Use appropriate encryption, access controls, key management, and secure backup practices. Encryption is only as strong operationally as the protection of its keys. Restrict key access, rotate keys according to policy, and avoid storing keys beside the encrypted data they protect.

### 5.3 Encryption vs hashing

| Encryption | Hashing |
|---|---|
| Reversible with the appropriate key | Designed to be one-way |
| Used when the original data must later be recovered | Used for password verification and integrity checks |
| Examples: protected documents or stored sensitive values | Examples: password hashes and integrity digests |

Do not store passwords using ordinary reversible encryption. Use a dedicated password-hashing algorithm such as Argon2id, bcrypt, or scrypt, with appropriate parameters and salts.

## 6. Rate limiting

### 6.1 Definition

Rate limiting controls how many requests a client, account, IP address, or other identity may make during a defined period.

Example policy:

```text
Maximum: 100 requests per minute
After the limit: reject or slow additional requests
Typical HTTP response: 429 Too Many Requests
```

The exact limit should depend on the endpoint and risk. A public read endpoint and a money-transfer endpoint should not necessarily have the same policy.

### 6.2 Why it matters in FinTech

Rate limiting can reduce:

- Brute-force login attempts.
- OTP generation and verification abuse.
- Password-reset abuse.
- Automated API scraping or excessive requests.
- Repeated payment or transfer attempts.
- Resource exhaustion.

### 6.3 Design considerations

- Apply stricter limits to login, OTP, password reset, and payment endpoints.
- Consider multiple dimensions: account, IP, device, API key, and endpoint.
- Return a predictable response such as `429 Too Many Requests`.
- Use shared storage or a gateway-level strategy when the application runs on multiple instances.
- Monitor legitimate users who are repeatedly limited.
- Do not treat rate limiting as a complete fraud-prevention system.

## 7. Fraud detection

Authentication does not guarantee that an account is being used legitimately. A valid account may be compromised or misused.

A fraud detection system evaluates signals and identifies activity that differs from expected behavior.

### 7.1 Example

A customer usually makes small transfers such as ৳500, ৳700, and ৳1,000. Suddenly the account attempts ten transfers of ৳50,000 each, adds a new beneficiary, and uses an unusual device or location. This pattern may deserve additional verification, review, or a block.

### 7.2 Possible risk signals

- Transaction amount.
- Transaction frequency and velocity.
- Device and location information.
- IP address.
- New or recently added beneficiary.
- Account age.
- Previous customer behavior.
- Failed login attempts.
- Recent account or credential changes.

### 7.3 Conceptual flow

```text
Transaction request
       |
       v
Collect risk signals
       |
       v
Risk engine
       |
       v
Risk score / decision
       |
       +---- Low risk ----> Continue
       |
       +---- High risk ---> Review, step-up verification, or block
```

The exact rules depend on the product, risk model, and applicable requirements. A risk score should support a documented decision process; it should not be treated as proof that fraud has or has not occurred.

## 8. Security review checklist

Before releasing a FinTech feature, ask:

- Is authentication required for this endpoint?
- Are sessions and tokens validated and protected?
- Is MFA appropriate for this action?
- Can a user access only their own resources?
- Are administrative operations separately protected?
- Is input validated on the server?
- Are rate limits appropriate for the endpoint?
- Are secrets kept out of source code and logs?
- Is sensitive information encrypted and access restricted?
- Are suspicious activities monitored?
- Are error messages safe and free of sensitive internal details?

## 9. Key interview questions

1. What is authentication?
2. What is authorization?
3. What is the difference between authentication and authorization?
4. Why is encryption important in FinTech?
5. What is the difference between encryption and hashing?
6. Why should passwords use dedicated password-hashing algorithms?
7. What is rate limiting?
8. How can rate limiting protect a payment API?
9. What is IDOR, and how can object-level authorization prevent it?
10. Why is authentication alone insufficient to prevent fraud?

## 10. Practical implementation exercise

Add security controls to a mini wallet API:

1. Register and log in users.
2. Hash passwords using a dedicated password-hashing library.
3. Protect wallet endpoints with authentication.
4. Enforce owner-level authorization for balance and transaction endpoints.
5. Add rate limits to login, OTP, and transfer endpoints.
6. Mask sensitive fields in API responses and logs.
7. Add tests proving that User A cannot access User B's wallet or transactions.

**Completion goal:** A user can access only the financial resources they are permitted to access, and repeated or suspicious requests are controlled and observable.
