# POSLife: Database Design, Cash Block

| Item | Value |
|---|---|
| Project | POSLife, point of sale for a hardware store in Mexico |
| Document | Database design, Section 2, block 6: Cash |
| Version | 1.0 |
| Status | Approved and frozen. Baseline for the Cash scripts and the later blocks |
| Date | Created 2026-12-09, approved 2026-12-10 |
| Baseline | POSLife-Requirements.md v1.3 (with the amendments of section 7), and the frozen Foundation, Catalog, Inventory, Customers and Sales design documents (v1.0) |
| Level of detail | Tables and key columns. SQL scripts come after the design is approved |

## 1. Scope and decisions

The Cash block holds the cash sessions of the registers, the cash that enters or leaves a drawer, the safe, the petty cash fund, the counts, the X and Z cuts and the daily closing with the bank deposit. It lives in the `cash` schema and follows the conventions of the Foundation document and the lookup rule of the Catalog document. Pesos only.

| Decision | Applied as |
|---|---|
| Business date | A session belongs to the day it was opened, even if it closes after midnight. Its movements and cuts carry the same business date |
| Expected cash | Calculated at cut time from the source tables, and stored in the cut record. Cash sales are not copied into a cash ledger |
| Safe | One safe for the store, with a ledger and a stored balance. The `safe` table allows more safes later |
| Ledgers | Cash movements, safe entries, petty cash movements, counts, cuts and closings are immutable. Corrections are reversing entries with authorization |
| Stored balances | The safe and the petty cash fund keep a stored balance next to their ledger, updated in the same transaction with a row lock, as in the Customers block |
| Blind count | The cashier counts first. The expected amount is calculated and shown only after the count is saved |
| Closed sessions | Never reopened. Corrections go through a supervisor, with an audit trail |

**Approved options and where they live**

| # | Option | Phase | Tables |
|---|---|---|---|
| 1 | Cash session, handover, closed sessions never reopen | P1 | `cash_session`, `cash_session_status` |
| 2 | Withdrawals and expenses with employee limits | P1 | `cash_movement`, existing `user_limit` |
| 3 | Deposits of extra change | P1 | `cash_movement` |
| 4 | Safe drops and drawer limit alert | P1 | `cash_movement`, `safe_ledger_entry`, `terminal_cash_policy` |
| 5 | Cash from other blocks (refunds, payments on account) | P1 | Read from the source tables (section 3) |
| 6 | "No sale" openings | P1 | `no_sale_log` |
| 7 | Cash supplier payments | P1 | `cash_movement.supplier_payment_id`, `petty_cash_movement` |
| 8 | Petty cash fund | P1 | `petty_cash_fund`, `petty_cash_movement`, `petty_cash_movement_type` |
| 9 | X and Z cuts, blind count by denomination | P1 | `cash_cut`, `cut_type`, `cash_count`, `cash_count_line`, `cash_count_context` |
| 10 | Cut totals | P1 | `cash_cut`, `cash_cut_payment_total` |
| 11 | Difference history per cashier | P1 | View in the Reporting block |
| 12 | End of day, bank deposit | P1 | `daily_closing`, `daily_closing_payment_total`, `bank_deposit` |
| 13 | Stored copies of cuts and closings | P1 | `stored_document`, `document_print_log` (existing) |
| 14 | Card batch reconciliation | P2 | `card_batch`, `card_batch_status` |
| 15 | Business date | P1 | `business_date` columns |
| 16 | Safe ledger and count | P1 | `safe`, `safe_ledger_entry`, `safe_entry_type` |
| 17 | Immutable movements | P1 | Triggers |
| 18 | Suggested opening amount | P1 | `cash_session.suggested_opening_amount` |
| 19 | Recount before closing | P1 | `cash_count.attempt_number`, `is_final` |
| 20 | Alerts | P1 | Alert definitions, jobs |
| 21 | Bank accounts and deposit reference | P1 | `bank_account`, `bank_deposit` |
| 22 | Expense receipt scan | P2 | Existing attachment tables |
| 23 | Difference follow-up | P2 | `cash_difference_followup`, `followup_status` |
| 24 | Opening count mismatch alert | P1 | `cash_session.opening_difference_amount`, alert |
| 25 | Forced closing of a forgotten session | P1 | `cash_session.is_forced_close` and related columns |
| 26 | Day lock after the daily closing | P1 | `daily_closing`, triggers |
| 27 | Spot count by a supervisor | P2 | `cash_spot_count` |
| 28 | Standard float and safe-to-drawer transfers | P1 | `terminal_cash_policy`, `cash_movement`, `safe_ledger_entry` |
| 29 | Counterfeit or damaged bill record | P1 structure, P2 use | `cash_movement` (type Cash loss) |
| 30 | Final safe drop at the Z cut (added in the final review) | P1 | `cash_cut.final_safe_drop_cash_movement_id` |
| 31 | Count interval and overdue alert for the safe and the petty cash fund (added in the final review) | P1 | Setting, alert definition |

