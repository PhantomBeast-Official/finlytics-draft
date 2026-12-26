# 04 — Accounting Engine and Algorithms

Status: `DRAFT`

This document is the rulebook for the accounting code in `packages/domain` and the accounting
module. Every number Finlytics shows must come from these rules.

## 1. Double-entry model

Every posted journal entry has two or more lines and must satisfy:

```text
sum(debit_minor) == sum(credit_minor) > 0
```

- Each line has exactly one positive side: debit or credit, never both, never neither.
- Debit increases assets and expenses. Credit increases liabilities, equity, and income.
- `normal_balance` on the account tells which side increases it.
- Account balance (displayed): `debit_total − credit_total` for debit-normal accounts;
  `credit_total − debit_total` for credit-normal accounts.
- Service checks balance inside one transaction; a scheduled integrity job re-checks posted
  entries daily and reports any imbalance.

## 2. Default chart of accounts (seeded per company)

Codes are four digits and grouped by leading digit. A company can add accounts; system accounts
used by automatic postings are marked `is_system` and cannot be deleted.

| Code | Name | Type | Normal | Used by |
|------|------|------|--------|---------|
| 1000 | Assets | asset | debit | Group |
| 1100 | Cash in Hand | asset | debit | Receipts, payments, expenses |
| 1110 | Bank Account | asset | debit | Bank transactions |
| 1120 | Accounts Receivable | asset | debit | Sales invoices, receipts (party tag) |
| 1130 | Inventory | asset | debit | Stock value |
| 1140 | Input Tax / Receivable Tax | asset | debit | Purchase VAT |
| 1200 | Fixed Assets | asset | debit | Asset purchases |
| 1290 | Accumulated Depreciation | asset | credit | Depreciation |
| 2000 | Liabilities | liability | credit | Group |
| 2100 | Accounts Payable | liability | credit | Vendor bills, payments (party tag) |
| 2110 | Output Tax Payable | liability | credit | Sales VAT |
| 2120 | Payroll Payable | liability | credit | Payroll runs |
| 2130 | Expense Payable | liability | credit | Accrued expenses |
| 2200 | Long-Term Loans | liability | credit | Loan records |
| 3000 | Equity | equity | credit | Group |
| 3100 | Owner's Capital | equity | credit | Opening balance |
| 3200 | Retained Earnings | equity | credit | Year-end close |
| 4000 | Income | income | credit | Group |
| 4100 | Sales Revenue | income | credit | Sales invoices |
| 4200 | Service Revenue | income | credit | Service invoices |
| 4900 | Other Income | income | credit | Manual entries |
| 5000 | Expenses | expense | debit | Group |
| 5100 | Cost of Goods Sold | expense | debit | Stock sales |
| 5200 | Rent Expense | expense | debit | Expenses |
| 5300 | Salary Expense | expense | debit | Payroll runs |
| 5400 | Utilities Expense | expense | debit | Expenses |
| 5800 | Inventory Adjustment | expense | debit | Stock adjustments |
| 5900 | Other Expenses | expense | debit | Manual entries |

## 3. Posting flow (one transaction)

1. Authenticate, resolve `company_id` and permissions.
2. Load the source document and check its status is `draft` (or not yet posted).
3. Resolve the fiscal year and period for the entry date; reject if the period is `closed` or `locked`.
4. Validate lines: at least two lines, each line has one positive side, postable accounts of this company, amounts non-negative.
5. Check `sum(debit) == sum(credit) > 0`.
6. Assign the document number with the row lock on `document_sequences`.
7. Insert `journal_entries` and `journal_lines`.
8. Update `account_period_balances` (or update snapshots) inside the same transaction.
9. Update the source document: status, `journal_entry_id`, posted fields.
10. Write the audit log row and the outbox event.
11. Commit. Any failure rolls back all steps together.

Idempotency: a partial unique index on `(company_id, source_type, source_id)` makes a second
posting of the same source impossible, even if two requests arrive at the same time. A
reversal is not a second posting of that source. It uses `journal_reversal` as its own source
(section 5).

## 4. Worked journal examples

**Sale on credit, BDT 10,000 + 15% VAT (BDT 1,500), customer owes BDT 11,500**

| Account | Debit | Credit |
|---------|-------|--------|
| 1120 Accounts Receivable (party = customer) | 11,500 | |
| 4100 Sales Revenue | | 10,000 |
| 2110 Output Tax Payable | | 1,500 |

