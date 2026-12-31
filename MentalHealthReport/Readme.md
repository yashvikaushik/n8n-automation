# MindCheck – AI-Powered Wellbeing Report Automation

An AI-powered wellbeing assessment automation built using n8n and Google Gemini. MindCheck processes user responses from a wellbeing questionnaire, generates personalised wellbeing insights, and delivers beautifully designed HTML reports directly through email.

## Live Demo

🌐 **Website:** https://mindful-mosaic-report.lovable.app

## Overview

MindCheck evaluates six wellbeing areas through a 10-question self-reflection assessment:

- Stress
- Anxiety
- Mood
- Sleep
- Motivation
- Daily Habits

The workflow transforms assessment responses into personalised insights and actionable recommendations.

## Workflow Architecture

1. **Webhook:** Receives assessment submissions from the MindCheck website.
2. **Google Gemini:** Analyses assessment responses and generates personalised wellbeing insights.
3. **HTML Report Generation:** Creates a professionally designed, personalised HTML wellbeing report.
4. **Gmail:** Automatically delivers the report to the user's email address.

## Workflow Preview

![MindCheck n8n Workflow](mentalhealth.png)

## Tech Stack

- **n8n** – Workflow automation
- **Google Gemini API** – AI-powered analysis and report generation
- **Gmail** – Automated email delivery
- **Webhooks** – Website-to-workflow communication
- **HTML & CSS** – Email report design
- **Lovable** – Frontend development

## Key Features

- Automated wellbeing assessment processing.
- AI-generated personalised insights.
- Analysis across six wellbeing dimensions.
- Personalised and actionable recommendations.
- Beautifully formatted HTML email reports.
- Automated email delivery.

## Setup

1. Import the workflow JSON into n8n.
2. Configure Google Gemini API credentials.
3. Configure Gmail credentials.
4. Set up the production webhook URL.
5. Connect the website to the webhook.
6. Publish the workflow and submit an assessment to test.

## Disclaimer

MindCheck is designed for personal wellbeing reflection and informational purposes. It does not provide medical diagnoses or replace professional mental health support.

## Author

Developed using n8n, Google Gemini and Lovable.
