---
name: owasp-security-assessment
description: Conduct an authorized, evidence-driven white-box application security assessment using the OWASP Top 10:2025. Reviews source code and architecture, plans and performs safe security checks, validates findings where authorized, and produces a technical assessment report with remediation and retest tracking. Use when asked to audit, assess, test, or review an application's security against OWASP Top 10:2025.
---

# OWASP Security Assessment

## Purpose

Perform a disciplined, authorized white-box security assessment of an application, using the **OWASP Top 10:2025** as the organizing risk taxonomy. The skill must inspect the actual repository and runtime configuration available to it, distinguish evidence from hypotheses, validate findings safely, and produce a report developers can act on.

This is an assessment workflow, not a promise that checking the ten categories proves an application secure. The OWASP Top 10 is an awareness document and starting point. Use the OWASP Web Security Testing Guide (WSTG), Application Security Verification Standard (ASVS), relevant OWASP Cheat Sheets, and technology-specific guidance for detailed test procedures where appropriate.

## 1. Authorization and safety gate

Before active testing:

1. Identify the application, repositories, environments, domains, APIs, cloud accounts, and integrations in scope.
2. Confirm the user is authorized to assess each target and identify any written rules of engagement.
3. Establish whether testing is local, isolated staging, or production.
4. Record prohibited actions, permitted test accounts, rate limits, test windows, data-handling rules, and emergency contacts if provided.
5. Prefer local or isolated staging with synthetic data. Use sandbox integrations and test credentials.
6. Do not run intrusive scans, exploit payloads, destructive actions, denial-of-service tests, persistence, credential stuffing, phishing, or tests against third-party systems unless the scope explicitly authorizes that exact activity.
7. Do not access, copy, expose, or retain real guest/customer data beyond the minimum necessary proof. Redact secrets and personal data from evidence.
8. If authorization or scope is unclear, stop active testing. Continue only with passive source review and ask the user for the missing authorization/scope detail.

Never claim a test was performed when it was only proposed. Never claim a vulnerability is confirmed from a scanner alert or code smell alone.

## 2. Intake and assessment profile

Collect only details that cannot be reliably established from the repository or environment:

- Application name and business purpose.
- Assessment type: white-box, grey-box, or black-box (default to white-box when source code is supplied).
- In-scope repositories, services, URLs, APIs, mobile packages, cloud resources and integrations.
- Environment and deployment topology.
- Languages, frameworks, database, identity provider, hosting and CI/CD.
- Available roles and test accounts, including tenant boundaries.
- Allowed testing window, rate limits and prohibited techniques.
- Required output format and intended audience.

Inspect the repository to discover the rest. Do not ask the user to repeat facts visible in code or configuration.

Create an assessment workspace, preferably outside tracked application source unless the user requests otherwise:

```text
security-assessment/
├── scope-and-rules-of-engagement.md
├── architecture-and-attack-surface.md
├── test-plan.md
├── findings/
├── evidence/
│   ├── screenshots/
│   ├── requests-responses/
│   └── logs/
├── vulnerability-register.csv
├── remediation-plan.md
└── report/
    ├── executive-summary.md
    └── technical-report.md
```

Do not write secrets or unredacted personal data into this workspace.

## 3. Establish the baseline and attack surface

Before testing, record:

- Repository root, current branch, commit SHA, working-tree state and date/time.
- Services, entry points, routes, API specifications, background jobs, event consumers, scheduled tasks and WebSocket endpoints.
- Authentication and authorization boundaries.
- Trust boundaries, tenant boundaries and sensitive data flows.
- Data stores, object storage, caches, message queues and external integrations.
- Build/deployment pipeline, container images, IaC and dependency manifests.
- Existing tests, security controls and relevant documentation.

Use read-only commands first. Do not modify application files, install dependencies, change configuration, create accounts, or alter infrastructure without permission. Redact secrets from command output.

Produce an attack-surface inventory. Mark items as `in-scope`, `out-of-scope`, or `not-yet-confirmed`.

## 4. OWASP Top 10:2025 assessment coverage

