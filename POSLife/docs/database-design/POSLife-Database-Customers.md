# POSLife: Database Design, Customers Block

| Item | Value |
|---|---|
| Project | POSLife, point of sale for a hardware store in Mexico |
| Document | Database design, Section 2, block 4: Customers |
| Version | 1.0 |
| Status | Approved and frozen. Baseline for the Customers scripts and the later blocks |
| Date | Created 2026-12-03, approved 2026-12-07 |
| Baseline | POSLife-Requirements.md v1.1 (with the amendments of section 6), and the frozen Foundation, Catalog and Inventory design documents (v1.0) |
| Level of detail | Tables and key columns. SQL scripts come after the design is approved |

## 1. Scope and decisions

The Customers block holds customers and everything tied to them: addresses, job sites, special prices, credit and receivables, payments, store credit, loyalty, notes, privacy records and cases. It lives in the `customer` schema and follows the conventions of the Foundation document and the lookup rule of the Catalog document.

| Decision | Applied as |
|---|---|
| Stored balances | Store credit, loyalty points and receivable items keep a stored balance next to their ledger, updated by the application in the same transaction with a row lock. No new database function is added |
| Público en general | A real customer row with a fixed number and a default flag, so every sale always has a customer |
| Loyalty balances | A separate balance per customer and program |
| Special prices | Start and end dates. An expired price is applied only with supervisor authorization, using the customer's last expired special price |
| Payments | Never deleted. A wrong payment is cancelled and its applications are reversed with reversing entries |
| Customer ID | Structure prepared now (card or barcode), use in Phase 2 |
| Ledgers | Store credit, loyalty and payment applications are immutable. Corrections are reversing entries |
| Loyalty expiry | A separate allocation table records which earned entry each redemption or expiry consumed |

**Approved options and where they live**

| # | Option | Phase | Tables |
|---|---|---|---|
| 1 | Customer file, status history, blocking with comment | P1 | `customer`, `customer_type`, `customer_status`, `customer_status_history` |
| 2 | One contact person with role | P1 | Columns on `customer` |
| 3 | Delivery addresses and notes | P1 | `customer_address`, `customer_note`, `customer_note_type` |
| 4 | Reserved fiscal data | P1 (use in P3) | Columns on `customer` |
| 5 | Search, duplicate detection, merge | P1 | Search columns and indexes, `customer_merge_log`, duplicate view in Reporting |
| 6 | Público en general | P1 | Default row in `customer` |
| 7 | Default price tier and special prices | P1 | `customer.default_price_tier_id`, `customer_special_price` |
| 8 | Credit limit, credit days, limit history | P1 | `customer`, `customer_credit_limit_history` |
| 9 | Receivables, payments, statement, aging | P1 | `receivable_item`, `customer_payment`, `payment_application`, `receivable_adjustment`, `customer_statement`, aging view in Reporting |
| 10 | Store credit ledger | P1 | `store_credit_balance`, `store_credit_entry` |
| 11 | Loyalty programs and ledger | P1 | `loyalty_program`, `loyalty_program_scope`, `loyalty_balance`, `loyalty_entry`, `loyalty_entry_allocation` |
| 12 | Job sites | P1 | `job_site`, `job_site_status` |
| 13 | Purchase history | P1 | Views in Reporting, over the Sales block |
| 14 | Register summary, alerts, segments, privacy and personal data requests | P1 | View in Reporting, `customer_note`, `customer_segment`, `customer_segment_member`, `privacy_notice_version`, `customer_consent`, `personal_data_request` |
| 15 | Cases and product requests | P2 | `customer_case` and related tables |
| 16 | Sending by email or WhatsApp, PO number, Excel import, partner redemption | P2 | `notification_outbox` (Foundation), `customer.requires_po_number`, import staging (Administration), `loyalty_voucher` later |
| 17 | Birthdays, marketing consent, interest on overdue balances | P3 | Added or switched on later |
| 18 | Merge log | P1 | `customer_merge_log` |
| 19 | Consent history and personal data request log | P1 | `customer_consent`, `personal_data_request` |
| 20 | Normalized search columns and indexes | P1 | `customer` |
| 21 | Unapplied payments | P1 | `customer_payment.unapplied_amount` |
| 22 | Receivable adjustments with authorization | P1 structure, P2 use | `receivable_adjustment`, `receivable_adjustment_type` |
| 23 | Credit review date and credit documents | P2 | Column added later, attachments (Foundation) |
| 24 | Special price dates, report, expired price flow | P1 | `customer_special_price`, view in Reporting |
| 25 | Reversal of payments and applications | P1 | `customer_payment.payment_status_id`, `payment_application` |
| 26 | Defaults by customer type | P1 | `customer_type` |
| 27 | Note types | P1 | `customer_note_type` |
| 28 | Temporary credit limit increase | P2 | `credit_limit_increase` |
| 29 | Refund of an unapplied balance | P2 | `payment_refund` |
| 30 | Customer ID (card or barcode) | Prepared, use in P2 | `customer_identifier`, `identifier_type` |

