# POSLife: Database Design, Quotes and Orders Block

| Item | Value |
|---|---|
| Project | POSLife, point of sale for a hardware store in Mexico |
| Document | Database design, Section 2, block 7: Quotes and orders |
| Version | 1.0 |
| Status | Approved and frozen. Baseline for the Quotes and orders scripts and the later blocks |
| Date | Created 2026-12-10, approved 2026-12-15 |
| Baseline | POSLife-Requirements.md v1.4 (with the amendments of section 6), and the frozen Foundation, Catalog, Inventory, Customers, Sales and Cash design documents (v1.0) |
| Level of detail | Tables and key columns. SQL scripts come after the design is approved |

## 1. Scope and decisions

This block holds quotes, orders, layaways, deposits, pick lists and deliveries. It lives in the `sales_order` schema and follows the conventions of the Foundation document and the lookup rule of the Catalog document. Pesos only.

| Decision | Applied as |
|---|---|
| Quote prices | Locked until the quote expires. A supervisor can extend the validity |
| Order prices | Locked when the order is confirmed. Only a supervisor can change them, and every change is logged |
| Reservations | Only confirmed orders and layaways reserve stock, through the Inventory reservation table. A quote or a draft order reserves nothing |
| Deposits | Each deposit receipt is tied to its order or layaway and keeps its own remaining amount, in a ledger with a stored balance |
| Layaways | An order of type Layaway that reuses the same lines and reservations, with its own agreement document and time limit |
| Fulfillment | An order is fulfilled by sales. Each sale updates the fulfilled quantities and marks its reservations Fulfilled in the completion transaction (Sales block) |
| Delivery | A delivery note belongs to a completed sale, so one order can ship in several trips |
| Table names | `customer_order` and `customer_order_line`, because `order` is a reserved word in SQL |

**Approved options and where they live**

| # | Option | Phase | Tables |
|---|---|---|---|
| 1 | Quote header, validity, statuses | P1 | `quote`, `quote_status` |
| 2 | Quote lines | P1 | `quote_line` |
| 3 | Notes, conditions, printing, email | P1 | `document_condition`, `quote_send_log` |
| 4 | Revisions, alternatives, partial conversion | P1 | `quote_revision`, `quote_revision_line`, `quote_line.is_alternative`, `converted_qty` |
| 5 | Lost reason and conversion report | P1 | `quote.lost_reason_id`, view in Reporting |
| 6 | Follow-up reminders | P1, case link P2 | `quote.follow_up_date`, job and alert |
| 7 | Orders | P1 | `customer_order`, `customer_order_line`, `order_status`, `order_type` |
| 8 | Reservations | P1 | `reservation` (Inventory), `reserved_until` |
| 9 | Back-orders and partial fulfillment | P1 | `customer_order_line.fulfilled_qty`, view |
| 10 | Pick list by location | P1 | `pick_list`, `pick_list_line`, `pick_list_status` |
| 11 | Customer pickup | P1 | `fulfillment_method`, pickup columns on `customer_order` |
| 12 | Purchase requirement and back-order release | P2 | `customer_order_line.purchase_requirement_line_id` |
| 13 | Deposits | P1 | `deposit`, `deposit_movement`, `deposit_status`, `deposit_movement_type` |
| 14 | Layaways | P1 | `order_type`, `layaway_agreement` |
| 15 | Cancellation refund rule | P1 | `cancellation_rule`, cancellation columns on `customer_order` |
| 16 | Delivery | P1 | `delivery`, `delivery_line`, `delivery_status`, `delivery_status_log` |
| 17 | Drivers and vehicles | P1 | `driver`, `vehicle` |
| 18 | Delivery fees | P1 | `delivery_zone`, `delivery_fee_rule`, setting for the service item |
| 19 | Proof of delivery | P1 | `delivery.delivered_to_name`, `proof_attachment_id` |
| 20 | License and insurance alerts, rescheduling | P2 | Date columns, `delivery.attempt_number`, `rescheduled_from_delivery_id` |
| 21 | Prepared: payment on delivery, route planning, cost tracking | Prepared | Reserved columns on `delivery` |
| 22 | Quote to order conversion | P1 | `customer_order.source_quote_id`, `customer_order_line.source_quote_line_id` |
| 23 | Re-price an expired quote | P1 | `quote_revision`, `quote_revision_line`, `quote.is_repriced` |
| 24 | Standard conditions | P1 | `document_condition` |
| 25 | Special-order flag | P1 | `customer_order_line.is_special_order` |
| 26 | Order change history | P1 | `customer_order_change_log`, `order_change_type` |
| 27 | Delivery contact and partial delivery notes | P1 | `delivery.contact_name`, `delivery_line` |
| 28 | Alerts | P1 | Alert definitions and jobs |
| 29 | Deposit liability report | P1 | View in Reporting |
| 30 | Delivery photo, time windows | P2 | Attachments, columns added later |
| 31 | Repeat an order | P2 | `customer_order.repeated_from_order_id` added later |
| 32 | Customer status check | P1 | Application rule, warning on quotes |
| 33 | Stored copies | P1 | `stored_document` (Foundation), `stored_document_id` columns |
| 34 | Open orders and deposits in the customer summary | P2 | View in Reporting |
| 35 | Locked price below cost (added in the final review) | P1 | `customer_order_line.below_cost_authorization_record_id`, authorization type |
| 36 | Pickup confirmation (added in the final review) | P1 | `order_pickup` |
| 37 | Delivery zone by postal code (added in the final review) | P1 | `delivery_zone_postal_code` |
| 38 | Customer notices (added in the final review) | P2 | `notice_template`, `notification_outbox` (Foundation) |
| 39 | Import quote lines from Excel (added in the final review) | P2 | Import framework of the Administration block |

