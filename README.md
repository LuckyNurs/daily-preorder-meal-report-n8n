# Daily Pre-Order Meal List Report (n8n)

This repository contains an **n8n workflow** used to generate and distribute a **Daily Pre-Order Meal Report**.

##  Features
- Fetches **PRE_ORDER** data from PostgreSQL
- Generates a daily Google Sheet
- Appends meal order data with automatic headers
- Shares the Google Sheet publicly (read-only)
- Sends summary and cancellation reports via Gmail
- Runs automatically on a schedule (Asia/Jakarta timezone)

##  Workflow Overview
Main components:
- **PostgreSQL**: Fetch completed & void pre-orders
- **Google Sheets**: Create + append report data
- **Google Drive**: Share generated sheet
- **Gmail**: Send daily reports
- **Schedule Trigger**: Runs daily at 07:15 WIB



##  How to Use

1. Open your **n8n instance**
2. Go to **Workflows → Import**
3. Import `daily-preorder-meal-report.json`
4. Reconnect credentials:
   - PostgreSQL
   - Google Sheets
   - Google Drive
   - Gmail
5. Activate the workflow

##  Notes !!
- Credentials are **not included** for security reasons
- Emails in the workflow may need adjustment
- Timezone is set to `Asia/Jakarta`

##  Requirements
- n8n v1+
- PostgreSQL
- Google Workspace (Sheets, Drive, Gmail)

---

## 📄 License
Internal / Private use