## 2. Tables

### 2.1 Customer file

| Table | Purpose | Key columns |
|---|---|---|
| `customer_type` | Catalog: Retail, Contractor, Company, with the defaults for new customers (extra 26) | `code`, `name`, `default_price_tier_id`, `default_credit_days`, `default_credit_limit_amount` |
| `customer_status` | Catalog: Active, Inactive, Blocked | `code`, `name`, `allows_sales` |
| `customer` | Customer master | `customer_id`, `customer_number` (global sequence), `name`, `customer_type_id`, `customer_status_id`, `is_default_customer`, `default_price_tier_id`, `credit_limit_amount`, `credit_days`, `contact_name`, `contact_role`, `phone`, `email`, `rfc`, `legal_name`, `tax_regime_id`, `fiscal_postal_code`, `cfdi_use_id`, `requires_po_number`, `merged_into_customer_id`, `anonymized_at`, `is_active` |
| `customer_status_history` | Every status change | `customer_id`, `old_customer_status_id`, `new_customer_status_id`, `comment`, `changed_at`, `changed_by` |

- **Defaults by customer type:** when a customer is created, the form proposes the price tier, credit days and credit limit of its type. The values are copied to the customer, so changing a type later does not change existing customers.
- **Público en general:** a seeded row with a fixed customer number, `is_default_customer` true (partial unique index, only one), always Active, with credit limit zero (check constraint). It cannot be blocked, merged or anonymized. The global sequence for customer numbers starts after the fixed number.
- **Blocking** requires a comment: a check on `customer_status_history` requires `comment` when the new status is Blocked. The history table gives the date and the user. Unblocking is recorded the same way.
- **Contact:** one contact person with role, phone and email, as in chapter 9.1.
- **Fiscal fields** are reserved for Phase 3 and are not required.
- **Search (extra 20):** generated columns hold the phone digits only and the uppercase RFC. Indexes: trigram on the unaccented name and contact, and plain indexes on phone digits and RFC. RFC is not unique, because the generic RFC and shared company data are legal, so duplicate detection warns and does not block.
- **Merge:** the duplicate customer keeps its row, is set Inactive and points to the kept customer in `merged_into_customer_id`. It is never deleted.
- **Anonymization** (personal data requests): customers with history are anonymized, not deleted. Personal fields are cleared and `anonymized_at` is set.
- `requires_po_number` supports the PO number on sales for company customers (chapter 19 of the requirements).

### 2.2 Addresses, job sites and notes

| Table | Purpose | Key columns |
|---|---|---|
| `customer_address` | Delivery addresses | `customer_id`, `label`, `street_line`, `neighborhood`, `municipality`, `state`, `postal_code`, `reference_note`, `is_default`, `is_active` |
| `job_site_status` | Catalog: Active, Closed | `code`, `name` |
| `job_site` | Job sites of a contractor | `customer_id`, `name`, `street_line`, `neighborhood`, `municipality`, `state`, `postal_code`, `reference_note`, `job_site_status_id`, `contact_name`, `contact_phone`, `closed_at` |
| `customer_note_type` | Catalog: Register alert, Internal note | `code`, `name`, `shows_at_register` |
| `customer_note` | Notes and alerts | `customer_id`, `customer_note_type_id`, `note_text`, `is_active`, `created_at`, `created_by` |

- Sales and deliveries carry the job site reference (chapter 19 of the requirements), and a delivery uses the job site address when one is set. Those references are defined in the Sales and Quotes and orders blocks.
- A note of type Register alert is shown when the customer is selected at the register (chapter 9.8). An Internal note, for example a collection comment, is never shown to the cashier (extra 27).

### 2.3 Segments

| Table | Purpose | Key columns |
|---|---|---|
| `customer_segment` | Segments or tags | `code`, `name`, `is_active` |
| `customer_segment_member` | Customers in a segment | `customer_segment_id`, `customer_id`, `added_at`, `added_by` |

