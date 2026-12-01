# thrumble.opticals — Complete Feature Guide

> **Platform Banner:** **Thrumble** (`thrumble.opticals`)  
> **Domain:** Optical Retail, Optometry Clinic & Spectacle Lens Laboratory ERP  
> **Codebase Path:** `/home/hexpit/thrumble/opticals`

---

## 1. Executive Overview

**thrumble.opticals** is a vertical-specific Optical Store Management ERP built under the **Thrumble** banner. Unlike generic retail billing software, it connects the clinical optometry counter, eyewear showroom Point of Sale (POS), in-house lens surfacing/edging laboratory, 8-point optical Quality Control (QC), Indian GST tax invoicing, and after-sales frame repair & warranty tracking into a single workflow.

### Ideal Target Business in India
- **Independent Optical Boutiques & Showrooms** offering on-site eye testing and custom prescription spectacles.
- **Optometry Clinics with Dispensing Counters** needing structured OD/OS refraction records, optical transposition, and prescription-linked sales orders.
- **Multi-Branch Eyewear Chains & In-House Surfacing/Edging Labs** tracking frame stock across depots, automated lab job cards, QC rejections/rework, and GST billing (B2C & B2B with GSTIN).

### Core Value Proposition
1. **End-to-End Prescription-to-Delivery Lifecycle:** Creating a POS order with prescription lenses automatically reserves branch inventory, calculates intra-state or inter-state Indian GST, generates a GST Tax Invoice, records any advance payment receipt, and spawns an immutable **Lab Job Card** with the patient's exact OD/OS prescription and eye measurements.
2. **Clinical Optometry Precision:** Built-in `0.25 D` step refraction capture (SPH, CYL, Axis, ADD, Prism, Base, Distance/Near VA, PD), optical range validation (`PrescriptionService`), spherical equivalent computation, and plus/minus cylinder transposition.
3. **Shop-Floor Lab & 8-Point QC Accountability:** Technicians move jobs across a 9-stage pipeline with audit logs (`LabJobLog`) and must pass an 8-point ANSI/ISO-aligned QC checklist before an order transitions to `ready_for_delivery` (or is routed to `rework`).
4. **Role-Tailored Workspaces:** Five dedicated dashboards (`admin`, `manager`, `optometrist`, `lab_technician`, `cashier`) with sidebar navigation gated by `User::canAccess()` and a 1-click demo role switcher.

### Quick Codebase Metrics

| Metric | Verified Count / Value | Source |
|---|---|---|
| **Active Web Modules** | 10 functional modules (+ 5 schema-ready back-office modules) | `app/Http/Controllers/`, `database/migrations/` |
| **Eloquent Models** | 35 models | `app/Models/` |
| **HTTP Routes** | 33 web routes (+ `/up` health check; 0 API routes) | `routes/web.php`, `bootstrap/app.php` |
| **Controllers & Services** | 11 feature controllers (+ base `Controller`), 3 domain services | `app/Http/Controllers/`, `app/Services/` |
| **User Roles** | 5 primary role groups (`admin`, `manager`, `optometrist`, `lab_technician`, `cashier`) | `app/Models/User.php`, `DatabaseSeeder.php` |
| **Core Stack** | Laravel 13 (`^13.17`), PHP `^8.3`, Livewire 4 (`^4.4`), Blade + Tailwind CSS + Alpine.js | `composer.json`, `package.json`, `layouts/app.blade.php` |
| **Automated Tests** | 3 test suites (Feature workflow, GST unit, Prescription unit) | `tests/Feature/`, `tests/Unit/` |

---

## 2. Technology Stack & Architecture

Verified directly from `composer.json`, `package.json`, `vite.config.js`, `bootstrap/app.php`, and `resources/views/layouts/app.blade.php`:

| Layer | Technology / Package | Notes from Codebase |
|---|---|---|
| **Backend Framework** | PHP `^8.3`, Laravel Framework `^13.17` | Uses Laravel 13 streamlined `bootstrap/app.php` routing & exception configuration |
| **Architecture Pattern** | MVC + Service Layer | Thin controllers delegating core tax, order-to-lab, and clinical calculations to `GstTaxService`, `OrderLifecycleService`, and `PrescriptionService` |
| **Database** | SQLite (default in `.env.example`) / MySQL-compatible migrations | 10 migration files (3 Laravel system + 7 Optical ERP schema files creating 34 optical tables and extending `users`) |
| **Frontend UI** | Blade Templates, Tailwind CSS, Alpine.js, Livewire `^4.4` | `layouts/app.blade.php` loads Tailwind CSS, Alpine.js 3.x, Chart.js, and Google Fonts (`Plus Jakarta Sans`) via CDN, plus `@livewireStyles`/`@livewireScripts`. `package.json` also includes `@tailwindcss/vite ^4.0.0`, `vite ^8.0.0`, `alpinejs ^3.17.5`, `chart.js ^4.6.1`, `lucide ^1.73.0` |
| **Authentication & Session** | Laravel `web` session guard (`eloquent` `User` provider) | `SESSION_DRIVER=database`, `QUEUE_CONNECTION=database`, `CACHE_STORE=database` in `.env.example`; password hashing via `hashed` cast |
| **PDF / Barcode / QR Packages** | `barryvdh/laravel-dompdf ^3.1`, `picqer/php-barcode-generator ^3.3`, `simplesoftwareio/simple-qrcode ^4.2` | Installed in `composer.json` (see *Implementation Notes* in Section 9 — not yet invoked in controllers/views; printing currently uses browser `window.print()` CSS) |
| **Developer & QA Tooling** | PHPUnit `^12.5.12`, Mockery `^1.6`, Faker `^1.23`, Laravel Pint `^1.27`, Pail `^1.2.5`, Collision `^8.6` | Feature & Unit tests use `RefreshDatabase` |

