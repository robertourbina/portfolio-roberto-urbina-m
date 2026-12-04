# POSLife: Database Design, Catalog Block

| Item | Value |
|---|---|
| Project | POSLife, point of sale for a hardware store in Mexico |
| Document | Database design, Section 2, block 2: Catalog |
| Version | 1.0 |
| Status | Approved and frozen. Baseline for the Catalog scripts and the later blocks |
| Date | Created 2026-11-27, approved 2026-11-28 |
| Baseline | POSLife-Requirements.md v1.0 and POSLife-Database-Foundation.md v1.0 (both frozen) |
| Level of detail | Tables and key columns. SQL scripts come after the design is approved |

## 1. Scope and decisions

The Catalog block holds everything that describes what the store sells: products, classification, presentations, prices, barcodes, cost, kits, locations and the mass update tool. It lives in the `catalog` schema and uses the conventions of the Foundation document (naming, standard columns, domains, audit triggers).

| Decision | Applied as |
|---|---|
| Classification | One self-referencing table for department, category and subcategory |
| Cost | Stored per base unit. The cost of a presentation is derived from its conversion factor |
| Price tier names | Configurable |
| Barcodes | Unique across all products, enforced by the database |
| Search | `pg_trgm` and `unaccent` indexes on description and aliases |
| Lookup rule (all blocks) | A lookup table with codes for business values that users see, that reports group by, or that the administrator may extend (statuses, types, reasons). A check constraint for small fixed technical values that only the code uses (for example `change_source`, `label_type`, audit `operation`) |

**Approved options and where they live**

| # | Option | Phase | Tables |
|---|---|---|---|
| 1 | Product master | P1 | `product`, `product_status`, `product_type` |
| 2 | Classification | P1 | `product_class`, `brand` |
| 3 | Presentations | P1 | `product_presentation` |
| 4 | Four price tiers | P1 | `price_tier`, `presentation_price` |
| 5 | Barcodes and labels | P1 | `product_barcode`, `barcode_type`, `label_print_queue` |
| 6 | Cost and margin | P1 | `product_cost`, `cost_history` |
| 7 | Kits | P1 | `kit_component` |
| 8 | Stock control | P1 | Columns on `product` |
| 9 | Locations | P1 | `location`, `location_type`, `product_location` |
| 10 | Search aliases | P1 | `product_alias` |
| 11 | Quantity-based pricing | P1 | `presentation_price_break` |
| 12 | Price and cost history | P1 | `price_history`, `cost_history` |
| 13 | Equivalents and substitutes | P1 | `product_equivalent`, `product_relation_type` |
| 14 | Mass update tool | P1 | `mass_update_field`, `mass_update_batch`, `mass_update_item`, `mass_update_status`, `mass_update_item_status` |
| 15 | Receiving inspection specs | P1 field, P2 use | Column on `product` |
| 16 | Technical attributes, variants, discontinued, special order, price floor | P2 | Added later by migration |
| 17 | Lot, serial numbers, warranty, landed cost | P3 | Prepared only, added later |
| 18 to 21 | Tier names, department defaults, unique barcodes, search indexes | P1 | `price_tier`, `product_class`, `product_barcode`, indexes |
| 22 to 24 | Photos, scheduled price changes, weight and dimensions | P2 | Attachments (existing), `scheduled_price_change`, columns on `product` |

Product suppliers (several per product, with part number, cost, order multiples) are defined in the Purchases block. Special customer prices are defined in the Customers block.

## 2. Tables

### 2.1 Classification and brands

| Table | Purpose | Key columns |
|---|---|---|
| `product_class` | Department (level 1), category (level 2) and subcategory (level 3) | `product_class_id`, `parent_product_class_id`, `level` (1 to 3), `code`, `name`, `default_tax_profile_id`, `target_margin_rate`, `default_decimal_places`, `sort_order`, `is_active` |
| `brand` | Brands | `code`, `name` (unique), `is_active` |

