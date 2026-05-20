# Security Ops Automation Pack

> **n8n automation workflows for security companies** — incident alerts, daily patrol reports, camera monitoring, and SLA escalation via WhatsApp and Google Sheets.

Built by someone who actually runs a security operation. These workflows solve real daily problems in private security, facilities management, and field team coordination.

---

## Workflows Included

| # | Workflow | Trigger | What it does |
|---|----------|---------|--------------|
| 01 | **Incident WhatsApp Alert** | Webhook (POST) | Receives incident report → sends formatted WhatsApp alert → logs to Google Sheets |
| 02 | **Daily Patrol Report** | Every day at 6PM | Reads patrol records from Sheets → compiles summary → sends to manager via WhatsApp |
| 03 | **Offline Camera Alert** | Every 15 minutes | Pings each camera URL → sends alert listing any offline cameras |
| 04 | **Ticket SLA Escalation** | Every hour | Checks open tickets against SLA thresholds → escalates breaches via WhatsApp |

---

## Stack

- **[n8n](https://n8n.io)** — workflow automation (self-hosted or cloud)
- **WhatsApp API** — via [Z-API](https://z-api.io) or [Evolution API](https://github.com/EvolutionAPI/evolution-api) (self-hosted, free)
- **Google Sheets** — as the data source and log destination
- No database required. No backend server required.

---

## Quick Start

### 1. Import a workflow into n8n

1. Open your n8n instance
2. Go to **Workflows → Import from file**
3. Select the `.json` file from the `workflows/` folder
4. Set up credentials (WhatsApp API + Google Sheets OAuth2)
5. Activate

### 2. Configure environment variables

Set these in your n8n environment (or directly in the credential nodes):

```
WHATSAPP_INSTANCE=your-zapi-instance-id
WHATSAPP_TOKEN=your-zapi-token
WHATSAPP_CLIENT_TOKEN=your-zapi-client-token
GOOGLE_SHEET_ID=your-spreadsheet-id
ALERT_PHONE=5511999999999
MANAGER_PHONE=5511999999999
```

Full setup instructions: [docs/setup.md](docs/setup.md)

---

## Workflow Details

### 01 — Incident WhatsApp Alert

**Use case:** A guard app, a form, or any system triggers this webhook when an incident is reported. The manager gets an instant WhatsApp message with all details, and the incident is logged automatically.

**Trigger:** `POST https://your-n8n/webhook/incident-alert`

**Payload example:**
```json
{
  "type": "INTRUSION",
  "location": "Gate B - Warehouse",
  "description": "Unauthorized person detected near the loading dock",
  "severity": "HIGH",
  "reportedBy": "Guard Lucas"
}
```

**WhatsApp message sent:**
```
[SECURITY ALERT]

Type: INTRUSION
Location: Gate B - Warehouse
Severity: HIGH
Reported by: Guard Lucas
Time: 20/05/2026 23:14

Description:
Unauthorized person detected near the loading dock
```

---

### 02 — Daily Patrol Report

**Use case:** Guards fill in a Google Sheets tab during the day. At 6PM, the manager receives a consolidated summary automatically — no manual report needed.

**Google Sheets expected columns:** `Date | Guard | Location | Status | Issue`

**WhatsApp message sent:**
```
DAILY PATROL REPORT — 20/05/2026

Total patrols: 12
Completed: 11
Pending/Issues: 1

Occurrences:
  - [Gate C] Broken lock reported

Report generated automatically by n8n
```

---

### 03 — Offline Camera Alert

**Use case:** Every 15 minutes, n8n pings each camera's local IP or stream URL. If any camera doesn't respond, the security team gets an immediate WhatsApp alert.

**Google Sheets expected columns:** `Name | Location | PingURL | Status`

---

### 04 — Ticket SLA Escalation

**Use case:** Open tickets past their SLA are automatically escalated to the manager via WhatsApp. Prevents issues from being forgotten.

**SLA thresholds:**
- `HIGH` priority → 1 hour
- `MEDIUM` priority → 4 hours
- `LOW` priority → 24 hours

**Google Sheets expected columns:** `ID | Title | Priority | Status | CreatedAt | AssignedTo`

---

## Customization

All workflows are plain JSON — easy to edit in n8n's visual editor. Common customizations:

- **Change notification channel:** Replace WhatsApp nodes with Telegram, email, or SMS
- **Add more recipients:** Duplicate the send node for multiple contacts or groups
- **Connect to your existing system:** Replace Google Sheets nodes with your CRM or database
- **Adjust schedules:** Change cron expressions in the trigger nodes

---

## Why n8n?

- Self-hosted = your data stays with you
- No per-task pricing (unlike Zapier/Make at scale)
- Visual editor — no code required for basic customizations
- Active open-source community

---

## License

MIT — free to use, modify, and deploy commercially.

---

## Need a Custom Implementation?

These workflows can be adapted for your specific operation. Available on [Fiverr](https://www.fiverr.com) — search for **Felipe Carmona** or message me directly.