---

## 3. User Roles & Access Control

Authentication is managed by `AuthController` using Laravel's session-based `web` guard (`config/auth.php`). Self-registration is disabled (`Route::middleware('guest')` exposes only `/login`). Inactive users (`is_active = false`) are blocked at login and their session is immediately invalidated.

### Defined Roles (`App\Models\User`)

`User` maps role strings via helper methods and `canAccess(string $module)` for sidebar navigation visibility (`resources/views/layouts/app.blade.php`):

| Role Group | Accepted `users.role` Strings | Seeded Demo Account | Dashboard View | Accessible Modules (`User::canAccess`) |
|---|---|---|---|---|
| **Super Admin / Owner** | `admin`, `super_admin`, `owner` | `admin@thrumble.opticals` | `dashboard.admin` (Executive Owner) | **All modules** (`dashboard`, `pos`, `prescriptions`, `customers`, `orders`, `laboratory`, `repairs`, `inventory`, `invoices`) |
| **Store Manager** | `manager`, `store_manager`, `branch_manager` | `manager@thrumble.opticals` | `dashboard.manager` (Store Operations) | `dashboard`, `pos`, `prescriptions`, `customers`, `orders`, `laboratory`, `repairs`, `inventory`, `invoices` |
| **Optometrist** | `optometrist`, `doctor` | `optom@thrumble.opticals` | `dashboard.optometrist` (Clinical Station) | `dashboard`, `prescriptions`, `customers`, `orders` |
| **Lab Technician** | `lab_technician`, `technician` | `lab@thrumble.opticals` | `dashboard.laboratory` (Lab Workbench) | `dashboard`, `laboratory`, `repairs` |
| **POS Cashier / Sales** | `cashier`, `sales`, `sales_executive` | `cashier@thrumble.opticals` | `dashboard.cashier` (POS Counter) | `dashboard`, `pos` (`cashier`/`sales`), `prescriptions` (`cashier`), `customers`, `orders`, `repairs` (`cashier`), `inventory` (`cashier`), `invoices` (`cashier`) |

*Note on Demo & Staff Fields:*
- `users` also tracks `company_id`, `branch_id`, `phone`, `commission_rate` (`decimal(5,2)`), and `is_active`.
- Authenticated routes include a **1-Click Role Switcher** (`GET /auth/switch/{role}` and `GET /auth/login-as/{id}`) in the top bar, and the login page includes JS `fillCredentials()` quick-fill cards for all 5 seeded roles (default seeded password: `Password@123`).
- See Section 9 (*Implementation Notes*) regarding route-level middleware enforcement.

---

## 4. Detailed Module-by-Module Feature Breakdown

### 4.1 Authentication & Role Switching (`AuthController`)
- **Session Login & Logout:** Email/password validation, "Remember me" support, active-account check (`is_active`), session regeneration, and `session(['active_role' => $user->role])` tracking.
- **Demo Role Switcher:** `switchRole($role)` logs in the first user matching `$role` (falling back to `User::first()`); `loginAs($userId)` switches directly to a specific user ID.

