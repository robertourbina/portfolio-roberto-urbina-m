# POSLife: Database Design, Sales Block

| Item | Value |
|---|---|
| Project | POSLife, point of sale for a hardware store in Mexico |
| Document | Database design, Section 2, block 5: Sales |
| Version | 1.0 |
| Status | Approved and frozen. Baseline for the Sales scripts and the later blocks |
| Date | Created 2026-12-08, approved 2026-12-09 |
| Baseline | POSLife-Requirements.md v1.2 (with the amendment of section 8), and the frozen Foundation, Catalog, Inventory and Customers design documents (v1.0) |
| Level of detail | Tables and key columns. SQL scripts come after the design is approved |

## 1. Scope and decisions

The Sales block holds the sale at the register: held sales, completed sales, lines, kit components, payments, rounding, returns and ticket reprints. It lives in the `sales` schema and follows the conventions of the Foundation document and the lookup rule of the Catalog document.

| Decision | Applied as |
|---|---|
| Ticket number | Assigned only when the sale is completed. A held sale has a held reference number |
| Drafts | A sale is saved automatically as a Pending draft with no number from the first line, so it survives a register crash |
| Tax | Calculated per line and rounded to two decimals on each line. The header is the sum of the lines |
| Total | The sale total is never rounded. The cash rounding is a separate adjustment linked to the sale (chapter 6.6) |
| Kit components | A child table of the kit line, without prices, with quantity and cost for stock and returns |
| Completed sales | Never deleted and never edited. Corrections go through a sales return (ch. 4 rule 5) |
| Stock, receivables, store credit, points | Posted in the same transaction as the sale, through the Inventory and Customers tables |
| Sale price | Stored with tax included, with the net amount, rate and tax amount on each line (ch. 4 rules 6 and 7) |

**Approved options and where they live**

| # | Option | Phase | Tables |
|---|---|---|---|
| 1 | Sale header and statuses | P1 | `sale`, `sale_status`, `sale_origin` |
| 2 | Hold, recall and drafts | P1 | `sale.held_reference_number`, draft rows |
| 3 | Sale lines | P1 | `sale_line` |
| 4 | Kits | P1 | `sale_line_component` |
| 5 | Prices, discounts, authorizations | P1 | `price_source`, price trace columns on `sale_line` |
| 6 | Void a line | P1 | Void columns on `sale_line` |
| 7 | Payments | P1 | `sale_payment` |
| 8 | Cash rounding adjustment | P1 | `sale.rounding_adjustment_amount`, `sale_payment` |
| 9 | Returns | P1 | `sales_return`, `sales_return_line`, `return_status`, `return_destination`, `return_refund_method` |
| 10 | Quote conversion and order fulfillment | P1 | `sale.source_quote_id`, `sale.source_order_id`, `sale_line.source_quote_line_id`, `sale_line.source_order_line_id` |
| 11 | Repeat sale | P1 | `sale.repeated_from_sale_id` |
| 12 | Reprints marked COPY | P1 | `document_print_log` |
| 13 | Zero-stock behavior | P1 | Setting, `zero_stock_sale_flag` (Inventory) |
| 14 | Price and stock lookup | P1 | No tables, a query |
| 15 | Post-outage capture | P2 | `sale_origin`, `sale.paper_ticket_number` |
| 16 | Prepared: payment on delivery, CFDI fields | P3 | Reserved snapshot columns |
| 17 | Customer snapshot | P1 | Snapshot columns on `sale` |
| 18 | Idempotency key | P1 | `sale.idempotency_key`, `sale_payment.idempotency_key` |
| 19 | Price trace on each line | P1 | `sale_line` |
| 20 | Exception reports | P1 | Views in the Reporting block |
| 21 | Nightly integrity check | P1 | `vw_sale_integrity_issues`, job |
| 22 | Stale held sales | P2 | Job and alert |
| 23 | SAT keys snapshot on lines | P3, prepared | Columns on `sale_line` |
| 24 | Search indexes | P1 | Indexes |
| 25 | Reason codes on discounts and overrides | P1 | `reason_id` on `sale_line` |
| 26 | Link to orders (added in the final review) | P1 | `sale.source_order_id`, `sale_line.source_order_line_id` |
| 27 | Soft lock for held sales (added in the final review) | P1 | `sale.in_use_terminal_id`, `sale.in_use_since` |
| 28 | Return window (added in the final review, switched off by default) | P1 | Setting, `sales_return.is_outside_return_window`, `sales_return.window_authorization_record_id` |

