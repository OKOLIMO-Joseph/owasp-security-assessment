# OWASP Security Assessment Skill

An evidence-driven white-box application security assessment skill for AI coding assistants, organized around the **OWASP Top 10:2025**.

It guides an agent through authorization and scope confirmation, repository and attack-surface reconnaissance, source-code review, safe dynamic checks, finding validation, remediation planning and professional reporting.

## What's included

- `SKILL.md` — Agent instructions, safety boundaries, workflow and OWASP Top 10:2025 test coverage.
- `template.md` — A structured technical security assessment report template.

## What the skill does

1. Confirms authorization, scope, environment and rules of engagement before active testing.
2. Establishes the actual repository/build baseline and maps the application's attack surface.
3. Assesses all ten OWASP Top 10:2025 categories, recording coverage status for each.
4. Reviews source code and traces security-sensitive flows to enforcement points and data sinks.
5. Selects tools based on the actual technology stack instead of running every scanner indiscriminately.
6. Validates findings and separates confirmed vulnerabilities from suspected issues, informational observations and false positives.
7. Produces evidence-backed findings, a vulnerability register, remediation priorities and retest results.

## OWASP Top 10:2025 coverage

1. A01 — Broken Access Control
2. A02 — Security Misconfiguration
3. A03 — Software Supply Chain Failures
4. A04 — Cryptographic Failures
5. A05 — Injection
6. A06 — Insecure Design
7. A07 — Authentication Failures
8. A08 — Software or Data Integrity Failures
9. A09 — Security Logging & Alerting Failures
10. A10 — Mishandling of Exceptional Conditions

The Top 10 is used as a risk taxonomy and starting point, not as a complete penetration-testing standard or proof of security. The skill points to OWASP WSTG, ASVS and Cheat Sheets for deeper test cases.

## Installation

### Google Antigravity / Gemini CLI

Workspace-specific:

```bash
mkdir -p .agents/skills
cp -r owasp-security-assessment .agents/skills/
```

Global (Windows PowerShell):

```powershell
New-Item -ItemType Directory -Force "$HOME\.gemini\config\skills"
Copy-Item -Recurse .\owasp-security-assessment "$HOME\.gemini\config\skills\"
```

Global (macOS/Linux):

```bash
mkdir -p ~/.gemini/config/skills
cp -r owasp-security-assessment ~/.gemini/config/skills/
```

### Claude Code

Workspace-specific:

```bash
mkdir -p .claude/skills
cp -r owasp-security-assessment .claude/skills/
```

Global (Windows PowerShell):

```powershell
New-Item -ItemType Directory -Force "$HOME\.claude\skills"
Copy-Item -Recurse .\owasp-security-assessment "$HOME\.claude\skills\"
```

Global (macOS/Linux):

```bash
mkdir -p ~/.claude/skills
cp -r owasp-security-assessment ~/.claude/skills/
```

### Cursor, Windsurf and other assistants

Use the platform's supported skill/rules mechanism. Some tools expect a `SKILL.md` in a specific directory; others use project rules or knowledge files. Check the current product documentation and adapt the installation path without changing the skill's safety requirements.

## How to use

Examples:

```text
Use the owasp-security-assessment skill to assess this repository against OWASP Top 10:2025.
```

```text
Perform a white-box security review of the Hoscover backend and frontend.
Use synthetic test data and do not run active tests against production.
```

```text
Assess A01:2025 Broken Access Control, with special attention to cross-tenant authorization.
Produce evidence-backed findings using the report template.
```

```text
Retest findings APP-SEC-001 and APP-SEC-004 against this branch.
Do not close a finding without reproducing the original test.
```

## Safety and limitations

- Only assess systems for which the user has authorization.
- Confirm scope and rules of engagement before active testing.
- Prefer local or isolated staging environments and synthetic data.
- Do not run destructive, denial-of-service, persistence, credential-stuffing or third-party tests unless explicitly authorized for the exact target and technique.
- Do not expose secrets or unnecessary personal data in reports.
- Scanner output is not automatically a confirmed vulnerability.
- Record untested and blocked areas honestly.
- OWASP Top 10 coverage does not constitute certification, compliance validation or proof that an application is secure.

## Official references

- [OWASP Top 10:2025](https://owasp.org/Top10/2025/)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
- [FIRST CVSS v4.0](https://www.first.org/cvss/v4.0/)