## 2. Tables

### 2.1 Catalogs

| Table | Content | Key columns |
|---|---|---|
| `cash_session_status` | Open, Closed | `code`, `name` |
| `cash_movement_type` | Withdrawal, Expense, Deposit, Safe drop, Transfer from safe, Supplier payment (cash), Cash loss | `code`, `name`, `direction` (into or out of the drawer), `document_type_id`, `uses_employee_limit`, `touches_safe` |
| `cut_type` | X partial cut, Z final cut | `code`, `name`, `closes_session` |
| `cash_count_context` | Opening, X cut, Z cut, Spot count, Petty cash, Safe | `code`, `name` |
| `safe_entry_type` | Drop from a register, Transfer to a register, Bank deposit, Funding of petty cash, Count adjustment, Reversal | `code`, `name`, `sign` |
| `petty_cash_movement_type` | Funding, Replenishment, Expense, Supplier payment, Count adjustment | `code`, `name`, `direction` |
| `bank_account` | Bank accounts used for deposits | `bank_name`, `account_alias`, `account_last_four`, `is_active` |

Rows added to existing Foundation catalogs (data only): document types `CASH_SESSION`, `WITHDRAWAL_RECEIPT`, `EXPENSE_RECEIPT`, `DEPOSIT`, `SAFE_DROP`, `X_CUT`, `Z_CUT`, `PETTY_CASH_MOVEMENT`, `DAILY_CLOSING` (chapter 18) and `CASH_LOSS_RECORD` (new, section 7); reason types for no sale, cash difference and forced closing; limit type for expense amount; authorization types for withdrawal above the limit, cash difference, forced closing, cash correction and correction after the daily closing.

`bank_account` stores the bank, an alias and the last four digits only. The full account number is never kept in the database.

### 2.2 Sessions

| Table | Purpose | Key columns |
|---|---|---|
| `cash_session` | One shift of a cashier on a register | `cash_session_id`, `branch_id`, `session_number` (global sequence), `terminal_id`, `cashier_user_id`, `business_date`, `opened_at`, `opening_amount`, `opening_count_id`, `suggested_opening_amount`, `opening_difference_amount`, `previous_cash_session_id`, `cash_session_status_id`, `closed_at`, `closed_by`, `closing_float_amount`, `is_forced_close`, `forced_close_reason_id`, `forced_close_authorization_record_id` |

- **Business date:** the day the session was opened, in the store time zone from the Foundation settings.
- **One open session** per register and per cashier, enforced by two partial unique indexes on rows with `closed_at` null.
- **Opening:** the cashier counts the drawer and confirms the opening count, saved as a count with the context Opening (`opening_count_id`). The system proposes the float the previous session on that register left (`suggested_opening_amount`, extra 18). When the confirmed amount is different, `opening_difference_amount` holds the gap and an alert goes to the supervisor (extra 24).
- **Shift handover:** the first cashier closes the session and the next one opens a new session on the same register. `previous_cash_session_id` links them.
- **Closing:** done by the Z cut (section 2.6). `closing_float_amount` is the amount left in the drawer for the next session.
- **Forced closing (extra 25):** when a cashier leaves without closing, a supervisor closes the session. The supervisor enters the count, gives a reason and authorizes. The session is flagged with `is_forced_close`, and the Z cut records who did it.
- **A closed session is never reopened.** A trigger rejects any update after closing. A correction is a reversing or correcting entry in `cash_movement` (flagged `is_correction`, with the authorization of a supervisor), which the cut reports show next to the original figures.

### 2.3 Cash movements

| Table | Purpose | Key columns |
|---|---|---|
| `cash_movement` | Cash entering or leaving a drawer, except sales, refunds and payments on account, which are read from their own tables | `cash_movement_id`, `branch_id`, `cash_movement_type_id`, `cash_session_id`, `business_date`, `occurred_at`, `document_type_id`, `document_number`, `amount` (always positive), `expense_category_id`, `reason_id`, `note`, `receipt_reference`, `supplier_payment_id`, `safe_ledger_entry_id`, `authorization_record_id`, `is_correction`, `reverses_cash_movement_id`, `terminal_id`, `created_by` |

