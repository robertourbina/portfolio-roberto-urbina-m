# POSLife: Database Design, Purchases Block

| Item | Value |
|---|---|
| Project | POSLife, point of sale for a hardware store in Mexico |
| Document | Database design, Section 2, block 8: Purchases |
| Version | 1.0 |
| Status | Approved and frozen. Baseline for the Purchases scripts and the later blocks |
| Date | Created 2026-12-16, approved 2026-12-18 |
| Baseline | POSLife-Requirements.md v1.5 (with the amendments of section 7), and the frozen Foundation, Catalog, Inventory, Customers, Sales, Cash and Quotes and orders design documents (v1.0) |
| Level of detail | Tables and key columns. SQL scripts come after the design is approved |

## 1. Scope and decisions

This block holds suppliers, their products, purchase requirements and orders, goods receiving, supplier invoices, payments and credit notes, and returns to suppliers. It lives in the `purchase` schema and follows the conventions of the Foundation document and the lookup rule of the Catalog document. Pesos only.

| Decision | Applied as |
|---|---|
| Cost and tax | The product cost excludes recoverable VAT. Supplier invoices store the net amount, the tax and the total separately |
| Tax entry | A supplier document can arrive with net prices, with tax-included prices, or with one global VAT amount. The system derives the net cost of each line by dividing by the rate or by spreading the global tax (section 3) |
| Receipt and invoice | Two documents: the goods receipt for the physical goods and the supplier invoice for the money, linked when both exist. A combined entry creates both from one supplier document, for small suppliers that issue only one |
| Supplier cost | Entered per supplier pack. The cost per base unit is derived with the conversion factor |
| Cost update | By the cost function of the Catalog block, called by the receiving process before the stock movement is posted |
| Stored balances | Invoices, credit notes and unapplied payments keep a stored balance next to their applications, updated in the same transaction with a row lock, as in the Customers block |
| Immutability | Receipts, payments, returns and applications are immutable. Corrections are reversing entries with authorization |

**Approved options and where they live**

| # | Option | Phase | Tables |
|---|---|---|---|
| 1 | Suppliers | P1 | `supplier`, `supplier_status`, `supplier_status_history`, `supplier_address` |
| 2 | Receiving without a purchase order | P1 | `supplier.allows_receiving_without_po` |
| 3 | Supplier products | P1 | `product_supplier` |
| 4 | One-time supplier | P1 | `supplier.is_one_time` |
| 5 | Suggested reorder and requirement | P1 | `purchase_requirement`, `purchase_requirement_line` |
| 6 | Purchase orders | P1 | `purchase_order`, `purchase_order_line`, `purchase_order_status`, `purchase_order_send_log` |
| 7 | Late delivery alerts | P1 | View, alert definition |
| 8 | Approval above a threshold | Prepared | Setting, `purchase_order.requires_approval` |
| 9 | Receiving | P1 | `goods_receipt`, `goods_receipt_line`, `goods_receipt_status`, `receipt_difference_type` |
| 10 | Cost update and alerts | P1 | Cost function, `repricing_candidate`, alert definitions |
| 11 | Location and back-orders | P1 | `goods_receipt_line.location_id`, reservation function |
| 12 | Inspection and quarantine | P2 | `inspection_result`, `quarantine_item` (Inventory) |
| 13 | Supplier price lists from Excel | P1 | Mass update tables (Catalog), `supplier_price_history` |
| 14 | Payables and payments | P1 | `supplier_invoice`, `supplier_payment`, `supplier_payment_application`, `supplier_payment_method` |
| 15 | Aging, statement, calendar | P1 | Views in Reporting |
| 16 | Returns to supplier | P1 | `supplier_return`, `supplier_return_line`, `supplier_credit_note` |
| 17 | Supplier performance, purchases by period | P1 | Views in Reporting |
| 18 | Orders without stock and product requests feed requirements | P2 | Source columns on `purchase_requirement_line` |
| 19 | Supplier advances | P2 | `supplier_payment.unapplied_amount` |
| 20 | Supplier cases | P2 | `supplier_case` and related tables |
| 21 | Suggested quantities from sales history | P2 | `purchase_requirement_line`, settings |
| 22 | Calendar of expected deliveries | P2 | View |
| 23 | Three-way match | P2 | `supplier_invoice_line`, `invoice_match` |
| 24 | Price comparison | P2 | View over `product_supplier`, `supplier_price_history` |
| 25 | Landed cost, supplier CFDI XML | P3 | Reserved columns |
| 26 | Prepared: early-payment discounts, attachments | Prepared | Reserved columns, attachment tables |
| 27 | Supplier pack and conversion | P1 | `product_supplier`, line columns |
| 28 | Preferred supplier | P1 | `product_supplier.is_preferred` |
| 29 | Reorder counts quantity on order | P1 | Requirement calculation |
| 30 | Requirements grouped into draft orders | P1 | `purchase_requirement_line.purchase_order_line_id` |
| 31 | Receiving tolerance | P1 | Settings, warning columns |
| 32 | Duplicate invoice detection | P1 | Unique index on `supplier_invoice` |
| 33 | One payment to several invoices, credit notes applied | P1 | `supplier_payment_application`, `supplier_credit_application` |
| 34 | Immutable receipts and payments | P1 | Triggers, reversal columns |
| 35 | Labels at receiving | P1 | `label_print_queue` (Catalog) |
| 36 | Supplier statement reconciliation | P2 | `supplier_statement_reconciliation` |
| 37 | Actual versus promised lead time | P2 | View |
| 38 | Close the pending lines of a partially received order (added in the final review) | P1 | `purchase_order_line.closed_base_qty`, `closed_at`, `close_reason_id` |
| 39 | Credit limit warning on purchase orders (added in the final review) | P1 | `purchase_order.credit_limit_warning` |
| 40 | List price plus two cascading discounts (added in the final review) | P1 | `product_supplier`, `purchase_order_line`, `goods_receipt_line` |
| 41 | One receipt covering several orders (added in the final review) | P1 | `purchase_order_line_id` on each receipt line |
| 42 | Supplier pack barcode (added in the final review) | P1 | `product_supplier.pack_barcode` |
| 43 | Internal barcode and label at receiving (added in the final review) | P1 | `INTERNAL_BARCODE` sequence, `label_print_queue` (Catalog) |
| 44 | Blind receiving (added in the final review) | P2 | `supplier.uses_blind_receiving`, setting |
| 45 | Quick creation of an unknown product (added in the final review) | P2 | `goods_receipt_line.is_new_product` |
| 46 | Change log for purchase orders after they are sent (added in the final review) | P2 | `purchase_order_change_log`, `purchase_change_type` |