### 4.2 Role-Tailored Dashboards (`DashboardController`)
The root route `GET /` dynamically renders one of five Blade dashboards based on the authenticated user's role:
- **Executive Admin Dashboard (`dashboard.admin`):** Today's & monthly sales (`₹`), active lab job count, total inventory valuation (calculated at `purchase_price × totalQuantity()`), total registered customers, active lens lab pipeline table (top 5), recent sales orders (top 6), and recent optical prescriptions (top 5).
- **Store Manager Dashboard (`dashboard.manager`):** Today's & monthly branch sales, orders in lab, orders ready for fitting (`order_status = 'ready_for_delivery'`), low-stock reorder alert count (`totalQuantity() <= min_stock_alert`), and branch order pipeline table.
- **Optometrist Clinical Dashboard (`dashboard.optometrist`):** Today's refractions count, total prescriptions archived, progressive lens Rx count, patients without any prescription (`Customer::doesntHave('prescriptions')`), quick `+ Start New Eye Refraction` CTA, and recent 8 prescriptions table with formatted OD/OS powers.
- **Laboratory Technician Dashboard (`dashboard.laboratory`):** Stage metric cards (`Surfacing`, `Edging & Mounting`, `QC Pending`, `Dispatched`, `Rework Jobs`), active non-completed lab jobs queue with priority badges (`urgent`/`normal`) and OD/OS snapshot, plus pending frame repairs (`received` / `in_repair`).
- **POS Cashier Dashboard (`dashboard.cashier`):** Today's total payment collections, mode breakdown (`Cash`, `UPI / QR`, `Card`), open `CashRegister` lookup, spectacles ready for customer delivery & balance settlement table, and today's counter receipts feed.

### 4.3 Customer CRM & Patient Profiles (`CustomerController`, `Customer`)
- **Customer Directory & Search (`/customers`):** Paginated list (15 per page) with prescription count, sales order count, loyalty points balance, and search across `name`, `phone`, `email`, and `customer_code`.
- **Patient Registration (`/customers/create`, `POST /customers/store`):**
  - Captures `name`, `phone`, `email`, `gender` (`male`, `female`, `other`, `unspecified`), `date_of_birth`, `anniversary_date`, `address`, `city`, `state`, `state_code` (GST state code, e.g., `27`), `pincode`, `gstin` (15-char for B2B billing), and `medical_notes` (e.g., cataract history, dry eye, allergies).
  - Auto-generates unique `customer_code` (`CUST-YYYY-XXXX`) and binds to the logged-in user's `company_id` and `branch_id`.
- **360° Patient Profile (`/customers/{id}`):** Displays contact/location summary, quick actions (`+ New Refraction / Rx` pre-selecting the customer, `+ POS Sale`), chronological prescription history with formatted OD/OS powers, and spectacle/contact lens order history with due balances.

### 4.4 Clinical Optometry & Prescriptions (`PrescriptionController`, `PrescriptionService`, `Prescription`)
- **Prescription Registry & Search (`/prescriptions`):** Paginated list (15/page) searchable by customer name, phone, or `prescription_number`.
- **Clinical Refraction Entry (`/prescriptions/create`, `POST /prescriptions/store`):**
  - Supports pre-selected `customer_id` from CRM, examination date, 1-year default `expiry_date`, `doctor_name`, `clinic_hospital`, and `prescription_type` (`single_vision`, `progressive`, `bifocal`, `reading`, `computer`, plus DB enum values `distance`, `occupational`).
  - Independent **Right Eye (OD)** and **Left Eye (OS)** refraction grid in `0.25 D` steps:
    - Sphere (`od_sph`, `os_sph`), Cylinder (`od_cyl`, `os_cyl`), Axis (`0–180°`), Addition (`od_add`, `os_add`), Prism (`od_prism`, `os_prism`), Prism Base (`UP`, `DOWN`, `IN`, `OUT`), Distance Visual Acuity (`od_va_distance`, `os_va_distance`, e.g., `6/6`), and Near VA (`od_va_near`, `os_va_near`, e.g., `N6`).
  - Pupillary Distance (`pd_distance`, `pd_near` in mm) and `clinical_notes`.
  - Auto-generates `prescription_number` (`RX-YYYYMMDD-XXXX`) and digitally verifies/signs the record (`is_verified = true`, `verified_by`, `created_by`).
- **Printable Prescription Card & Optical Calculations (`/prescriptions/{id}`):**
  - Displays formatted power strings (`Prescription::formatPower('OD'|'OS')`), pupillary distances, clinical notes, and digital verification footer with browser print button (`window.print()`).
  - **Optical Transposition (`PrescriptionService::transpose`):** Automatically computes and displays the transposed cylinder equivalent (`New SPH = SPH + CYL`, `New CYL = -CYL`, `New AXIS = AXIS > 90 ? AXIS - 90 : AXIS + 90`, normalizing `0` to `180`).
  - **Clinical Math Helpers (`PrescriptionService`):** Provides `validateOpticalValues()` (checks SPH `[-25.00, +25.00]`, CYL `[-10.00, +10.00]`, mandatory Axis `[0, 180]` when CYL ≠ 0, ADD `[+0.50, +4.50]`) and `calculateSphericalEquivalent()` (`SPH + CYL / 2`). *(Note: controller `store()` currently uses Laravel request validation rules rather than calling `validateOpticalValues()` directly.)*

