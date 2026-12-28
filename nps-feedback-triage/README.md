# Triage NPS feedback with Airtable, Claude, Gmail, Slack and Google Sheets

**Status:** published on n8n — [view the template on n8n.io](https://n8n.io/workflows/24281-triage-nps-feedback-with-airtable-claude-gmail-slack-and-google-sheets/)

This workflow triggers on new Airtable NPS feedback, enriches it from Postgres, uses Anthropic Claude to classify and summarize the comment, then routes outcomes to Airtable tables and Gmail notifications, with Slack alerts and Google Sheets logging for manual-review and processed cases.

## How it works
1. Triggers when a new record is added to an Airtable "Feedback Form" table based on the Feedback Date field.
2. Looks up the customer in a Postgres customers table by normalized email and flags the case for manual review if no matching product data is found.
3. Sends the enriched feedback (comment, NPS score, product) to Anthropic Claude to return structured JSON with sentiment, category, summary, and a recommended action.
4. Routes the feedback by category (satisfaction, suggestion, observation, technical_issue, complaint), falling back to manual review if the AI output is invalid.
5. Creates the corresponding Airtable record and sends the required Gmail notifications (thank-you email for satisfaction, team alert for technical issues, team alert plus customer apology for complaints, and suggestion theme tagging for suggestions).
6. Appends an audit entry to a Google Sheets Logs tab for both processed and manual-review cases, and posts a Slack alert for items needing manual review.

## Requirements and credentials
- n8n (cloud or self-hosted).
- Airtable (personal access token).
- Postgres.
- Anthropic (Claude API key).
- Gmail (OAuth2).
- Slack.
- Google Sheets (OAuth2).

## Setup
1. Add credentials for Airtable, Postgres, Anthropic, Gmail, Slack, and Google Sheets.
2. In Airtable, create the six tables referenced by the workflow (Feedback Form, Happy Customers, Customer Suggestions, Observations, Technical Support, Complaints) with the expected field names, then replace all `YOUR_AIRTABLE_BASE` and `YOUR_*_TABLE` placeholders.
3. Ensure your Postgres customers table includes the required columns (email, product, purchase_date, sales_channel, amount) and that emails match the lookup logic used in the query.
4. Create a Google Sheet with a Logs tab and the specified header columns, then set `YOUR_GOOGLE_SHEET_ID` in the Google Sheets nodes.
5. Update notification targets by setting `YOUR_TEAM_ALERT_EMAIL` (and optionally `YOUR_TEAM_BCC_EMAIL`) in Gmail nodes and `YOUR_CUSTOMER_SUPPORT_CHANNEL` in the Slack node, including the "Open in Airtable" links that contain placeholders.

## How to import
1. Download `workflow.json` from this folder.
2. In n8n, open **Workflows**, click **Create workflow** (or open an empty workflow).
3. Open the editor menu (three dots, top right) and choose **Import from file**, then select `workflow.json`. You can also paste the JSON onto the canvas.
4. Open each node that needs a credential and connect your own account.
5. Replace every placeholder (values starting with `YOUR_`, plus example emails or channels) with your own IDs.
6. Test with sample data, then publish or activate the workflow.

---
Made by Agente Diario — https://agentediario.com