## 2. Tables

### 2.1 Catalogs

| Table | Content | Key columns |
|---|---|---|
| `supplier_status` | Active, Inactive, Blocked | `code`, `name`, `allows_purchasing` |
| `purchase_requirement_status` | Open, Converted, Cancelled | `code`, `name` |
| `requirement_source` | Reorder suggestion, Manual, Customer order (P2), Product request (P2), Sales history (P2) | `code`, `name` |
| `purchase_order_status` | Draft, Approved, Sent, Partially received, Received, Cancelled | `code`, `name`, `is_final` |
| `goods_receipt_status` | Draft, Posted, Reversed | `code`, `name` |
| `receipt_difference_type` | None, Short, Over, Damaged | `code`, `name` |
| `inspection_result` (P2) | Accepted, Quarantine | `code`, `name` |
| `supplier_document_type` | Invoice, Informal note (non-fiscal). Credit notes have their own table | `code`, `name`, `is_fiscal`, `is_tax_recoverable` |
| `tax_entry_mode` | Net prices (tax added), Tax-included prices, Global tax amount | `code`, `name` |
| `supplier_invoice_status` | Open, Paid, Cancelled | `code`, `name` |
| `supplier_payment_method` | Bank transfer, Cash from a register, Petty cash fund | `code`, `name`, `creates_cash_movement` |
| `supplier_payment_status` | Posted, Cancelled | `code`, `name` |
| `supplier_return_status` | Draft, Posted, Closed, Cancelled | `code`, `name` |
| `supplier_return_resolution` | Pending, Credit note, Replacement | `code`, `name` |
| `purchase_change_type` (P2) | Quantity, Price, Expected date, Line added, Line removed, Other | `code`, `name` |

New rows in existing Foundation catalogs (data only): document types `SUPPLIER`, `PURCHASE_REQUIREMENT`, `PURCHASE_ORDER`, `GOODS_RECEIPT`, `SUPPLIER_RETURN` and `SUPPLIER_PAYMENT` (chapter 18) and `SUPPLIER_CASE` (new, section 8); reason types for supplier return, receipt reversal and supplier payment cancellation; authorization types for supplier blocking, receipt reversal, supplier payment above the employee limit, payment cancellation and supplier return.

### 2.2 Suppliers

| Table | Purpose | Key columns |
|---|---|---|
| `supplier` | Supplier master | `supplier_id`, `supplier_number` (global sequence), `name`, `legal_name`, `rfc`, `contact_name`, `contact_role`, `phone`, `email`, `credit_days`, `credit_limit_amount`, `lead_time_days`, `minimum_order_amount`, `supplier_status_id`, `allows_receiving_without_po`, `is_one_time`, `uses_blind_receiving`, `notes` |
| `supplier_status_history` | Every status change | `supplier_id`, `old_supplier_status_id`, `new_supplier_status_id`, `comment`, `changed_at`, `changed_by` |
| `supplier_address` | Addresses | `supplier_id`, `label`, `street_line`, `neighborhood`, `municipality`, `state`, `postal_code`, `is_default`, `is_active` |