- Campaigns use segments for eligibility (chapter 10.3). Segments assigned by a calculation (recency, frequency, amount) are Phase 3.

### 2.4 Special prices

| Table | Purpose | Key columns |
|---|---|---|
| `customer_special_price` | Special price per customer and presentation, tax included | `customer_id`, `product_presentation_id`, `price_amount` (`dom_unit_price`), `valid_from`, `valid_to`, `valid_during` (generated date range), `is_active`, `note` |

- The dates are optional. A missing `valid_from` or `valid_to` means open on that side.
- An exclusion constraint prevents two periods from overlapping for the same customer and presentation (it uses the `btree_gist` extension).
- A special price has priority over the customer's tier, and campaigns, tiers, special prices and manual discounts do not stack (chapters 6.4 and 10.4).
- **Expired price flow (option A):** when a customer has no valid special price for a presentation, the register finds the one with the latest end date. The cashier can ask to use it, a supervisor authorizes with their own credentials (existing `authorization_record`, with a new row in the `authorization_type` catalog), and the sale line records the price source and the authorization. No new table is needed.
- **Report (extra 24):** a view in the Reporting block lists special prices with no start or no end date, and prices still active after their end date, with the customer, product and price.
- When a special price is saved below the product cost, the screen warns the user with cost permission. The register still blocks the sale below cost (chapter 10.4).
- Audited with `audit_log`.

### 2.5 Credit

| Table | Purpose | Key columns |
|---|---|---|
| `customer_credit_limit_history` | Every change of limit or credit days | `customer_id`, `old_credit_limit_amount`, `new_credit_limit_amount`, `old_credit_days`, `new_credit_days`, `reason`, `authorization_record_id`, `changed_at`, `changed_by` |
| `credit_limit_increase` (P2) | Temporary increase | `customer_id`, `extra_amount`, `valid_from`, `valid_to`, `reason`, `authorization_record_id`, `ended_at` |

- The effective limit is the customer's limit plus the active temporary increases. A job closes expired increases.
- A credit sale is blocked when it would exceed the effective limit or the customer has overdue balances. A supervisor can authorize an exception, stored as `authorization_record_id` on the receivable item (chapter 9.3).
- The credit review date and the credit application documents (extra 23, P2) are one column added later and the existing attachment tables.

### 2.6 Receivables and payments

| Table | Purpose | Key columns |
|---|---|---|
| `receivable_item` | One row per credit sale (charge) | `receivable_item_id`, `branch_id`, `customer_id`, `job_site_id`, `source_document_type_id`, `source_document_id`, `document_date`, `due_date`, `original_amount`, `balance_amount`, `authorization_record_id`, `row_version` |
| `payment_status` | Catalog: Posted, Cancelled | `code`, `name` |
| `customer_payment` | Payment on account (document) | `customer_payment_id`, `branch_id`, `payment_receipt_number` (global sequence), `customer_id`, `payment_date`, `payment_method_id`, `amount`, `unapplied_amount`, `reference`, `apply_mode` (specific or oldest first), `payment_status_id`, `terminal_id`, `cash_session_id`, `created_by`, `cancelled_at`, `cancelled_by`, `cancel_reason_id`, `authorization_record_id` |
| `payment_application` | Payment applied to an item | `customer_payment_id`, `receivable_item_id`, `applied_amount`, `applied_at`, `applied_by`, `reverses_payment_application_id` |
| `receivable_adjustment_type` | Catalog: Return, Discount, Write-off, Interest (P3, off) | `code`, `name`, `requires_authorization` |
| `receivable_adjustment` | Reduction or increase of an item outside a payment | `receivable_item_id`, `receivable_adjustment_type_id`, `amount`, `reason_id`, `authorization_record_id`, `source_document_type_id`, `source_document_id`, `created_at`, `created_by` |
| `refund_method` | Catalog: Cash, Store credit | `code`, `name` |
| `payment_refund` (P2) | Refund of an unapplied balance | `customer_payment_id`, `refund_amount`, `refund_method_id`, `authorization_record_id`, `cash_movement_id`, `store_credit_entry_id`, `refunded_at`, `refunded_by` |
| `customer_statement` | Statement (document) | `customer_statement_id`, `statement_number` (global sequence), `customer_id`, `period_from`, `period_to`, `opening_balance`, `closing_balance`, `stored_document_id`, `generated_at`, `generated_by` |