## 2. Tables

### 2.1 Catalogs and rules

| Table | Content | Key columns |
|---|---|---|
| `quote_status` | Open, Converted, Expired, Rejected | `code`, `name`, `is_final` |
| `order_status` | Draft, Confirmed, Partially fulfilled, Fulfilled, Cancelled | `code`, `name`, `is_final` |
| `order_type` | Order, Layaway | `code`, `name`, `uses_agreement` |
| `fulfillment_method` | Delivery, Pickup | `code`, `name` |
| `pick_list_status` | Open, Picked, Cancelled | `code`, `name` |
| `deposit_status` | Open (with a remaining amount), Closed (nothing remains, the ledger shows how), Cancelled (receipt made by mistake) | `code`, `name` |
| `deposit_movement_type` | Applied to a sale, Refunded as cash, Refunded as store credit, Retained after cancellation, Reversal | `code`, `name`, `sign` |
| `delivery_status` | Pending, Prepared, On route, Delivered, Failed or returned, Cancelled (note made by mistake before dispatch) | `code`, `name`, `is_final` |
| `order_change_type` | Quantity, Price, Promised date, Line added, Line removed, Fulfillment method, Other | `code`, `name` |
| `document_condition` | Reusable standard conditions text | `code`, `name`, `condition_text`, `applies_to` (quote, order or both), `is_default`, `is_active` |
| `cancellation_rule` | Refund rule of cancellations (chapter 11.3) | `order_type_id`, `refund_method` (cash or store credit), `retained_percent`, `special_order_retained_percent`, `is_active` |
| `delivery_zone` | Delivery zones | `code`, `name`, `base_fee_amount`, `is_active` |
| `delivery_fee_rule` | Fee by zone and order amount | `delivery_zone_id`, `min_order_amount`, `max_order_amount`, `fee_amount`, `is_free` |
| `delivery_zone_postal_code` | Postal codes of each zone, so the address suggests the zone and the fee | `delivery_zone_id`, `postal_code` (unique) |
| `notice_template` (P2) | Text of customer notices | `code`, `channel`, `subject`, `body_text`, `is_active` |
| `driver` | The store's own drivers | `employee_id`, `license_number`, `license_expiry_date`, `phone`, `is_active` |
| `vehicle` | The store's own vehicles | `code`, `plate`, `description`, `insurance_expiry_date`, `inspection_expiry_date`, `is_active` |

New rows in existing Foundation catalogs (data only): document types `QUOTE`, `ORDER`, `DEPOSIT_RECEIPT`, `LAYAWAY_AGREEMENT`, `DELIVERY_NOTE` and `PICK_LIST` (chapter 18); reason types for lost quote, order cancellation and failed delivery; authorization types for quote validity extension, order price change, order cancellation, deposit receipt cancellation and deposit refund; the payment method "Customer deposit".

