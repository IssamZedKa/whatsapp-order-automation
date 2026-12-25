# WhatsApp Order Automation

![Cover](cover.jpg)

**Live demo:** https://issamzedka.github.io/whatsapp-order-automation/
**Portfolio:** https://issamzedka.github.io/issam-services/

## Problem

Orders taken in WhatsApp chats are copied by hand into spreadsheets and get lost.

## Solution

Demo flow that turns a WhatsApp order conversation into a structured, confirmed order for the store team.

## Features

- Structured order capture from chat
- Order confirmation message
- Team notification with order summary
- COD-friendly flow for Morocco/Gulf stores

## How it works

1. Customer orders on WhatsApp
2. Details captured and confirmed
3. Team receives structured order

## Tech stack

HTML, CSS, JavaScript (static demo); production: WhatsApp Business API + n8n + Sheets/CRM

## Repository structure

```text
.
├── index.html          # Live demo (GitHub Pages entry point)
├── docs/
│   ├── architecture.md # System design and data flow
│   └── setup.md        # Local run + production setup
├── .gitignore
└── README.md
```

## Running locally

No build step. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Production version

This repository is the interactive demo. The production build connects the
same flow to real systems (store platform, WhatsApp Business API, CRM/Sheets,
n8n workflows) with the client's own credentials — see
[docs/setup.md](docs/setup.md). No real customer data or credentials are
stored in this repository.

## Author

**Issam ZedKa — ZedKa Automation**
AI automation for e-commerce: WhatsApp orders, COD confirmation, automatic
invoices and fast customer replies for Shopify and WordPress/WooCommerce.