- **Blocking** requires a comment, like customers. The history gives the date and the user. A blocked supplier cannot receive new purchase orders.
- **One-time supplier (option 4):** a quick record for an urgent purchase from a store the business does not normally use. Only the name is required, and `is_one_time` is true. It allows receiving without an order by default. Converting it to a full supplier sets the flag false and requires the rest of the data (contact, credit terms). The supplier keeps its number and its history.
- **Search:** trigram and unaccent index on the name, plain index on the RFC. The RFC is not unique, to allow a one-time supplier to be completed later.
- A supplier has one contact person with role (chapter 12.1).
- Audited with `audit_log`.

### 2.3 Supplier products

| Table | Purpose | Key columns |
|---|---|---|
| `product_supplier` | What each supplier sells | `product_supplier_id`, `product_id`, `supplier_id`, `supplier_part_number`, `supplier_description`, `pack_description`, `base_qty_per_pack` (`dom_qty`), `pack_barcode`, `list_price_amount` (`dom_unit_price`, list price per pack without tax), `discount_percent_1`, `discount_percent_2`, `pack_cost_amount` (generated: net cost per pack after the discounts), `unit_cost_amount` (generated: pack cost divided by base quantity per pack), `order_multiple_packs`, `minimum_order_packs`, `is_preferred`, `last_cost_at`, `is_active` |
| `supplier_price_history` | Every change of a supplier price | `product_supplier_id`, `old_list_price_amount`, `new_list_price_amount`, `old_discount_percent_1`, `new_discount_percent_1`, `old_discount_percent_2`, `new_discount_percent_2`, `old_pack_cost_amount`, `new_pack_cost_amount`, `changed_at`, `changed_by`, `change_source` (manual, mass update, receipt), `mass_update_batch_id` |

- **Several suppliers per product**, unique on (product, supplier, part number).
- **Pack and conversion (extra 27):** the supplier sells a pack, for example a box of 12 or a bag of 25 kg. `base_qty_per_pack` converts it to the base unit of the product. Orders and receipts are in packs, and stock is in base units. The supplier price is entered per pack, and `unit_cost_amount` is derived (answer 3).
- **Preferred supplier (extra 28):** at most one per product (partial unique index). Reorder suggestions use it.
- **Discounts (extra 40):** the price is entered as a list price per pack plus up to two cascading discounts, for example 10% and then 5%. The net cost of the pack is derived from them. When a supplier gives a net price, the list price is that price and the discounts are zero. The mass update tool changes the list price and the discounts, and the net cost follows.
- **Pack barcode (extra 42):** the code the supplier prints on the box, unique for each supplier. Receiving finds the supplier product by scanning it.
- **Order multiples:** `order_multiple_packs` rounds suggestions up. `minimum_order_packs` is the smallest order of the product, and `supplier.minimum_order_amount` is the smallest order of the supplier.
- **Price lists from Excel (option 13):** the price list file is loaded with the mass update tool of the Catalog block (the target is `product_supplier`, with rows seeded in `mass_update_field`). A trigger writes `supplier_price_history` with the batch.
- The supplier part number lives here, as chapter 12.1 defines it per supplier.

### 2.4 Purchase requirements and orders

| Table | Purpose | Key columns |
|---|---|---|
| `purchase_requirement` | Requirement document | `purchase_requirement_id`, `branch_id`, `requirement_number` (global sequence), `purchase_requirement_status_id`, `requirement_source_id`, `created_at`, `created_by`, `note` |
| `purchase_requirement_line` | Products to buy | `purchase_requirement_id`, `product_id`, `product_supplier_id`, `on_hand_base_qty`, `on_order_base_qty`, `suggested_base_qty`, `pack_qty` (rounded to the multiple), `reason_text`, `customer_order_line_id` (P2), `product_request_id` (P2), `purchase_order_line_id` |
| `purchase_order` | Purchase order | `purchase_order_id`, `branch_id`, `order_number` (global sequence), `supplier_id`, `purchase_order_status_id`, `order_date`, `expected_date`, `amount_without_tax`, `tax_amount`, `total_amount`, `duplicated_from_purchase_order_id`, `sent_at`, `credit_limit_warning`, `requires_approval`, `approved_by`, `approved_at`, `approval_authorization_record_id`, `cancelled_at`, `cancelled_by`, `cancel_reason_id`, `notes`, `row_version` |
| `purchase_order_line` | Order lines | `purchase_order_line_id`, `purchase_order_id`, `line_number`, `product_id`, `product_supplier_id`, `supplier_part_number_snapshot`, `description_snapshot`, `pack_qty`, `base_qty_per_pack`, `ordered_base_qty`, `received_base_qty`, `closed_base_qty`, `list_price_amount`, `discount_percent_1`, `discount_percent_2`, `pack_cost_amount`, `tax_profile_id`, `tax_rate_percent`, `amount_without_tax`, `tax_amount`, `total_amount`, `expected_date`, `closed_at`, `closed_by`, `close_reason_id` |
| `purchase_order_send_log` | Orders sent by email | `purchase_order_id`, `sent_to_email`, `sent_at`, `sent_by`, `result` |