- **Stored balance:** `balance_amount` on each item is updated by the application in the same transaction as the application, adjustment or reversal, after locking the row. The amounts are `dom_amount`, and a check keeps the balance between zero and the original amount.
- **Applying a payment:** to specific items or oldest first. Any part not applied stays in `unapplied_amount` as a balance in favor of the customer (extra 21), and later applications reduce it.
- **Reversal (extra 25):** a payment is never deleted or edited. Cancelling it sets the status to Cancelled, keeps the receipt number, and creates reversing rows in `payment_application` (negative amounts, pointing to the original application), which restore the item balances. A supervisor authorizes the cancellation. A cash payment cancelled after its cash session closed goes through the supervisor correction in the Cash block.
- **Return of a credit sale:** the Sales block creates a `receivable_adjustment` of type Return, which reduces the item.
- **Aging:** a view in the Reporting block groups open items by days past due (current, 30, 60, 90). Overdue means `due_date` before today with a balance.
- **Statement:** generated on demand, numbered, and stored as an official copy with `stored_document` so the exact original can be reprinted (chapter 14.4).
- `cash_session_id` is defined in the Cash block. Cash payments from a register appear in the cash cut.
- Nothing in these tables is deleted. Corrections are new rows.

### 2.7 Store credit

| Table | Purpose | Key columns |
|---|---|---|
| `store_credit_balance` | Current balance, one row per customer | `customer_id`, `balance_amount`, `row_version` |
| `store_credit_entry_type` | Catalog: Issued (return), Redeemed (sale), Refund of unapplied balance, Adjustment, Reversal | `code`, `name`, `sign` |
| `store_credit_entry` | Ledger | `store_credit_entry_id`, `branch_id`, `customer_id`, `store_credit_entry_type_id`, `amount` (signed), `balance_after_amount`, `store_credit_note_number` (global sequence, for issues), `source_document_type_id`, `source_document_id`, `reverses_store_credit_entry_id`, `authorization_record_id`, `created_at`, `created_by` |

- The balance is locked, updated and written with the entry in one transaction, and cannot go below zero (check constraint).
- The ledger is immutable: a trigger rejects update, delete and truncate.

### 2.8 Loyalty

| Table | Purpose | Key columns |
|---|---|---|
| `redemption_form` | Catalog: Discount, Store credit | `code`, `name` |
| `loyalty_program` | Program settings (chapter 9.5) | `loyalty_program_id`, `code`, `name`, `valid_from`, `valid_to`, `earn_points`, `earn_per_amount`, `expiry_days`, `fixed_expiry_date`, `min_redeem_points`, `point_value_amount`, `redemption_form_id`, `is_active` |
| `loyalty_program_scope` | Products where points are earned or redeemed | `loyalty_program_id`, `use_type` (earn or redeem), `product_class_id`, `product_id` |
| `loyalty_balance` | One row per customer and program | `customer_id`, `loyalty_program_id` (unique pair), `points_balance`, `row_version` |
| `loyalty_entry_type` | Catalog: Earned, Redeemed, Expired, Reversed (return), Adjusted | `code`, `name`, `sign` |
| `loyalty_entry` | Ledger | `loyalty_entry_id`, `branch_id`, `customer_id`, `loyalty_program_id`, `loyalty_entry_type_id`, `points` (signed), `expires_at`, `balance_after_points`, `source_document_type_id`, `source_document_id`, `reverses_loyalty_entry_id`, `authorization_record_id`, `created_at`, `created_by` |
| `loyalty_entry_allocation` | Which earned entry each redemption, expiry or reversal consumed | `earned_loyalty_entry_id`, `consuming_loyalty_entry_id`, `points` (signed), `created_at` |

- A program with no scope rows applies to all products. A scope row names a category or a product (exactly one of the two).
- A program has either `expiry_days` (counted from each earning) or `fixed_expiry_date`, or neither (check constraint).
- Points are earned and redeemed under the rules of their own program. A return reverses the points in the program that granted them.
- **Expiry and allocation:** the points left in an earned entry are its `points` minus the sum of its allocations, shown by a view in the Reporting block. A redemption consumes the oldest earned entries first, and writes one allocation row per earned entry it uses. The expiry job (existing job definition) writes an Expired entry for what remains of entries past `expires_at`, with its allocations. Reversing a redemption or an expiry writes allocations with negative points, so nothing is ever updated or deleted, and the ledger and the allocations are fully immutable. Points restored after their entry's expiry date are expired again by the next run of the job.
- Campaigns with a points multiplier (chapter 10.2) refer to a program (Campaigns block).
- Redemption at partner businesses (P2, vouchers or codes) is a later table, `loyalty_voucher`.