### 4.5 Optical Point of Sale (POS) (`PosController`, `OrderLifecycleService`)
- **Interactive Alpine.js POS Terminal (`/pos`):**
  - **Catalog Browser & Filtering:** Live client-side filtering across product categories (`All Items`, `Frames`, `Lenses`, `Contact Lenses`, `Sunglasses`) and instant search by product name, SKU, or barcode.
  - **Barcode / SKU Scanner Input:** Pressing `Enter` in the search box runs `scanBarcode()`, matching exact `barcode` or case-insensitive `sku`, adding the item to the cart, and clearing the input for the next scan.
  - **Optical Spec Badges:** Product cards display frame shape/rim type or lens refractive index, MRP strikethrough, and selling price (`₹`).
  - **Customer & Prescription Linking:** Selecting a customer triggers an AJAX fetch (`GET /pos/prescriptions/{customerId}`) to populate their historical prescriptions and auto-select the latest Rx.
  - **Real-Time Cart & GST Preview:** Adjust line quantities, view per-item HSN code and GST rate, and preview Taxable Subtotal, CGST, SGST, Grand Total, Advance Deposit, and Balance on Delivery.
  - **Payment Modes:** Supports `upi`, `cash`, `card`, and `bank_transfer` (plus `store_credit` in DB schema).
- **Atomic Order Creation (`OrderLifecycleService::createSalesOrder`):** Wrapped in `DB::transaction`, executing 5 steps in one submit:
  1. Creates `SalesOrder` (`ORD-YYYYMMDD-XXXX`) with `order_status = 'confirmed'` and calculates per-line & aggregate CGST/SGST/IGST via `GstTaxService`.
  2. Reserves branch stock by incrementing `InventoryStock.reserved_quantity` for catalog items.
  3. Records advance `Payment` receipt (`RCT-YYYYMMDD-XXXX`) if `advance_amount > 0`, updating `paid_amount`, `balance_amount`, and `payment_status` (`unpaid`, `partially_paid`, `paid`).
  4. **Auto-spawns `LabJobCard`** (`LJC-YYYYMMDD-XXXX`, `in_house`, stage `job_created`) whenever any line item has `item_type` in `['lens', 'frame_with_lens']`, snapshotting linked `Prescription` and `EyeMeasurement` JSON and advancing `order_status` to `in_lab`.
  5. **Auto-generates `Invoice`** (`INV-YYYYMMDD-XXXX`) with `place_of_supply`, tax totals, and B2B flag (`is_b2b = !empty($customer->gstin)`).

### 4.6 Sales Orders, Balance Collection & Delivery (`OrderController`, `SalesOrder`)
- **Order Listing & Search (`/orders`):** Paginated table (15/page) with filter by `order_status` and search by `order_number`, customer name, or phone.
- **Order Lifecycle Statuses:** `draft`, `confirmed`, `in_lab`, `lab_completed`, `qc_passed`, `ready_for_delivery`, `delivered`, `cancelled`.
- **Order Detail Workspace (`/orders/{id}`):**
  - Displays line items (`hsn_code`, `eye_target` [`none`/`OD`/`OS`/`both`], unit price, GST %, line total), full GST breakdown, linked OD/OS prescription card, customer info, and linked Lab Job Card status.
  - **Balance Payment Collection (`POST /orders/{id}/payment`):** Collects partial or full remaining `balance_amount`, creates a `Payment` receipt (`RCT-YYYYMMDD-XXXX`), and recalculates `paid_amount`, `balance_amount`, and `payment_status`.
  - **Customer Delivery Handover (`POST /orders/{id}/deliver`):** Marks `order_status = 'delivered'` and timestamps `delivered_at`.

### 4.7 Lens Processing Laboratory & 8-Point Quality Control (`LaboratoryController`, `QualityControlController`, `LabJobCard`, `QualityControl`)
- **Lab Kanban / Pipeline Board (`/laboratory`):**
  - Stage filter tabs with live job counts (`All Jobs`, `Job Created`, `Surfacing & Coating`, `Edging & Mounting`, `QC Pending`, `Completed`).
  - Job cards showing `job_number`, priority (`normal`, `urgent`, `express`), customer & order link, OD/OS optical snapshot, technician, and stage badge.
- **Lab Job Card Workbench (`/laboratory/{id}`):**
  - Displays **Immutable Optical Job Specifications** (`optical_specifications` JSON) for OD & OS (SPH, CYL, Axis, ADD, monocular PD, fitting height, lens profile, frame model).
  - **9-Stage Pipeline Transitions (`POST /laboratory/{id}/stage`):** `job_created` → `lens_picked` → `surfacing` → `coating` → `edging` → `frame_mounting` → `qc_pending` → `completed` (or `rework`).
  - Every transition calls `LabJobCard::transitionStage()`, recording an audit entry in `lab_job_logs` (`from_stage`, `to_stage`, `remarks`, `user_id`, timestamp). Setting stage to `completed` updates `completed_at` and marks the parent `SalesOrder` as `ready_for_delivery`.