- Department defaults (extra 19) are the nullable `default_` and `target_` columns on `product_class`. The application uses the nearest level that has a value, and the defaults only pre-fill the new product form and the imports.
- The levels are enforced by the database: a check ties a null parent to level 1, and a composite foreign key (`parent_product_class_id`, parent level) makes sure a category hangs from a department and a subcategory from a category.
- A product points to its most specific class. Roll-ups to department use the hierarchy in the reporting views.

### 2.2 Product master

| Table | Purpose | Key columns |
|---|---|---|
| `product_type` | Catalog: Stocked item, Kit, Service | `code`, `name`, `affects_stock` |
| `product_status` | Catalog: Active, Inactive, On hold | `code`, `name`, `is_sellable` |
| `product` | Product master | `product_id`, `product_code` (consecutive internal code from the global sequence, unique), `description`, `brand_id`, `product_class_id`, `product_type_id`, `product_status_id`, `base_unit_id` (`unit_of_measure`), `tax_profile_id`, `sat_product_service_id` (reserved), `is_returnable`, `min_stock_qty`, `max_stock_qty`, `reorder_point_qty`, `receiving_inspection_spec`, `notes` |

- Stock quantities are in the base unit.
- `receiving_inspection_spec` is free text, one check per line, shown at receiving (ch. 7.8 and 12.3). It is a P1 field and its use is P2.
- The activation rules (unit, presentation, tier 1 price, tax profile, cost) and "imported products start On hold" are application rules, with an exception report for products that are Active without cost or price (ch. 14.4). A database check cannot compare several tables.
- Products with history are deactivated, never deleted.
- The supplier part number lives in `product_supplier` (Purchases block), because ch. 12.1 defines it per supplier.
- Search: a trigram index on the unaccented description, and a unique index on `product_code`. The unaccent function needs an immutable wrapper function, which is a script detail.

### 2.3 Presentations

| Table | Purpose | Key columns |
|---|---|---|
| `product_presentation` | Ways to sell a product (piece, bag, box) | `product_presentation_id`, `product_id`, `unit_id`, `name`, `conversion_factor` (`dom_qty`, base units per presentation), `is_base`, `is_default_sale`, `decimal_places` (0 to 4), `sort_order`, `is_active` |

- Exactly one base presentation per product (`is_base`, factor 1), enforced by a partial unique index and a check. At most one `is_default_sale` per product.
- The decimal rule per presentation (ch. 7.9) is `decimal_places`.
- Example: washers are counted in pieces (base). A one-kilogram bag is a presentation with an approximate factor.
- A kit has one presentation, and its fixed price is its four prices.
- `decimal_places` must be 0 when the unit does not allow decimals (`unit_of_measure.allows_decimals`). This is an application check.

### 2.4 Prices

| Table | Purpose | Key columns |
|---|---|---|
| `price_tier` | Four tiers with configurable names | `tier_number` (1 to 4, unique), `name`, `is_active` |
| `presentation_price` | Current price per presentation and tier, tax included | `product_presentation_id`, `price_tier_id`, `price_amount` (`dom_unit_price`) |
| `presentation_price_break` | Quantity-based prices | `product_presentation_id`, `price_tier_id`, `min_qty`, `price_amount` |
| `price_history` | Every price change | `product_presentation_id`, `price_tier_id`, `old_price_amount`, `new_price_amount`, `changed_at`, `changed_by`, `change_source` (manual, mass update, import, scheduled), `mass_update_batch_id`, `reason` |

- Unique on (presentation, tier). Tier 1 always exists for an active product, and tier 1 can never be deactivated. If a customer's tier has no price, the application falls back to tier 1 (ch. 6.4).
- A trigger writes `price_history` on every insert or update of `presentation_price`. Price tables are not written to `audit_log`, because the history table already records who, when, old and new, and mass updates would flood the audit log.
- Net price and margin are calculated from the tax profile and the cost, not stored (ch. 4 rule 6, ch. 7.3).
- Price breaks apply from `min_qty`, which must be greater than 1 (quantity 1 is the normal price).

### 2.5 Cost

| Table | Purpose | Key columns |
|---|---|---|
| `product_cost` | Current cost per base unit, one row per product | `product_id`, `average_cost`, `last_cost`, `last_cost_at` (`dom_unit_price`) |
| `cost_history` | Every cost change | `product_id`, `old_average_cost`, `new_average_cost`, `old_last_cost`, `new_last_cost`, `changed_at`, `changed_by`, `source_document_type_id`, `source_document_id` |