- **Direction** comes from the movement type, so the amount is always positive and a reversal is a new row pointing to the original.
- **Withdrawals and expenses:** the permission matrix decides which employees can make them, and the withdrawal limit (and the new expense limit) of the Foundation `user_limit` table sets the maximum. Above the limit a supervisor authorizes, stored in `authorization_record_id`. Expenses carry a category, a note and a receipt reference. A scan of the receipt can be attached later through the attachment tables (P2).
- **Deposit** of extra change into the drawer. **Transfer from safe** is a deposit whose change comes from the safe, and it writes a safe ledger entry.
- **Safe drop:** the amount leaves the drawer and enters the safe, with a safe ledger entry in the same transaction.
- **Supplier payment in cash** from a register creates this movement, linked to the supplier payment of the Purchases block. It follows the same limits and authorizations as a withdrawal (chapter 12.5). The movement takes its number from the supplier payment, so it has no number of its own.
- **Cash loss (extra 29):** a counterfeit or damaged bill found, with a reason and an attached evidence. It is a loss, kept apart from counting differences. A loss record has its own number (`CASH_LOSS_RECORD`). The screens come in Phase 2.
- **Immutable:** a trigger rejects update and delete.
- **Day lock:** see section 2.9.

| Table | Purpose | Key columns |
|---|---|---|
| `no_sale_log` | Drawer openings without a sale (chapter 8.2) | `no_sale_log_id`, `cash_session_id`, `terminal_id`, `user_id`, `reason_id`, `note`, `opened_at` |
| `terminal_cash_policy` | Cash settings per register | `terminal_id`, `drawer_limit_amount`, `standard_float_amount` |

- A "no sale" opening needs a reason and is logged. An alert reports an unusual number of openings by cashier.
- The drawer limit triggers the safe drop alert. The standard float is the amount a session normally starts with (extra 28).

### 2.4 Counts by denomination

| Table | Purpose | Key columns |
|---|---|---|
| `cash_count` | One count of cash | `cash_count_id`, `branch_id`, `cash_count_context_id`, `cash_session_id`, `petty_cash_fund_id`, `safe_id`, `attempt_number`, `is_final`, `counted_by`, `counted_at`, `total_counted_amount` |
| `cash_count_line` | Quantity of each denomination | `cash_count_id`, `denomination_id`, `quantity`, `line_amount` |

- The denominations come from the Foundation catalog, which is configurable.
- A count belongs to exactly one of a session, a petty cash fund or a safe (check constraint).
- **Recount (extra 19):** when the difference is above the threshold, the cashier can count again. Every attempt is kept, with its `attempt_number`, and the last one marked `is_final` is the one the cut uses.
- A count is never edited. It is the record of what the cashier counted before seeing the expected amount.

### 2.5 Safe and bank

| Table | Purpose | Key columns |
|---|---|---|
| `safe` | The store's safe (one row now) | `safe_id`, `name`, `balance_amount`, `row_version`, `is_active` |
| `safe_ledger_entry` | Ledger of the safe | `safe_ledger_entry_id`, `branch_id`, `safe_id`, `safe_entry_type_id`, `business_date`, `amount` (signed), `balance_after_amount`, `cash_movement_id`, `petty_cash_movement_id`, `bank_deposit_id`, `authorization_record_id`, `reverses_safe_ledger_entry_id`, `created_at`, `created_by` |
| `bank_deposit` | Bank deposit recorded at the end of the day | `bank_deposit_id`, `branch_id`, `business_date`, `bank_account_id`, `amount`, `deposit_slip_number`, `deposited_at`, `deposited_by`, `daily_closing_id`, `safe_ledger_entry_id`, `note` |

- The safe balance is locked, updated and written with the entry in one transaction, and it cannot go below zero (check constraint). The ledger is immutable.
- The safe has its own count (context Safe), and a difference becomes a Count adjustment entry with the authorization of a supervisor.
- A bank deposit takes its money out of the safe through a ledger entry, so the deposit and the safe always agree.
- A setting holds the interval between counts of the safe and of the petty cash fund (for example weekly). An alert reports a count that is overdue.

### 2.6 Cuts