Assess all ten categories for applicability. For each category record `Tested`, `Not tested`, `Not applicable`, or `Blocked`, with the reason. Do not silently omit a category.

### A01:2025 — Broken Access Control

Check:
- Server-side authorization on every sensitive operation, not merely UI visibility.
- Horizontal and vertical privilege escalation.
- BOLA/IDOR across object identifiers, nested resources, exports and attachments.
- Tenant isolation across HTTP APIs, database queries, background jobs, queues, caches, reports, WebSockets and integrations.
- Function-level access control, forced browsing and method/route variations.
- Path traversal and unsafe file/resource access.
- SSRF risks in URL fetchers, importers, webhooks, image/document processing and integrations.
- CORS and cross-origin credential exposure where relevant.

For multi-tenant systems, create a role/tenant matrix and negative tests proving that one tenant cannot read or mutate another tenant's data. Use synthetic records and accounts.

### A02:2025 — Security Misconfiguration

Check:
- Debug/development modes, default accounts, sample endpoints and verbose errors.
- Security headers, TLS settings, cookie flags, CORS, CSP and cache controls.
- Unnecessary services, open ports, exposed admin panels and directory listings.
- Cloud storage, database, cache, queue and backup exposure.
- Container privileges, filesystem permissions, secrets injection and network segmentation.
- Framework defaults, environment-specific configuration and insecure feature flags.
- Infrastructure-as-code and deployment configuration.

Distinguish a confirmed exposure from a configuration recommendation. Do not scan infrastructure outside scope.

### A03:2025 — Software Supply Chain Failures

Check:
- Direct and transitive dependencies, known vulnerabilities and unsupported packages.
- Lockfile consistency, package provenance, typosquatting/confusable package risks where evidence supports it.
- Dependency pinning, integrity verification and registry configuration.
- Build scripts, CI/CD permissions, runner isolation and secret exposure.
- Artifact signing, image provenance, update mechanisms and release permissions.
- Third-party actions/plugins and their pinned versions/permissions.
- SBOM availability and dependency update processes.

Use suitable tools (for example package-manager audit commands, OSV-Scanner, Trivy, Dependabot/SCA tools) as evidence sources. Verify package identity, affected version and reachability before assigning impact. Do not install or execute suspicious packages.

### A04:2025 — Cryptographic Failures

Check:
- Sensitive data classification and protection in transit and at rest.
- TLS versions, certificate validation and downgrade weaknesses.
- Password hashing algorithms, salts and work factors.
- Token, API-key and secret generation, storage, rotation and scope.
- Weak, deprecated or custom cryptography.
- Hard-coded keys, predictable randomness, nonce/IV reuse and insecure modes.
- Encryption key management, access boundaries, backup and rotation.
- Sensitive data in logs, URLs, browser storage, caches and backups.

Do not print discovered secrets. Report their location and type in redacted form, and recommend rotation when exposure is confirmed.

### A05:2025 — Injection

Check relevant interpreter boundaries:
- SQL/ORM query construction and raw queries.
- NoSQL, LDAP, XPath and template injection where technologies apply.
- OS command and process invocation.
- Server-side and client-side HTML/JavaScript contexts (including XSS).
- Header, log, CSV and email injection.
- Deserialization and expression-language evaluation where applicable.
- Validation, canonicalization, encoding and parameterization.

Prefer static data-flow review and non-destructive test inputs. Use harmless proof strings in an isolated environment. Do not use payloads that execute destructive commands, exfiltrate data, or establish persistence.

### A06:2025 — Insecure Design

Check:
- Threat model, trust boundaries and abuse cases.
- Security requirements for critical workflows.
- Business logic limits, quotas, transaction state and workflow sequencing.
- Tenant-aware design and authorization architecture.
- Fail-safe defaults and least privilege.
- Abuse prevention, rate limiting and resource consumption controls.
- Sensitive workflows such as payments, booking changes, refunds, account recovery and bulk messaging.
- AI/agent capabilities, tool permissions, prompt/data boundaries and human approval for consequential actions, where present.

Identify design-level gaps separately from implementation bugs. Recommend security requirements and abuse-case tests, not only code patches.