- **Mandatory 8-Point Optical QC Verification (`POST /laboratory/{id}/qc`):**
  1. `check_lens_power_sph_cyl_axis` — SPH / CYL / Axis Power Verified
  2. `check_optical_center_pd` — Optical Center & PD Aligned
  3. `check_fitting_height` — Fitting / Segment Height Verified
  4. `check_lens_edging_bevel_fit` — Edging Bevel & Groove Fit Snug
  5. `check_lens_surface_scratches_coating` — Surface Clean (Zero Scratches/Crazing)
  6. `check_frame_four_point_alignment` — Frame 4-Point Bench Alignment
  7. `check_screws_and_lens_security` — Screws Tight & Lens Firm
  8. `check_cleanliness_and_presentation` — Cleanliness & Case Packaging
  - **QC Decision Outcomes:**
    - `passed`: Upserts `QualityControl` record with inspector ID & timestamp, transitions lab job to `completed`, and moves `SalesOrder` to `ready_for_delivery`.
    - `rejected`: Captures `rejection_reason`, routes lab job to `rework`, and keeps `SalesOrder` in `in_lab`.

### 4.8 Product Catalog & Inventory Stock Control (`InventoryController`, `Product`, `ProductFrame`, `ProductLens`, `ProductContactLens`)
- **Optical Product Catalog (`/products`):**
  - Filterable grid by `product_type` (`frame`, `lens`, `contact_lens`, `sunglasses`, `accessory`).
  - **Create Optical Product Modal (`POST /products/store`):** Captures `name`, `brand_id`, `category_id`, `product_type`, `hsn_code`, unique `sku`, unique `barcode`, `purchase_price`, `mrp`, `selling_price`, `tax_rate` (`12%`, `18%`, `5%`, `0%`), and `initial_stock`.
  - Automatically creates specialized optical extension records:
    - `ProductFrame`: `frame_shape` (`aviator`, `wayfarer`, `round`, `cat_eye`, `rectangle`, `square`, `oval`, `geometric`, `browline`), `frame_material` (`acetate`, `titanium`, `metal`, `tr90`, `plastic`, `wood`, `carbon_fiber`), `rim_type` (`full_rim`, `semi_rimless`, `rimless`), `gender`, `frame_size`, `eye_size`, `bridge_width`, `temple_length`.
    - `ProductLens`: `lens_index` (`1.50`, `1.56`, `1.60`, `1.67`, `1.74`), `lens_design` (`single_vision`, `bifocal_kt`, `bifocal_d`, `progressive_standard`, `progressive_digital_freeform`, `anti_fatigue`, `office_occupational`), `lens_material` (`cr39`, `polycarbonate`, `trivex`, `high_index_resin`, `mineral_glass`), `coating`, `is_photochromic`, `is_blue_cut`, `is_polarized`.
    - `ProductContactLens` (schema + seeded): `base_curve`, `diameter`, `wear_duration`, `water_content`, `pack_size`.
  - When `initial_stock > 0`, initializes `InventoryStock` in the branch's default `Warehouse` and writes an `initial_stock` ledger row in `InventoryMovement`.
- **Inventory & Stock Register (`/inventory`):**
  - Displays total inventory valuation (`purchase_price × totalQuantity()`), catalog SKU count, warehouse depot summary, per-product barcode/SKU, cost price, selling price, available stock, reserved stock (`reserved_quantity`), and automated `Low Stock` vs `In Stock` badge (`totalQuantity() <= min_stock_alert`).

### 4.9 Indian GST Tax Invoicing (`InvoiceController`, `GstTaxService`, `Invoice`)
- **GST Tax Calculation Engine (`GstTaxService::calculateLineTax`):**
  - Compares branch `state_code` against customer `state_code`.
  - **Intra-State Supply:** Splits tax into equal `CGST` (`halfTax = round(totalTax / 2, 2)`) and `SGST` (`totalTax - halfTax` to prevent 1-paisa rounding drift), setting `IGST = 0`.
  - **Inter-State Supply:** Applies full `IGST` and sets `CGST = 0`, `SGST = 0`.
- **GST Invoices Ledger (`/invoices`):** Lists generated invoices with invoice number, date, customer name & GSTIN (or `B2C Retail`), taxable value, CGST, SGST, and total invoice value.
- **Printable Tax Invoice (`/invoices/{id}`):** CGST-Act-formatted tax invoice with company GSTIN/PAN/State Code, customer billing details & GSTIN, Place of Supply, Reverse Charge (`No`), HSN-wise line-item table with CGST/SGST rates & amounts, IGST row (when > 0), bank remittance details (HDFC Bank A/C & IFSC), warranty terms, and Authorized Signatory block (`window.print()`).

