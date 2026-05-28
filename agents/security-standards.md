# Security Standards & AppSec Rules

This document defines the absolute, mandatory application security (AppSec) constraints, cryptography standards, and dependency management rules. These rules are governed by the principles of the OWASP Top 10 and must be strictly adhered to across all environments to ensure product safety and system integrity.

## 1. Authentication & Session Management

- **Stateless & Stateful Auth:** All API endpoints must enforce authentication via secure, short-lived JWTs or strongly encrypted, signed session cookies.
- **Session Revocation:** Systems must implement mechanisms to revoke tokens immediately. Refresh token rotation must be enforced, and all user sessions must be globally invalidated upon a password reset or detected anomaly.
- **Role-Based Access Control (RBAC):** Authorization validation must occur at the backend Service layer for every request. UI element hiding is exclusively a UX feature and must never be relied upon for security.
- **Rate Limiting & Brute Force Prevention:** Critical endpoints (e.g., `/login`, `/register`, `/reset-password`) must have strict rate-limiting and account lockout mechanisms to prevent credential stuffing and brute-force attacks.

## 2. Data Protection & Cryptography

- **Encryption in Transit:** All network communication must occur over TLS 1.2 or higher (HTTPS). HSTS (HTTP Strict Transport Security) must be enabled. Unencrypted HTTP traffic is strictly forbidden.
- **Password Cryptography:** Passwords must be hashed using memory-hard, industry-standard algorithms (e.g., Argon2id or bcrypt) with unique, per-user cryptographic salts.
- **Data at Rest & PII:** Personally Identifiable Information (PII) and sensitive financial data must be encrypted at rest. Application logs and analytics streams must strictly mask or omit PII, credentials, and bearer tokens.

## 3. Web Application Security (AppSec)

- **Input Validation & Sanitization:** Never trust client data. All user inputs (body payloads, query parameters, route segments) must be strictly validated against an explicit schema (e.g., Zod) at the Controller layer.
- **Cross-Site Scripting (XSS) Prevention:** Frontend rendering must rely on framework-native escaping. The use of features like `dangerouslySetInnerHTML` is prohibited without explicitly documented justification and human approval.
- **Cross-Site Request Forgery (CSRF):** Cookie-based sessions must enforce strict `SameSite=Strict`, `Secure`, and `HttpOnly` flags. State-mutating requests (POST, PUT, DELETE, PATCH) must require anti-CSRF tokens if relying on cookies.
- **Content Security Policy (CSP):** A strict CSP must be deployed via HTTP headers to mitigate XSS and data injection attacks by restricting the sources of executable scripts, stylesheets, and media.
- **CORS Policies:** Cross-Origin Resource Sharing (CORS) must explicitly whitelist trusted domains. Wildcard (`*`) origins are completely prohibited in production.

## 4. Supply Chain & Dependency Management

- **Vulnerability Scanning (SCA):** All dependencies (NPM packages, Docker base images) must be automatically scanned for known CVEs during the CI pipeline. High or Critical vulnerabilities must fail the build.
- **Version Pinning:** Production builds must use strictly pinned versions via lockfiles (`package-lock.json`, `pnpm-lock.yaml`) to ensure deterministic builds and prevent supply chain poisoning from unexpected updates.

## 5. Secrets & Infrastructure

- **Environment Injection:** API keys, database credentials, and signing secrets must be injected dynamically at runtime via secure environment variables or a dedicated Secrets Manager (e.g., AWS Secrets Manager, HashiCorp Vault).
- **Zero Hardcoding:** Hardcoding secrets in source code or committing `.env` files to version control is a critical, zero-tolerance violation.
