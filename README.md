# AI Expense Receipt Assistant

**Expense reports without the reports.** Employees snap a photo of a receipt in Telegram. An AI vision model reads it and a policy engine checks it against company rules. Managers approve flagged spend with one tap, and finance gets a clean month-end pack automatically.

![n8n](https://img.shields.io/badge/n8n-workflow-EA4B71?logo=n8n&logoColor=white)
![Telegram](https://img.shields.io/badge/Channel-Telegram-26A5E4?logo=telegram&logoColor=white)
![OpenAI](https://img.shields.io/badge/Vision-GPT--4.1%20mini-412991?logo=openai&logoColor=white)
![Postgres](https://img.shields.io/badge/Ledger-PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-blue)

> **Public template.** This is a public re-implementation built as a reusable n8n template. It is not any client's production workflow and contains no client data. No accuracy benchmark is published for it; test it on your own documents.

## What it does

Employee expenses are among the most disliked processes in any company. Receipts get lost, spreadsheets are filled in weeks late, managers rubber-stamp what they can't check, and finance chases everyone at month-end.

This assistant moves the whole process into a chat app employees already use:

| Stage | What happens | Business control |
|---|---|---|
| **① Intake & Identity** | Employee sends a receipt photo (with an optional caption) to the company Telegram bot | Only registered, active employees can submit; others get a polite onboarding message |
| **② AI Vision** | An OpenAI vision model reads the photo directly into a **schema-locked expense record** | Values not printed on the receipt become `null`. The model never guesses |
| **③ Policy Engine** | Receipt age, per-category limits, auto-approve ceiling, alcohol, weekend spend, duplicates, AI confidence | Policy is configuration and is applied the same way every time |
| **④ Manager Approval** | Flagged expenses go to the employee's manager with **Approve / Reject** buttons | Clear approval chain with a 72 h timeout escalation status |
| **⑤ Ledger & Reply** | Idempotent upsert into PostgreSQL; the employee gets an instant confirmation or rejection reason | Full audit trail: original Telegram file ID, flags, decision, execution ID |
| **⑥ Monthly Finance Pack** | On the 1st, finance receives an HTML summary by department and category with a CSV attached | Month-end close without chasing anyone |

### How it differs from AP invoice automation

This repo targets **employee spend** (T&E, meals, fuel, small purchases), not supplier invoices. It is mobile-first, enforces policy per employee, and routes approvals through managers rather than accounts payable.

### Policy rules out of the box

| Rule | Type | Default |
|---|---|---|
| Not a receipt / illegible / no total / no date | ❌ Reject | always |
| Older than `maxReceiptAgeDays` or future-dated | ❌ Reject | 90 days |
| Same employee + merchant + date + amount already filed | ❌ Reject | always |
| Over category limit (e.g. Meals $75, Lodging $350) | 🟡 Manager | configurable map |
| At or above `autoApproveLimit` | 🟡 Manager | $250 |
| Contains alcohol | 🟡 Manager | always |
| Weekend purchase | 🟡 Manager | always |
| AI confidence below threshold / items don't reconcile | 🟡 Manager | 0.80 |
| Everything else | ✅ Auto-approve | n/a |

---

## Architecture

```mermaid
flowchart LR
    subgraph S1["① Intake & Identity"]
        A["📱 Telegram Bot<br/>receipt photo"] --> B["⚙️ Config<br/>Expense Policy"]
        B --> C["🗂️ Lookup Employee<br/>(Postgres)"]
        C --> D{"Registered?"}
        D -- no --> D1["💬 Onboarding reply"]
        D -- yes --> E{"Photo attached?"}
        E -- no --> E1["💬 How-to reply"]
    end

    subgraph S2["② AI Vision"]
        E -- yes --> F["🖼️ Attach Image"]
        F --> G["🤖 GPT-4.1 mini Vision<br/>temperature 0"]
        H["📐 Expense JSON Schema"] -.-> G
    end

    subgraph S3["③ Policy Engine"]
        G --> I["⚖️ Evaluate Expense<br/>age · limits · alcohol<br/>weekend · duplicates · confidence"]
        I --> J{"Decision"}
    end

    subgraph S4["④ Manager Approval"]
        J -- flagged --> K["👔 Telegram Approve / Reject<br/>(72 h)"]
        K --> L["Apply Decision"]
    end

    subgraph S5["⑤ Ledger & Reply"]
        J -- rejected --> M["🧾 Prepare Expense"]
        J -- auto-approved --> M
        L --> M
        M --> N["🐘 Upsert Postgres"]
        N --> O["💬 Confirm to Employee"]
    end

    subgraph S6["⑥ Monthly Finance Pack"]
        P["⏰ 1st of month 08:00"] --> Q["🐘 Fetch last month"]
        Q --> R["📄 CSV"] --> S["📊 HTML summary"] --> T["📧 Email Finance"]
    end
```

---

## Repository Structure

```
├── workflows/
│   └── expense_receipt_assistant.json   # Import this into n8n
├── db/
│   └── schema.sql                       # employees + expenses tables
├── .env.example                         # Credential & policy checklist
├── .gitignore
└── README.md
```

---

## Setup & n8n Import

**Quick start:** run `db/schema.sql`, register employees, import `workflows/expense_receipt_assistant.json` into n8n, attach the four credentials, edit `Config · Expense Policy`, then activate and send the bot a receipt photo.

<details>
<summary><b>Full setup, step by step</b></summary>

### Prerequisites

- n8n **1.90+** on a **public HTTPS URL** (Telegram webhooks require it)
- PostgreSQL 13+
- Telegram bot token from [@BotFather](https://t.me/BotFather)
- [OpenAI API key](https://platform.openai.com/api-keys) with access to a vision-capable model
- Gmail account for the monthly report

### Step 1: Database

```bash
psql "$DATABASE_URL" -f db/schema.sql
```

Register employees, mapping each person's Telegram user ID to their profile and manager:

```sql
INSERT INTO employees (full_name, email, department, cost_center, telegram_user_id, manager_telegram_chat_id)
VALUES ('Jane Doe', 'jane@yourcompany.com', 'Sales', 'CC-200', 123456789, 987654321);
```

> Tip: unregistered users who message the bot are told their Telegram ID, so they can send it to finance.

### Step 2: Import the workflow

1. In n8n, open **Workflows → Add workflow → ⋯ → Import from File**.
2. Select `workflows/expense_receipt_assistant.json`.

### Step 3: Credentials

| Credential name | n8n type | Used by |
|---|---|---|
| `Expense Assistant · Telegram Bot` | Telegram API | Trigger, replies, approvals |
| `Expense Assistant · OpenAI API` | OpenAI | Vision model |
| `Expense Assistant · Postgres` | Postgres | Employee lookup, ledger, report |
| `Expense Assistant · Gmail (Finance)` | Gmail OAuth2 | Monthly report |

### Step 4: Configure the policy

Edit **`Config · Expense Policy`**:

| Setting | Default | Purpose |
|---|---|---|
| `baseCurrency` | `USD` | Fallback when the receipt shows no currency |
| `autoApproveLimit` | `250` | At or above this, manager approval is required |
| `maxReceiptAgeDays` | `90` | Older receipts are rejected |
| `confidenceThreshold` | `0.8` | Below this, the expense is flagged for the manager |
| `categoryLimits` | JSON map | Per-category ceilings (Meals 75, Lodging 350, …) |
| `financeApproverChatId` | placeholder | Fallback approver when an employee has no manager |

Set the report recipient in **`Report · Email Finance Pack`**.

### Step 5: Activate

Toggle the workflow **Active**. n8n registers the Telegram webhook automatically. Send the bot a receipt photo to test.

</details>

### Customising

- **Slack / WhatsApp / MS Teams** instead of Telegram: swap the trigger and reply nodes. The policy engine doesn't depend on the channel.
- **Multi-currency:** add an FX-rate HTTP node before the policy engine and compare limits in base currency.
- **Payroll / ERP export:** add an HTTP node after the Postgres upsert to push approved expenses to Expensify, SAP Concur, Xero or your payroll provider.

---
## Limits

- **Duplicate memory is local to the n8n instance.** Expense keys (employee + merchant + date + total) are kept in n8n workflow static data: saved only for active (production) executions, capped at the last 20,000 keys, and not shared between instances.
- **Single currency.** Limits are compared to the receipt amount as printed; there is no FX conversion.
- **Confidence is self-reported by the model.** Low confidence only routes the expense to a manager; it is not a measured accuracy.
- **Telegram only, photos only.** Receipt images stay in Telegram; the database stores the `file_id`, not a copy.
- **Approvals expire.** A manager request left unanswered for 72 hours is recorded as `APPROVAL_TIMEOUT`.
- **Paid API.** Each receipt makes one OpenAI vision call on your own key.

## Document AI family

Three public repos on the same theme, getting a document from inbox to ledger:

- [enterprise-ai-invoice-automation](https://github.com/MuhammadRehanRasool/enterprise-ai-invoice-automation): supplier invoices: Gmail inbox → OCR → LLM extraction → finance controls → Slack approval → Google Sheets ledger (n8n)
- **ai-expense-receipt-assistant** (this repo): employee receipts: Telegram photo → vision LLM → policy engine → manager approval → PostgreSQL (n8n)
- [ReceiptLens-OCR-LLM](https://github.com/MuhammadRehanRasool/ReceiptLens-OCR-LLM): notebook experiment: open-weight OCR (PaddleOCR) + LLM (Zephyr-7B) → JSON, zero-shot

## Security & Privacy

- No secrets in the workflow JSON; credentials live in n8n's encrypted store.
- Only employees in the `employees` table can submit expenses.
- Receipt text is treated as untrusted input (prompt-injection hardening in the system prompt).
- Receipt photos stay in Telegram; only the `file_id` is stored. Add a Drive or S3 upload node if your retention policy requires copies.

## License

[MIT](LICENSE)