| Table | Purpose | Key columns |
|---|---|---|
| `cash_cut` | X partial cut or Z final cut | `cash_cut_id`, `branch_id`, `document_type_id`, `cut_number` (global sequence), `cut_type_id`, `is_final_cut`, `cash_session_id`, `business_date`, `cut_at`, `cut_by`, amounts below, `cash_count_id`, `counted_amount`, `difference_amount`, `difference_threshold_amount`, `difference_note`, `authorization_record_id`, `closing_float_amount`, `final_safe_drop_cash_movement_id`, `backup_job_run_id`, `is_backup_failed`, `stored_document_id` |
| `cash_cut_payment_total` | Totals by payment method | `cash_cut_id`, `payment_method_id`, `sales_amount`, `returns_amount`, `payments_on_account_amount`, `transaction_count` |

**Amounts stored in the cut (the expected cash calculation, section 3)**

`opening_amount`, `cash_sales_amount`, `payments_on_account_amount`, `customer_deposits_amount` (defined with the Quotes and orders block, zero until then), `cash_refunds_amount`, `deposits_amount`, `safe_transfers_in_amount`, `withdrawals_amount`, `expenses_amount`, `safe_drops_amount`, `supplier_payments_amount`, `cash_losses_amount`, `corrections_amount`, `expected_cash_amount`.

**Information columns (chapter 8.4):** `rounding_adjustment_amount`, `returns_amount`, `cancellations_count`, `cancellations_amount`, `discounts_amount`.

- **Blind count:** the cut is created after the final count of the session is saved. The screen calculates the expected amount only then and shows it with the difference.
- **Threshold:** a difference above the configured threshold needs a note and the authorization of a supervisor. The threshold is copied into the cut, so history does not change when the setting changes.
- **X cut:** can be repeated during a session and does not close it.
- **Z cut:** at most one per session (partial unique index on `is_final_cut`). It closes the session and stores `closing_float_amount`.
- **Final safe drop:** at the Z cut, the cash counted minus the float left in the drawer moves to the safe in the same transaction, as a Safe drop movement with its own number and a safe ledger entry, linked from `final_safe_drop_cash_movement_id`. The safe receives the cash really counted, and any difference stays in the cut. A zero amount creates no drop. A forced closing does the same, using the count entered by the supervisor.
- **Backup:** a backup runs before every final cut (chapter 8.5), and `backup_job_run_id` points to its run in the jobs center. A failed backup never stops the cut: it proceeds, `is_backup_failed` is set and an alert goes to the administrator.
- **Stored copy:** the printed cut is saved with `stored_document`, so the exact original can be reprinted. Reprints are marked COPY in `document_print_log`.
- **Difference history per cashier (option 11):** a view over `cash_cut` (and over spot counts in Phase 2) shows overages and shortages over time.
- Immutable. A cut is never edited. A correction is a correcting movement.

### 2.7 Petty cash

| Table | Purpose | Key columns |
|---|---|---|
| `petty_cash_fund` | The store fund (one row now) | `petty_cash_fund_id`, `name`, `balance_amount`, `row_version`, `is_active` |
| `petty_cash_movement` | Ledger of the fund (document) | `petty_cash_movement_id`, `branch_id`, `petty_cash_fund_id`, `petty_cash_movement_type_id`, `movement_number` (global sequence), `business_date`, `amount` (always positive), `balance_after_amount`, `expense_category_id`, `note`, `receipt_reference`, `supplier_payment_id`, `safe_ledger_entry_id`, `authorization_record_id`, `reverses_petty_cash_movement_id`, `created_at`, `created_by` |

- Expenses are charged to the fund with category and receipt. A payment to a supplier from the fund creates the movement and follows the employee limits and authorizations of chapter 8, as chapter 12.5 requires.
- Funding and replenishment are recorded movements. When the money comes from the safe, the movement is linked to a safe ledger entry. When it comes from outside the system, for example a bank withdrawal, it is recorded without a link.
- The fund has its own count (context Petty cash). A difference becomes a Count adjustment movement with authorization.
- The balance is stored and updated with the movement in one transaction. It cannot go below zero. The ledger is immutable.

### 2.8 Daily closing

| Table | Purpose | Key columns |
|---|---|---|
| `daily_closing` | Consolidated closing of all registers for a business date | `daily_closing_id`, `branch_id`, `closing_number` (global sequence), `business_date` (unique per branch), `closed_at`, `closed_by`, `sessions_count`, `expected_cash_amount`, `counted_amount`, `difference_amount`, `bank_deposit_amount`, `safe_balance_amount`, `petty_cash_balance_amount`, `stored_document_id` |
| `daily_closing_payment_total` | Totals by payment method for the whole store | `daily_closing_id`, `payment_method_id`, `sales_amount`, `returns_amount`, `payments_on_account_amount` |