## 2. Tables

### 2.1 Catalogs

| Table | Content | Key columns |
|---|---|---|
| `sale_status` | Pending, Completed, Partially returned, Returned, Cancelled | `code`, `name`, `is_final` |
| `sale_origin` | Register, Captured after an outage (P2) | `code`, `name` |
| `price_source` | List price (tier), Customer special price, Expired special price (authorized), Quote locked price, Campaign, Manual override (authorized), Kit fixed price, Quantity price break | `code`, `name` |
| `return_status` | Pending authorization, Completed, Cancelled | `code`, `name` |
| `return_destination` | Back to stock, Written off as damaged | `code`, `name` |
| `return_refund_method` | Cash, Original payment method, Store credit, Reduce account balance | `code`, `name` |

New rows in existing Foundation catalogs (data only, no structure change): document types `SALE_TICKET`, `HELD_SALE` and `SALES_RETURN`; reason types for discount, price override, line void and sales return; authorization types for price override, expired special price, discount above limit, line void, sales return, return outside the window and sale cancellation; and the payment methods listed in section 2.5.

### 2.2 Sale header

| Table | Purpose | Key columns |
|---|---|---|
| `sale` | One row per sale | `sale_id`, `branch_id`, `held_reference_number`, `ticket_number`, `sale_status_id`, `sale_origin_id`, `terminal_id`, `cash_session_id`, `cashier_user_id`, `seller_employee_id`, `customer_id`, `job_site_id`, `po_number`, `is_delivery`, `delivery_customer_address_id`, `delivery_address_text`, `source_quote_id`, `source_order_id`, `repeated_from_sale_id`, `paper_ticket_number`, `held_at`, `held_by`, `completed_at`, `captured_at`, `captured_by`, `cancelled_at`, `cancelled_by`, `cancel_reason_id`, `idempotency_key`, `in_use_terminal_id`, `in_use_since`, `row_version`, amounts and snapshots below |

**Amounts**

| Column | Meaning |
|---|---|
| `amount_without_tax` | Sum of the lines without tax |
| `tax_amount` | Sum of the line taxes |
| `ticket_discount_amount` | Ticket-level discount, tax included (also spread across the lines) |
| `total_amount` | Exact total, tax included, never rounded |
| `rounding_adjustment_amount` | Signed difference between the exact total and the cash charged. Zero when rounding is off or no cash is paid |
| `total_savings_amount` | Campaign savings shown on the ticket (chapter 10.5) |

**Customer snapshot (extra 17):** `customer_number_snapshot`, `customer_name_snapshot`, `price_tier_id` (the tier applied). A reprint always shows what was true at the sale, even after the customer is changed or anonymized.

**Reserved for CFDI (Phase 3, switched off):** `customer_rfc_snapshot`, `customer_legal_name_snapshot`, `customer_tax_regime_snapshot`, `customer_fiscal_postal_code_snapshot`, `cfdi_use_code`.

**Rules**

