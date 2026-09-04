# Tool Reference

All 29 tools, grouped. Parameter defaults are shown in parentheses. All list-style tools support `page` / `per_page` (max 1000) unless noted.

---

## Clients

### `invbg_list_clients`
Lists clients with filters: `name`, `search` (free text), `bulstat` (EIK), `vat_number`, `egn`, `is_person` (true = individual). Returns totals plus client records with their IDs — the ID feeds every client-scoped tool below.

### `invbg_get_client`
One client by `id` — full record.

### `invbg_create_client` *(write)*
Adds a client: `name` (required), `is_person` (false), `bulstat`, `vat_number`, `is_reg_vat`, `egn`, `town`, `address`, `mol`, `country`. The API requires `mol` and `is_reg_vat` even though its spec doesn't — the tool auto-fills them (`mol` = name, `is_reg_vat` = false).

### `invbg_lookup_company`
Bulgarian commercial register (Търговски регистър) lookup by `bulstat` **or** `name`. Returns the official name, EIK, VAT number, MOL and address — use it to fill `invbg_create_client` with registry-accurate data.

### `invbg_client_health`
The "what kind of client is X?" card. Takes `client_id` or `name` (looked up, errors helpfully on multiple matches). Returns: yearly turnover per currency, first/last invoice, outstanding balance, unpaid count, average days-to-pay computed from payment records of recent paid documents, a payment-behavior label, and recurring-billing status (typical amount/day, trend, missing months).

---

## Invoices — reading

### `invbg_list_invoices`
Raw document listing with the API's own filters: `client_id`, `client_name` (wildcards `%`/`_`), `status[]` (paid / unpaid / partially-paid), `type[]` (`dan` tax invoice, `prof` proforma, `deb` debit note, `cred` credit note, `protocol`, `custom`), `number`, `date_from`/`date_to`, `search`.

### `invbg_get_invoices_for_period`
The bulk fetch: **all** documents for a period in one call, auto-paginating. `days_back` (90) or explicit `date_from`/`date_to`; optional `client_id`, `status[]`, `type[]`. Returns compact summaries (id, number, type, date, client, creator, total, currency, status, balance).

### `invbg_get_invoice`
Full document by `id`: issuer, recipient, amounts, VAT, payment info, **line items**, linked payments.

### `invbg_get_invoice_items`
Only the line items of a document (name, quantity, unit, price, VAT, totals) plus currency and grand total — lighter than the full document.

### `invbg_list_comments`
Comments left on documents; filter one document with `entity_id`.

---

## Invoices — documents out

### `invbg_get_invoice_pdf_link`
Creates a shareable `l.inv.bg` link for one or more documents (`ids[]`). The viewer downloads PDFs without logging in. `language` (BG/EN/DE), `valid_days` (30, max 30).

### `invbg_send_document` *(write)*
Same share mechanism but **delivered by inv.bg to a recipient**: `recipient` takes an email address or phone number. `show_accept_buttons` (false) adds accept/reject buttons for documents needing client confirmation.

---

## Invoices — writing

### `invbg_create_invoice_draft` *(write)*
Creates a **draft only** (`is_draft: 1` is forced) — a human reviews and issues it in the inv.bg UI. Reference an existing client with `client_id` (preferred) or pass `to_name` (inv.bg matches or creates the client). `items[]` need `name`, `price`, `quantity` (1), `quantity_unit` (бр.), optional `vat_percent`. Document-level `vat_percent` (20) is required by the API. Optional: `type` (dan), `payment_currency`, `payment_method`, `date_mature`, `notes`.

### `invbg_mark_invoice_paid` *(write)*
Flips a document's `status` to `paid` (or back to `unpaid`) via PATCH — **no payment record is created**. Matches a workflow where documents are flagged paid manually. Use `invbg_record_payment` when the money movement itself should be tracked.