- The closing consolidates all the Z cuts of the business date, records the bank deposit (`bank_deposit`), and stores the safe and petty cash balances at that moment.
- It is refused while a session of that business date is still open, unless a supervisor force-closes it first.

### 2.9 Day lock (extra 26)

After the daily closing, the business date is closed:

- A trigger rejects the insert of any session, movement, cut, safe entry or petty cash movement dated to a closed business date.
- The only way in is a correction: a reversing or correcting entry flagged `is_correction`, with the authorization of a supervisor (a specific authorization type). It keeps the original business date, so the day's figures stay right, and a view shows the closing together with the later corrections.
- The `daily_closing` row itself is never changed.
- A new session after a closing starts on the next business date.

### 2.10 Phase 2 tables

| Table | Purpose | Key columns |
|---|---|---|
| `card_batch_status` | Pending, Matched, With difference, Closed | `code`, `name` |
| `card_batch` | Card terminal totals against card sales | `terminal_id`, `business_date`, `payment_method_id`, `batch_reference`, `reported_amount`, `system_amount`, `difference_amount`, `card_batch_status_id`, `note`, `reconciled_by`, `reconciled_at` |
| `cash_spot_count` | Surprise count by a supervisor during a session | `cash_session_id`, `cash_count_id`, `counted_by`, `expected_cash_amount`, `difference_amount`, `note` |
| `followup_status` | Open, Investigated, Explained, Closed | `code`, `name` |
| `cash_difference_followup` | Follow-up of a difference | `cash_cut_id`, `cash_spot_count_id`, `followup_status_id`, `assigned_to`, `note`, `updated_at`, `updated_by` |

- A spot count does not close the session, and its difference goes to the cashier's difference history.
- Card reconciliation compares the reported total of the card terminal with the card payments of the register on that business date. No card terminal identifier is needed on the payments.

## 3. Expected cash (calculated at cut time)

The cut reads the source tables for the session and stores each component. The system never keeps a running cash ledger of sales.

| Component | Source | Sign |
|---|---|---|
| Opening amount | `cash_session.opening_amount` | + |
| Cash sales | Sum of cash rows of `sale_payment` for the session, net of change and already including the rounding adjustment | + |
| Payments on account in cash | `customer_payment` with a cash method, status Posted, for the session | + |
| Customer deposits in cash | Quotes and orders block (zero until defined) | + |
| Deposits and transfers from the safe | `cash_movement` | + |
| Cash refunds | Completed `sales_return` with refund method Cash, for the session | - |
| Withdrawals, expenses, safe drops, supplier payments, cash losses | `cash_movement` | - |
| Corrections | `cash_movement` flagged as correction, by direction | +/- |

- The rounding adjustment is shown in the cut for information. It is not added again, because the cash charged on the sale already includes it. This is why the cash cut balances (chapter 6.6).
- A payment on account that was cancelled does not count. Its reversal is already in the source table.
- The Quotes and orders block adds its cash deposits and refunds to this list when it is defined.

## 4. Jobs and alerts (rows in the Foundation tables)

| Item | Type | Phase |
|---|---|---|
| Session still open after closing time or for too long | Job and alert, using the business calendar | P1 |
| Drawer above its limit (safe drop needed) | Alert definition | P1 |
| Unusual number of "no sale" openings | Alert definition | P1 |
| Opening count different from the previous float | Alert definition | P1 |
| Difference above the threshold | Alert definition | P1 |
| Sessions open when the daily closing is due | Alert definition | P1 |
| Backup before the final cut | Existing backup job, referenced by `backup_job_run_id`. A failure raises an alert and never stops the cut | P1 |
| Count of the safe or the petty cash fund overdue | Alert definition | P1 |
| Open difference follow-ups | Alert definition | P2 |

## 5. Audit and privileges

**Audited with `audit_log`:** `cash_movement_type`, `cut_type`, `cash_count_context`, `safe_entry_type`, `petty_cash_movement_type`, `bank_account`, `terminal_cash_policy`, `safe`, `petty_cash_fund`.

**Not audited (immutable documents and ledgers):** `cash_session`, `cash_movement`, `no_sale_log`, `cash_count`, `cash_count_line`, `safe_ledger_entry`, `bank_deposit`, `cash_cut`, `cash_cut_payment_total`, `petty_cash_movement`, `daily_closing`, `daily_closing_payment_total`.