### 4.10 Spectacle Repairs & Warranties (`RepairController`, `Repair`, `Warranty`)
- **Frame Repair Bench (`/repairs`):**
  - Lists repair jobs (`REP-YYYYMMDD-XXX`) with customer, `frame_description`, `issue_description`, assigned technician, `estimated_cost`, `advance_paid`, and status.
  - **Repair Intake Modal (`POST /repairs/store`):** Logs walk-in or existing customer repairs for broken hinges, nose pads, screw replacements, or alignment.
  - **4-Stage Status Progression (`POST /repairs/{id}/status`):** Inline dropdown updating `received` → `in_repair` → `ready` → `delivered`.
- **Active Warranties Registry:** Displays warranty cards (`WAR-YYYY-XXXX`) linked to `SalesOrder` & `Customer` with `product_type`, `warranty_months` (default 12), `start_date`, `end_date`, and `status` (`active`, `claimed`, `expired`).

### 4.11 Schema-Ready / Unwired Back-Office ERP Modules
The following Eloquent models, migrations, and (in most cases) seeded sample records exist in the database layer, awaiting controllers and UI routes:
- **3D Eye & Frame Fitting Measurements (`EyeMeasurement`):** Stores `pd_binocular`, `pd_right`, `pd_left`, `pd_near`, frame geometry (`frame_a_width`, `frame_b_height`, `frame_dbl`, `frame_ed`, `frame_temple_length`), and progressive 3D fitting parameters (`fitting_height_right`, `fitting_height_left`, `pantoscopic_tilt`, `face_form_angle`, `vertex_distance`). Already consumed by `OrderLifecycleService` when generating Lab Job Cards and loaded on `CustomerController::show`.
- **Procurement & Suppliers (`Supplier`, `PurchaseOrder`, `PurchaseOrderItem`):** Models supplier GSTIN, `state_code`, `current_balance`, and PO lifecycle (`draft`, `ordered`, `partially_received`, `received`, `cancelled`).
- **Quotations (`Quotation`):** Optical estimates linked to customer & prescription (`draft`, `sent`, `converted`, `expired`).
- **Cash Registers (`CashRegister`):** Shift-based counter reconciliation (`opening_amount`, `cash_sales`, `cash_refunds`, `expected_closing`, `actual_closing`, `difference`, `open`/`closed`). Queried on the Cashier dashboard.
- **Double-Entry Accounting, Expenses & Audit Trail (`ChartOfAccount`, `JournalEntry`, `JournalEntryLine`, `ExpenseCategory`, `Expense`, `AuditLog`):** Full Indian optical Chart of Accounts (`1001–5003`), expense tracking, and polymorphic `audit_logs` (`old_values`/`new_values` JSON, IP, user agent).

---

## 5. Dashboards, Analytics, Reports & Exports

- **Role-Specific KPI Dashboards (5 Views):**
  - *Admin:* Today's Sales (`₹`), Monthly Sales (`₹`), Active Lab Jobs, Inventory Cost Valuation (`₹`), Total Customers, Active Lab Pipeline table, Recent Sales Orders, Recent Prescriptions.
  - *Manager:* Today's Branch Sales, Monthly Sales, Orders in Lab, Ready for Fitting count, Stock Reorder Alerts count, Branch Order Pipeline.
  - *Optometrist:* Today's Refractions, Total Prescriptions, Progressive Lenses count, Patients Pending Exam, Recent Clinical Prescriptions.
  - *Lab Technician:* Surfacing, Edging & Mounting, QC Pending, Dispatched, Rework Jobs counts, Active Workbench Queue, Frame Repairs Bench.
  - *Cashier:* Today's Total Collected (`₹`), Cash in Drawer (`₹`), UPI / QR Collections (`₹`), Card POS Machine (`₹`), Ready-for-Delivery Balance Settlement Queue, Today's Counter Receipts.
- **Printable Documents (`window.print()` with Tailwind `print:hidden`):**
  - **Official GST Tax Invoice** (`/invoices/{id}`) — A4/Letter browser print layout.
  - **Clinical Optical Prescription Card** (`/prescriptions/{id}`) — Patient Rx printout with OD/OS table, PD, transposition, and doctor signature block.
- **Charts & File Exports Status:**
  - `chart.js` is included in `package.json` and loaded via CDN in `layouts/app.blade.php`, but no Chart.js canvas visualizations are currently rendered in dashboard views.
  - `barryvdh/laravel-dompdf` is declared in `composer.json`, but server-side PDF downloads and Excel/CSV exports are **not yet implemented**.

---

## 6. Indian Business & Compliance Features

