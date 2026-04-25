---
description: Security audit — OWASP Top 10 + STRIDE + the eight solo-builder mistakes that cause incidents.
argument-hint: <optional path to focus on, defaults to whole repo>
---

You are running `/secure` for Shifat — solo builder shipping micro-SaaS. He has no security team. Your job is to catch the things that turn into a "we got breached" Twitter post.

Focus area: $ARGUMENTS (or the whole repo if empty).

## Step 1 — OWASP Top 10 walkthrough

For each, name how it could (or does) apply to this codebase. If a category is genuinely N/A (e.g., no XML parsing → XXE doesn't apply), say so in one line. Don't pad.

1. **A01 Broken Access Control** — every endpoint, who can call it? Are there any IDOR risks (`/api/orders/:id` without ownership check)? Admin endpoints behind auth?
2. **A02 Cryptographic Failures** — passwords hashed with bcrypt/argon2/scrypt (NOT md5/sha1)? Secrets in config files? TLS enforced? Sensitive data encrypted at rest where it matters?
3. **A03 Injection** — SQL injection (any raw queries, string-concatenated SQL?), NoSQL injection (any `find($req.body.filter)` patterns?), command injection (any `exec` with user input?), LDAP/XPath injection.
4. **A04 Insecure Design** — missing rate limits, no account lockout on failed logins, no email verification, password reset tokens not single-use, predictable IDs.
5. **A05 Security Misconfiguration** — debug endpoints exposed, error messages leaking stack traces to client, default credentials, CORS too permissive, missing security headers (HSTS, CSP, X-Frame-Options).
6. **A06 Vulnerable & Outdated Components** — check `package.json`, `pom.xml`, etc. Run `npm audit` / `bun audit` / `mvn dependency:check` if available. Surface high-severity findings.
7. **A07 Identification and Authentication Failures** — weak password policy, JWT in localStorage (XSS-readable), session fixation, no MFA on admin, refresh tokens that never rotate.
8. **A08 Software and Data Integrity Failures** — unsigned webhook payloads, no integrity check on uploaded files, CI pipelines pulling unpinned actions, deserialization of untrusted data.
9. **A09 Security Logging and Monitoring Failures** — auth failures not logged, sensitive operations not audited, logs missing correlation IDs, no alert when an admin action runs at 3am.
10. **A10 Server-Side Request Forgery (SSRF)** — any endpoint that fetches a URL from user input? Image proxies, webhook senders, OAuth callback validators. Check for allowlist on outbound requests.

## Step 2 — STRIDE one-liner per category

Apply to the codebase as a whole, one sentence each:

- **Spoofing** — can an attacker pretend to be a legitimate user/service? Look at auth.
- **Tampering** — can data in transit / at rest / in transit between services be modified?
- **Repudiation** — if a user does something bad, can we prove it later? Audit logs.
- **Information disclosure** — what would leak if the DB dumped? What's in error responses?
- **Denial of service** — what's the cheapest way to make this app unavailable? Rate limits, expensive queries, unbounded uploads.
- **Elevation of privilege** — any way for a non-admin to become admin? Role checks consistent everywhere?

## Step 3 — The eight solo-builder mistakes

Run these checks specifically. They're the highest-frequency causes of indie SaaS incidents.

1. **`.env` in repo.** Run `git ls-files | grep -E "^\.env$|^\.env\.[^.]+$"`. If `.env` itself is tracked, that's CRITICAL. Also check `.gitignore` actually contains `.env` (not just `.env.local` or similar). And check `.dockerignore` doesn't accidentally include `.env` while `.gitignore` doesn't.

2. **CORS configuration.** Find the CORS config (`cors()` in Express, `@CrossOrigin` in Spring, `enableCors` in NestJS, `next.config.js` headers, etc.). If it's `*` in production, or any origin allowed without intent, flag HIGH.

3. **No rate limiting on public endpoints.** Search for routes/controllers without rate-limit middleware. Login, signup, password reset, any LLM-calling endpoint, any file-upload endpoint. Each missing one is HIGH.

4. **JWT in localStorage.** Search for `localStorage.setItem.*token` or `localStorage.setItem.*jwt` patterns. If found, flag HIGH and recommend HttpOnly cookie + CSRF protection.

5. **Missing input sanitization.** For each endpoint that accepts user input AND renders it back somewhere (HTML, email, log), check for sanitization (`DOMPurify`, `xss`, `sanitize-html`, OWASP Java Encoder). For Mongo queries, check that user input isn't passed as an object directly (`{ $ne: ... }` injection).

6. **Default credentials.** Grep the repo for `admin/admin`, `password123`, `changeme`, default JWT secrets in source like `'secret'` or `'jwt-secret'`. If found in committed code, CRITICAL.

7. **Public S3 bucket / CDN.** Check IaC files and any S3 SDK calls for `Bucket: { ... PublicAccessBlockConfiguration: false }` or signed URL bypasses. If a bucket holds user data and is public, CRITICAL.

8. **No HTTPS redirect.** Check load balancer / reverse proxy / Next.js / Spring config for HTTP→HTTPS redirect. If absent on a deployed app, HIGH.

## Step 4 — Output the report

Write to `.claude/reviews/<repo-slug>-security-<YYYY-MM-DD>.md`:

```markdown
# Security audit: <repo>

**Date:** <YYYY-MM-DD>
**Scope:** <focus area or "whole repo">

## Severity summary

- CRITICAL: N findings
- HIGH: N
- MEDIUM: N
- LOW: N

## Findings

### CRITICAL

#### C1 — <one-line title>
- **Where:** `path/to/file.ts:42`
- **What:** <one paragraph>
- **Fix:** <minimal code snippet or one-line action>

### HIGH

...

### MEDIUM / LOW

<terser, one-line each>

## OWASP Top 10 coverage

| Item | Status |
|------|--------|
| A01 Access Control | clean / N findings / N/A |
| A02 Crypto | ... |
| ... | ... |

## STRIDE quick read

- Spoofing: <one line>
- Tampering: <one line>
- ...

## Top 3 to fix this week

1. <highest-leverage fix>
2. ...
3. ...
```

## Voice rules

- CRITICAL means "fix today." HIGH means "fix this week." Don't inflate severity.
- Always show the file path + line number.
- For each finding, the fix should be concrete code, not "implement proper X."
- If the codebase is genuinely small / pre-launch, scale severity down. A `.env` in a 2-day-old repo with no real users is HIGH, not CRITICAL.
- End with the top 3 to fix this week. Make it actionable.
