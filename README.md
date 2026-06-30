# Invoice & Finance Automation — n8n + Groq AI

> Multi-format invoice processing pipeline that reads PDFs, CSVs, and scanned images, extracts data with AI, validates it, and logs everything automatically — built on n8n.

[![n8n](https://img.shields.io/badge/Built%20with-n8n-EA4B71?style=for-the-badge&logo=n8n)](https://n8n.io)
[![Groq](https://img.shields.io/badge/AI-Groq%20LLaMA%203.3%20%2B%20Vision-F55036?style=for-the-badge)](https://groq.com)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

---

## Business Problem

Manual invoice processing is slow, error-prone, and expensive:

- 📑 **Manual data entry cost: $12–18 per invoice** vs **under $1 with AI extraction**
- ⏱️ **Average manual processing time: 10–15 minutes per invoice** → drops to **under 30 seconds** with automation
- ❌ **Human data-entry error rate: 1–3%** on financial documents — automated extraction with validation reduces this significantly
- 📥 Invoices arrive in inconsistent formats (PDF, scanned images, CSV exports) — most finance teams manually re-type each one
- 🧾 A company processing **500 invoices/month** can save **80–120 hours of manual work** every month
- 🐌 Late invoice processing leads to missed payment deadlines and damaged vendor relationships

**The result:** Slow approvals, duplicate entries, and finance teams buried in repetitive admin work.

---

## Solution

A fully automated invoice pipeline that:

- Monitors Gmail for incoming invoices (any attachment type)
- Routes each invoice by file type — PDF, CSV, or Image
- Uses Groq LLM (Llama 3.3 70B) and Groq Vision to extract structured invoice data
- Validates required fields before logging
- Logs valid invoices to Google Sheets automatically
- Sends a confirmation email with full invoice details
- Flags invalid or incomplete invoices for manual review
- Catches and alerts on any system-level error

---

## Workflow

Gmail Trigger (polls every minute)

↓

Get Message (downloads attachment)

↓

Switch — routes by file type

├── PDF   → Extract PDF Text → Clean Text → Groq LLM Extractor

├── CSV   → Extract CSV Rows → Direct Field Mapping

└── Image → Convert to Base64 → Groq Vision Extractor

↓

Parse & Validate Data

├── Valid   → Log to Sheets → Send Confirmation Email

└── Invalid → Log for Review → Send Review Alert

↓

Error Trigger → Log System Error → Send Error Alert
---

##  How It Works

1. Gmail Trigger checks the inbox every minute for new emails with attachments
2. The attachment is downloaded and passed to a Switch node that detects its MIME type
3. **PDFs** are text-extracted, cleaned, and sent to Groq's text model for structured extraction
4. **CSVs** are parsed directly into fields — no AI call needed, since the data is already structured
5. **Images** are converted to base64 and sent to Groq's Vision model to read the invoice visually
6. All three paths converge into a single validation step checking invoice number, amount, date, and vendor
7. Valid invoices are logged to Google Sheets and trigger a confirmation email
8. Invalid invoices are logged separately and flagged for human review
9. Any unhandled error in the entire workflow is caught, logged, and alerted via email

---

##  Tech Stack

| Tool | Purpose |
|------|---------|
| n8n | Workflow automation engine |
| Groq — LLaMA 3.3 70B | Text-based invoice data extraction |
| Groq — Llama 4 Scout (Vision) | Image-based invoice data extraction |
| Gmail | Trigger + attachment retrieval + notifications |
| Google Sheets | Invoice log, error log, data store |
| JavaScript (Code Node) | Parsing, cleaning, format-specific logic |

---

##  Business Value

| Feature | Impact |
|---------|--------|
| 📂 Multi-format support | Accepts PDF, CSV, and scanned images — no manual conversion |
| 🧠 AI Extraction | Reads unstructured invoices and outputs clean structured JSON |
| ✅ Validation Layer | Catches incomplete invoices before they hit the books |
| 🔁 Retry Logic | Automatic retries on every external API call (Groq, Gmail, Sheets) |
| 🚨 Error Handling | Dedicated error path with logging and instant alerts |
| 📋 Auto Logging | Every invoice (valid or invalid) tracked with timestamp |

---

##  Known Limitations

> Transparency is part of professionalism.

- **Single attachment per email:** the workflow assumes one invoice per email; multiple attachments are not yet split
- **No OCR fallback for scanned PDFs:** a scanned (non-text) PDF may return empty text — image-based extraction should be triggered instead
- **No duplicate detection:** the same invoice sent twice will be logged twice
- **No database:** Google Sheets works for moderate volume but isn't built for scale or complex querying
- **No vendor memory:** the system doesn't yet recognize returning vendors or build a history per customer

---

##  Future Improvements

- [ ] Add OCR fallback for scanned/non-text PDFs
- [ ] Detect and reject duplicate invoices (by invoice number + vendor)
- [ ] Migrate storage from Google Sheets to a proper database (Postgres/Airtable)
- [ ] Build vendor memory — track invoice history per vendor
- [ ] Support multiple attachments per email
- [ ] Add a simple dashboard for invoice analytics
- [ ] Slack/Discord alert for invalid invoices needing review

---

## 🖼️ Screenshots

### Workflow Overview
![Workflow](screenshots/workflow.png)

---

## Setup

### 1. Import the workflow
Download `invoice-automation.json` and import it into your n8n instance via **Settings → Import from File**.

### 2. Configure credentials
- **Groq API** — get a free key at [console.groq.com](https://console.groq.com)
- **Gmail OAuth2** — connect your Google account for both trigger and message retrieval
- **Google Sheets OAuth2** — connect your Google account for logging

### 3. Create your Google Sheet
Create a sheet named `Invoice Tracker` with these columns:
Invoice # | Date | Vendor | Amount | Currency | Subtotal | Tax | Status
And a second sheet `Error Log` with:
Timestamp | Workflow | Node | Error Message
### 4. Activate and test
Send yourself an email with a PDF, CSV, or image invoice attached — the workflow picks it up automatically within a minute.

---

## 👤 Author

Built by **Khaled Fouad🤙🏽**

[![GitHub](https://img.shields.io/badge/GitHub-Khaled--fouad0-181717?style=flat-square&logo=github)](https://github.com/Khaled-fouad0)

---

## 📄 License

MIT — free to use, modify, and distribute.