- **Suggested reorder (option 5):** from the minimum stock and the reorder point, using the on-hand quantity (which includes quarantine) and the quantity already on order (extra 29). Products On hold are skipped. The suggestion is rounded up to the supplier's multiples and minimum. In Phase 2 the suggestion also uses sales history, lead time and safety stock (option 21).
- **From requirement to order (extra 30):** the requirement lines are grouped by the preferred supplier into draft purchase orders, and each line keeps the link to its order line.
- **Orders:** a draft can be edited. Approved, Sent, Partially received, Received and Cancelled follow the statuses of chapter 12.2. A cancelled order keeps its number. Duplicating a previous order copies it as a new draft and records `duplicated_from_purchase_order_id`.
- **Approval above a threshold is prepared and off:** a setting holds the amount, and when it is switched on, `requires_approval` is set for orders above it and an authorization is needed to move the order to Approved.
- **Printing** on the report printer (reprints marked COPY), **sending** by email logged in `purchase_order_send_log`.
- `received_base_qty` is a working column, updated by receiving under a row lock. The status becomes Partially received or Received from it.
- **Closing pending lines (extra 38):** when a supplier will not complete an order, the pending quantity of a line is closed with a reason (`closed_base_qty`, who and when). The pending quantity is the ordered quantity minus the received and the closed quantity. The order becomes Received when every line is received or closed, and it stops appearing as a late delivery.
- **Credit limit warning (extra 39):** when an order is approved, a warning appears if its total plus the open payables of the supplier exceed the supplier's credit limit. The warning is stored in `credit_limit_warning`. It does not block the order.
- **Late deliveries (option 7):** a view lists orders past `expected_date` (and lines past their own date) with the supplier and the pending lines, and an alert definition raises them. The calendar of expected deliveries (Phase 2) reads the same dates.

### 2.5 Goods receiving

| Table | Purpose | Key columns |
|---|---|---|
| `goods_receipt` | Goods receipt (document) | `goods_receipt_id`, `branch_id`, `receipt_number` (global sequence), `supplier_id`, `purchase_order_id`, `goods_receipt_status_id`, `supplier_document_type_id`, `supplier_document_number`, `supplier_document_date`, `tax_entry_mode_id`, `amount_without_tax`, `tax_amount`, `total_amount`, `supplier_invoice_id`, `received_at`, `received_by`, `terminal_id`, `reverses_goods_receipt_id`, `reversal_authorization_record_id`, `notes` |
| `goods_receipt_line` | Received items | `goods_receipt_line_id`, `goods_receipt_id`, `purchase_order_line_id`, `product_id`, `product_supplier_id`, `ordered_base_qty`, `received_pack_qty`, `base_qty_per_pack`, `received_base_qty`, `damaged_base_qty`, `receipt_difference_type_id`, `entered_pack_price_amount`, `discount_percent_1`, `discount_percent_2`, `pack_cost_amount`, `unit_cost_amount`, `tax_profile_id`, `tax_rate_percent`, `amount_without_tax`, `tax_amount`, `total_amount`, `location_id`, `inspection_result_id` (P2), `quarantine_item_id` (P2), `previous_last_cost`, `cost_change_percent`, `has_cost_alert`, `has_margin_alert`, `has_tolerance_warning`, `is_new_product`, `stock_movement_id` |

