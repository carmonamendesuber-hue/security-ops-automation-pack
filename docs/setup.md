# Setup Guide

## Requirements

- n8n (self-hosted or cloud) — [n8n.io](https://n8n.io)
- WhatsApp Business API access (via [Z-API](https://z-api.io) or [Evolution API](https://github.com/EvolutionAPI/evolution-api))
- Google Sheets (for logging and reports)
- SMTP or Gmail credentials (for email alerts)

## How to Import a Workflow

1. Open your n8n instance
2. Go to **Workflows → Import from file**
3. Select the desired `.json` file from the `workflows/` folder
4. Configure the credentials nodes (WhatsApp, Google Sheets, SMTP)
5. Activate the workflow

## Credential Setup

### WhatsApp (Z-API)
- Create an account at z-api.io
- Create an instance and scan the QR code
- Copy the `Instance ID` and `Token`
- In n8n: add a new **HTTP Request** credential with these values

### WhatsApp (Evolution API — self-hosted)
- Deploy Evolution API on your VPS
- Create an instance via the API
- Use the instance name and API key in the HTTP Request nodes

### Google Sheets
- In n8n: add a **Google Sheets OAuth2** credential
- Authorize with your Google account
- Share your target spreadsheet with the service account email

## Environment Variables (optional)

If running n8n via Docker, you can set these in your `.env`:

```
WHATSAPP_INSTANCE=your-instance-id
WHATSAPP_TOKEN=your-token
GOOGLE_SHEET_ID=your-spreadsheet-id
ALERT_PHONE=5511999999999
```
