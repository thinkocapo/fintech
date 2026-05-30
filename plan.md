# Net Worth Breakdown — Plan

A single-page tool (`index.html`) for breaking down total net worth into categorized line items, plus a separate calculator for stock options.

## 1. Net Worth Input

- A single input field at the top: **Total Net Worth** (in dollars).
- All percentage-to-dollar math in the table below derives from this value.

## 2. Line Items Table

A table with **10 rows by default**. Each row has the following columns:

| Column | Description |
|---|---|
| **Category** | Dropdown: `Bank Account`, `Mid-Term`, `Long-Term`. |
| **Notes** | Free-text annotation (e.g. "retirement", "mutual fund", "emergency fund"). |
| **% of Net Worth** | User enters a percentage (e.g. `30%`). |
| **Dollar Value** | Auto-computed: `(% / 100) × Total Net Worth`. Read-only. |

### Default row layout

The 10 rows are pre-seeded with suggested categories/notes so the user can fill them in quickly:

- **Rows 1–3** — Checking and Savings accounts (Category: `Bank Account`)
- **Rows 4–7** — Mutual Funds (Category: `Mid-Term`)
- **Rows 8–10** — IRA and 401k (Category: `Long-Term`)

The user can override the category and notes for any row.

### Totals row

At the bottom of the table, show:
- **Total % allocated** (sum of the `%` column) — flag in red if it exceeds 100%.
- **Total $ allocated** (sum of the `Dollar Value` column).

## 3. Stock Options (Separate Table)

A separate section below the main table for stock options:

- **Total # of options** — numeric input.
- **Strike price** — numeric input (per share).
- **Sale price** — numeric input (per share, what you expect to net on a secondary-market sale after exercising).
- **Computed payout** — `# of options × (Sale price − Strike price)`, displayed as a dollar amount.

Stock options are **not** included in the Net Worth total above — they're tracked separately as a potential future gain.

## 4. Footer

At the very bottom of the page, in small/muted text:

> crypto not shown

## Out of Scope

- Persistence (no localStorage / no backend) — values reset on reload.
- Crypto holdings.
- Historical tracking or charts over time.
