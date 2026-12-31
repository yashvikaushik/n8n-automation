# MindCheck – AI-Powered Wellbeing Report Automation

An AI-powered wellbeing assessment automation built using n8n and Google Gemini. MindCheck processes user responses from a wellbeing questionnaire and generates personalised, beautifully formatted HTML wellbeing reports delivered directly through email.

## Overview

MindCheck evaluates six wellbeing areas through a 10-question self-reflection assessment:

- Stress
- Anxiety
- Mood
- Sleep
- Motivation
- Daily Habits

The workflow transforms submitted assessment responses into personalised insights and actionable recommendations.

## Workflow Architecture

1. **Webhook:** Receives assessment submissions from the MindCheck website.
2. **Google Gemini:** Analyses the submitted responses and generates personalised wellbeing insights.
3. **Google Gemini – HTML Generation:** Converts the analysis into a professionally designed HTML report.
4. **Gmail:** Delivers the personalised report to the user's email address.

## Tech Stack

- n8n – Workflow automation
- Google Gemini API – AI-powered analysis and HTML generation
- Gmail – Automated email delivery
- Webhooks – Website-to-workflow communication
- HTML & CSS – Report design
- Lovable – Frontend integration

## Key Features

- Automated assessment processing.
- AI-generated personalised wellbeing insights.
- Analysis across six wellbeing dimensions.
- Practical and personalised recommendations.
- Responsive HTML email reports.
- Automated report delivery.

## Workflow Preview

_Add workflow screenshots here._

## Setup

1. Import the workflow JSON into n8n.
2. Configure Google Gemini API credentials.
3. Configure Gmail credentials.
4. Update the webhook integration with your website.
5. Publish the workflow.
6. Submit an assessment to test the automation.

## Important Note

MindCheck is designed for personal wellbeing reflection and informational purposes. It does not provide medical diagnoses or replace professional mental health support.

## Author

Developed as an AI-powered workflow automation project using n8n and Google Gemini.