### 2.9 Privacy and consent

| Table | Purpose | Key columns |
|---|---|---|
| `privacy_notice_version` | Versions of the notice | `version_code`, `effective_from`, `notice_attachment_id` |
| `consent_type` | Catalog: Privacy notice, Marketing (P3) | `code`, `name` |
| `customer_consent` | Consent history | `customer_id`, `consent_type_id`, `privacy_notice_version_id`, `granted_at`, `revoked_at`, `recorded_by` |
| `personal_data_request_type` | Catalog: Export, Anonymize | `code`, `name` |
| `personal_data_request_status` | Catalog: Received, In progress, Completed, Rejected | `code`, `name` |
| `personal_data_request` | Log of requests | `customer_id`, `personal_data_request_type_id`, `personal_data_request_status_id`, `requested_at`, `completed_at`, `handled_by`, `note` |

- The wording of the notice and the retention rules are reviewed by a legal advisor (open technical point 4 of the requirements).

### 2.10 Merge log and customer ID

| Table | Purpose | Key columns |
|---|---|---|
| `customer_merge_log` | Trace of each merge | `kept_customer_id`, `merged_customer_id`, `merged_at`, `merged_by`, `authorization_record_id`, `moved_records` (summary of what moved) |
| `identifier_type` | Catalog: Card barcode | `code`, `name` |
| `customer_identifier` | **Prepared, off for now.** Cards or barcodes of a customer | `customer_id`, `identifier_type_id`, `code` (unique), `is_active`, `issued_at`, `issued_by`, `deactivated_at` |

- A customer can have several identifiers, for example a replaced card. Only one is active at a time per type.
- The structure exists from the first version. The screens and the register search by identifier come in Phase 2, with the loyalty program.

### 2.11 Cases (P2)

| Table | Purpose | Key columns |
|---|---|---|
| `case_type` | Catalog: Collections follow-up, Complaint, Delivery issue, Warranty or return follow-up, Quote follow-up, General inquiry, Product request | `code`, `name` |
| `case_priority` | Catalog | `code`, `name`, `sort_order` |
| `case_status` | Catalog: Open, In progress, Resolved, Closed | `code`, `name`, `is_closed` |
| `customer_case` | Case | `customer_case_id`, `branch_id`, `case_number` (global sequence), `customer_id`, `case_type_id`, `case_priority_id`, `assigned_to`, `due_date`, `case_status_id`, `title`, `description`, `promised_payment_date`, `opened_at`, `closed_at` |
| `case_note_type` | Catalog: Note, Call | `code`, `name` |
| `customer_case_note` | Log of notes and calls | `customer_case_id`, `case_note_type_id`, `note_text`, `created_at`, `created_by` |
| `customer_case_link` | Related documents | `customer_case_id`, `reference_table`, `reference_id` |
| `product_request_outcome` | Catalog: Product created, Special order, Declined | `code`, `name` |
| `product_request` | Extra data of a product request case | `customer_case_id` (unique), `requested_description`, `requested_qty`, `product_id`, `product_request_outcome_id`, `decline_reason` |
| `product_request_supplier_query` | Suppliers consulted | `product_request_id`, `supplier_id`, `cost`, `lead_time_days`, `minimum_order`, `response_date`, `note` |

- A created product starts On hold (Catalog). Requests for the same product are grouped to show demand, in a Reporting view.
- `supplier_id` is linked to the supplier table in the Purchases block.
- Quote follow-up reminders (chapter 11.1) create cases of type Quote follow-up. Collection reminders use the promised payment date.
- The tables arrive with the Phase 2 scripts.

## 3. Jobs and alerts (rows in the Foundation tables)

| Item | Type | Phase |
|---|---|---|
| Loyalty points expiry | Job | P1 |
| Check of stored balances against ledgers (receivables, store credit, loyalty) | Job and alert | P1 |
| Overdue receivables | Alert definition | P1 |
| Special prices without period or expired | Alert definition | P1 |
| Close expired temporary credit increases | Job | P2 |
| Case reminders and credit review due | Job and alert | P2 |

## 4. Audit and privileges

