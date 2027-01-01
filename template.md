# Security Assessment Report — <Application Name>

**Classification:** Confidential — Internal Security Assessment  
**Assessment period:** <Start date> to <End date>  
**Report date:** <Date>  
**Assessment type:** White-box / Grey-box / Black-box  
**Application version:** <Release, build or commit SHA>  
**Environment:** <Local / isolated staging / production>  
**Prepared by:** <Assessor/team>  
**Report version:** <Version>

> **Authoring rules:** Replace every placeholder. Delete guidance text that does not apply. Do not invent results. Mark unperformed checks as Not tested, Blocked, or Not applicable and explain why. Do not include secrets, live credentials, or unnecessary personal data.

---

## 1. Executive Summary

### 1.1 Assessment objective

<What was assessed, why, and the intended decision supported by this assessment.>

### 1.2 Overall outcome

<Concise evidence-based summary. Do not claim the application is secure or certified solely because the Top 10 was reviewed.>

### 1.3 Findings summary

| Severity | Confirmed | Suspected | Informational |
|---|---:|---:|---:|
| Critical | <n> | <n> | <n> |
| High | <n> | <n> | <n> |
| Medium | <n> | <n> | <n> |
| Low | <n> | <n> | <n> |
| Informational | — | — | <n> |

### 1.4 Priority actions

1. <Action, finding IDs, owner/role and target timeframe.>
2. <Action, finding IDs, owner/role and target timeframe.>
3. <Action, finding IDs, owner/role and target timeframe.>

### 1.5 Key limitations

<Important scope, access, environment, time or coverage limitations.>

---

## 2. Scope and Rules of Engagement

### 2.1 In-scope assets

| Asset | Type | Environment | Authorization basis |
|---|---|---|---|
| <Repository/service/domain/API> | <Web/API/mobile/infra> | <Environment> | <Owner approval/reference> |

### 2.2 Out-of-scope assets

<List assets and activities explicitly excluded.>

### 2.3 Rules and safety constraints

- Authorized testing window: <...>
- Permitted accounts/roles: <...>
- Permitted scan intensity/rate limits: <...>
- Prohibited techniques: <...>
- Test data policy: <Synthetic data / approved test data>
- Emergency stop/contact: <...>
- Third-party integration constraints: <...>

### 2.4 Assessment approach

<White-box/grey-box/black-box approach, source and runtime access, and why the approach was selected.>

---

## 3. System Overview and Attack Surface

### 3.1 Architecture

<Describe components, trust boundaries, data stores, identity systems, integrations, queues, background workers and deployment boundaries. Include a diagram if useful.>

### 3.2 Technology inventory

| Component | Technology/version | Evidence/source |
|---|---|---|
| Frontend | <...> | <...> |
| Backend/API | <...> | <...> |
| Database | <...> | <...> |
| Identity/authentication | <...> | <...> |
| Hosting/infrastructure | <...> | <...> |
| CI/CD/dependencies | <...> | <...> |

### 3.3 Sensitive data and trust boundaries

<Identify sensitive data classes and where they are created, processed, stored and transmitted. Avoid reproducing actual personal data.>

### 3.4 Roles and tenant model

| Role/tenant | Intended permissions | Test identity (synthetic) |
|---|---|---|
| <Role A / Tenant A> | <...> | <...> |
| <Role B / Tenant B> | <...> | <...> |

---

## 4. Methodology and Test Execution

### 4.1 Standards and references

- OWASP Top 10:2025
- OWASP Web Security Testing Guide (version consulted: <...>)
- OWASP ASVS (version consulted: <...>)
- Relevant OWASP Cheat Sheets: <...>
- CVSS v4.0, where applicable

### 4.2 Tools

| Tool | Version | Purpose | Mode/target |
|---|---|---|---|
| <Tool> | <Version> | <Purpose> | <Mode and authorized target> |

### 4.3 Test execution record

| Test ID | Date | Category | Environment/build | Tester role | Result |
|---|---|---|---|---|---|
| <T-001> | <...> | <A01:2025> | <...> | <...> | Pass/Fail/Inconclusive/Blocked/Not run |

### 4.4 Evidence handling

<Describe redaction, storage, access control, retention and cleanup.>

---

## 5. OWASP Top 10:2025 Coverage Matrix

Use one status per category: **Tested**, **Not tested**, **Not applicable**, or **Blocked**. Link all relevant finding IDs and test IDs.