### `invbg_record_payment` *(write)*
Records a real payment through `/payments/batch`: `amount`, `currency`, `currency_rate` (1, rate to BGN), `payment_processor` (bank / cash / paypal / epay). The API demands a destination: `bank_account_id` for bank/paypal/epay (see `invbg_list_bank_accounts`) or `cashbox_id` for cash. Optional `invoice_allocations[]` (`invoice_id` + `amount`) — **allocation is what marks a document paid**.

---

## Payments, catalog, bank, firm

### `invbg_list_payments`
Payments with `expense` (0 income / 1 expense), `contragent_id`, `search`. Shows amount, date, processor, how much is allocated.

### `invbg_list_items`
The item/service catalog (name, price, unit); `search`, `tag_name`.

### `invbg_list_bank_accounts`
Bank accounts: alias, bank, IBAN, BIC, currency, default flag.

### `invbg_list_bank_transactions`
Imported bank transactions (empty if bank feeds aren't used).

### `invbg_get_firm_info`
Firm profile (name, EIK, VAT registration, address, MOL) + the **next free invoice number**.

---

## Recurring billing

### `invbg_detect_recurring`
Heuristic detection of clients billed on a cadence. Groups documents by client+currency over `months_back` (12); keeps clients present in ≥ `min_months` (4) distinct months. Per client: typical amount (median) with a stability flag (`amount_tolerance`, ±5%), typical billing day (`day_tolerance`, ±5 days), **months_missing** (skipped months — the churn alarm), last invoice, unpaid count/total, distinct creators, and a trend: `increased` / `decreased` / `stable` / `stopped`. Sorted by unpaid total then recurrence strength.

### `invbg_list_recurring_templates`
inv.bg's periodic-invoice templates, **derived** from documents flagged `issued_from_periodic_invoice` (the APIv3 exposes no template endpoint). Per client+currency: median amount, interval (weekly → yearly), last and estimated next issue date, and an `active` flag (inactive after ~1.7 intervals of silence).

---

## Reports & analytics (computed)

inv.bg's own `/reports/*` endpoints return XLSX binaries only, so these are computed from document data. Results are cached 5 minutes.

### `invbg_report_turnover`
Turnover grouped by `dimension`: `client`, `creator` (which user issued how much), or time (`day` / `week` / `month` / `year`). Per group and currency: document count, total, paid, outstanding. Credit notes subtract. Window: `months_back` (12) or `date_from`/`date_to`; optional `client_id`, `limit` (50).

### `invbg_report_receivables_aging`
The collections alarm. Every unpaid/partially-paid document bucketed by days overdue — `not_due`, `1-30`, `31-60`, `61-90`, `90+` — counted from the due date (issue date when none). Grouped per client with a per-invoice breakdown (`include_invoices`, true) plus grand totals per currency.

### `invbg_report_item_turnover`
Which items/services sold how much: quantity, revenue, document count per item and currency, aggregated from line items. Fetches each document individually (parallel batches), so the period is capped at **300 documents** — narrow the range or filter by `client_id` if exceeded. `months_back` (3).

### `invbg_report_vat_summary`
Tax-return helper: monthly taxable base, VAT amount and gross total per currency. Excludes proformas and drafts; subtracts credit notes. `months_back` (12).

### `invbg_compare_periods`
Period-over-period movement. `mode`: `mom` (this month-to-date vs the same days last month), `yoy` (year-to-date vs the same span last year), or `custom` with four explicit dates. Returns totals per currency for both periods plus per-client classification: **new**, **grown** (>+5%), **shrunk**, **lost**, stable count.

### `invbg_cashflow_forecast`
Combines recurring detection with aging: expected monthly income per currency from active recurring clients (their typical amounts), the list of those clients with billing day and trend, and the **overdue collections backlog** — money already earned but uncollected. `months_ahead` (3).

### `invbg_dunning_list`
The payment-reminder package. For each client with overdue documents (worst first, `max_clients` 10, `min_days_overdue` 1): overdue total, oldest overdue days, the invoice list, and **one shareable PDF link covering all their overdue documents** — ready to paste into a reminder email.
