# Internal AI Operations & Automation Portfolio

Governance-first, low-code AI automation pipelines built for internal IT operations, security triage, and enterprise change management—designed with human-in-the-loop approval gates, strict JSON schema validation, mutual-exclusion routing, and production error handlers.

## Projects

| # | Project | Core Capabilities | Lab Stack | Enterprise M365 Equivalent |
| :--- | :--- | :--- | :--- | :--- |
| **01** | [Autonomous IT Ticket Triage & Escalation Agent](./01-it-ticket-triage) | AI incident classification, P1/phishing human-approval gating, auto-generated containment runbooks, JSON parse fail-safe | Make.com, Make AI Toolkit, Google Sheets | Copilot Studio, Power Automate, SharePoint / Dataverse |
| **02** | [Nessus Vulnerability Triage & Change-Control Pipeline](./02-nessus-vuln-triage) | 3-way risk & reboot routing, infrastructure owner assignment, mandatory change-control rollback plans, parse error fail-safe | Make.com, Make AI Toolkit, Google Sheets | Power Automate, Teams Approvals, Dataverse / ITSM |
| **03** | [Make JSON Data-Parsing Workflow](./03-make-json-parser) | Webhook JSON ingestion, strict schema validation, idempotent duplicate blocking, Dead-Letter Queue (`400`/`422`/`200`) | Make.com, Webhooks, Google Sheets | Power Automate HTTP Trigger, Azure APIM, Dataverse |

> **Why Make.com + Google Sheets?** These live prototypes run in an isolated personal sandbox with synthetic test data so they stay completely separate from real employer systems while proving portable workflow design.

## What Every Project Includes
* **Visual Flowchart:** A plain-English diagram showing how data moves from start to finish.
* **Safety & Permissions:** Minimum required access plus human approval before risky actions run.
* **Safe Testing:** Fake sample data so anyone can test the flow without touching real systems.
* **Error Handling & Rollback:** Clear steps for what happens if something breaks and how to undo it.

## Microsoft Credentials
* **Microsoft Copilot Studio** (`APL-6006`)
* **Microsoft Power Automate** (`APL-7002`)