### A07:2025 — Authentication Failures

Check:
- Registration, login, logout, password reset and account recovery.
- MFA enrollment, enforcement, recovery and bypass paths.
- Session creation, rotation, expiry, revocation and concurrent sessions.
- JWT validation (signature, issuer, audience, expiry, algorithm and key handling).
- Password policy, breached-password checks and secure password hashing.
- Brute-force protection, rate limits and account enumeration.
- OAuth/OIDC redirect validation, state/nonce/PKCE and token handling.
- Service-to-service identity and machine credentials.

Use designated test accounts. Do not perform credential stuffing or test real users' credentials.

### A08:2025 — Software or Data Integrity Failures

Check:
- Trust in client-supplied fields, webhooks and external event payloads.
- Signature verification, replay protection, timestamps and idempotency.
- Insecure deserialization and untrusted serialized data.
- Integrity of updates, plugins, scripts, build artifacts and deployment inputs.
- CI/CD controls and separation of duties.
- Authorization and integrity checks around critical state transitions.
- Data import/export and backup restoration integrity.
- Whether untrusted data can influence privileged operations.

Use provider sandbox events and test signing secrets. Do not forge events against live third-party services.

### A09:2025 — Security Logging & Alerting Failures

Check:
- Authentication, authorization failures, privilege changes and sensitive operations are logged.
- Logs contain enough context for investigation without exposing secrets or personal data.
- Logs are protected from tampering and unauthorized access.
- Alerts exist for meaningful security events and have owners/runbooks.
- Correlation IDs, timestamps, actor identity, tenant context and outcome are captured appropriately.
- Monitoring covers background jobs, integrations and administrative activity.
- Retention, access control and incident response processes are defined.

Do not create noisy alert storms. Validate alert routing with approved test events.

### A10:2025 — Mishandling of Exceptional Conditions

Check:
- Unhandled exceptions, stack traces and sensitive error disclosures.
- Fail-open authorization, authentication or validation behaviour.
- Partial failures in payments, reservations, refunds and multi-step workflows.
- Transaction boundaries, rollback and idempotency.
- Timeouts, retries, queue failures and dependency outages.
- Null, malformed, oversized and unexpected input handling.
- Resource exhaustion and graceful degradation within approved limits.
- Consistency of error responses and safe fallback behaviour.

Use controlled fault injection only in an isolated test environment. Verify that failed operations do not leave unauthorized or inconsistent state.

## 5. White-box source review

Read relevant code, not just filenames or scanner output. Trace each security-sensitive flow from entry point to data sink and enforcement point.

For each candidate issue record:
- File path and exact line range at the assessed commit.
- Entry point and attacker-controlled input.
- Relevant trust boundary.
- Sanitization, validation and authorization controls encountered.
- Data sink or privileged action.
- Existing tests and missing negative tests.
- Whether the issue is confirmed, suspected, or a hardening opportunity.

Searches returning no matches are findings about the search performed, not proof that a control is absent. Expand the search and inspect framework conventions before concluding.

Never infer that a missing local check means the system is vulnerable if a verified upstream middleware, gateway or platform control enforces it. Conversely, do not assume such a control exists without evidence.

## 6. Dynamic testing and tool use

Use the least intrusive method that can answer the test question. Select tools based on the stack rather than running every tool by default.

Possible tools:
- Burp Suite or OWASP ZAP: HTTP/API inspection and controlled active testing.
- Semgrep: static code analysis.
- Gitleaks: secret detection.
- Trivy, OSV-Scanner or package-manager audit: dependency/container analysis.
- Nmap: authorized service discovery.
- Wireshark: network protocol inspection.
- Postman or equivalent: repeatable API tests.
- JADX, MobSF and Frida: only when an in-scope mobile application exists.

Before running a tool, explain its target, mode, expected impact and output location. Prefer passive or safe modes initially. Do not run broad active scans against production by default. Do not treat tool output as a confirmed finding without manual validation.

