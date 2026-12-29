# Internal AI Operations & Automation Portfolio

Governance-first, low-code AI automation pipelines built for internal IT operations, security triage, and enterprise change management—designed with human-in-the-loop approval gates, strict JSON schema validation, mutual-exclusion routing, and production error handlers.

## Projects

| # | Project | Core Capabilities | Lab Stack | Enterprise M365 Equivalent |
| :--- | :--- | :--- | :--- | :--- |
| **01** | [Autonomous IT Ticket Triage & Escalation Agent](./01-it-ticket-triage) | AI incident classification, P1/phishing human-approval gating, auto-generated containment runbooks, JSON parse fail-safe | Make.com, Make AI Toolkit, Google Sheets | Copilot Studio, Power Automate, SharePoint / Dataverse |
| **02** | [Nessus Vulnerability Triage & Change-Control Pipeline](./02-nessus-vuln-triage) | 3-way risk & reboot routing, infrastructure owner assignment, mandatory change-control rollback plans, parse error fail-safe | Make.com, Make AI Toolkit, Google Sheets | Power Automate, Teams Approvals, Dataverse / ITSM |

> **Why Make.com + Google Sheets in this lab?** All live prototypes run in an isolated, vendor-neutral personal sandbox using synthetic payloads to maintain strict separation from production employer tenants while demonstrating portable workflow design, schema validation, and error-handling architecture.

## Governance & Production Standards
Every workflow in this repository is documented and tested against five operational controls:
1. **Plain-English Architecture:** End-to-end Mermaid diagrams detailing triggers, deterministic routing rules, and human-in-the-loop gates.
2. **Least-Privilege Access:** Scoped connector permissions and user-context authentication principles rather than over-privileged service accounts.
3. **Deterministic Guardrails:** Strict JSON schema parsing, mutual-exclusion routing, and fail-safe branches so malformed AI outputs never trigger unintended actions.
4. **Safe Dry-Run Verification:** Sanitized synthetic test payloads and repeatable validation steps that never touch live users or production endpoints.
5. **Auditability & Rollback:** Timestamped execution logs, structured error alerts, and documented rollback procedures for every state-changing step.

## Verified Microsoft Credentials & Stack Alignment
* **Microsoft Applied Skills:** Build an agent in Microsoft Copilot Studio (`APL-6006`)
* **Microsoft Applied Skills:** Create and manage automated processes by using Power Automate (`APL-7002`)
* **Core Enterprise Focus:** Microsoft 365, Power Platform DLP & Governance, Entra ID Authentication, Active Directory, Vulnerability Remediation, and IT Change Control

## Roadmap
* `03-copilot-studio-governance-blueprint` *(Planned)* — Managed Environment strategy, Power Platform Admin Center (PPAC) Data Policy (DLP) matrix, and rollback checklist for enterprise Copilot Studio deployments.