- **Modes:** against an order, in full or in part, or direct (no order). A direct receipt is allowed only for suppliers with `allows_receiving_without_po`. Products are entered by barcode scan, which finds the presentation or the supplier pack (by its pack barcode).
- **Several orders in one receipt (extra 41):** each receipt line carries its own purchase order line, so one delivery of a supplier can cover several orders. The order on the header is filled only when all lines belong to the same order.
- **Blind receiving (extra 44, Phase 2):** a setting, global or per supplier (`uses_blind_receiving`), hides the ordered quantity until the receiver has saved the count. The differences are shown afterwards.
- **Statuses:** Draft while the goods are being scanned and counted. Posting makes the receipt Posted and moves stock and cost in one transaction. A posted receipt is never edited or deleted. A mistake is corrected by reversing it, with the authorization of a supervisor. The reversal is a new receipt row that points to the original, and it reverses the stock movements through the stock function, so it is refused when the units have already left stock and the balance would go below zero. In that case a supplier return is used.
- **Supplier document:** the number and the date of the supplier's document, and its type (invoice, informal note).
- **Differences (chapter 12.3):** short, over or damaged, per line. Damaged units are not received into stock (`damaged_base_qty`) and can be returned to the supplier through a supplier return. Over-receipt is accepted with a warning above a configurable tolerance, and a price different from the order has the same warning (extra 31). The warning is stored in `has_tolerance_warning`.
- **Cost update (option 10):** posting calls the cost function of the Catalog block for each line, with the received quantity in base units and the net cost per base unit. The function keeps both costs (average and last purchase), writes `cost_history`, and the cost method setting decides which one margins use. The average is the weighted average of the on-hand quantity before the receipt (including quarantine) and the received quantity. When the on-hand quantity before the receipt is zero or negative, the average becomes the received cost. The cost function runs first, and then the stock movement is posted with that cost. When a receipt is reversed, the cost function removes the reversed quantity at the reversed cost from the weighted average, without rewriting the history, and keeps the current average when nothing would remain.
- **Cost alert:** when the new cost differs from the last cost by more than a configurable percentage, `has_cost_alert` is set and an alert is raised.
- **Margin alert:** when the new cost brings the margin of a product below the configured threshold, `has_margin_alert` is set and the product is listed in `repricing_candidate` for repricing.
- **Location (chapter 12.3):** assigned on receiving, to the product location of the Catalog block.
- **Back-orders:** after posting, the receiving process reserves the pending order lines of customers for the received products, oldest first, through the Inventory reservation function, and raises a notification (chapter 12.3).
- **Labels (extra 35):** when the cost or a price changes, a request is added to `label_print_queue` (Catalog block).
- **Internal barcode (extra 43):** when a received product has no barcode, receiving generates an internal barcode from the `INTERNAL_BARCODE` sequence for its base presentation and queues a label.
- **Unknown product (extra 45, Phase 2):** a product that is not in the catalog can be created from the receiving screen. It starts On hold, is linked to the supplier part number, and the line is flagged `is_new_product`, so a view lists the products waiting for price, tax and activation.
- **Inspection and quarantine (P2):** when a product has inspection specs, the receiver marks each line Accepted or Quarantine, with a note. Quarantine lines create a `quarantine_item` in the Inventory block, and units enter quarantine, not available for sale. The columns exist from Phase 1.

| Table | Purpose | Key columns |
|---|---|---|
| `repricing_candidate` | Products to reprice after a cost change | `product_id`, `goods_receipt_line_id`, `price_tier1_amount`, `new_margin_percent`, `threshold_percent`, `created_at`, `resolved_at`, `resolved_by` |

### 2.6 Supplier invoices and payables

| Table | Purpose | Key columns |
|---|---|---|
| `supplier_invoice` | Supplier document that creates a payable | `supplier_invoice_id`, `branch_id`, `supplier_id`, `supplier_document_type_id`, `supplier_document_number`, `supplier_document_date`, `due_date`, `tax_entry_mode_id`, `amount_without_tax`, `tax_amount`, `total_amount`, `balance_amount`, `supplier_invoice_status_id`, `purchase_order_id`, `goods_receipt_id`, `cfdi_uuid` (reserved, Phase 3), `early_payment_discount_percent`, `early_payment_discount_days` (prepared), `entered_by`, `entered_at`, `row_version` |
| `supplier_credit_note` | Credit note from a supplier | `supplier_credit_note_id`, `branch_id`, `supplier_id`, `supplier_return_id`, `supplier_document_number`, `supplier_document_date`, `amount_without_tax`, `tax_amount`, `total_amount`, `balance_amount`, `entered_by`, `entered_at` |
| `supplier_credit_application` | Credit note applied to an invoice | `supplier_credit_note_id`, `supplier_invoice_id`, `applied_amount`, `applied_at`, `applied_by`, `reverses_supplier_credit_application_id` |
| `supplier_invoice_receipt` | Link between invoices and receipts when one invoice covers several receipts | `supplier_invoice_id`, `goods_receipt_id` |

