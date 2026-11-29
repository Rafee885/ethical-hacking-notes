# Lesson 1: Common Web Vulnerability Classes and How to Defend Against Them

This lesson explains the main vulnerability classes (based on the OWASP Top 10 categories) from a **defender's** point of view: what the weakness is, why it happens and how to fix it. It does not contain attack payloads.

## 1. Broken access control
- **What:** users can act outside their permissions, e.g. viewing another user's record by changing an ID.
- **Why:** authorisation is checked in the UI but not on the server.
- **Defend:** enforce checks server-side on every request, deny by default, use indirect or unguessable references, log access failures.

## 2. Cryptographic failures
- **What:** sensitive data is sent or stored without proper protection.
- **Defend:** HTTPS everywhere, modern password hashing (bcrypt, scrypt or Argon2) with unique salts, never invent your own crypto, keep secrets out of source control.

## 3. Injection (SQL, command, template)
- **What:** untrusted input is interpreted as code or a query.
- **Defend:** parameterised queries or prepared statements, strict input validation, least-privilege database accounts, avoid building shell commands from user input.

## 4. Insecure design
- **What:** the flaw is in the design, not a coding slip, e.g. no rate limit on password reset.
- **Defend:** threat modelling early, abuse-case thinking, secure design patterns, security requirements per feature.

## 5. Security misconfiguration
- **What:** default accounts, verbose errors, open cloud storage, unneeded features enabled.
- **Defend:** hardened baselines, remove unused services, disable directory listing, review config in CI.

## 6. Vulnerable and outdated components
- **What:** known-vulnerable libraries or plugins left unpatched.
- **Defend:** keep an inventory, enable dependency alerts (Dependabot), update promptly, remove unused plugins and themes.

## 7. Identification and authentication failures
- **What:** weak passwords allowed, no brute-force protection, poor session handling.
- **Defend:** multi-factor authentication, lockout or rate limiting, secure and rotating session IDs, check passwords against known-breached lists.

## 8. Software and data integrity failures
- **What:** trusting unsigned updates, plugins or CI pipelines.
- **Defend:** verify signatures and checksums, protect the build pipeline, review third-party code.

## 9. Security logging and monitoring failures
- **What:** attacks go unnoticed because nothing is logged or watched.
- **Defend:** log logins, access denials and input validation failures, centralise logs, alert on anomalies, test incident response.

## 10. Server-side request forgery (SSRF)
- **What:** the server is tricked into making requests to internal resources.
- **Defend:** allow-list outbound destinations, block internal address ranges, do not return raw upstream responses.

## Practice (legal and safe)
Use intentionally vulnerable training apps that you run yourself, such as OWASP Juice Shop or DVWA, in a local container or VM. Never test systems you do not own or have written permission to test.

## Review questions
1. Why is a client-side permission check not enough?
2. What is the difference between hashing and encryption for passwords?
3. Name two controls that reduce the impact of an injection flaw even if input validation fails.