- A setting holds the product that is sold as the delivery fee (a service item of the Catalog block).
- Dates of license, insurance and inspection are stored from the first version. Their alerts are Phase 2.
- The dispatcher decides the load of a vehicle. There are no weight or dimension fields (chapters 11.4 and 22).
- The cancellation rule is configurable per order type. A special-order line can have its own retention percentage, so the exceptions of chapter 11.3 are data and not code.

### 2.2 Quotes

| Table | Purpose | Key columns |
|---|---|---|
| `quote` | Quote header | `quote_id`, `branch_id`, `quote_number` (global sequence), `customer_id`, `prospect_name`, `prospect_phone`, `prospect_email`, `job_site_id`, `prepared_by`, `quote_status_id`, `revision_number`, `quote_date`, `valid_until`, `original_valid_until`, `validity_authorization_record_id`, `price_tier_id`, `customer_name_snapshot`, `is_repriced`, `document_condition_id`, `conditions_text`, `notes`, amounts, `follow_up_date`, `follow_up_done_at`, `lost_reason_id`, `lost_note`, `closed_at` |
| `quote_line` | Quote lines | `quote_line_id`, `quote_id`, `line_number`, `product_id`, `product_presentation_id`, `product_description_snapshot`, `qty`, `converted_qty`, `is_alternative`, `alternative_of_quote_line_id`, price and tax columns |
| `quote_revision` | Header of each earlier revision | `quote_revision_id`, `quote_id`, `revision_number`, the header columns of the quote as they were (customer or prospect, job site, `valid_until`, `price_tier_id`, `is_repriced`, conditions, notes, amounts), `revised_by`, `revised_at`, `reason` |
| `quote_revision_line` | Lines of each earlier revision | `quote_revision_id`, `line_number`, `product_id`, `product_presentation_id`, `product_description_snapshot`, `qty`, `is_alternative`, `alternative_of_line_number`, price and tax columns as they were |
| `quote_send_log` | Quotes sent by email | `quote_id`, `revision_number`, `sent_to_email`, `sent_at`, `sent_by`, `result`, `stored_document_id` |

- **Customer or prospect:** a quote has a customer from the customer file, or a prospect with a name and a contact, and at least one of the two (check constraint). The prospect becomes a customer when someone creates the file, and the quote is then linked.
- **Number and mistakes:** the quote number comes from the global sequence when the quote is first saved. A quote is never deleted. A quote made by mistake is closed as Rejected with a seeded reason such as "Entered by mistake".
- **Validity:** `valid_until` is the quote date plus the validity setting (one week by default). A supervisor can extend it, which keeps `original_valid_until` and the authorization. A job marks expired quotes. Prices are locked until the end of that date.
- **Price and tax columns** are the same as in a sale line: tier, price source, list price, unit price, campaign and its saving, manual discount, reason, authorization, tax profile and rate, net amount, tax and total, rounded per line. The kit components are not copied. They are resolved from the Catalog at conversion, because a kit has a fixed price.
- **Alternatives:** a substitute or equivalent is a line flagged `is_alternative`, linked to the line it replaces. Alternatives are not in the totals. The customer picks one, and conversion uses the chosen lines.
- **Revisions:** changing a quote that was already printed or sent creates a new `revision_number`. The earlier header and lines are copied, as they were, into `quote_revision` and `quote_revision_line`, so each revision can be reviewed and reprinted in full. The current quote and its lines always hold the latest revision. Re-pricing an expired quote (extra 23) is a new revision with current prices and a new validity, flagged `is_repriced`. The expired revision stays in the history. Revision tables are read-only.
- **Statuses:** Open, Converted, Expired, Rejected. A partially converted quote stays Open, and each line keeps `converted_qty`, updated under a row lock by the sale or order that converts it. When all lines are fully converted, the status becomes Converted.
- **Lost reason:** required when the quote is Rejected or Expired. It uses the existing reason catalog (type lost quote) and feeds the conversion report.
- **Follow-up reminder** is a date before the expiry. A job raises an alert, and in Phase 2 a case of type Quote follow-up can be linked through `customer_case_link` (Customers block).
- **Email sending** is logged in `quote_send_log`, with a stored copy of what was sent (extra 33). In Phase 2, sending moves to the notification outbox.
- **Printing** goes to the report printer, with reprints marked COPY in `document_print_log` (Sales block).
- A quote for a blocked customer, or one with an overdue balance, shows a warning (extra 32).
- A line below cost shows a warning when the quote is saved, to users with cost permission (extra 35). In Phase 2 the lines of a quote can be imported from an Excel list (extra 39), through the import framework of the Administration block.

