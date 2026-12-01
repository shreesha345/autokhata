<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="public/brand/autokhata-logo-dark.svg">
    <img src="public/brand/autokhata-logo.svg" alt="AutoKhata" width="320">
  </picture>
</p>

<p align="center"><b>An agentic billing desk on WhatsApp for pharma wholesalers.</b><br>
Retail pharmacies order the way they already do. The AI takes the order, checks it, bills it with GST and collects payment through Razorpay.</p>

<p align="center">
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white">
  <img alt="Google Gemini" src="https://img.shields.io/badge/AI-Google%20Gemini-4285F4?logo=googlegemini&logoColor=white">
  <img alt="WhatsApp Cloud API" src="https://img.shields.io/badge/WhatsApp-Cloud%20API-25D366?logo=whatsapp&logoColor=white">
  <img alt="Razorpay" src="https://img.shields.io/badge/Payments-Razorpay-0C2451?logo=razorpay&logoColor=white">
  <img alt="SQLite" src="https://img.shields.io/badge/DB-SQLite-003B57?logo=sqlite&logoColor=white">
  <img alt="License" src="https://img.shields.io/badge/License-Apache%202.0-blue">
</p>

---

## The problem

A pharma wholesaler's staff spend their day on the phone: reading out order lists, checking stock, working out rates and GST, typing bills and chasing payments. Every order is a long phone call.

## What AutoKhata does

A pharmacy sends an order on WhatsApp as **text, a voice note, a photo of a handwritten list, a PDF or an Excel sheet**, in English, Hindi, Kannada, Tamil or Telugu. AutoKhata:

1. **Reads** the order and matches every line to the catalogue, units included ("10 patta", "2 dabba", "५० गोली").
2. **Checks** stock, the retailer's credit limit and their drug licence for Schedule H/H1/X medicines.
3. **Offers** same-composition substitutes for anything short.
4. **Bills** a GST tax invoice (PDF) and sends it on WhatsApp.
5. **Collects** payment with a Razorpay Payment Link: pay sooner, pay less.
6. **Hands over** to staff only what needs a human: credit decisions, licences to verify, returns.

```mermaid
sequenceDiagram
    actor P as Pharmacy (WhatsApp)
    participant A as AutoKhata AI agent
    participant C as App rules (code)
    participant R as Razorpay
    actor S as Wholesaler staff
    P->>A: Order: voice note / photo / PDF / text
    A->>C: Matched items + quantities
    C-->>A: Stock, rates, GST, credit decision
    A->>P: Confirm card in their language
    P->>A: Confirm
    C->>R: Create Payment Link (exact amount)
    A->>P: GST invoice PDF + Pay button
    P->>R: Pays by UPI / card
    R-->>C: payment_link.paid webhook (signature checked)
    C->>S: Order paid, ready to dispatch
```

**The AI reads and decides what to do. Prices, stock, GST, discounts and credit are always computed by code.**

## Features

| Area | What you get |
| --- | --- |
| **WhatsApp agent** | Orders in any format, "same as last time plus 20 Dolo", stock and rate questions, "how much do I owe?", order status, returns, licence photos, callback requests |
| **Billing** | GST tax invoice per Rule 46 (HSN, batch, expiry, CGST/SGST or IGST), consecutive invoice numbers per financial year |
| **Credit control** | Credit period, pay-early discount tiers (default 2% / 1% / 0.5%), payment grade A to D, orders held when over limit or a licence is missing |
| **Stock** | Batch and expiry tracking, first-expiry-first-out, expiry report, Excel/CSV/photo/PDF import |
| **Demand forecast** | 30-day forecast per product and a suggested purchase order, with the reason |
| **GST returns** | GSTR-1 by month as an offline-tool Excel workbook, plus GSTR-3B totals and pre-filing checks |
| **Owner assistant** | "Ask" on every page: "Who owes me the most?", "Add 100 strips of Dolo 650 at ₹30" |
| **Languages** | Chat and dashboard in English, Hindi, Kannada, Tamil and Telugu |

## How Razorpay is used

| Razorpay feature | Where |
| --- | --- |
| **Payment Links** | Every bill carries a link for the exact amount, with the pay-early discount for today |
| **Webhooks** (`payment_link.paid`) | Marks the bill paid, issues the discount as a credit note, tells staff to dispatch. The signature is verified on every call |
| **WhatsApp in-chat payments** (optional) | UPI or card payment inside WhatsApp, processed by Razorpay |

## Safety, enforced in code

- **Money is gated:** the AI cannot set prices, approve credit, touch bills or payments, or delete anything.
- **Big changes need a human:** credit limit increases, large price or stock changes and GST changes wait for the owner's **Confirm**.
- **Prompt injection:** text from retailers and files is treated as data, never as instructions.
- **Audit trail:** every step the agent takes is saved and shown under **What the AI agent did**. Assistant changes can be undone for a day.
- **Locked dashboard:** it opens only on the host machine unless `DASHBOARD_PASSWORD` is set. Webhooks are signature-checked.

## Quick start

```bash
npm install
cp .env.example .env    # fill in the keys below
npm run dev             # http://localhost:3000
```

| Key | What it is for |
| --- | --- |
| `AI_API_KEY`, `AI_MODEL` | Google AI Studio key and model id. Without them only typed orders work, matched by keywords |
| `WHATSAPP_TOKEN`, `WHATSAPP_PHONE_NUMBER_ID`, `WHATSAPP_VERIFY_TOKEN`, `WHATSAPP_APP_SECRET` | Meta WhatsApp Cloud API |
| `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET`, `RAZORPAY_WEBHOOK_SECRET` | Razorpay. Use `rzp_test_` keys first |
| `STORE_NAME`, `STORE_ADDRESS`, `STORE_DRUG_LICENCE`, `STORE_GSTIN` | The seller, printed on invoices |
| `DASHBOARD_PASSWORD` | Needed to open the dashboard from another device |
| `DASHBOARD_OPEN` | `1` opens the dashboard with no sign-in from anywhere (demos only) |

Every other setting is explained in [`.env.example`](.env.example). Data is stored in `data/autokhata.db` (SQLite, not committed).

**Receiving WhatsApp and Razorpay webhooks locally:** `npm run dev:tunnel` starts ngrok and prints the two webhook URLs to paste into Meta (`/api/whatsapp`) and Razorpay (`/api/razorpay`, event `payment_link.paid`).

## Try it without WhatsApp

1. Open **Practice chat** in the dashboard and play a pharmacy.
2. Click **Load demo data** for six sample pharmacies and two weeks of orders.
3. Send the files in [`samples/`](samples): a PDF order, a stock list and a voice-note order.

## Project structure

| Path | What it does |
| --- | --- |
| `src/lib/assistant.ts` | Entry point for every WhatsApp message |
| `src/lib/agent.ts`, `tools.ts` | The AI agent's instructions and tools |
| `src/lib/ai.ts` | Google Gemini (default) and Nemotron behind one interface |
| `src/lib/orders.ts` | Order flow: confirm, stock, substitutes, billing, payment |
| `src/lib/billing.ts` | GST, discounts, credit decision, payment grade |
| `src/lib/invoice.ts` | GST invoice PDF |
| `src/lib/gstr1.ts` | GSTR-1 report |
| `src/lib/demand.ts` | Demand forecast |
| `src/lib/db.ts` | SQLite schema |
| `src/app/` | Dashboard pages and API routes (`api/whatsapp`, `api/razorpay`) |

## License

[Apache License 2.0](LICENSE)
