# ⚙️ n8n Automation Projects

A collection of practical workflow automation projects built using **n8n, JavaScript, APIs, and third-party integrations**.

This repository documents my hands-on learning and implementation of workflow automation, focusing on reducing manual tasks, connecting applications, and building useful automated systems.

## 📂 Projects

### 01. Dental Buzz – Lead Qualification & Welcome Email Automation

An automated lead management workflow for a dental clinic that collects enquiry details, validates customer information, classifies leads, stores records, and sends welcome emails.

**Key Features**
- Lead collection through forms and webhooks.
- Customer detail validation using JavaScript.
- Genuine and Not Genuine lead classification.
- Automated Google Sheets record creation.
- Welcome email notifications through Gmail.

**Technologies:** n8n, JavaScript, Google Sheets, Gmail, Webhooks.

[View Project →](./01-dental-buzz-lead-automation/)

---

### 02. Daily Lead Summary to Slack

An automated reporting workflow that retrieves daily lead records from Google Sheets, calculates the total number of leads, and sends a summary notification to Slack.

**Key Features**
- Scheduled daily execution at 10 PM (IST).
- Retrieves lead records from Google Sheets.
- Calculates the total number of leads.
- Sends automated Slack notifications.

**Technologies:** n8n, Google Sheets, Slack, Schedule Trigger.

[View Project →](./02-daily-lead-summary-slack/)

---

## 🛠️ Tools & Technologies

- **Workflow Automation:** n8n
- **Programming:** JavaScript
- **Integrations:** Google Sheets, Gmail, Slack
- **Automation Concepts:** Triggers, Webhooks, Data Mapping, Expressions, Scheduling, Data Validation, API Integrations

## 🎯 What I'm Learning

Through these projects, I'm exploring:
- Designing and connecting multi-step workflows.
- Working with JSON and dynamic data mapping.
- Automating repetitive business processes.
- Integrating third-party applications and APIs.
- Handling data validation and workflow execution.

## 📌 Repository Structure

```text
n8n-automation/
│
├── 01-dental-buzz-lead-automation/
│   ├── README.md
│   └── workflow.json
│
├── 02-daily-lead-summary-slack/
│   ├── README.md
│   ├── daily-lead-summary.json
│   └── workflow.png
│
└── README.md
```

## 🚀 More Projects Coming Soon

This repository will continue to grow as I build and experiment with more practical automation workflows, AI integrations, and API-driven solutions.

---

**Built with curiosity and a passion for automation.**