### 2.3 Orders and layaways

| Table | Purpose | Key columns |
|---|---|---|
| `customer_order` | Order or layaway header | `customer_order_id`, `branch_id`, `order_number` (global sequence), `order_type_id`, `order_status_id`, `customer_id`, `job_site_id`, `source_quote_id`, `prepared_by`, `order_date`, `promised_date`, `grace_days`, `confirmed_at`, `confirmed_by`, `fulfillment_method_id`, `delivery_customer_address_id`, `delivery_address_text`, `delivery_contact_name`, `delivery_contact_phone`, `is_ready_for_pickup`, `ready_for_pickup_at`, `pickup_authorized_person`, `po_number`, `document_condition_id`, `conditions_text`, `notes`, amounts, `cancelled_at`, `cancelled_by`, `cancel_reason_id`, `cancellation_rule_id`, `retained_amount`, `refund_amount`, `cancellation_authorization_record_id`, `row_version` |
| `customer_order_line` | Order lines | `customer_order_line_id`, `customer_order_id`, `line_number`, `product_id`, `product_presentation_id`, `product_description_snapshot`, `qty`, `fulfilled_qty`, `cancelled_qty`, `is_special_order`, `source_quote_line_id`, `purchase_requirement_line_id` (Phase 2), `below_cost_authorization_record_id`, price and tax columns |
| `layaway_agreement` | The agreement of a layaway (document) | `layaway_agreement_id`, `agreement_number` (global sequence), `customer_order_id` (unique), `agreed_total_amount`, `valid_until`, `terms_text`, `stored_document_id`, `created_at`, `created_by` |
| `customer_order_change_log` | Changes after confirmation (extra 26) | `customer_order_id`, `customer_order_line_id`, `order_change_type_id`, `old_value`, `new_value`, `reason_id`, `authorization_record_id`, `changed_at`, `changed_by` |
| `order_pickup` | Each pickup of goods by a customer (extra 36) | `order_pickup_id`, `customer_order_id`, `sale_id`, `collected_by_name`, `is_authorized_person`, `collected_at`, `handed_by`, `note` |

- **Statuses:** Draft (editable, no reservation, prices not locked), Confirmed, Partially fulfilled, Fulfilled, Cancelled.
- **Number:** `order_number` is empty while the order is a Draft and comes from the global sequence at confirmation, as with the ticket number of a sale. A Draft that is never confirmed consumes no number and can be deleted. From confirmation on, an order is never deleted, and a cancelled order keeps its number.
- **Confirmation:** an order always has a customer from the customer file. A blocked customer cannot confirm it (extra 32). Confirming locks the prices, creates the reservations for the stocked lines, and sets `confirmed_at`. A configurable minimum deposit can be required to confirm a layaway (open point 4).
- **Price lock (answer 1):** after confirmation a price change needs a supervisor, is written to the change log with its authorization, and never changes a fulfilled quantity.
- **Locked price below cost (extra 35):** chapter 10.4 blocks selling below cost, and a locked price is a promise to the customer. When a quote or order converts to a sale and the cost has risen above the locked price, the sale proceeds only with supervisor authorization to honor the price. On a sale it is stored in the authorization of the line (price source "Quote locked price", Sales block), and on an order line in `below_cost_authorization_record_id`. It is logged.
- **Reservations:** one reservation row per stocked line in the Inventory block, with the order as source and `reserved_until` equal to the promised date plus the grace days. Only the available quantity is reserved. The rest of the line is a **back-order**, shown by a view as quantity minus fulfilled, cancelled and reserved. When goods arrive, receiving reserves back-orders oldest first and sends an alert (Purchases block, chapter 12.3).
- **Fulfillment:** the order is fulfilled by one or more sales. Each sale updates `fulfilled_qty` under a row lock and marks the reservation Fulfilled in the completion transaction, and the order status becomes Partially fulfilled or Fulfilled. A check keeps `fulfilled_qty` plus `cancelled_qty` within `qty`.
- **Special-order lines (extra 25):** a line flagged `is_special_order` is bought for the customer, and the cancellation rule uses it for the retention percentage.
- **Pickup:** for pickup orders, `is_ready_for_pickup` and its date mark the order as ready, with the name of the authorized person. The sale at pickup is linked to the order as usual, and each handover is recorded in `order_pickup`, with the name of the person who collected the goods, whether that person is the authorized one, the time and the employee who handed them over. An order can be collected in several parts.
- **Layaway:** the order type Layaway reuses these tables and requires a `layaway_agreement` with the time limit. The reservations follow the agreement date as `reserved_until`. When the limit passes, a job releases the reservations and cancels the layaway with the reason "Layaway expired" (open point 1).
- **Cancellation (chapter 11.3):** the active `cancellation_rule` for the order type decides the retained percentage, with a different percentage for special-order lines, and the refund method. The result is stored on the order (`retained_amount`, `refund_amount`) and applied to the deposits as deposit movements. A supervisor authorizes a cancellation that has deposits.
- Orders are linked to sales through the Sales block columns `source_order_id` and `source_order_line_id`. Their foreign keys are added here.

