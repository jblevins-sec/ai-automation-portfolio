# Project 01: Autonomous Internal IT Ticket Triage & Escalation Agent

## 1. Business Problem & Impact
Small internal IT teams spend hours manually reading, categorizing, and prioritizing incoming support tickets—creating a real risk that high-severity security incidents (phishing, MFA tampering, or core financial portal compromises) sit behind routine hardware requests. This pipeline automates initial triage and runbook drafting while enforcing a strict human-in-the-loop approval gate before any high-risk or privileged action is taken.

## 2. Architecture Diagram

```mermaid
flowchart TD
    A["New Ticket Added<br/>(Google Sheets: Incoming_Tickets)"] --> B["AI Triage & Classification<br/>(Make AI Toolkit - Strict JSON)"]
    B --> C{"Valid JSON Output?"}
    C -- "No (Parse Error)" --> E["Fail-Safe Error Handler<br/>Capture Raw Ticket + Raw AI Output"]
    E --> F["Route to P1_Escalations<br/>Status: ERROR - MANUAL REVIEW"]
    C -- "Yes" --> D{"P1 Incident OR<br/>Needs Human Approval?"}
    D -- "Yes (Route 1)" --> G["Attach 3-Step Containment Runbook"]
    G --> H["Route to P1_Escalations<br/>Status: AWAITING ADMIN APPROVAL"]
    D -- "No (Route 2 - Fallback)" --> I["Attach 3-Step Tech Checklist"]
    I --> J["Route to Standard_Queue<br/>Status: READY FOR TECH"]