If the sold item is stocked, a second entry or second pair of lines records COGS:
debit 5100 Cost of Goods Sold and credit 1130 Inventory at weighted average cost.

**Customer receipt BDT 11,500 into bank**

| Account | Debit | Credit |
|---------|-------|--------|
| 1110 Bank Account | 11,500 | |
| 1120 Accounts Receivable (party = customer) | | 11,500 |

Allocation rows link this receipt to the invoice; the invoice becomes `paid` when
`amount_paid_minor == total_minor`.

**Purchase of stock on credit, BDT 8,000 + 15% input VAT (BDT 1,200)**

| Account | Debit | Credit |
|---------|-------|--------|
| 1130 Inventory | 8,000 | |
| 1140 Input Tax / Receivable Tax | 1,200 | |
| 2100 Accounts Payable (party = vendor) | | 9,200 |

**Rent paid in cash BDT 5,000**

| Account | Debit | Credit |
|---------|-------|--------|
| 5200 Rent Expense | 5,000 | |
| 1100 Cash in Hand | | 5,000 |

**Sales return (credit note) BDT 2,000 + VAT 300**

Reverse the original proportion: debit 4100 Sales Revenue 2,000, debit 2110 Output Tax Payable 300,
credit 1120 Accounts Receivable 2,300. If stock comes back, reverse the COGS lines at the
original cost.

## 5. Reversal and void

- Void is allowed only before posting.
- A posted entry is corrected by one full reversal entry with opposite lines and a reason.
  A partial return is a new credit note or debit note with its own document and source, not
  a reversal.
- Reversal date must be in an open period; default is the original date if open, else the
  earliest open period.
- Both entries stay in the books forever. Reports show both.
- The reversal entry has `type = 'reversal'`, `reversal_of_entry_id` = original entry id,
  `source_type = 'journal_reversal'`, and `source_id` = original entry id. The original entry
  gets `reversed_by_entry_id` = reversal entry id.
- The unique index on `(company_id, source_type, source_id)` stays unchanged. The original
  `(source_type, source_id)` pair belongs to the first posting only and is never reused. A
  second reversal of the same entry hits the index and is rejected.

## 6. Fiscal year and period close

States: period `open` → `closed` → `locked`; fiscal year `open` → `closed`.

1. **Close period (month):** accountant checks trial balance and pending documents; closing
   blocks new postings in that period. Re-open is allowed by a user with the
   `accounting.period.reopen` permission and is audited.
2. **Lock period:** no re-open without platform admin and a note; used after statements are issued.
3. **Close fiscal year:**
   - all periods of the year are closed;
   - a closing journal entry zeroes all income and expense accounts into
     `3200 Retained Earnings` (or `3100 Owner's Capital` if configured);
   - an opening entry for the next year carries asset, liability, and equity balances forward;
   - year status becomes `closed`; next fiscal year is created if missing.
4. Profit of the current open year is shown in reports as "current year profit" until the close.

## 7. Financial statements

All statements read **posted** entries only.

**Trial balance** for a date range:

- For each postable account: `debit_total`, `credit_total`, and balance in normal direction.
- Filter: `entry_date BETWEEN from AND to` and `status = 'posted'`.
- Invariant: total debit = total credit.

**Income statement (Profit & Loss)** for a period:

- Revenue = sum of income account balances (credit − debit).
- Expenses = sum of expense account balances (debit − credit).
- Gross profit = revenue from sales − COGS; operating profit = gross profit − operating expenses;
  net profit = operating profit + other income − other expenses.

**Balance sheet** as of a date:

- Assets = sum of asset balances; Liabilities = sum of liability balances;
  Equity = sum of equity balances + current year profit.
- Invariant: `assets == liabilities + equity`. Any difference is a defect and must fail the report.

**Cash flow statement (indirect, phase later):**

- Start with net profit.
- Add non-cash expenses (depreciation).
- Adjust changes in working capital accounts (receivables, payables, inventory, prepayments).
- Show investing (fixed asset purchases) and financing (loans, capital) movements.
- Accounts carry `cash_flow_category` metadata so classification is data, not code.

## 8. Solvency and performance ratios

All ratios are computed from period or as-of-date statement lines. Division by zero returns
`null` with a reason code, never an error or infinity.