- **Numbers:** a held sale gets `held_reference_number` from the `HELD_SALE` sequence when the cashier holds it. `ticket_number` comes from the `SALE_TICKET` sequence inside the completion transaction and is unique and never reused. A cancelled held sale keeps its held reference with status Cancelled and never gets a ticket number, so ticket numbers stay continuous.
- **Statuses (chapter 6.2):** Pending, Completed, Partially returned, Returned, Cancelled. Only a Pending sale can be cancelled. The statuses Partially returned and Returned are set by the return transaction.
- **Customer:** always set. The default customer is the seeded Público en general row (Customers block).
- **Seller** is optional, by setting.
- **Cashier and cash session:** `cashier_user_id` and `cash_session_id` are set when the sale is completed, not when the draft is created. A held sale can survive a shift handover, and it is completed under the cashier and the session open at that time.
- **Stock:** a draft or a held sale reserves no stock. Stock moves only at completion. Service products, such as delivery fees, post no stock movement.
- **PO number** is required by the application when the customer has `requires_po_number`.
- **Delivery:** `is_delivery` flags the sale. The address comes from the job site or the customer address, and a text copy is stored at completion. Delivery statuses and lists belong to the Quotes and orders block, which references `sale_id`.
- **Quote conversion:** `source_quote_id` keeps the link. The foreign key is added in the Quotes and orders block. Partial conversion is traced at line level.
- **Order fulfillment:** `source_order_id` and, on each line, `source_order_line_id` link the sale to the order it fulfills, in full or in part, with the deposit applied as a payment (Quotes and orders block). The reservations of the fulfilled lines are marked Fulfilled in the completion transaction. The foreign keys are added in that block.
- **Held sale lock:** a held sale can be recalled from any register. Recalling it sets `in_use_terminal_id` and `in_use_since`, so another register sees it as in use. The lock expires after a configurable timeout, so a crash does not block the sale, and it is released when the sale is held again or completed. Saving also checks `row_version`, so two registers cannot overwrite each other.
- **Post-outage capture (P2):** the sale origin is "Captured after an outage". `paper_ticket_number` holds the paper number, `completed_at` holds the original time of the sale, and `captured_at` and `captured_by` hold the system time and the user who entered it. A normal ticket number is assigned at capture.
- **Drafts:** the sale is saved automatically as a Pending row from the first line, with no number. After a crash, the cashier recovers it by register and cashier. A draft becomes a held sale when the cashier holds it, and only then gets its held reference number. Drafts consume no numbers, so continuity is not affected. An abandoned draft that never got a number can be deleted by a cleanup job (see section 3).
- **Immutable once completed:** a trigger rejects deletes, except for a Pending draft that never received a held reference or a ticket number, and rejects updates to a Completed sale except the status columns. A Pending sale can be edited.
- **Indexes (extra 24):** unique on `ticket_number`, on `held_reference_number`, on `idempotency_key`. Others on (`customer_id`, `completed_at`), `completed_at`, (`terminal_id`, `cashier_user_id`) for Pending sales (draft recovery and held sales), and `job_site_id`.

### 2.3 Sale lines and kit components

| Table | Purpose | Key columns |
|---|---|---|
| `sale_line` | One row per product line | `sale_line_id`, `sale_id`, `line_number`, `product_id`, `product_presentation_id`, `product_description_snapshot`, `presentation_name_snapshot`, `qty`, `base_qty`, `returned_qty`, `is_returnable_snapshot`, price, tax and cost columns below, `is_voided`, `source_quote_line_id`, `source_order_line_id` |

**Price trace (extra 19)**

| Column | Meaning |
|---|---|
| `price_tier_id` | Tier applied |
| `price_source_id` | Where the price came from (list price, special price, expired special price, quote locked price, campaign, manual override, kit fixed price, quantity price break) |
| `list_price_amount` | Unit price from the source, tax included (`dom_unit_price`) |
| `unit_price_amount` | Final unit price after campaign or override, before manual discounts |
| `campaign_id`, `campaign_saving_amount` | Campaign reference and amount saved (chapter 19) |
| `line_discount_amount` | Manual line discount, tax included |
| `ticket_discount_share_amount` | Share of the ticket discount given to this line |
| `reason_id` | Reason for a manual discount or price override (extra 25) |
| `authorization_record_id` | Override, discount above limit or expired special price |

**Tax and totals (ch. 4 rule 7)**