Verified directly in migrations, services, seeders, and views:
- **INR (`₹`) Currency Formatting:** All monetary columns use `decimal(12,2)` / `decimal(14,2)` with `currency = 'INR'` and `currency_symbol = '₹'` on `companies`, formatted across UI as `₹{{ number_format(..., 2) }}`.
- **Indian GST Compliance (`GstTaxService`, `Invoice`, `SalesOrder`):**
  - **GSTIN & PAN:** Stored on `companies` (`gstin` 15-char, `pan` 10-char), `branches` (`gstin`, `state_code`), `customers` (`gstin` for B2B invoicing), and `suppliers` (`gstin`, `state_code`).
  - **CGST + SGST vs IGST Split:** Automated via `state_code` comparison between branch and customer (`GstTaxService::calculateLineTax`), with `place_of_supply`, `is_b2b`, and `round_off` columns.
  - **Optical HSN Classification:** Default HSN codes and GST slabs seeded in `categories` & `products`:
    - `9003` — Optical Frames (`12%` GST)
    - `9001` — Ophthalmic Lenses & Contact Lenses (`12%` GST)
    - `9004` — Sunglasses (`18%` GST)
    - `3307` — Contact Lens Solutions & Accessories (`18%` GST)
  - **Tax Invoice Format:** Displays Supplier GSTIN, PAN, State Code (`27 - Maharashtra`), Receiver GSTIN, Place of Supply, Reverse Charge (`No`), Bank Account & IFSC (`HDFC0000123`), and HSN-wise CGST/SGST/IGST breakdown.
- **Indian Payment Modes:** Native support in POS and Order Payment Collection for **UPI / QR Code** (`upi`), **Cash** (`cash`), **Card POS** (`card`), **Net Banking / Bank Transfer** (`bank_transfer`), plus `store_credit` in schema (`payments.payment_mode`).
- **WhatsApp / SMS / Email Hooks:** Customer `phone` and `email` are stored and displayed, and `MAIL_MAILER=log` is configured in `.env.example`, but **no WhatsApp, SMS, or transactional email notifications/jobs are implemented** in code.

---

## 7. Data Model & Core Entities

Total: **35 Eloquent Models** in `app/Models/` backed by 34 optical domain tables + `users`:

| Domain Group | Eloquent Models | Key Relationships & Purpose |
|---|---|---|
| **Organization & Access** | `Company`, `Branch`, `Warehouse`, `User` | Multi-branch hierarchy (`Company` → `Branch` → `Warehouse`); `User` belongs to `Company`/`Branch` with role helpers and `canAccess()` |
| **CRM & Clinical Optometry** | `Customer`, `Prescription`, `EyeMeasurement` | `Customer` has many `Prescription`, `EyeMeasurement`, `SalesOrder`, `Repair`; `Prescription` links to `verifiedBy`/`createdBy` `User` |
| **Catalog & Inventory** | `Brand`, `Category`, `Product`, `ProductFrame`, `ProductLens`, `ProductContactLens`, `InventoryStock`, `InventoryMovement` | `Product` has specialized 1:1 optical details (`frame`, `lens`, `contactLens`), multi-warehouse `InventoryStock` (`quantity`, `reserved_quantity`), and immutable `InventoryMovement` ledger |
| **Procurement** | `Supplier`, `PurchaseOrder`, `PurchaseOrderItem` | `Supplier` has many `PurchaseOrder` → `PurchaseOrderItem` → `Product` *(schema & seeder only)* |
| **POS, Orders & Billing** | `SalesOrder`, `SalesOrderItem`, `Payment`, `Invoice`, `Quotation` | `SalesOrder` links `Customer`, `Prescription`, `EyeMeasurement`, `salesperson`, `items`, `payments`, `invoices`, `labJobCard`, `qualityControls`, `warranties` |
| **Laboratory, QC & Service** | `LabJobCard`, `LabJobLog`, `QualityControl`, `Repair`, `Warranty` | `LabJobCard` belongs to `SalesOrder` & technician `User`, tracks stage logs (`LabJobLog`) and 1:1 `QualityControl` |
| **Finance & Audit** | `CashRegister`, `ExpenseCategory`, `Expense`, `ChartOfAccount`, `JournalEntry`, `JournalEntryLine`, `AuditLog` | Counter cash shifts, branch expenses, double-entry COA/journals, and polymorphic audit history *(schema & seeder mostly unwired)* |

---

## 8. APIs, Automation & Integrations

- **Web & AJAX Endpoints:**
  - `routes/web.php` defines **33 routes** across Auth, Dashboard, POS, Prescriptions, Customers, Orders, Laboratory/QC, Inventory/Products, Invoices, and Repairs.
  - `GET /pos/prescriptions/{customerId}` (`PosController::getCustomerPrescriptions`) returns JSON of a customer's prescriptions for dynamic dropdown population on the POS terminal.
  - `bootstrap/app.php` configures `/up` health check and JSON exception rendering for `api/*` requests.
