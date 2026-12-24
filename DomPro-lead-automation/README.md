# DomPro — Website Lead Automation

A practical n8n workflow that receives website enquiries, normalizes the submitted data, stores each lead in Google Sheets, and sends a Telegram notification based on the requested budget.

## Workflow overview

1. **Webhook** — receives a website form submission via HTTP POST.
2. **Замовлення (Edit Fields / Set)** — extracts the submitted fields and converts the budget to a number. The routing threshold is set to **1,000**.
3. **Append row in sheet (Google Sheets)** — appends the lead to the spreadsheet.
4. **Перевірка (IF)** — checks whether the budget is greater than or equal to 1,000.
5. **Telegram notification**:
   - Budget **≥ 1,000** — sends an urgent, high-budget notification.
   - Budget **< 1,000** — sends a standard new-lead notification.
6. **Respond to Webhook** — returns a confirmation response to the website.

## Data fields

- Name
- Phone
- Email
- Requested service
- Message
- Budget

## Stack

- n8n
- Webhook (HTTP POST)
- Google Sheets
- Telegram Bot

## Test results

The workflow was tested with sample form submissions using both budget paths. Successful executions were observed; Telegram notifications were received and rows were added to Google Sheets.

## Import and configuration

The workflow JSON in this folder is a **sanitized portfolio copy**. It intentionally contains placeholders instead of live connection details:

- `YOUR_WEBHOOK_PATH`
- `YOUR_GOOGLE_SHEET_ID`
- `YOUR_SHEET_TAB_ID`
- `YOUR_TELEGRAM_CHAT_ID`

After importing into n8n, configure your own Webhook path, Google Sheets document and sheet, and Telegram credentials/chat ID. Reconnect credentials in n8n. The exported workflow is inactive by default; activate it only after configuration and testing.

## Security note

Do not commit API tokens, passwords, private webhook URLs, personal customer data, or live credential identifiers. Use environment-specific credentials in n8n and keep this repository free of secrets.

---
Created as a hands-on n8n automation portfolio project.
