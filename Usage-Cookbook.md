# Usage Cookbook

Real prompts to type into Claude once the connector is attached, and what happens under the hood.

## Everyday questions

| Prompt | Tools fired |
|--------|-------------|
| "List my clients named Paros" | `invbg_list_clients` (name filter) |
| "Show all invoices from the last 90 days" | `invbg_get_invoices_for_period` (`days_back: 90`) |
| "What's inside invoice 2702?" | `invbg_get_invoice_items` |
| "All unpaid invoices of МОРЕ 2020" | `invbg_list_clients` → `invbg_list_invoices` (`client_id`, `status: [unpaid]`) |
| "Give me a PDF of invoice 1603" | `invbg_get_invoice_pdf_link` — returns a clickable l.inv.bg link |
| "Who created the most invoices this year?" | `invbg_report_turnover` (`dimension: creator`) |

## Money questions

| Prompt | Tools fired |
|--------|-------------|
| "Top 10 clients by revenue this year" | `invbg_report_turnover` (`dimension: client`) |
| "How does this month compare to last month?" | `invbg_compare_periods` (`mode: mom`) |
| "Which clients did we lose vs last year?" | `invbg_compare_periods` (`mode: yoy`) — see `clients.lost` |
| "Best-selling services last quarter" | `invbg_report_item_turnover` |
| "Monthly VAT figures for the accountant" | `invbg_report_vat_summary` |
| "How much money is overdue, and from whom?" | `invbg_report_receivables_aging` |
| "How much should we expect next month?" | `invbg_cashflow_forecast` |

## Recurring billing

| Prompt | Tools fired |
|--------|-------------|
| "Which recurring clients skipped a month?" | `invbg_detect_recurring` — check `months_missing` |
| "Is anyone's monthly amount shrinking?" | `invbg_detect_recurring` — `trend: decreased` |
| "What periodic invoice templates are active?" | `invbg_list_recurring_templates` |
| "What kind of client is Greenmall?" | `invbg_client_health` (`name: "GREENMALL"`) |

## Collections workflow

> "Prepare payment reminders for everyone more than 30 days overdue."

1. `invbg_dunning_list` (`min_days_overdue: 30`) — per client: overdue total, oldest days, invoice list, **one shareable PDF link**.
2. Claude drafts the reminder emails, pasting each client's link.
3. Optionally: "send invoice 2650 to client@example.com" → `invbg_send_document`.
4. When money arrives: "mark invoice 2650 paid" → `invbg_mark_invoice_paid`, or "record a 558 EUR bank payment to fibank for invoice 2650" → `invbg_list_bank_accounts` + `invbg_record_payment` with an allocation.

## Creating documents

> "Draft a proforma for МОРЕ 2020: 10 hours consulting at 80 EUR."

1. `invbg_list_clients` resolves the client ID.
2. `invbg_create_invoice_draft` (`type: prof`, items, `payment_currency: EUR`).
3. The result is a **draft** — it appears in inv.bg for review; issuing is always a human action in the UI.

> "Add Нова Фирма ЕООД as a client, EIK 123456789."

1. `invbg_lookup_company` (`bulstat: 123456789`) pulls the registry record.
2. `invbg_create_client` with the official name, MOL and address.

## Tips

- Analytics tools share a 5-minute cache — asking several money questions in a row is fast after the first.
- Everything except the five write tools is read-only; exploring is safe.
- Amount fields follow the document currency; totals are always broken out per currency, never mixed.