**Audited with `audit_log`:** `customer_type`, `customer_status`, `customer`, `customer_address`, `job_site`, `customer_note`, `customer_segment`, `customer_segment_member`, `customer_special_price`, `loyalty_program`, `loyalty_program_scope`, `privacy_notice_version`, `customer_identifier`.

**Not audited (own history or immutable ledger):** `customer_status_history`, `customer_credit_limit_history`, `customer_consent`, `personal_data_request`, `customer_merge_log`, `receivable_item`, `customer_payment`, `payment_application`, `receivable_adjustment`, `store_credit_entry`, `loyalty_entry`, `loyalty_entry_allocation`.

**Privileges:** `pos_app` writes these tables. Ledger, allocation and application tables reject update and delete by trigger. The only columns changed in place are the stored balances (`balance_amount`, `points_balance`), `unapplied_amount` and the status of a payment.

## 5. Validation against the requirements

| Requirement | Covered by |
|---|---|
| Ch. 9.1 Customer file | `customer`, `customer_status_history`, `customer_address`, search columns, merge, consent |
| Ch. 9.2 Pricing | `default_price_tier_id`, `customer_special_price` |
| Ch. 9.3 Credit and receivables | Credit columns and history, `receivable_item`, `customer_payment`, `payment_application`, `customer_statement`, aging view |
| Ch. 9.4 Store credit | `store_credit_balance`, `store_credit_entry` |
| Ch. 9.5 Loyalty | Program, scope, balance, entry and allocation tables, expiry job, reversal by returns |
| Ch. 9.6 Job sites | `job_site` |
| Ch. 9.7 History | Reporting views over the Sales block |
| Ch. 9.8 P1 | Summary view, register alerts, segments, credit history, personal data requests |
| Ch. 9.8 P2 | Case tables, `notification_outbox`, `requires_po_number`, import staging |
| Ch. 9.8 P3 | Added later |
| Ch. 9.9 and 18 | `CUSTOMER`, `PAYMENT_RECEIPT`, `CUSTOMER_STATEMENT`, `STORE_CREDIT_NOTE`, `CASE` sequences |
| Ch. 6.4, 10.4 | Special price priority and no stacking, kept in the application |
| Ch. 15.3 | `authorization_record_id` on credit exceptions, limit changes, expired prices, adjustments, cancellations |
| Ch. 14.4 | Exception reports for special prices and customers without a contact |
| Ch. 4 rule 5 | Nothing is deleted, corrections are reversing rows |
| Ch. 22 | Authorized buyers and credit approval workflow are not in the design |

## 6. Requirement amendments to record in chapter 19

The block adds the following to frozen chapters. The owner authorized them on 2026-12-04. They are listed in chapter 19 of the requirements, version 1.1.

| Section | Addition | Reason |
|---|---|---|
| Customers | Special customer prices can have start and end dates. A report lists prices without a valid period. An expired price is applied only with supervisor authorization, using the last expired price | Contractor price agreements (chapter 9) |
| Customers | Received payments can be cancelled, keeping the receipt number, with reversing entries | Correction of cashier errors |
| Customers | A payment larger than the open items stays as a balance in favor (P1). Its refund in cash or store credit needs authorization (P2) | Money received on account (chapter 9) |
| Customers | Default price tier, credit days and credit limit by customer type | Faster, consistent customer creation |
| Customers | Customer notes have two types: register alert and internal note | Collection comments must not show at the register |
| Customers | Temporary credit limit increase with end date and authorization (P2), and credit review date (P2) | Large one-off jobs, periodic credit review |
| Customers | Receivable adjustments (discount, write-off) with reason and authorization (use in P2) | Closing small or uncollectible balances |
| Customers and prepared items | Customer ID (card or barcode) structure prepared, switched off, use in P2 with loyalty | Future loyalty cards (chapters 9 and 20) |

## 7. Resolved points

All four review points were answered.

| # | Point | Resolution |
|---|---|---|
| 1 | Receivable balance | Stored on each item and checked by a job |
| 2 | Special price level | Per presentation |
| 3 | Merge scope | A merge moves every reference to the kept customer and keeps the duplicate as Inactive. The table list is completed in the last block |
| 4 | Loyalty expiry | A separate allocation table (`loyalty_entry_allocation`) records which earned entry each redemption consumed, instead of a `points_remaining` column |

## 8. Change control

Changes only for a very important reason and with the owner's authorization. Every change is listed here.

| Date | Section | Change | Reason |
|---|---|---|---|
| | | None yet | |
