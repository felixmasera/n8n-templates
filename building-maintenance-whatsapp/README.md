# Triage building maintenance requests from WhatsApp text, voice and photos with Claude

**Status:** published on n8n — [view the template on n8n.io](https://n8n.io/workflows/26786)

Property managers and building administrators who receive maintenance requests on WhatsApp. A tenant can write, send a voice note, or send a photo. The workflow opens a ticket, decides how urgent it is, logs it, alerts the right channel, and confirms receipt to the tenant.

## How it works
1. **WhatsApp Trigger** receives incoming messages. Delivery and read receipts are dropped, and a repeated message ID is ignored so one report does not become two tickets.
2. **Route by Message Type** splits text, audio, image, and other types.
3. Text is used as written. A voice note is downloaded and transcribed with OpenAI Whisper. A photo is downloaded and described by Claude vision, and the caption is kept. If media cannot be downloaded or read, the ticket still continues and is flagged for manual review.
4. **Normalize and Enrich Ticket** stores the tenant, phone, message type, issue text, timestamp, and a ticket ID such as `MNT-20261226-A1B2`.
5. **Triage Maintenance Request** uses Claude with a structured output parser. It returns category, urgency (CRITICAL, HIGH, MEDIUM, LOW), unit or area, summary, recommended action, suggested vendor, and a tenant reply in the tenant's language.
6. **Validate Triage Result** checks those fields. Missing or invalid urgency becomes MEDIUM and is flagged for manual review. A safety check raises urgency to CRITICAL for a gas leak, flooding, fire, smoke, a trapped elevator, or an electrical hazard.
7. The ticket is appended to Google Sheets with Status OPEN.
8. CRITICAL and HIGH tickets alert Slack and email the building manager. MEDIUM and LOW tickets are posted to the maintenance queue in Slack.
9. The tenant receives a WhatsApp confirmation with the ticket ID, urgency, and expected next step.

## Requirements and credentials
- n8n (cloud or self-hosted) with a public HTTPS webhook URL.
- WhatsApp OAuth2 (Meta app ID and secret) for **WhatsApp Trigger**.
- WhatsApp API (access token) to download media and send the confirmation. A Meta System User token is recommended so it does not expire after a few hours.
- OpenAI, for Whisper transcription of voice notes.
- Anthropic (Claude), for photo analysis and ticket triage.
- Google Sheets.
- Slack.
- Gmail.

## Setup
1. Connect the credentials listed above.
2. Create a Google Sheet (`YOUR_SHEET_ID`) with a tab named `Tickets` and this header row:
   `Ticket ID | Timestamp | Tenant Name | Tenant Phone | Message Type | Unit or Area | Category | Urgency | Summary | Recommended Action | Suggested Vendor | Status | Manual Review | Issue Text | Safety Override`
3. Set the Slack channels `YOUR_SLACK_URGENT_CHANNEL_ID` (**Slack Alert — Urgent Maintenance**) and `YOUR_SLACK_QUEUE_CHANNEL_ID` (**Slack Log — Maintenance Queue**), and invite the Slack app to both. Replace `maintenance@example.com` in **Email Building Manager**.
4. Replace `YOUR_WHATSAPP_PHONE_NUMBER_ID` on **Confirm Ticket on WhatsApp** with the Phone number ID of your Cloud API number (not the phone number itself).
5. Publish the workflow, then subscribe the Meta app to your WhatsApp Business Account. WhatsApp allows only one webhook URL per app, so publishing this workflow replaces the webhook of any other workflow that uses the same app.
6. Test with a text message, a voice note, a photo with a caption, and an unsupported message type (for example a sticker or location). Check the sheet, the Slack channels, the manager email and the WhatsApp confirmation.

## Customization
- Edit categories and urgency rules in the triage prompt, the structured output example, **Validate Triage Result**, and **Route by Urgency**.
- Edit the safety keyword list if tenants write in another language.
- Change the confirmation wording on **Confirm Ticket on WhatsApp**.

## How to import
1. Download `workflow.json` from this folder.
2. In n8n, open **Workflows**, click **Create workflow** (or open an empty workflow).
3. Open the editor menu (three dots, top right) and choose **Import from file**, then select `workflow.json`. You can also paste the JSON onto the canvas.
4. Open each node that needs a credential and connect your own account.
5. Replace every placeholder (values starting with `YOUR_`, plus example emails or channels) with your own IDs.
6. Test with sample data, then publish or activate the workflow.

---
Made by Agente Diario — https://agentediario.com