| Column | Meaning |
|---|---|
| `tax_profile_id`, `tax_rate_id`, `tax_rate_percent` | Profile and rate used, copied so history never changes |
| `line_total_amount` | Total of the line, tax included |
| `amount_without_tax` | Net amount of the line |
| `tax_amount` | Tax of the line, rounded to two decimals |

- Each line is calculated and rounded on its own, and the header is the sum of the lines. A ticket discount is spread over the lines in proportion to their amounts, and the rounding remainder goes to the largest line, so every line carries its final amounts (CFDI works per line).
- **Cost snapshot (ch. 4 rule 10):** `unit_cost` (base unit, `dom_unit_price`) and `line_cost_amount` are copied from the product cost at the time of the sale.
- **Stock:** `base_qty` is the quantity times the conversion factor. Completion posts the stock movements with the sale line as the source, which makes a double posting impossible.
- **Void (ch. 6.4):** a voided line stays in the table with `is_voided`, `voided_at`, `voided_by`, `void_reason_id` and `void_authorization_record_id`. It is excluded from the totals. Every void needs supervisor authorization and is logged.
- **Returns:** `returned_qty` is a working column, updated by the return transaction under a row lock, and a check keeps it between zero and `qty`. `is_returnable_snapshot` copies the product's non-returnable flag at the sale.
- **Prepared (P3):** `sat_product_service_code` and `sat_unit_code` snapshots (extra 23).

| Table | Purpose | Key columns |
|---|---|---|
| `sale_line_component` | Components of a kit line | `sale_line_component_id`, `sale_line_id`, `component_product_id`, `component_presentation_id`, `component_qty`, `base_qty`, `returned_qty`, `unit_cost`, `line_cost_amount`, `refund_share_amount` |

- The kit line carries the fixed price. Components carry no price. They carry quantity and cost, so stock, margin and returns work (decision on kit components).
- Stock is deducted for the components, with the kit as `kit_product_id` on the movements (Inventory block), so kit sales can be reported.
- The ticket prints the kit and its components.
- `refund_share_amount` is the part of the kit price attributed to the component at the time of the sale. It is used only to calculate a refund when one component is returned (see open point 1). It is never printed.

### 2.4 Pricing rules (summary)

- The unit price comes from the customer's special price when valid, otherwise from the customer's tier, with tier 1 as the fallback (chapters 6.4 and 9.2).
- A campaign, a tier price, a special price and a manual discount do not stack. The customer gets the best price (chapter 10.4).
- The cashier cannot change a price. A price override, a discount above the role limit and the use of the last expired special price each need supervisor authorization, stored as `authorization_record_id` on the line.
- Selling below cost is blocked, at the register.
- These rules are application rules. The table stores the result and its trace.

### 2.5 Payments

| Table | Purpose | Key columns |
|---|---|---|
| `sale_payment` | One row per payment method used | `sale_payment_id`, `sale_id`, `payment_method_id`, `amount` (applied to the sale), `tendered_amount`, `change_amount`, `card_last_four`, `reference`, `store_credit_entry_id`, `receivable_item_id`, `cash_session_id`, `sat_payment_form_code`, `idempotency_key`, `created_at`, `created_by` |

- **Methods:** cash, card, transfer, check, customer credit, store credit and mixed payments (several rows). The deposit balance of the Quotes and orders block is added there as another payment method.
- **Card payments** store only the reference or the last four digits, never the full number. A check constraint limits `card_last_four` to four digits.
- **Cash:** `tendered_amount` is what the customer gave and `change_amount` is the change returned. The cash charged is the total plus the rounding adjustment, and the payments add up to that amount.
- **Customer credit:** the sale creates a `receivable_item` (Customers block) and this row points to it. The credit rules (limit, overdue balance, supervisor exception) apply.
- **Store credit:** the redemption writes a `store_credit_entry` and this row points to it.
- **Loyalty:** points earned and redeemed are written to the loyalty ledger with the sale as the source (Customers block). Redemption by discount is already part of the line prices. Redemption into store credit uses the store credit ledger.
- `cash_session_id` is repeated here so the cash cut can sum payments by method without joining the sale. It is defined in the Cash block.
- `sat_payment_form_code` is the reserved SAT payment key, a snapshot copied from the payment method.