- **Net, tax and total are stored separately** (answer 1). A check keeps the total equal to the net plus the tax.
- **Due date:** the document date plus the credit days of the supplier.
- **Duplicate detection (extra 32):** a unique index on (supplier, supplier document number) among documents that are not Cancelled, so the same invoice cannot be entered twice.
- **Stored balance:** `balance_amount` is updated with each application in the same transaction under a row lock, and a check keeps it between zero and the total. A job compares the stored balances with the applications.
- **Informal documents:** a small supplier that issues only a note is entered with the document type Informal note, which is not fiscal and has no recoverable tax. The amount paid is the cost, so `amount_without_tax` holds the total, `tax_amount` is zero, and the tax mode is not used (section 3).
- **Corrections:** an invoice can be edited only while it has no payment applied. After that, it is cancelled only after its applications are reversed. Changes are audited.
- **Cost and invoice:** the cost of a product is the one entered at the receipt. If a separate invoice shows a different price, the difference appears in the three-way match (Phase 2), and in Phase 1 the receipt is reversed and entered again with the right price.
- Prepared and off: the early-payment discount columns. Supplier documents can be attached through the attachment tables. The reading of supplier CFDI XML files is Phase 3.

### 2.7 Combined entry for small suppliers

Some suppliers issue only one document. The receiving screen has a combined mode that, from that single supplier document, creates the goods receipt and the supplier invoice in the same transaction. Both use the same document number and date, the receipt points to the invoice (`goods_receipt.supplier_invoice_id`), and the invoice points back (`goods_receipt_id`).

- The two documents stay separate in the data, so the three-way match, the reversals and the payment all work the same way.
- A supplier document of type Informal note creates a payable and a receipt, with no recoverable tax.
- The combined mode is a screen option, not a different table.

### 2.8 Payments

| Table | Purpose | Key columns |
|---|---|---|
| `supplier_payment` | Payment to a supplier (document) | `supplier_payment_id`, `branch_id`, `payment_number` (global sequence), `supplier_id`, `payment_date`, `supplier_payment_method_id`, `amount`, `unapplied_amount`, `bank_account_id`, `reference`, `cash_movement_id`, `petty_cash_movement_id`, `supplier_payment_status_id`, `authorization_record_id`, `cancelled_at`, `cancelled_by`, `cancel_reason_id`, `created_by`, `created_at` |
| `supplier_payment_application` | Payment applied to an invoice | `supplier_payment_id`, `supplier_invoice_id`, `applied_amount`, `applied_at`, `applied_by`, `reverses_supplier_payment_application_id` |

- **Methods (chapter 12.5):** bank transfer, cash from a register, or the petty cash fund. A cash payment creates the matching cash movement in the Cash block (`cash_movement_id`), and a payment from the petty cash fund creates the petty cash movement (`petty_cash_movement_id`). Both follow the employee limits and the authorizations of chapter 8, and the movement takes its number from this payment.
- **One payment to several invoices (extra 33):** the applications spread the amount. Any part not applied stays in `unapplied_amount`. In Phase 2 it becomes a supplier advance, applied to later invoices (option 19).
- **Cancellation:** a payment is never deleted. Cancelling it sets the status to Cancelled, keeps the number, creates reversing applications that restore the invoice balances, and needs a supervisor authorization. A cash payment also gets a reversing cash movement.
- **Payment calendar, aging and supplier statement** are views in the Reporting block.
- **Supplier statement reconciliation (Phase 2):** their statement against the system, to find missing invoices and credit notes.

### 2.9 Returns to supplier

| Table | Purpose | Key columns |
|---|---|---|
| `supplier_return` | Return document | `supplier_return_id`, `branch_id`, `return_number` (global sequence), `supplier_id`, `goods_receipt_id`, `reason_id`, `supplier_return_status_id`, `supplier_return_resolution_id`, `replacement_goods_receipt_id`, `authorization_record_id`, `returned_at`, `returned_by`, `note` |
| `supplier_return_line` | Items returned | `supplier_return_id`, `product_id`, `base_qty`, `unit_cost`, `line_cost_amount`, `stock_movement_id`, `quarantine_item_id` (P2) |

- Posting creates the supplier return movement through the stock function, at the cost of the returned units. The return can come from available stock, from damaged goods at receiving, or (Phase 2) from quarantine.
- **Resolution:** a credit note, which creates a `supplier_credit_note` linked to the return, or a replacement, which arrives as a goods receipt linked through `replacement_goods_receipt_id`.
- A supplier case can be opened for a claim in Phase 2.

### 2.10 Phase 2 tables