- Cost is one of the three things the database controls through functions (ch. 4). `product_cost` is only written by the cost function, called from purchase receiving, and the function writes `cost_history` in the same transaction.
- The cost method (average, last purchase, or both with one used for margins) is a setting. Both costs are always kept, so changing the method needs no data migration.
- The cost of a presentation is `cost × conversion_factor`.
- Cost is kept apart from `product` so that register queries never read it. Visibility (administrator, owner and purchasing only, ch. 15.2) is enforced by the application.
- A kit has no cost row of its own. Its cost is derived from its components, and each sale keeps the cost snapshot per component.
- Each sale line keeps its own cost snapshot (Sales block, ch. 4 rule 10).

### 2.6 Barcodes and labels

| Table | Purpose | Key columns |
|---|---|---|
| `barcode_type` | Catalog: Manufacturer, Internal | `code`, `name` |
| `product_barcode` | Several barcodes per presentation | `product_presentation_id`, `barcode` (unique), `barcode_type_id`, `is_primary`, `is_active` |
| `label_print_queue` | Labels waiting to print (shelf and barcode) | `product_presentation_id`, `label_type`, `copies`, `requested_by`, `requested_at`, `printed_at` |

- The database enforces one owner per barcode across all products. A deactivated barcode stays reserved.
- Internal barcodes come from the `INTERNAL_BARCODE` global sequence, built as an in-store EAN-13 (prefix 20 to 29) with a check digit. The internal product code comes from `PRODUCT_CODE` (ch. 18). The exact format is confirmed in the technical design.
- The label queue lets a price change or a mass update request new shelf labels. The label printer role is reserved (ch. 17), so printing itself is application work.

### 2.7 Kits

| Table | Purpose | Key columns |
|---|---|---|
| `kit_component` | Fixed contents of a kit | `kit_product_id`, `component_presentation_id`, `component_qty` (`dom_qty`, in that presentation) |

- A kit is a product of type Kit with its own presentation and fixed price. Stock is virtual: selling a kit deducts the components, converted to base units (ch. 6.3).
- Unique on (kit, component). Components must be stocked items, so they cannot be kits or services. Stock deduction stays one level deep. This is an application check, with a database check on the component's product type.
- The cashier cannot modify a kit, and the ticket prints its components (Sales block).

### 2.8 Locations

| Table | Purpose | Key columns |
|---|---|---|
| `location_type` | Catalog: Sales floor, Back warehouse | `code`, `name` |
| `location` | Locations catalog | `location_type_id`, `aisle`, `shelf`, `level`, `bin`, `barcode` (prepared, P2 location barcodes), `is_active` |
| `product_location` | Where a product is kept | `product_id`, `location_id`, `is_primary` |

- Unique on (type, aisle, shelf, level, bin) and on (product, location).
- Pick lists sort by aisle, shelf, level and bin (ch. 11.2).
- Inventory per location and transfers are prepared: the future stock-by-location table will reference `location_id`.

### 2.9 Aliases, equivalents and substitutes

| Table | Purpose | Key columns |
|---|---|---|
| `product_alias` | Several names per product for search | `product_id`, `alias`, `is_active` |
| `product_relation_type` | Catalog: Equivalent, Substitute | `code`, `name`, `is_symmetric` |
| `product_equivalent` | Equivalents and substitutes | `product_id`, `related_product_id`, `product_relation_type_id`, `note` |

- Aliases have the same trigram and unaccent index as the description.
- An equivalent is stored once and read in both directions. A substitute is one-directional. A product cannot relate to itself.

### 2.10 Mass update tool

Also used for supplier price lists (ch. 12.4), which is why the tables are generic.