### 2.4 Pick lists

| Table | Purpose | Key columns |
|---|---|---|
| `pick_list` | Pick list (document) | `pick_list_id`, `branch_id`, `pick_list_number` (global sequence), `customer_order_id`, `pick_list_status_id`, `created_at`, `created_by`, `picked_at`, `picked_by` |
| `pick_list_line` | Items to pick | `pick_list_id`, `customer_order_line_id`, `product_id`, `location_id`, `location_sort_key`, `qty_to_pick`, `picked_qty` |

- The location and its sort key (aisle, shelf, level, bin) are copied from the primary product location (Catalog block), so the list is printed in walking order and stays stable.
- Printing goes to the report printer and reprints are logged.

### 2.5 Deposits

| Table | Purpose | Key columns |
|---|---|---|
| `deposit` | Deposit receipt (document) | `deposit_id`, `branch_id`, `receipt_number` (global sequence), `customer_id`, `customer_order_id`, `deposit_status_id`, `received_amount`, `remaining_amount`, `payment_method_id`, `card_last_four`, `reference`, `cash_session_id`, `terminal_id`, `received_at`, `received_by`, `idempotency_key`, `stored_document_id` |
| `deposit_movement` | Ledger of the deposit | `deposit_movement_id`, `branch_id`, `deposit_id`, `deposit_movement_type_id`, `amount`, `balance_after_amount`, `source_document_type_id`, `source_document_id`, `source_line_id`, `cash_session_id`, `store_credit_entry_id`, `authorization_record_id`, `reverses_deposit_movement_id`, `created_at`, `created_by` |

- **Tied to its order (answer 2):** a deposit always belongs to an order or layaway, and keeps its own `remaining_amount`. It is a balance in favor of the customer, held until it is applied or refunded.
- **Stored balance:** `remaining_amount` is updated with the ledger entry in one transaction under a row lock, and a check keeps it between zero and the received amount. The ledger is immutable.
- **Applied to the sale:** the final sale has a payment row with the method "Customer deposit". The deposit movement points to the sale and its payment row through the source columns, so the Sales block needs no new column.
- **Refund:** a deposit refund in cash is recorded with its cash session, in store credit it creates a store credit entry. Both need the authorization defined by the cancellation rule.
- **Retention:** the retained part after a cancellation is a movement of type Retained. It is money the store keeps, reported separately.
- **Cancelled receipt:** a receipt made by mistake is cancelled with a reversing movement and a supervisor authorization. It keeps its number.
- **Cash:** deposits received in cash and deposit refunds in cash have their `cash_session_id`, so the Cash block reads them for the expected cash: the deposits in the line "customer deposits" and the refunds in the line "cash refunds". A cancelled receipt does not count.
- **Liability:** a view in the Reporting block lists deposits with a remaining amount, by customer and age (extra 29).

### 2.6 Deliveries