| Table | Purpose | Key columns |
|---|---|---|
| `case_type` rows for suppliers | Delivery issue, Warranty claim, Price dispute, Quality issue, General inquiry | Same catalogs as the Customers cases |
| `supplier_case` | Case with a supplier | `supplier_case_id`, `branch_id`, `case_number` (global sequence), `supplier_id`, `case_type_id`, `case_priority_id`, `assigned_to`, `due_date`, `case_status_id`, `title`, `description`, `opened_at`, `closed_at` |
| `supplier_case_note` | Log of notes and calls | `supplier_case_id`, `case_note_type_id`, `note_text`, `created_at`, `created_by` |
| `supplier_case_link` | Related documents (receipt, invoice, return, order) | `supplier_case_id`, `reference_table`, `reference_id` |
| `supplier_invoice_line` | Lines of an invoice, for the three-way match | `supplier_invoice_id`, `product_id`, `qty`, `unit_price_amount`, `amount_without_tax`, `tax_amount` |
| `invoice_match` | Result of the three-way match | `supplier_invoice_id`, `purchase_order_id`, `goods_receipt_id`, `qty_difference`, `price_difference_amount`, `total_difference_amount`, `match_status`, `reviewed_by`, `reviewed_at`, `note` |
| `supplier_statement_reconciliation` | Their statement against ours | `supplier_id`, `period_from`, `period_to`, `supplier_balance_amount`, `our_balance_amount`, `difference_amount`, `note`, `reconciled_by`, `reconciled_at` |
| `purchase_order_change_log` | Changes to an order after it was sent (extra 46) | `purchase_order_id`, `purchase_order_line_id`, `purchase_change_type_id`, `old_value`, `new_value`, `reason_id`, `changed_at`, `changed_by` |

- Supplier cases reuse the priority, status and note type catalogs of the Customers cases.
- The three-way match compares the order, the receipt and the supplier invoice, and lists the differences. Price comparison between suppliers and the actual versus promised lead time are views over the data already stored.

## 3. How the tax of a supplier document is handled

The cost of a product is net. The supplier document can reach the system in three ways, chosen on the document (`tax_entry_mode`):

| Mode | What the clerk enters | How the net cost is found |
|---|---|---|
| Net prices | Price per pack without tax | The price is the net cost. The tax is added from the product's tax profile |
| Tax-included prices | Price per pack with tax | The price is divided by 1 plus the rate of the product's tax profile |
| Global tax amount | Prices without tax per line, and the tax of the whole document | The global tax is spread over the lines in proportion to their net amount, so the tax of each line is derived and the header tax equals what the supplier printed |

- The rate comes from the tax profile of each product and the rates table with effective dates (Foundation). A line with an exempt or 0% profile has no tax.
- Discounts apply to the pack price before tax. With tax-included prices, the tax is removed first.
- The line stores what was entered (`entered_pack_price_amount`) and the discounts, and the result (`pack_cost_amount`, tax and total), so the calculation can be reviewed.
- The totals of the document are checked against the sum of the lines, and a difference of a few cents from rounding goes to the largest line, as in the Sales block.
- **Recoverable tax:** for an invoice, the tax is recoverable and is not part of the cost. For an informal note, which is not a fiscal document, the tax cannot be recovered, so the cost of the product is the total paid. The tax mode does not apply to an informal note. The prices as paid are the cost.

## 4. Jobs and alerts (rows in the Foundation tables)

| Item | Type | Phase |
|---|---|---|
| Purchase order past its expected date | Alert definition and view | P1 |
| Cost different from the last cost | Alert definition | P1 |
| Margin below the threshold after a cost change | Alert definition | P1 |
| Supplier invoice due soon or overdue | Alert definition | P1 |
| Back-order available after receiving | Alert, raised by receiving | P1 |
| Check of stored balances against applications | Job and alert | P1 |
| Calendar of expected deliveries, late ones highlighted | View | P2 |
| Supplier case reminders | Job and alert | P2 |

## 5. Audit and privileges

**Audited with `audit_log`:** `supplier`, `supplier_address`, `product_supplier`, `supplier_invoice`, the catalogs of this block, and the new settings.

**Not audited (documents and ledgers with their own history):** `purchase_requirement`, `purchase_order` (status changes and its send log), `goods_receipt`, `supplier_payment`, `supplier_payment_application`, `supplier_credit_note`, `supplier_credit_application`, `supplier_return`, `supplier_price_history`, `repricing_candidate`.

**Privileges:** `pos_app` writes these tables. Triggers reject delete on all documents, reject any change to a Posted receipt, a payment application or a credit application, and reject a change to a supplier invoice that has applications. The stock and cost changes happen only through the Inventory and Catalog functions.

## 6. Validation against the requirements