| Table | Purpose | Key columns |
|---|---|---|
| `mass_update_field` | Fields the administrator allows the tool to change | `field_code`, `label`, `target_table`, `target_column`, `data_type`, `allowed_operations` (value, percentage, amount), `requires_authorization`, `is_enabled` |
| `mass_update_batch` | One batch | `mass_update_batch_id`, `target_area` (product or supplier price list), `source_type` (filter or Excel), `source_attachment_id`, `mass_update_status_id` (previewed, authorized, applied, undone, cancelled), `row_count`, `error_count`, `authorization_record_id`, `created_by`, `applied_at`, `undone_at`, `undone_by`, `note` |
| `mass_update_status` | Catalog: Previewed, Authorized, Applied, Undone, Cancelled | `code`, `name` |
| `mass_update_item_status` | Catalog: Pending, Applied, Skipped, Error | `code`, `name` |
| `mass_update_item` | Old and new value per record and field | `mass_update_batch_id`, `record_id`, `field_code`, `old_value`, `new_value`, `mass_update_item_status_id`, `error_message` |

- Flow: select, preview (items stored with old and new values), authorize, apply, and undo the whole batch.
- Undo restores the old values. An item whose current value no longer equals the applied value is skipped and flagged, so later manual changes are not overwritten.
- Authorization uses `authorization_record` (type: mass update). The change goes through the same price and cost functions, so `price_history` records the batch.
- Import from a previous POS (products start On hold) is part of the Administration block and uses its own staging tables.

## 3. Audit and privileges

**Audited with `audit_log`:** `product_class`, `brand`, `price_tier`, `product`, `product_presentation`, `product_barcode`, `kit_component`, `location`, `product_location`, `product_equivalent`, `mass_update_field`, `mass_update_batch`.

**Not audited (own history instead):** `presentation_price`, `presentation_price_break` (`price_history`), `product_cost` (`cost_history`), `mass_update_item` (the batch is the record).

**Privileges:** `pos_app` reads and writes the catalog tables, but changes `product_cost` only by executing the cost function.

## 4. Validation against the requirements

| Requirement | Covered by |
|---|---|
| Ch. 7.1 Identification | `product`, `product_barcode`, `product_class`, `brand`, `PRODUCT_CODE` and `INTERNAL_BARCODE` sequences |
| Ch. 7.2 Presentations and prices | `product_presentation`, `presentation_price`, `price_tier` |
| Ch. 7.3 Cost | `product_cost`, `cost_history`, cost method setting |
| Ch. 7.4 Tax | `tax_profile_id` and `sat_product_service_id` on `product` |
| Ch. 7.5 Stock control | Min, max and reorder point on `product`, product type |
| Ch. 7.6 Locations | `location`, `product_location` |
| Ch. 7.7 Status | `product_status`, application activation rules |
| Ch. 7.8 Other | Inspection spec, `product_equivalent`, `label_print_queue`, mass update tables |
| Ch. 7.9 P1 list | Aliases, services, decimal rules, quantity pricing, price and cost history, non-returnable flag. Several suppliers per product in Purchases |
| Ch. 7.9 P2 and P3 | Added later by migration |
| Ch. 6.3 Kits | `kit_component`, product type Kit |
| Ch. 6.4 Price tiers | `price_tier`, tier 1 fallback in the application |
| Ch. 4 rules 6, 7, 10 | Prices with tax included, tax profile on product, cost snapshot in the sale line |
| Ch. 14.4 Exception reports | Products without cost or price, duplicate barcodes (covers imports only, see section 5) |
| Ch. 15.2 | Cost isolated in `product_cost` |
| Ch. 12.4 | Mass update tables shared with supplier price lists |
| Ch. 16.2 | Product import, in the Administration block |

## 5. Resolved points

All five review points were answered with the recommended option.

| # | Point | Resolution |
|---|---|---|
| 1 | Barcode uniqueness | Unique barcodes. The duplicate barcode report (ch. 14.4) covers import staging and rejected attempts |
| 2 | Kit components | Stocked items only |
| 3 | Price storage | One current price row plus `price_history` |
| 4 | Inspection spec | Free text, one check per line |
| 5 | Internal barcode format | In-store EAN-13 range with a check digit, confirmed in the technical design |

## 6. Change control

Changes only for a very important reason and with the owner's authorization. Every change is listed here.

| Date | Section | Change | Reason |
|---|---|---|---|
| | | None yet | |