| Table | Purpose | Key columns |
|---|---|---|
| `delivery` | Delivery note (document) | `delivery_id`, `branch_id`, `delivery_number` (global sequence), `sale_id`, `customer_order_id`, `customer_id`, `job_site_id`, `delivery_address_text`, `delivery_zone_id`, `contact_name`, `contact_phone`, `planned_date`, `driver_id`, `vehicle_id`, `delivery_status_id`, `prepared_at`, `prepared_by`, `dispatched_at`, `delivered_at`, `delivered_to_name`, `proof_attachment_id`, `failed_reason_id`, `attempt_number`, `rescheduled_from_delivery_id`, `stored_document_id`, reserved columns below |
| `delivery_line` | Items on a delivery | `delivery_id`, `sale_line_id`, `qty`, `delivered_qty` |
| `delivery_status_log` | Every status change | `delivery_id`, `delivery_status_id`, `changed_at`, `changed_by`, `note` |

- **Address:** from the job site or the customer address, copied to the delivery as text, with the contact person who receives the goods (extra 27).
- **Partial deliveries:** a sale can ship in several deliveries, each with its own note and number, and `delivery_line` says which quantities travel on which trip.
- **Fee:** the delivery fee is a service line on the sale, chosen from `delivery_fee_rule` by zone and order amount.
- **Delivery lists** per driver and per day come from a view in the Reporting block. The dispatcher decides the load.
- **Proof (chapter 11.4):** the name of the person who received it, and optionally an image of the signature stored as an attachment. A photo of the delivery uses the same attachment tables (Phase 2).
- **Failed or returned:** the reason is required, and the delivery can be rescheduled with a new note that points to the failed one (Phase 2, with `attempt_number`). A failed delivery does not change stock. If the customer refuses the goods, a sales return is made. A delivery note made by mistake before dispatch is set to Cancelled and keeps its number.
- **Reserved, switched off:** `amount_to_collect`, `collected_amount`, `collected_by` (payment on delivery), `stop_order`, `distance_km` (route planning) and `delivery_cost_amount` (cost tracking).
- A stored copy of the signed or delivered note can be kept with `stored_document_id` (extra 33).

## 3. Jobs and alerts (rows in the Foundation tables)

| Item | Type | Phase |
|---|---|---|
| Expire quotes past their validity | Job (existing definition) | P1 |
| Quote about to expire, follow-up due | Job and alert | P1 |
| Release reservations past the promised date plus grace | Job (existing definition), alert before the release | P1 |
| Release expired layaways | Job (existing definition) | P1 |
| Layaway near its limit | Alert definition | P1 |
| Order past the promised date | Alert definition | P1 |
| Delivery not closed the same day | Alert definition | P1 |
| Back-order available after receiving | Alert, raised by receiving | P1 |
| License, insurance or inspection about to expire | Alert definition | P2 |
| Customer notices (order ready for pickup, delivery on route, quote about to expire) | Notification outbox with templates | P2 |

## 4. Audit and privileges

**Audited with `audit_log`:** `order_type`, `document_condition`, `cancellation_rule`, `delivery_zone`, `delivery_fee_rule`, `driver`, `vehicle` and the other catalogs of this block.

**Not audited (documents with their own history):** `quote` (with `quote_revision`), `customer_order` (with `customer_order_change_log`), `deposit` (with `deposit_movement`), `delivery` (with `delivery_status_log`), `pick_list`, `layaway_agreement`.

**Privileges:** `pos_app` writes these tables. Triggers reject delete on all documents, reject any change to deposit movements, and reject changes to a Confirmed order outside the logged paths. A Draft order has no number and can be deleted. From confirmation on, an order is never deleted.

## 5. Validation against the requirements