### 2.6 Returns

| Table | Purpose | Key columns |
|---|---|---|
| `sales_return` | Return document | `sales_return_id`, `branch_id`, `return_number` (global sequence), `sale_id`, `customer_id`, `return_status_id`, `reason_id`, `authorization_record_id`, `return_refund_method_id`, `refund_reference`, `total_refund_amount`, `cash_session_id`, `store_credit_entry_id`, `is_outside_return_window`, `window_authorization_record_id`, `terminal_id`, `created_by`, `completed_at` |
| `sales_return_line` | Items returned | `sales_return_line_id`, `sales_return_id`, `sale_line_id`, `sale_line_component_id`, `qty`, `base_qty`, `return_destination_id`, `refund_amount`, `amount_without_tax`, `tax_amount`, `campaign_adjustment_amount`, `unit_cost`, `line_cost_amount` |

- A return is linked to the original sale, needs a reason and supervisor authorization (chapter 6.7), and cannot exceed what was sold. Items marked non-returnable cannot be returned.
- **Return window (switched off by default):** a setting holds a number of days after the sale. When it is set and the return is made later than that, `is_outside_return_window` is true and the return needs a second authorization, from an administrator, stored in `window_authorization_record_id`. This adds to chapter 6.7 and is recorded as an amendment (section 8).
- **Refund amount:** the price actually paid for the item, after discounts and campaigns. For "buy X get Y" and bundles, `campaign_adjustment_amount` holds the reduction so the customer cannot keep the free item (chapter 10.4).
- **Kit returns:** a line without `sale_line_component_id` returns the whole kit and all its components. A line with a component returns only that component, with the refund taken from its `refund_share_amount`, the share of the kit price attributed to that component in proportion to the list prices of the components at the time of the sale.
- **Destination:** "Back to stock" posts a return movement. "Written off as damaged" posts a return movement and a write-off movement with the same source, so the stock stays the same, the kardex shows what happened, and the loss appears in the write-off reports. The write-off uses a seeded reason, "Damaged return", in the existing reason catalog.
- **Refund methods:** cash (appears in the cash cut, from `cash_session_id`), the original payment method, store credit (writes a store credit entry), or a reduction of the account balance for credit sales (creates a receivable adjustment of type Return in the Customers block).
- **Loyalty:** the points earned on the sale are reversed in the program that granted them (Customers block).
- **Sale status:** the return transaction updates `returned_qty` and sets the sale to Partially returned or Returned.
- Immutable, like all documents. A mistake in a return is corrected by a new document with the authorization of a supervisor.

### 2.7 Reprints

| Table | Purpose | Key columns |
|---|---|---|
| `document_print_log` | Every print of an official document | `document_type_id`, `document_id`, `print_number`, `is_copy`, `printed_by`, `terminal_id`, `printer_role`, `printed_at` |

- The first print is the original. Every later print is marked COPY with its copy number, keeps the original number and is logged (chapter 6.8).
- The table is generic. Other blocks (cash cuts, quotes, delivery notes, statements) use it too, and it is defined here because the ticket is the first document that needs it.

## 3. Jobs, alerts and views

| Item | Type | Phase |
|---|---|---|
| Nightly sale integrity check (extra 21) | Job and alert, reading `vw_sale_integrity_issues` | P1 |
| Clean up abandoned drafts that never received a number | Job | P1 |
| Alert for held sales left for too long | Job and alert | P2 |
| Unusual cancellations, voids, overrides and returns by cashier | Views in the Reporting block (chapter 14.4) | P1 |
| Returns made outside the return window | View in the Reporting block | P1 |
| Customer purchase history, sales by job site | Views in the Reporting block | P1 |

**Integrity check:** the view lists sales where the lines do not add up to the header, the payments do not cover the total plus the rounding adjustment, the stored tax differs from a recalculation, a completed line of a stocked product has no stock movement, the cash session of a payment differs from the session of the sale, or a quantity breaks the decimals allowed by its presentation.