**Privileges:** `pos_app` writes these tables. Triggers reject delete on all of them, reject update on closed sessions, cuts and closings, and reject any insert into a closed business date except authorized corrections. The only columns changed in place are the stored balances (`safe.balance_amount`, `petty_cash_fund.balance_amount`) and the closing columns of an open session.

## 6. Validation against the requirements

| Requirement | Covered by |
|---|---|
| Ch. 8.1 Sessions | `cash_session`, opening count, partial unique indexes, handover link, correction rule |
| Ch. 8.2 Cash movements | `cash_movement`, employee limits, `no_sale_log`, safe drops, cash refunds and supplier payments |
| Ch. 8.3 Petty cash | `petty_cash_fund`, `petty_cash_movement`, own count |
| Ch. 8.4 Cash cut | `cash_cut`, blind count, denominations, threshold and authorization, difference history, stored copy |
| Ch. 8.5 End of day | `daily_closing`, `bank_deposit`, `backup_job_run_id` |
| Ch. 8.6 Phase 2 | `card_batch` |
| Ch. 8.7 and 18 Numbering | Sequences for session, withdrawal, expense, deposit, safe drop, X and Z cuts, petty cash movement, daily closing |
| Ch. 6.6 Rounding | Rounding adjustment shown in the cut, not counted twice |
| Ch. 6.7, 9.3 | Cash refunds and payments on account read from `sales_return` and `customer_payment` |
| Ch. 12.5 | Cash supplier payments and petty cash payments create the movement |
| Ch. 14.1, 14.4 | Cash reports and stored copies of cuts |
| Ch. 15.3 | Authorizations for withdrawals above the limit, cash differences, forced closing, corrections |
| Ch. 16.3 | Backup before each final cut |
| Ch. 4 rules 3, 9 | Global sequences, immutable ledgers with reversing entries |

## 7. Requirement amendments to record in chapter 19

The extras approved in the review add behavior to chapter 8, which is frozen. The owner authorized them on 2026-12-10. They are listed in chapter 19 of the requirements, version 1.3.

| Section | Addition | Reason |
|---|---|---|
| Cash | Recount before closing when the difference is above the threshold, keeping every count | Many differences are counting errors |
| Cash | Forced closing of a forgotten session by a supervisor, with reason and flag | A cashier who leaves without closing would block the register and the end of day |
| Cash | Day lock: after the daily closing, a business date accepts only authorized correcting entries | Keeps the closed day and the bank deposit consistent |
| Cash | Standard float per register, suggested opening amount from the previous float, and an alert when the opening count differs | Fewer opening errors, earlier detection of shortages |
| Cash | Transfers from the safe to a drawer for change, recorded in the safe ledger | The change that enters a drawer has a source |
| Cash | Safe ledger and count, bank accounts catalog and deposit slip reference | Reconciliation of the bank deposit with the safe |
| Cash | Spot count by a supervisor during a session (P2) | Loss prevention |
| Cash | Counterfeit or damaged bill record as a cash loss with reason and evidence (use in P2), with its own document number | A real loss, kept apart from counting differences |
| Cash | Follow-up status of cash differences: Open, Investigated, Explained, Closed (P2) | Differences do not stay without an owner |
| Cash | At the final cut, the cash counted minus the float left in the drawer moves to the safe in the same transaction as a safe drop | The safe ledger must match the real cash |
| Cash | Configurable interval for counting the safe and the petty cash fund, with an alert when a count is overdue | Periodic control of the store's cash |
| Cash | A failed backup before a final cut never stops the cut. The failure is flagged on the cut and the administrator is alerted | The cash process must never depend on the backup |

## 8. Resolved points

All four review points were answered.

| # | Point | Resolution |
|---|---|---|
| 1 | Where petty cash comes from | Linked to a safe ledger entry when it comes from the safe, recorded without a link when it comes from outside the system |
| 2 | Daily closing with open sessions | Refused while a session of the date is open, unless a supervisor force-closes it |
| 3 | Backup before the Z cut fails | The cut proceeds, the failure is flagged and the administrator is alerted. A backup failure never stops the process |
| 4 | Card batch reconciliation (P2) | Per register and business date |

## 9. Change control

Changes only for a very important reason and with the owner's authorization. Every change is listed here.

| Date | Section | Change | Reason |
|---|---|---|---|
| | | None yet | |