| Requirement | Covered by |
|---|---|
| Ch. 11.1 Quotes | `quote`, `quote_line`, validity and extension, locked prices, revisions, alternatives, partial conversion, lost reason, reminders, email, printing |
| Ch. 11.2 Orders | `customer_order`, reservations, grace period and alert, back-orders, pick list by location, pickup, Phase 2 purchase requirement link |
| Ch. 11.3 Deposits and layaways | `deposit`, `deposit_movement`, `layaway_agreement`, `cancellation_rule` |
| Ch. 11.4 Delivery | `delivery`, statuses, drivers and vehicles, lists per driver and day, fees by zone or amount, proof, prepared columns |
| Ch. 11.5 and 18 Numbering | `QUOTE`, `ORDER`, `DEPOSIT_RECEIPT`, `LAYAWAY_AGREEMENT`, `DELIVERY_NOTE` and `PICK_LIST` sequences |
| Ch. 6.1 | Quote conversion and delivery flag, through the Sales block links |
| Ch. 9.8 P2 | Quote follow-up case link, PO number on the order |
| Ch. 14.4 | Stored copies of delivery notes and the other documents |
| Ch. 15.3 | Authorizations for validity extension, price change, cancellation, deposit refund |
| Ch. 16.7 | Jobs for quote expiry, order and layaway release |
| Cash block | Deposits and refunds in cash feed the cut |
| Ch. 10.4 | Locked price below cost honored only with supervisor authorization |
| Ch. 4 rules 3, 5 | Global sequences, no deletion of documents |

## 6. Requirement amendments to record in chapter 19

The extras approved in the review and the decisions on prices and deposits add behavior to chapter 11, which is frozen. The owner authorized them on 2026-12-15. They are listed in chapter 19 of the requirements, version 1.4.

| Section | Addition | Reason |
|---|---|---|
| Quotes and orders | A quote can be converted into an order, in full or in part, keeping the locked prices | A quote often becomes a reserved order |
| Quotes and orders | An expired quote can be re-priced as a new revision with current prices, keeping the history | Faster than retyping the quote |
| Quotes and orders | Reusable standard conditions for quotes, orders and layaways | Consistent wording |
| Quotes and orders | Order prices are locked when the order is confirmed and changed only by a supervisor | The customer pays what was agreed |
| Quotes and orders | Changes to a confirmed order are logged with a reason | Traceability of quantities and dates |
| Quotes and orders | Each deposit is tied to its order or layaway and keeps its own remaining amount, and a report lists the money held for customers by age | Deposits are money the store owes |
| Quotes and orders | A blocked customer cannot confirm an order, and a quote shows a warning for a blocked or overdue customer | Avoids reserving stock and taking deposits where the store should not serve |
| Quotes and orders | Delivery contact on the delivery, and one delivery note per trip when an order ships in parts | The driver needs a contact, and an order can ship in several trips |
| Quotes and orders | Stored copies of quotes sent, delivery notes, deposit receipts and layaway agreements | The exact original can be reprinted |
| Quotes and orders | Alerts for orders past the promised date, quotes about to expire, layaways near their limit and deliveries not closed the same day | Follow-up without manual checks |
| Quotes and orders | Phase 2: delivery photo and time windows, repeat an order, open orders and deposits in the customer summary | Proof, speed and a better view at the register |
| Quotes and orders | A delivery note made by mistake before dispatch can be Cancelled, and keeps its number | Numbered documents are never deleted |
| Quotes and orders | A locked quote price below the current cost is honored at conversion only with supervisor authorization, and a quote shows a warning when a line is below cost | A locked price is a promise to the customer, and chapter 10.4 blocks sales below cost |
| Quotes and orders | Phase 2: customer notices by email or WhatsApp (order ready for pickup, delivery on route, quote about to expire) | Fewer calls to the customers |
| Quotes and orders | Phase 2: the lines of a quote can be imported from an Excel list | Contractors send material lists |

## 7. Resolved points

All four review points were answered.

| # | Point | Resolution |
|---|---|---|
| 1 | Layaway that expires with a deposit | The job releases the stock and cancels the layaway. If the cancellation rule says store credit, the refundable part is credited automatically. If it says cash, it stays as the customer's deposit balance until it is refunded at the counter |
| 2 | Quote revisions | Full revision tables for the header and the lines (`quote_revision`, `quote_revision_line`), instead of a JSON snapshot |
| 3 | Delivery after the sale | A delivery note always belongs to a completed sale. Payment on delivery stays prepared and off |
| 4 | Minimum deposit | A setting with a minimum deposit percentage to confirm a layaway, off by default |

## 8. Change control

Changes only for a very important reason and with the owner's authorization. Every change is listed here.

| Date | Section | Change | Reason |
|---|---|---|---|
| | | None yet | |