| Ratio | Formula | Meaning |
|-------|---------|---------|
| Working capital | Current assets − Current liabilities | Short-term cushion in money |
| Current ratio | Current assets / Current liabilities | Ability to pay short-term bills |
| Quick ratio | (Current assets − Inventory − Prepayments) / Current liabilities | Ability to pay without selling stock |
| Cash ratio | (Cash + Bank) / Current liabilities | Strictest short-term test |
| Debt ratio | Total liabilities / Total assets | Share of assets funded by debt |
| Debt-to-equity | Total liabilities / Total equity | Leverage against owners |
| Equity ratio | Total equity / Total assets | Owner-funded share |
| Interest coverage | EBIT / Interest expense | Ability to service interest |
| Net profit margin | Net profit / Revenue | Profit per unit of sales |
| Return on assets | Net profit / Average total assets | Asset efficiency |
| Return on equity | Net profit / Average equity | Return for owners |
| Receivable days (DSO) | Average receivables / Revenue × days | Collection speed |
| Payable days (DPO) | Average payables / Purchases × days | Payment speed |
| Inventory days (DIO) | Average inventory / COGS × days | Stock holding time |
| Debt service coverage | (Net profit + Depreciation + Interest) / (Principal + Interest due) | Loan repayment capacity |

Account subtype (`current_asset`, `fixed_asset`, `current_liability`, `long_term_liability`,
`cash`, `bank`, `inventory`, `receivable`, `payable`) drives the ratios. Issued statements are
saved as immutable snapshots so an old report always shows the same numbers.

## 9. Inventory valuation (weighted average cost)

Per `(company, warehouse, item)` row in `stock_balances`.

**Stock in** (quantity `q`, total cost `c`, cost includes purchase price + landed costs, excludes recoverable input tax):

```text
new_value = old_value + c
new_qty   = old_qty + q
avg_cost  = round_half_up(new_value / new_qty)   // stored in minor units
value     = old_value + c                         // keeps total exact
```

**Stock out** (quantity `q`):

```text
total_cost = q × avg_cost       // exact integer product
new_qty    = old_qty − q
new_value  = old_value − total_cost
```

- If `new_qty == 0`, value becomes 0 and avg cost resets to 0.
- Selling stock posts COGS at `total_cost` and writes a negative `stock_movements` row.
- Negative stock is blocked by default (configurable per company); the error names the item,
  warehouse, and shortage.
- Transfer between warehouses writes two movements linked by `transfer_group_id`: out at the
  source average cost, in at the same total cost.
- Stock adjustments write a movement and a journal entry against `5800 Inventory Adjustment`.
- Invariant: `quantity_on_hand == sum(stock_movements.quantity_delta)` and
  `value_minor == sum(stock_movements.total_cost_minor)`; a daily check verifies both.

Worked example:

1. Buy 10 units for 1,000 → qty 10, avg 100, value 1,000.
2. Buy 10 units for 1,200 → qty 20, value 2,200, avg 110.
3. Sell 5 units → COGS 550, qty 15, value 1,650.

## 10. Tax and discount math

Taxable amount = `gross − discount` (line level).

- **Exclusive tax:** `tax = round_half_up(taxable × rate_bp / 10000)`; total = taxable + tax.
- **Inclusive tax:** `tax = round_half_up(taxable × rate_bp / (10000 + rate_bp))`;
  total = taxable; net = taxable − tax.
- Discount can be a percent or an amount; both resolve to a rounded `discount_minor` before tax.
- VAT collected on sales goes to `2110 Output Tax Payable`; VAT paid on purchases goes to
  `1140 Input Tax / Receivable Tax`.
  Net tax payable = output − input, computed per tax return period.

## 11. Payroll (Phase 6 outline)

1. Basic salary, allowances, and deductions come from the employee's salary structure.
2. Attendance and approved unpaid leave adjust payable days.
3. Tax and contribution rules use the same basis-point engine.
4. A payroll run creates payslips and one journal entry: debit `5300 Salary Expense`, credit
   `2120 Payroll Payable` (and tax/contribution payable accounts).
5. Paying salaries debits `2120 Payroll Payable` and credits `1110 Bank Account` or
   `1100 Cash in Hand`.
6. A run is immutable after posting; corrections use an adjustment run.

## 12. Document generation and verification

- Template version is chosen when rendering; the stored document records template version.
- PDF file hash `sha256` and a public `verify_code` (random, non-guessable) let an outsider
  confirm the document number, company, date, and total through a verification page.
- Rendered file key: `companies/{company_id}/documents/{document_id}/v{version}.pdf`.
- Documents are rendered only from posted data. A draft document can be previewed as a
  watermark "DRAFT" PDF.
- Tampering detection: re-hash the file and compare with the stored `sha256`.