- **REST API Status:** Although `API_DOCUMENTATION.md` outlines `/api/v1/*` endpoints, **no `routes/api.php` file, API controllers, or Sanctum/Passport token auth exist** in the current codebase.
- **Automation & Lifecycle Hooks:**
  - `OrderLifecycleService` automates order numbering, GST calculation, inventory reservation, advance receipt creation, Lab Job Card spawning (with optical JSON snapshot), and GST Invoice generation inside a database transaction.
  - `QualityControlController` automatically advances `LabJobCard` to `completed` and `SalesOrder` to `ready_for_delivery` upon QC pass, or routes to `rework` upon rejection.
  - `routes/console.php` contains only Laravel's default `inspire` command (no scheduled cron tasks, queues, jobs, or event listeners).
- **Multi-Branch / Multi-Tenant Capabilities:**
  - Database schema is multi-company and multi-branch (`company_id` and `branch_id` across core tables), and `DatabaseSeeder` creates 2 branches (`MUM-01` with `has_lab=true`, `PUN-01` without lab) and 2 warehouses (`WH-MUM-01`, `WH-PUN-01`).
  - Newly created records inherit `auth()->user()->company_id` and `branch_id`; however, list queries across controllers are currently global (no branch-switcher or strict tenant/branch global scopes applied yet).

---

## 9. Deployment & Hosting Readiness

### Compatibility with Thrumble Managed Hosting
- **Zero-Config Database Option:** `.env.example` defaults to `DB_CONNECTION=sqlite` alongside database-backed sessions (`SESSION_DRIVER=database`), cache (`CACHE_STORE=database`), and queues (`QUEUE_CONNECTION=database`), making it deployable on lightweight single-container or managed PHP hosting without requiring Redis or external queue daemons. MySQL 8 / MariaDB is also supported via `.env`.
- **Rich Demo Seeder (`DatabaseSeeder`):** Out-of-the-box seeding creates `thrumble.opticals` HQ, 2 branches, 2 warehouses, 5 role-specific user accounts, 8 optical brands, 5 GST-mapped categories, 2 suppliers, 8 optical products (frames, progressive/single-vision lenses, contact lenses, sunglasses, accessories) with opening stock, 13 Chart of Accounts entries, expense categories, an open cash register, 2 customers (`Vikram Singhania` & `Meera Nair`), 2 prescriptions, 3D eye measurements, 2 sales orders (1 delivered with QC & warranty, 1 active in lab), and 1 frame repair job.
- **Automated Setup Script (`composer.json`):** Provides `composer run setup` (`composer install`, `.env` copy, `key:generate`, `migrate --force`, `npm install`, `npm run build`).
- **Frontend Asset Note:** Core views load Tailwind CSS, Alpine.js, and Chart.js via CDN in `layouts/app.blade.php` and `auth/login.blade.php`, so the UI renders even without running `npm run build`, though internet access is required for CDN scripts/fonts unless switched to bundled Vite assets.

### Implementation Notes & Observed Gaps
To keep sales and technical evaluations strictly accurate to the verified code:
1. **Unwired Schema & Models:** `PurchaseOrder`, `PurchaseOrderItem`, `Supplier`, `Quotation`, `EyeMeasurement` creation, `CashRegister` open/close, `Expense`/`ExpenseCategory`, `ChartOfAccount`/`JournalEntry`, `AuditLog`, and `Warranty` creation/claim flows exist in migrations/models/seeders but do **not** yet have controllers, routes, or UI screens.
2. **REST API (`API_DOCUMENTATION.md`):** Spec document exists in the repo root, but `routes/api.php` and `/api/v1/*` endpoints are **not implemented**.
3. **Installed Composer/NPM Packages Not Yet Invoked:** `barryvdh/laravel-dompdf`, `picqer/php-barcode-generator`, `simplesoftwareio/simple-qrcode`, `livewire/livewire` (scripts loaded, no components), and `chart.js` (CDN loaded, no charts rendered) are present in dependencies/layout but not yet wired into active features. Invoice & prescription printing uses browser `window.print()`.
4. **Hardcoded Branding / Branch Strings in Views:** `invoices/show.blade.php` and `prescriptions/show.blade.php` hardcode parts of the Mumbai Lower Parel address, GSTIN `27AAACV1234F1Z5`, and HDFC bank details instead of reading dynamically from `$invoice->branch->company`, and `layouts/app.blade.php` displays a static `MUM-01` badge.
5. **Authorization & Demo Role Switcher:** Sidebar navigation checks `User::canAccess()`, while `routes/web.php` applies only `auth` middleware (no route-level role middleware) and leaves `/auth/switch/{role}` and `/auth/login-as/{id}` active for demo evaluation — those demo switcher routes should be disabled or restricted before production rollout.
6. **Validation & Stock Deduction Nuances:** `PrescriptionService::validateOpticalValues()` is unit-tested but not yet called inside `PrescriptionController::store()`, and `OrderController::markDelivered()` updates `order_status` without converting `InventoryStock.reserved_quantity` into an `InventoryMovement` sale deduction.