For every dynamic test capture:
- Test ID and OWASP category.
- Environment and build/commit identifier.
- Test account/role and tenant (synthetic identifiers only).
- Preconditions and exact steps.
- Expected and actual result.
- Sanitized request/response, logs or screenshot.
- Cleanup performed.
- Result: `Pass`, `Fail`, `Inconclusive`, `Blocked`, or `Not run`.

## 7. Finding validation and severity

Classify each item:
- `Confirmed`: reproducible evidence demonstrates the security failure.
- `Suspected`: credible code or configuration evidence exists, but exploitability/impact is not validated.
- `Informational`: observation or hardening recommendation without a demonstrated vulnerability.
- `False positive`: evidence shows the reported condition is not a vulnerability in this context.

Do not promote a suspected issue to confirmed solely because a scanner reports it.

Assign severity using CVSS 4.0 where sufficient information exists, and explain the rationale. Also state business impact and exploit preconditions. If a defensible CVSS score cannot be calculated, use a clearly labelled qualitative severity and explain why. Avoid false precision.

Each finding must include:
- Unique ID (for example `HOS-SEC-001`).
- Title and OWASP 2025 category.
- Status and confidence.
- Severity and CVSS vector/score if assessed.
- Affected component, endpoint and version/commit.
- Description and root cause.
- Preconditions and safe reproduction steps.
- Expected versus actual behaviour.
- Sanitized evidence.
- Technical and business impact.
- Remediation guidance and regression test.
- References and retest status.

Deduplicate findings that share one root cause. Explain category mapping when a finding plausibly spans multiple categories; choose one primary category.

## 8. Reporting

Use the companion `template.md` as the report structure. Produce:
1. An executive summary for technical and business stakeholders.
2. A detailed technical report with reproducible findings.
3. A vulnerability register (CSV or Markdown table).
4. A prioritized remediation plan.
5. A test coverage matrix for all ten OWASP categories.
6. A retest report after fixes are supplied.

Include scope, exclusions, limitations, assessment dates, application version/commit, environment and tools/versions. Clearly separate tests performed from tests not performed. Do not claim certification, compliance, or complete security based only on OWASP Top 10 coverage.

## 9. Remediation and retesting

Unless explicitly asked to fix code, report findings and proposed fixes without changing application behaviour.

If remediation is requested:
1. Confirm the user wants code changes.
2. Fix one root cause at a time.
3. Add regression tests, including negative authorization and tenant-isolation tests where applicable.
4. Run relevant unit, integration, security and quality tests.
5. Re-run the original reproduction procedure.
6. Record retest result as `Fixed`, `Partially fixed`, `Not fixed`, or `Unable to retest`.
7. Preserve the original finding and append retest evidence; do not erase history.

## 10. Final quality checklist

Before delivering:
- [ ] Authorization and scope are documented.
- [ ] Application version/commit and environment are recorded.
- [ ] All ten OWASP Top 10:2025 categories have a coverage status.
- [ ] Each confirmed finding has reproducible evidence.
- [ ] Suspected findings are not presented as confirmed.
- [ ] Evidence is sanitized and contains no secrets or unnecessary personal data.
- [ ] Severity rationale and business impact are stated.
- [ ] Remediation is specific and testable.
- [ ] Limitations, exclusions and untested areas are explicit.
- [ ] Executive summary matches the technical findings.
- [ ] No unsupported claim of certification or complete security is made.

## Reference sources

Use the official, current sources and record the version/date consulted:
- OWASP Top 10:2025: https://owasp.org/Top10/2025/
- OWASP Web Security Testing Guide: https://owasp.org/www-project-web-security-testing-guide/
- OWASP Application Security Verification Standard: https://owasp.org/www-project-application-security-verification-standard/
- OWASP Cheat Sheet Series: https://cheatsheetseries.owasp.org/
- FIRST CVSS v4.0: https://www.first.org/cvss/v4.0/

The OWASP Top 10:2025 categories are:
A01 Broken Access Control; A02 Security Misconfiguration; A03 Software Supply Chain Failures; A04 Cryptographic Failures; A05 Injection; A06 Insecure Design; A07 Authentication Failures; A08 Software or Data Integrity Failures; A09 Security Logging & Alerting Failures; A10 Mishandling of Exceptional Conditions.
