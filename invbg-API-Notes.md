# inv.bg API Notes

Quirks of the inv.bg APIv3 discovered during live development. The official spec lives at `https://api.inv.bg/v3/swagger/en.yaml` (rendered at [api.inv.bg/docs/en](https://api.inv.bg/docs/en)); path definitions `$ref` into sub-files under `/v3/swagger/en/`.

## Basics

- Base URL: `https://api.inv.bg/v3`
- Auth: `Authorization: Bearer <JWT>` on every request. The raw token without the `Bearer ` prefix is rejected (401).
- Max `per_page` is **1000**; listings return `next_page` / `prev_page` URLs.
- Deletes return **204 No Content**; so does PATCH.

## The API is stricter than its spec

Fields the spec marks optional but the API requires:

| Endpoint | Actually required |
|----------|-------------------|
| `POST /clients` | `mol`, `is_reg_vat` |
| `POST /invoices` | document-level `vat` object (`{"percent": 20}`) |
| `POST /payments`, `/payments/batch` | `details` naming the destination — `{"bank_account_id": N}` or `{"cashbox_id": N}` |
| `POST /payments/batch` | the `invoices` key must exist even when empty |

## Missing / XLSX-only endpoints

- **`/reports/*` return XLSX binaries only** (the `Accept` header must be a spreadsheet MIME type). There is no JSON variant — any JSON reporting has to be computed from `/invoices` data.
- **No periodic-invoice template endpoint.** The native "периодични фактури" feature is invisible to APIv3 except through the `issued_from_periodic_invoice=1` filter on `/invoices`; templates must be reconstructed from the documents they issued.

## Data-quality traps

- List responses' `balance_paid` / `balance_due` can **contradict `status`** — e.g. `status: "paid"` with a non-zero `balance_due`. Treat `status` as authoritative for paid/unpaid classification.
- Documents can be marked paid **without any payment record** (`payments: []` on the detail, empty `/invoices/{id}/history`). Payment-timing analytics legitimately return null in that case.
- Cyrillic text everywhere — responses are UTF-8 JSON with escaped sequences.

## Useful lesser-known endpoints

| Endpoint | What it does |
|----------|--------------|
| `GET /utils/commercial-register?bulstat=…` or `?name=…` | Bulgarian commercial register lookup (official name, EIK, VAT, MOL, address) |
| `GET /utils/check-vat/{vat}` | VIES VAT number validation |
| `POST /links/share` | Shareable document links; optional `recipient` (email/phone) makes inv.bg deliver it; `valid_until` max 30 days ahead |
| `PATCH /invoices/{id}` with `{"status": "paid"}` | Flips payment status without creating a payment |
| `GET /invoices/free-number` | Next free document number |
| `GET /cashboxes` | Cashbox IDs needed for cash payments |

## Plan limits

Some operations fail with plan-limit errors regardless of correct input — e.g. `POST /clients` returns 400 with "client count limit reached for your tariff plan" on lower tiers. Surface these messages to the user; they're account issues, not bugs.
