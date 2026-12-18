# Automated IT Ticketing & SLA Escalation System (n8n + Gemini AI)

An end-to-end IT Helpdesk automation workflow built with **n8n**, **Google Gemini AI**, **Google Sheets**, and **Telegram API**. This system automates ticket classification, enforces multi-tier Service Level Agreement (SLA) escalations, and enables two-way ChatOps status updates directly from Telegram.

## System Demo

https://github.com/user-attachments/assets/7bc46847-c66f-4273-8d9f-7ca3999fc4f4

---

## 🎯 Problem & Solution
* **Problem:** Manual IT ticket triage causes delayed responses for critical issues, lacks structured SLA tracking, and requires technicians to switch back and forth between chat apps and spreadsheets to update ticket statuses.
* **Solution:** Automated intake using AI to detect urgency, instant Telegram alerts with automated 15-minute and 30-minute SLA escalation timers, and a ChatOps reply listener that updates Google Sheets in real time.

---

## 🏗️ System Architecture

### Workflow 1: Intake, AI Triage & Multi-Tier SLA Escalation
![Workflow 1 Architecture](workflow-1.png)

1. **Intake & AI Triage:** Receives IT issue submissions via Form Trigger and uses **Google Gemini AI** (with structured JSON output) to classify the issue category and urgency level (`Low`, `Medium`, `High`, `Urgent`).
2. **Database Logging & Priority Filter:** Appends all ticket records to **Google Sheets** and filters out `Low`/`Medium` tickets to prevent notification fatigue.
3. **SLA Monitoring (Tier 1 - 15 Mins):** Sends an instant alert to the IT Support Telegram group for `High`/`Urgent` tickets. After a 15-minute wait timer, it checks Google Sheets; if the status is still `Open`, it sends **Warning 1 (Reminder)** to the group.
4. **Critical Escalation (Tier 2 - 30 Mins):** Runs a second wait timer. If no technician has responded after 30 minutes total, it automatically escalates a critical report directly to the **IT Manager**.

---

### Workflow 2: Two-Way ChatOps Listener & Real-Time Update
![Workflow 2 Architecture](workflow-2.png)

1. **ChatOps Listener & Validation:** Listens for incoming messages in the IT Telegram group and validates whether the message is a direct **Reply** containing the confirmation keyword (`"Yes"`) and a valid **Ticket ID**.
2. **Database Update & Confirmation:** Updates the corresponding ticket status in **Google Sheets** from `Open` to `In Progress` (which automatically halts the active SLA escalation timers in Workflow 1) and sends a confirmation message back to the Telegram group.

---

## 🛠️ Tech Stack
* **Workflow Orchestration:** n8n (Self-Hosted)
* **AI & NLP Classification:** Google Gemini AI (Structured JSON Output)
* **Database:** Google Sheets API
* **Notification & ChatOps:** Telegram Bot API

---

## 🚀 How to Use / Import
1. Download `workflow-1-intake-sla.json` and `workflow-2-chatops-listener.json` from this repository.
2. Open your **n8n** instance and create two new workflows.
3. Click the menu icon (`...`) in the top right $\rightarrow$ **Import from File** and select the JSON files.
4. Configure your own credentials for **Google Gemini**, **Google Sheets**, and **Telegram Bot API**.
5. Adjust the SLA wait timers (e.g., `30s` for demo mode or `15m`/`30m` for production) and activate both workflows.
