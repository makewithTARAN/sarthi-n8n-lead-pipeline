# Sarthi — Automated Lead Qualification & Onboarding Pipeline

An end-to-end, 36-node **n8n** workflow that automates inbound lead validation, CRM enrichment, custom JavaScript scoring, document generation, and tiered sales onboarding—reducing manual lead processing time from **~30 minutes to under 1 minute** per submission.

![Sarthi n8n Workflow Overview](assets/workflow-overview.png)

---

## Key Highlights

* **96% Faster Lead Processing:** Automates validation, enrichment, scoring, brief creation, and outreach in under 60 seconds.
* **Two-Stage Email Verification:** Filters out disposable/personal domains and verifies deliverability via the **Hunter.io API** (`status = valid` and `score > 20`), logging rejected leads with failure reasons to **Google Sheets**.
* **CRM Enrichment & Account Tiering:** Merges verified lead profiles with historical revenue and account data from **Airtable**, classifying accounts into **New**, **General** (`< $100K` revenue), and **VIP** (`>= $100K` revenue) customers.
* **Custom JavaScript Scoring Engine:** Evaluates leads on a `0–3` scale across email confidence (`> 60`), target region (`IN`, `UK`, `US`), and industry (`Software`) to assign **High**, **Medium**, or **Low** priority.
* **Human-in-the-Loop & Tiered Routing:**
  * **High-Value Leads (`Score = 3`):** Generates a personalized PDF lead brief from a Google Docs template, deletes the temporary Doc, alerts the team on **Slack**, schedules a **Google Calendar** meeting 5 days out, sends a welcome email, waits, and dispatches a follow-up confirmation.
  * **Medium-Value Leads (`Score = 2`):** Generates the PDF brief and triggers a **Gmail human-in-the-loop approval** (`sendAndWait`) for the sales manager before escalating to executive outreach.
  * **Low-Value Leads (`Score = 1`):** Logs the entry into a dedicated `leads-to-be-nurtured` Google Sheet for future enrichment.

---

## Tech Stack & Integrations

* **Orchestration & Logic:** n8n (Form Trigger, Switch, IF, Merge, Wait, JavaScript Code Node)
* **Verification & CRM:** Hunter.io API, Airtable
* **Productivity & Storage:** Google Sheets, Google Docs, Google Drive, Google Calendar
* **Communication:** Slack, Gmail

---

## Workflow Architecture

```text
[n8n Form Submission]
        │
        ▼
[1. Basic Email Validation] ──(Fail)──► [Log Discarded Lead to Google Sheets]
        │ (Pass)
        ▼
[2. Hunter.io Email Verifier] ──(Score ≤ 20)──► [Log Discarded Lead to Google Sheets]
        │ (Valid & Score > 20)
        ▼
[3. Enrich & Merge with Airtable CRM] ──► [Revenue Switch: New / General / VIP]
        │
        ▼
[4. JavaScript Lead Scoring (0–3)]
   ├── +1 Email Confidence > 60
   ├── +1 Target Region (IN, UK, US)
   └── +1 Software Industry
        │
        ▼
[5. Priority Tier Routing]
   ├── High Value (3)   ──► Generate PDF Brief ─► Slack Alert ─► Calendar Invite ─► Welcome & Follow-up Emails ─► Log
   ├── Medium Value (2) ──► Generate PDF Brief ─► Gmail Manager Approval ─► Escalate or Log
   └── Low Value (1)    ──► Append to Google Sheets Nurture Queue