| Requirement | Covered by |
|---|---|
| Ch. 12.1 Suppliers | `supplier`, status history, `product_supplier`, one-time supplier, receiving without order setting |
| Ch. 12.2 Requirements and orders | Requirement and order tables, multiples, duplicate order, print and email, late alerts, approval prepared |
| Ch. 12.3 Receiving | `goods_receipt`, barcode entry, differences, cost update, alerts, location, back-orders, inspection and quarantine (P2) |
| Ch. 12.4 Price lists | Mass update tool on `product_supplier` |
| Ch. 12.5 Payables and payments | `supplier_invoice`, `supplier_payment`, methods and cash movements, aging and calendar views, returns with credit note or replacement |
| Ch. 12.6 Phases | P1 tables, P2 tables of section 2.10, P3 reserved columns, prepared items |
| Ch. 12.7 and 18 Numbering | `SUPPLIER`, `PURCHASE_REQUIREMENT`, `PURCHASE_ORDER`, `GOODS_RECEIPT`, `SUPPLIER_RETURN` and `SUPPLIER_PAYMENT` sequences |
| Ch. 7.3 Cost | Cost function with net cost, both costs kept, margin on the net price |
| Ch. 7.1 Barcodes | Internal barcode and label queued at receiving |
| Ch. 8.2, 12.5 Cash | Cash and petty cash payments create the cash movement and follow the employee limits |
| Ch. 9.8 P2 | `product_request_id` on requirement lines, supplier of the request queries |
| Ch. 11.2 P2 | `customer_order_line_id` on requirement lines, back-order release |
| Ch. 13 Inventory | Receipt and supplier return movements, quarantine, reservations |
| Ch. 15.3 | Authorizations for blocking, reversal, payments above the limit, returns |
| Ch. 4 rules 3, 5 | Global sequences, no deletion of documents |

## 7. Requirement amendments to record in chapter 19

The extras approved in the review and the decisions on tax and documents add behavior to chapter 12, which is frozen. The owner authorized the first eleven on 2026-12-17 and the others, from the final review, on 2026-12-18. They are listed in chapter 19 of the requirements, version 1.5.

| Section | Addition | Reason |
|---|---|---|
| Purchases | Supplier cost is entered per supplier pack, with a conversion to base units, and orders and receipts are in packs | Suppliers sell boxes and bags, the store counts pieces and kilograms |
| Purchases | A preferred supplier per product, and reorder suggestions that count the quantity already on order and skip products On hold | A default supplier and no duplicate orders |
| Purchases | Purchase requirements grouped by preferred supplier into draft purchase orders | Chapter 12.2 starts from a requirement |
| Purchases | A supplier document can be entered with net prices, tax-included prices or a global tax amount, and the system derives the net cost | Suppliers show tax in different ways |
| Purchases | The goods receipt and the supplier invoice are separate documents, with a combined entry that creates both from one supplier document | Small suppliers issue only one document |
| Purchases | Informal (non-fiscal) supplier documents are accepted, with no recoverable tax | Small suppliers without invoices |
| Purchases | Receiving tolerance: a warning when the quantity received or the price differs from the order by more than a configured percentage | Errors at the dock |
| Purchases | Duplicate supplier invoice detection, one payment applied to several invoices, and credit notes applied to later invoices | Common payables errors and practices |
| Purchases | Receipts and payments are never edited or deleted, and corrections are reversals with authorization | Same rule as the other documents |
| Purchases | Labels requested at receiving when a cost or price changes | Shelf labels stay correct |
| Purchases | Phase 2: supplier statement reconciliation, actual versus promised lead time per supplier, and supplier cases with their own number | Control of suppliers |
| Purchases | The pending lines of a partially received purchase order can be closed with a reason | Suppliers often ship short, and the order should not stay late forever |
| Purchases | A warning when a purchase order plus the open payables of the supplier exceed its credit limit | The credit limit stored for the supplier is used |
| Purchases | Supplier price as a list price plus up to two cascading discounts, with the net cost derived | Hardware suppliers price this way |
| Purchases | One goods receipt can cover several purchase orders of the same supplier, and the supplier pack barcode can be used to receive | A delivery often serves several orders, and the scanned code is often the box code |
| Purchases | At receiving, a product without a barcode gets an internal barcode and a label request | Chapter 7.1 asks for internal barcodes for products without one |
| Purchases | Phase 2: blind receiving as a setting | Loss prevention |
| Purchases | Phase 2: quick creation of an unknown product from the receiving screen, On hold, linked to the supplier part number | New items arrive and the receiver should not stop the work |
| Purchases | Phase 2: change log for purchase orders after they are sent | Traceability |

## 8. Resolved points

All four review points were answered.

| # | Point | Resolution |
|---|---|---|
| 1 | One document or two | Two in the data (goods receipt and supplier invoice), with a combined mode on the receiving screen that creates both from one supplier document |
| 2 | Recoverable VAT on informal notes | An informal note is not fiscal, its tax is not recoverable, and the cost of the product is the total paid |
| 3 | One-time suppliers | They allow receiving without an order by default, and the setting can be changed |
| 4 | Over-receipt | Accepted with a warning above the configurable tolerance |

## 9. Change control

Changes only for a very important reason and with the owner's authorization. Every change is listed here.

| Date | Section | Change | Reason |
|---|---|---|---|
| | | None yet | |