| ID and category | Status | Areas examined | Findings / test IDs | Limitations |
|---|---|---|---|---|
| A01:2025 Broken Access Control | <...> | <...> | <...> | <...> |
| A02:2025 Security Misconfiguration | <...> | <...> | <...> | <...> |
| A03:2025 Software Supply Chain Failures | <...> | <...> | <...> | <...> |
| A04:2025 Cryptographic Failures | <...> | <...> | <...> | <...> |
| A05:2025 Injection | <...> | <...> | <...> | <...> |
| A06:2025 Insecure Design | <...> | <...> | <...> | <...> |
| A07:2025 Authentication Failures | <...> | <...> | <...> | <...> |
| A08:2025 Software or Data Integrity Failures | <...> | <...> | <...> | <...> |
| A09:2025 Security Logging & Alerting Failures | <...> | <...> | <...> | <...> |
| A10:2025 Mishandling of Exceptional Conditions | <...> | <...> | <...> | <...> |

---

## 6. Detailed Findings

> Duplicate this section for each finding. Use unique IDs such as APP-SEC-001. Keep evidence sanitized. A scanner alert alone is not a confirmed vulnerability.

### <APP-SEC-001> — <Finding title>

| Attribute | Value |
|---|---|
| Primary OWASP category | <A01:2025 — ...> |
| Status | Confirmed / Suspected / Informational / False positive |
| Severity | Critical / High / Medium / Low / Informational |
| Confidence | High / Medium / Low |
| CVSS v4.0 | <Score and vector, or Not scored with reason> |
| Affected component | <Service/file/endpoint/version> |
| Environment | <...> |
| First observed | <Date> |
| Retest status | Not retested / Fixed / Partially fixed / Not fixed / Unable to retest |

**Description and root cause**

<Explain the condition and why it occurs. For white-box findings cite exact file paths and line ranges at the assessed commit.>

**Preconditions**

<Required role, account, tenant, configuration, network position or other conditions.>

**Reproduction procedure**

1. <Safe, authorized setup using synthetic data.>
2. <Exact request/action or code path.>
3. <Expected and actual observable outcome.>

**Expected result**

<Security behaviour expected.>

**Actual result**

<Observed behaviour, or clearly mark as not dynamically validated.>

**Evidence**

- Evidence ID: <E-...>
- Artifact: <sanitized request/response, screenshot, log excerpt or code reference>
- Location: <path or evidence reference>
- Redactions: <...>

**Impact**

- Technical impact: <...>
- Business impact: <...>
- Exploitability/preconditions: <...>

**Remediation**

<Specific code/configuration/design change. Identify likely component and safe implementation direction.>

**Regression tests**

- Positive test: <...>
- Negative/security-boundary test: <...>

**References**

<Relevant OWASP page, cheat sheet, CWE, vendor advisory or other source.>

---

## 7. Vulnerability Register

| Finding ID | Title | OWASP category | Status | Severity | CVSS | Component | Owner | Remediation status |
|---|---|---|---|---|---|---|---|---|
| <APP-SEC-001> | <...> | <...> | <...> | <...> | <...> | <...> | <...> | Open |

---

## 8. Remediation Plan

| Priority | Finding IDs | Recommended action | Owner | Target date | Dependency |
|---|---|---|---|---|---|
| P0 | <...> | <...> | <...> | <...> | <...> |
| P1 | <...> | <...> | <...> | <...> | <...> |
| P2 | <...> | <...> | <...> | <...> | <...> |
| P3 | <...> | <...> | <...> | <...> | <...> |

Prioritize based on exploitability, impact, exposure, affected data/workflows and compensating controls—not severity labels alone.

---

## 9. Retesting and Closure

| Finding ID | Original status | Fix/build assessed | Retest procedure | Result | Residual risk |
|---|---|---|---|---|---|
| <...> | <...> | <...> | <...> | Fixed/Partially fixed/Not fixed/Unable to retest | <...> |

<Explain regressions, remaining issues, accepted risks and findings that could not be retested. Preserve original findings and append retest evidence.>

---

## 10. Limitations and Unverified Areas

<List unavailable source code, inaccessible environments, unavailable roles, excluded integrations, tests not run, tool limitations and assumptions. Explain how each limitation affects confidence.>

---

## 11. Conclusion

<Concise, evidence-based conclusion about observed risk and recommended next steps. Do not state that the application is fully secure, OWASP compliant or certified based only on this assessment.>

---

## Appendix A — Evidence Index

| Evidence ID | Finding/test ID | Artifact | Date | Redactions |
|---|---|---|---|---|
| <E-001> | <...> | <...> | <...> | <...> |

## Appendix B — Test Log

| Test ID | Category | Procedure summary | Result | Evidence | Notes |
|---|---|---|---|---|---|
| <T-001> | <...> | <...> | <...> | <...> | <...> |

## Appendix C — References

- OWASP Top 10:2025: https://owasp.org/Top10/2025/
- OWASP Web Security Testing Guide: https://owasp.org/www-project-web-security-testing-guide/
- OWASP ASVS: https://owasp.org/www-project-application-security-verification-standard/
- OWASP Cheat Sheet Series: https://cheatsheetseries.owasp.org/
- FIRST CVSS v4.0: https://www.first.org/cvss/v4.0/
