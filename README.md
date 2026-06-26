# n8n Automation - Beauty Parlour Service Request

## Project Overview

This repository contains an n8n workflow that automates beauty parlour service request handling. The workflow detects new customer booking requests from Google Sheets, generates an AI-powered booking summary, sends an internal Telegram notification, creates a branded PDF confirmation, and emails the confirmation document to the customer.

## Business Problem

Beauty parlour staff manually reviewing booking requests, preparing confirmation messages, creating documents, and sending customer emails can become repetitive and inconsistent.

## Solution

The automation performs the following:

1. Detects a new customer booking request from Google Sheets.
2. Uses OpenAI to generate a professional internal booking summary.
3. Sends the booking summary to Telegram.
4. Generates a branded HTML confirmation document.
5. Converts the HTML confirmation into a PDF using PDFBolt.
6. Sends the confirmation PDF to the customer through Gmail.

## Workflow

```text
Google Sheets Trigger
   ↓
OpenAI - Message a Model
   ↓
Telegram - Staff Notification
   ↓
HTML - Confirmation Template
   ↓
PDFBolt - Convert HTML to PDF
   ↓
Gmail - Send Customer Confirmation
```

## Tools Used

- n8n
- Google Sheets
- OpenAI
- Telegram Bot API
- HTML
- PDFBolt
- Gmail

## Repository Structure

```text
n8n-automation-beauty-parlour-service-request/
│
├── README.md
├── workflow/
│   └── beauty-parlour-service-request-workflow.template.json
│
├── docs/
│   └── workflow-documentation.docx
│
├── screenshots/
│   ├── 01-workflow-overview.png
│   ├── 02-google-sheets-trigger.png
│   ├── 03-openai-message-generation.png
│   ├── 04-telegram-notification-node.png
│   ├── 05-telegram-output.png
│   ├── 06-html-template.png
│   ├── 07-pdf-generation.png
│   ├── 08-gmail-configuration.png
│   └── 09-customer-email-result.png
│
└── .gitignore
```

## Screenshots

### Workflow Overview

![Workflow Overview](screenshots/01-workflow-overview.png)

### Google Sheets Trigger

![Google Sheets Trigger](screenshots/02-google-sheets-trigger.png)

### OpenAI Message Generation

![OpenAI Message Generation](screenshots/03-openai-message-generation.png)

### Telegram Notification Node

![Telegram Notification Node](screenshots/04-telegram-notification-node.png)

### Telegram Output

![Telegram Output](screenshots/05-telegram-output.png)

### HTML Template

![HTML Template](screenshots/06-html-template.png)

### PDF Generation

![PDF Generation](screenshots/07-pdf-generation.png)

### Gmail Configuration

![Gmail Configuration](screenshots/08-gmail-configuration.png)

### Customer Email Result

![Customer Email Result](screenshots/09-customer-email-result.png)

## Setup Notes

Before importing this workflow into n8n, configure these credentials in your own n8n instance:

- Google Sheets OAuth credential
- OpenAI credential
- Telegram Bot credential
- PDFBolt credential
- Gmail OAuth credential

The workflow JSON is provided as a safe template. Private values such as credentials, Google Sheet links, and Telegram chat IDs have been removed or replaced with placeholders.

## Documentation

The complete workflow reference document is available here:

```text
docs/workflow-documentation.docx
```

## Status

Completed as an n8n automation project.
