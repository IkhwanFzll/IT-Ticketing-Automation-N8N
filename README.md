# Automated IT Ticketing & SLA Escalation System (n8n + Gemini AI)

An end-to-end IT Helpdesk automation workflow built with **n8n**, **Google Gemini AI**, **Google Sheets**, and the **Telegram Bot API**. It automates ticket classification, enforces multi-tier Service Level Agreement (SLA) escalations, and enables two-way ChatOps status updates directly from Telegram.

> This is my first portfolio project, built while learning n8n. It is a working demo, not a production system. See [Limitations & Roadmap](#-limitations--roadmap) for what I know can be improved.

## 🎬 System Demo

https://github.com/user-attachments/assets/05c1e76e-b398-499f-8300-32ea1aba0c12 

a 75-second walkthrough from form submission to ticket logging, Telegram alert, reply, and status update.

## 🎯 Problem & Solution

- **Problem:** Manual IT ticket triage causes delayed responses for critical issues, lacks structured SLA tracking, and forces technicians to switch back and forth between chat apps and spreadsheets to update ticket statuses.
- **Solution:** Automated intake that uses AI to detect urgency, instant Telegram alerts with automated 15-minute and 30-minute SLA escalation timers, and a ChatOps reply listener that updates Google Sheets in real time.

## 🏗️ System Architecture

### Workflow 1: Intake, AI Triage & Multi-Tier SLA Escalation

<img width="100%" alt="workflow-1" src="https://github.com/user-attachments/assets/8d26e10c-7c1d-4557-ac40-75c0263bc3c8" />

1. **Intake & AI Triage:** Receives IT issue submissions via Form Trigger and uses Google Gemini AI (structured JSON output) to classify the issue category and urgency level (`Low`, `Medium`, `High`, `Urgent`).
2. **Database Logging & Priority Filter:** Appends every ticket to Google Sheets, then filters out `Low`/`Medium` tickets so they are logged only and do not trigger notifications.
3. **SLA Monitoring (Tier 1, 15 min):** Sends an instant alert to the IT Support Telegram group for `High`/`Urgent` tickets. After a 15-minute wait timer, it checks Google Sheets; if the status is still `Open`, it sends Warning 1 (reminder) to the group.
4. **Critical Escalation (Tier 2, 30 min):** Runs a second wait timer. If no technician has responded after 30 minutes in total, it escalates a critical report directly to the IT Manager.

### Workflow 2: Two-Way ChatOps Listener & Real-Time Update

<img width="100%" alt="workflow-2" src="https://github.com/user-attachments/assets/803f00c9-5cd0-4bf9-b0f2-7ed0740dda0c" />

1. **ChatOps Listener & Validation:** Listens for incoming messages in the IT Telegram group and validates that the message is a direct reply containing the confirmation keyword (`"Yes"`) and a valid Ticket ID.
2. **Database Update & Confirmation:** Updates the ticket status in Google Sheets from `Open` to `In Progress` (the SLA checks in Workflow 1 read this status, so the escalation stops) and sends a confirmation message back to the Telegram group.

## 🧠 Design Decisions

- **Only `High`/`Urgent` tickets go to Telegram.** `Low`/`Medium` tickets are not time-critical, so they are only logged in the database. This avoids alert fatigue, so the channel stays meaningful when something urgent arrives.
- **Human confirmation by reply.** A technician has to reply `"Yes"` to take a ticket. No reply means the SLA timers keep running and the alert escalates.
- **Configurable timers.** Wait times are short in demo mode (e.g. 30s) and can be set to 15m/30m for realistic use.

## 🛠️ Tech Stack

- **Workflow Orchestration:** n8n (self-hosted)
- **AI & NLP Classification:** Google Gemini AI (structured JSON output)
- **Database:** Google Sheets API
- **Notification & ChatOps:** Telegram Bot API

## 🚀 How to Use / Import

1. Download `workflow-1-intake-sla.json` and `workflow-2-chatops-listener.json` from this repository.
2. Open your n8n instance and create two new workflows.
3. Click the menu icon (`...`) in the top right, choose **Import from File**, and select the JSON files.
4. Configure your own credentials for Google Gemini, Google Sheets, and Telegram Bot API.
5. Adjust the SLA wait timers (e.g. `30s` for demo mode or `15m`/`30m` for production) and activate both workflows.

> No credentials are included in the exported workflows. You need to create your own.

## ⚠️ Limitations & Roadmap

I built this with the tools I had available (no company email or ticketing license), so some parts are intentionally simple. These are the known limitations and how I plan to improve them.

| Area | Current state | Planned improvement |
| --- | --- | --- |
| **Intake channels** | Form Trigger only | Add email (Gmail/IMAP) and Telegram direct messages as intake channels |
| **Ticket storage** | Google Sheets | Replace with a real ticketing system such as GLPI or Jira via API (ticket creation, status changes, technician assignment) |
| **Reliability** | No global error handling or duplicate-ticket check | Add a global Error Workflow with notifications, duplicate detection, and retries |
| **Self-service** | Every request becomes a ticket | Add a small knowledge base (FAQ/SOP) so common issues, such as password reset or VPN, get an automatic answer first |
| **Reply validation** | Keyword (`"Yes"`) plus Ticket ID | Restrict updates to authorized technicians and support more status commands |
| **Security** | Demo form without authentication | Protect the form/webhook with authentication |
| **Reporting** | None | Optional. Most ticketing systems already provide reports, so this would only matter for a standalone setup |

## 👤 Author

**Ikhwan Fazilla**