## 4. Audit and privileges

**Audited with `audit_log`:** the catalogs of this block.

**Not audited (immutable documents with their own history):** `sale`, `sale_line`, `sale_line_component`, `sale_payment`, `sales_return`, `sales_return_line`, `document_print_log`. Voids, overrides and returns carry their own authorization records.

**Privileges:** `pos_app` writes these tables. Triggers reject delete on all of them (except unnumbered drafts) and reject update on completed documents, except the status columns, `returned_qty` and `return_status_id` while a return is pending.

## 5. The completion transaction (summary)

One transaction does everything, and a failure in any step cancels the whole sale:

1. Take the ticket number from the `SALE_TICKET` sequence.
2. Save the final amounts, the customer snapshot and the cost snapshot.
3. Post the stock movements, with the kit components, through the Inventory function. A zero-stock sale is checked here and flagged if the setting allows it.
4. Save the payments, and create the receivable item, the store credit entry and the loyalty entries when they apply. When the sale fulfills an order, mark its reservations as Fulfilled and release them from the reserved stock.
5. Set the status to Completed.

The same transaction rule applies to a return.

## 6. Validation against the requirements

| Requirement | Covered by |
|---|---|
| Ch. 6.1 Sale flow | `sale`, held reference, quote conversion, repeat sale, customer, seller, delivery flag, zero-stock setting, lookup query |
| Ch. 6.2 Statuses | `sale_status`, cancellation rule, return statuses |
| Ch. 6.3 Kits | `sale_line_component`, kit reference on movements, whole-kit and component returns |
| Ch. 6.4 Prices and authorizations | Price trace, authorization columns, void columns |
| Ch. 6.5 Payments | `sale_payment`, card last four only, reserved SAT key |
| Ch. 6.6 Rounding | Exact total, `rounding_adjustment_amount`, cash tendered and change |
| Ch. 6.7 Returns | Return tables, refund methods, points reversal, price paid |
| Ch. 6.8 Tickets | `document_print_log` |
| Ch. 6.9 and 18 Numbering | `SALE_TICKET`, `SALES_RETURN` and `HELD_SALE` sequences |
| Ch. 4 rules 3, 5, 6, 7, 10 | Sequences, immutability, tax-included prices, tax columns, cost snapshot |
| Ch. 10.4, 10.5 | Campaign reference, savings, refund adjustment |
| Ch. 15.3 | Authorization references on lines, voids, returns, cancellations |
| Ch. 16.8 | Origin and paper ticket number for post-outage capture |
| Ch. 14.4 | Exception views by cashier |
| Ch. 19 (Sales rows) | Campaign reference, job site, PO number, outage origin, zero-stock authorization |
| Ch. 11.2 Orders | `source_order_id`, `source_order_line_id`, reservations fulfilled in the completion transaction |
| Ch. 6.7 Return window | Setting, `is_outside_return_window`, second authorization (amendment in section 8) |

## 7. Resolved points

All three review points were answered with the recommended option.

| # | Point | Resolution |
|---|---|---|
| 1 | Refund of one kit component | The kit price is attributed to the components in proportion to their list prices at the time of the sale, stored as `refund_share_amount` and never printed |
| 2 | Damaged returns in the kardex | A return movement plus a write-off movement |
| 3 | Unsaved sales | Autosaved as a Pending draft with no number. A held reference is given only when the cashier holds the sale |

## 8. Requirement amendment to record in chapter 19

The owner authorized it on 2026-12-09. It is listed in chapter 19 of the requirements, version 1.2.

| Section | Addition | Reason |
|---|---|---|
| Sales | Return window: a configurable number of days after the sale, off by default, after which a return needs the authorization of an administrator | Control of late returns (chapter 6.7) |

## 9. Change control

Changes only for a very important reason and with the owner's authorization. Every change is listed here.

| Date | Section | Change | Reason |
|---|---|---|---|
| | | None yet | |
