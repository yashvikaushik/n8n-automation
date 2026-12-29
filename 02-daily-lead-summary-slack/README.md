# Daily Lead Summary to Slack

An n8n automation workflow that fetches daily lead records from Google Sheets, calculates the total number of leads, and sends an automated summary to Slack.

## Workflow Architecture

1. **Schedule Trigger:** Runs daily at 10 PM.
2. **Google Sheets:** Retrieves lead records.
3. **Total Leads Count:** Calculates the total lead count.
4. **Slack:** Sends the daily lead summary to a Slack channel.

## Technologies Used

- n8n
- Google Sheets
- Slack
- Schedule Trigger

## Key Features

- Automated daily execution.
- Lead data retrieval from Google Sheets.
- Automatic lead count calculation.
- Daily Slack notifications.

## Workflow Screenshot
![Daily Lead Summary Workflow](Daily%20leads.png)

## Setup Instructions

1. Import the workflow JSON into n8n.
2. Connect your Google Sheets account.
3. Configure your spreadsheet.
4. Connect your Slack account.
5. Select the destination Slack channel.
6. Activate the workflow.

**Note:** Credentials and spreadsheet configuration must be set up by anyone importing this workflow.
