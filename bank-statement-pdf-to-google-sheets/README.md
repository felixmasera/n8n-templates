# Extract bank statement transactions from PDFs to Google Sheets with Google Drive and Gemini

**Status:** published on n8n — [view the template on n8n.io](https://n8n.io/workflows/21114-extract-bank-statement-transactions-from-pdfs-to-google-sheets-with-google-drive-and-gemini/)

Accountants, freelancers and small businesses in Latin America who copy bank statement transactions by hand.

## How it works
1. Drop a statement PDF into a Google Drive folder.
2. The workflow downloads it and extracts the text.
3. Google Gemini returns every transaction as JSON (date, description, amount, debit/credit, balance), handling both 1.234,56 and 1,234.56 formats.
4. Each transaction is appended as a row in Google Sheets.
5. Always check totals against the original statement.

## Requirements and credentials
- n8n (cloud or self-hosted) and a Google account.
- Google Drive credential (OAuth2), used by the trigger and the download node.
- Google Sheets credential (OAuth2).
- Google Gemini credential (API key from https://aistudio.google.com/apikey). The default model (gemini-3.5-flash-lite) is on the Gemini API free tier, so it runs at no cost within the free rate limits. Free-tier data may be used by Google to improve its products; switch to a paid key for sensitive statements.
- Gmail credential (OAuth2), for the notification and error-alert emails.
- A Google Sheet with the headers: `Fecha | Descripcion | Importe | Tipo | Saldo | Archivo`.
- Text-based PDFs only (run OCR first for scans).

## Setup
1. Add the Google Drive, Google Sheets, Google Gemini and Gmail credentials.
2. Pick the folder in the **Nuevo PDF en Drive** trigger.
3. Select your spreadsheet and sheet in the Google Sheets nodes.
4. Set the recipient address in the **Enviar aviso** and **Aviso de error** Gmail nodes.
5. Activate the workflow once the credentials are added.

## Customization
- Change the model or prompt in **IA: leer movimientos**.
- Swap the trigger for Gmail attachments.
- Add a category column to the prompt.

## How to import
1. Download `workflow.json` from this folder.
2. In n8n, open **Workflows**, click **Create workflow** (or open an empty workflow).
3. Open the editor menu (three dots, top right) and choose **Import from file**, then select `workflow.json`. You can also paste the JSON onto the canvas.
4. Open each node that needs a credential and connect your own account.
5. Replace every placeholder (values starting with `YOUR_`, plus example emails or channels) with your own IDs.
6. Test with sample data, then publish or activate the workflow.

---
Made by Agente Diario — https://agentediario.com
