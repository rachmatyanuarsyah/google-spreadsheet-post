# Blueprint Platform Omnichannel Commerce & Business Management
## Gabungan SPEC-001 dan Blueprint E-Commerce Terintegrasi Accurate Online

**Versi:** 1.0 — Draft untuk review dan implementasi  
**Tanggal:** 28 November 2026  
**Arsitektur:** Modular Monolith + Background Workers  
**Target awal:** Satu perusahaan; tenant-ready  
**Bahasa:** Indonesia  
**Stack utama:** Vite + React + TypeScript + tRPC + Drizzle ORM + PostgreSQL

---

## 1. Ringkasan Eksekutif

Platform ini menggabungkan dua cakupan:

1. **D2C e-commerce**: storefront, katalog, cart, checkout, transfer bank manual, pengiriman, akun pelanggan, CMS, promo, SEO, dan customer care.
2. **Business operations**: inventory multi-gudang, purchasing, costing internal, operational ledger, manufacturing sederhana, marketplace extension framework, dan integrasi akuntansi.

Platform menjadi pusat operasional produk, harga, pesanan, stok, fulfillment, biaya, dan data pelanggan. Sistem akuntansi eksternal tidak wajib untuk menjalankan aplikasi: platform memiliki **akuntansi dasar internal**. Accurate Online dan Mekari Jurnal merupakan modul integrasi opsional yang dapat diaktifkan atau dinonaktifkan per tenant.

### Keputusan penting

- Pembayaran awal menggunakan **transfer bank manual** dengan unggah bukti dan verifikasi admin.
- Payment gateway adalah modul opsional, dapat diaktifkan/nonaktifkan melalui konfigurasi.
- Shipping adalah modul opsional. Integrasi tarif dan tracking menggunakan adapter **RajaOngkir**; dapat dimatikan dan diganti dengan pengiriman manual/flat rate.
- Modul integrasi akuntansi Accurate Online dan Mekari Jurnal bersifat opsional dan terpisah.
- Platform tetap menjalankan jurnal, buku besar, saldo akun, operational ledger, dan costing internal saat integrasi akuntansi eksternal OFF.
- API aplikasi menggunakan **tRPC** dengan type-safe procedures. Integrasi pihak ketiga tetap memakai HTTP REST/webhook sesuai kontrak provider.
- Stack aplikasi: **Vite + React + TypeScript + tRPC + Drizzle ORM + PostgreSQL**.
- Modular monolith untuk MVP; background jobs dan transactional outbox untuk integrasi yang andal.
- Operational ledger dan inventory ledger internal menjadi sumber kebenaran operasional. Accurate/Mekari menerima sinkronisasi jika modulnya aktif; bukan pemilik tunggal stok operasional.

---

## 2. Tujuan Produk

### 2.1 Tujuan bisnis

- Memiliki kanal penjualan D2C yang tidak bergantung penuh pada marketplace.
- Mengurangi input data berulang dan selisih stok.
- Menyatukan katalog, order, inventory, purchasing, produksi, fulfillment, dan pembukuan dasar.
- Menyediakan extension point untuk marketplace, payment gateway, shipping provider, dan accounting provider.
- Mendukung pertumbuhan dari satu toko menjadi platform tenant-ready tanpa harus memecah sistem menjadi microservices sejak awal.

### 2.2 Prinsip desain

1. Modular dan API-first.
2. Satu sumber kebenaran operasional untuk produk, harga, inventory, dan order.
3. Inventory movement dan journal entry bersifat append-only setelah diposting.
4. External provider selalu melalui adapter; domain tidak bergantung pada DTO provider.
5. Integrasi asynchronous, idempotent, retryable, dan dapat direkonsiliasi.
6. Modul integrasi dapat ON/OFF tanpa menghapus data historis.
7. Tidak melakukan posting ke sistem eksternal secara diam-diam; kegagalan masuk antrean dan terlihat di admin.
8. MVP modular monolith; batas domain harus memungkinkan ekstraksi service di masa depan.
9. Data bisnis tenant-scoped; tenant context diturunkan dari session/membership, bukan dipercaya dari payload.
10. Uang disimpan sebagai integer minor unit atau NUMERIC; tidak menggunakan floating point.

---

## 3. Cakupan Produk dan Modul

### 3.1 Panel

| Panel | Pengguna | Fungsi |
|---|---|---|
| Storefront | Pengunjung/pelanggan | Beranda, katalog, pencarian, detail produk, cart, checkout, konten |
| Customer Account | Pelanggan login | Pesanan, pembayaran, tracking, profil, alamat, retur, ulasan |
| Admin | Owner dan staf | Operasional seluruh modul, dashboard, konfigurasi, integrasi, audit |

### 3.2 Modul inti

| Modul | Isi | Status |
|---|---|---|
| Identity & Organization | User, tenant, membership, role, permission | Core |
| Catalog | Produk, SKU, varian, barcode, kategori, media | Core |
| Pricing | Price list, harga channel, harga customer/group | Core |
| Storefront | Katalog publik, SEO, cart, checkout | Core |
| Orders | Sales order, status, order snapshot | Core |
| Payments | Transfer manual; gateway adapter opsional | Core + optional adapter |
| Inventory | Multi-gudang, reservation, movement ledger, lot/expiry configurable | Core |
| Fulfillment | Shipment, packing, tracking timeline | Core |
| Shipping | Manual/flat-rate; RajaOngkir adapter opsional | Core + optional adapter |
| Purchasing | Supplier, PO, goods receipt | Core |
| Costing | Perpetual weighted average, COGS, production cost | Core |
| Accounting Basic | Chart of accounts, journal, ledger, trial balance, reports | Core |
| Accounting Integration | Accurate Online dan Mekari Jurnal adapter | Optional |
| Manufacturing | BOM, production order, consumption, output, traceability | Core sederhana |
| Promotions | Voucher, discount, bundle, free shipping, flash sale | Core |
| Marketplace Hub | Channel account, listing, order import, price/stock sync framework | Framework; provider bertahap |
| CMS & SEO | Blog, resep, landing page, campaign, metadata, sitemap | Core |
| Customer Care | FAQ, ticket, AI/RAG extension | Fase lanjutan |
| Automation | Scheduler, approval, event-driven jobs | Core infrastructure |
| Reporting | Sales, inventory, margin, finance, operations | Core bertahap |

### 3.3 Batas MVP

MVP mencakup:
- Storefront dan admin dasar.
- Catalog, pricing, customer, cart, checkout, order.
- Transfer bank manual + upload bukti + verifikasi admin.
- Shipping module ON/OFF; jika ON memakai RajaOngkir untuk rate/tracking sesuai layanan yang tersedia.
- Multi-warehouse inventory, reservation, stock movement.
- Accounting basic internal.
- Integrasi Accurate Online opsional dengan konfigurasi OFF secara default.
- CMS dasar, promo dasar, SEO teknis, RBAC, audit log, observability.
- Purchasing/receiving dan costing dasar.
- Manufacturing BOM/production order dapat dijadwalkan fase berikutnya tetapi model domain dan schema extension disiapkan.

Out of MVP:
- Full enterprise MRP, payroll, tax engine multi-negara, native mobile apps, autonomous financial posting, marketplace connector lengkap untuk seluruh marketplace, advanced WMS, multi-company consolidation.

---

## 4. Architecture Decision Records

### ADR-001 — Modular Monolith

Satu deployable backend dengan module boundary yang tegas, PostgreSQL sebagai database utama, dan worker untuk proses asynchronous.

**Alasan:** transaksi order-stock-ledger perlu konsistensi; tim dapat mengembangkan domain secara paralel tanpa biaya operasional microservices.

### ADR-002 — Internal Operational Source of Truth

- Catalog, pricing, orders, inventory, costing, operational ledger dan accounting basic dikelola platform.
- Accurate/Mekari merupakan external accounting destination / accounting system of record resmi bagi perusahaan yang mengaktifkan integrasi.
- Integrasi provider tidak boleh mengubah internal ledger secara langsung tanpa proses import, mapping, validasi, dan audit.
- Saat external accounting OFF, semua transaksi tetap tercatat di accounting basic internal.

### ADR-003 — Payments

- Default payment method: bank transfer manual.
- Bukti transfer disimpan sebagai media private dan diverifikasi admin.
- Gateway adapter disiapkan tetapi OFF sampai tenant mengaktifkannya dan mengisi credentials.
- Payment provider tidak boleh diwajibkan untuk membuat order.

### ADR-004 — Shipping

- Shipping module dapat ON/OFF.
- Jika ON, provider default adalah RajaOngkir melalui `ShippingAdapter`.
- Jika OFF, checkout memakai opsi yang dikonfigurasi: pickup, flat rate/manual shipping, atau shipping quote admin.
- Provider API key disimpan encrypted; response rate disimpan sebagai quote snapshot pada order.

### ADR-005 — Accounting Integration

- `accounting_basic` selalu aktif sebagai bagian core.
- `accounting_accurate` dan `accounting_mekari` adalah integration modules terpisah, OFF by default.
- Tenant boleh mengaktifkan satu provider utama pada awal implementasi; multi-provider simultaneous sync harus melalui konfigurasi dan reconciliation policy eksplisit.
- Jangan mengirim jurnal ganda ke dua provider tanpa persetujuan/aturan yang jelas.

### ADR-006 — tRPC

- Frontend internal berkomunikasi dengan backend melalui tRPC procedures dan inferred TypeScript types.
- tRPC menggantikan REST controller untuk API aplikasi first-party.
- Webhook, OAuth callback, health endpoints, dan provider callbacks menggunakan HTTP route biasa karena pihak eksternal tidak berbicara tRPC.
- Versioning dilakukan melalui router namespace/schema compatibility dan release discipline; provider-facing endpoints tetap diberi path versi.

### ADR-007 — Vite + React + Drizzle

- Vite + React + TypeScript untuk admin dan storefront.
- Public storefront wajib SEO-friendly. Gunakan Vite SSR/SSG entry untuk halaman publik yang perlu diindeks; admin tetap SPA.
- Drizzle ORM + Drizzle Kit untuk schema dan migrations.
- PostgreSQL adalah database transaksi utama.
- Redis + BullMQ (atau queue equivalent) untuk jobs, retries, rate limiting, cache, dan scheduled tasks.

---

## 5. Arsitektur Sistem

```text
Customer Browser
  ├── Storefront (Vite + React; SSR/SSG for public SEO pages)
  └── Customer Account / Admin SPA
          │
          ▼
tRPC Client (typed procedures)
          │ HTTPS
          ▼
Node.js + TypeScript Application
  ├── Identity / Organization
  ├── Catalog / Pricing
  ├── Cart / Orders
  ├── Payments (manual transfer + optional gateway)
  ├── Inventory / Purchasing / Costing
  ├── Fulfillment / Shipping (optional RajaOngkir)
  ├── Accounting Basic
  ├── Accounting Integrations (optional Accurate/Mekari)
  ├── Manufacturing
  ├── Marketplace Hub
  ├── CMS / SEO / Promotions
  └── Customer Care / Automation
          │
          ├── PostgreSQL (Drizzle)
          ├── Transactional Outbox
          └── Redis Queue / Workers
                ├── Accurate Online Adapter (optional)
                ├── Mekari Jurnal Adapter (optional)
                ├── RajaOngkir Adapter (optional)
                ├── Payment Gateway Adapter (optional)
                ├── Marketplace Adapters (phased)
                └── Email / WhatsApp / AI providers
```

### 5.1 Repository layout

```text
apps/
  web/                    # Vite + React storefront/admin
  server/                 # Node.js tRPC server + workers
packages/
  domain/                 # Domain types, invariants, calculations
  trpc/                   # routers, procedures, context, shared validators
  db/                     # Drizzle schema, migrations, repositories
  ui/                     # shared React UI
  integrations/
    accurate/
    mekari/
    rajaongkir/
    payment-gateway/
    marketplace/
  config/                 # feature module registry, env validation
  observability/
```

### 5.2 Backend module rules

Setiap module memiliki:
- `domain/`: entities, value objects, policies, state machine.
- `application/`: use cases/services.
- `infrastructure/`: Drizzle repositories, provider adapters.
- `trpc/`: routers dan input/output schemas.
- `events/`: event handlers.
- `tests/`: unit, integration, contract tests.

Module tidak boleh query tabel module lain secara bebas. Gunakan application service atau domain event. Repository hanya boleh diakses oleh module pemilik.

---

## 6. Module Configuration dan ON/OFF

Feature module configuration tenant-scoped:

```ts
type ModuleKey =
  | "payments.manual_transfer"
  | "payments.gateway"
  | "shipping"
  | "shipping.rajaongkir"
  | "accounting.basic"
  | "accounting.accurate"
  | "accounting.mekari"
  | "marketplace"
  | "manufacturing"
  | "ai.customer_care";

type ModuleState = {
  key: ModuleKey;
  enabled: boolean;
  config: Record<string, unknown>;
  updatedAt: Date;
  updatedBy: string;
};
```

### Rules

1. `accounting.basic` selalu enabled; bukan feature toggle yang dapat dimatikan.
2. `payments.manual_transfer` enabled pada fase awal; dapat dinonaktifkan hanya jika metode pembayaran lain tersedia.
3. `payments.gateway` default OFF.
4. `shipping` dapat OFF. Saat OFF, checkout tetap valid melalui pickup/flat rate/manual shipping.
5. `shipping.rajaongkir` hanya dapat ON jika `shipping` ON dan credentials tervalidasi.
6. `accounting.accurate` dan `accounting.mekari` default OFF.
7. Menonaktifkan modul menghentikan job baru, tetapi tidak menghapus histori, credentials (kecuali user memilih revoke/delete), atau transaksi.
8. Perubahan konfigurasi dicatat di audit log.
9. Modul yang OFF tidak boleh menampilkan action aktif di UI dan prosedur tRPC harus menolak request dengan `MODULE_DISABLED`.
10. Perubahan module state tidak boleh memutus order yang sudah berjalan; transaksi existing diselesaikan memakai snapshot konfigurasi/provider.

### Module settings UI

Admin → Settings → Modules:
- status ON/OFF;
- konfigurasi;
- status koneksi;
- tombol test connection;
- log jobs;
- last sync;
- retry failed job;
- link ke dokumentasi setup.

---

## 7. Storefront dan Customer Experience

### 7.1 Storefront

- Home: banner, featured products, category, promo, content.
- Collection/category listing.
- Product detail: gallery, variant, price, stock availability, product schema.
- Search, filters, sorting, pagination.
- Cart persistent untuk guest dan login.
- Checkout: contact, address, shipping choice, voucher, payment method.
- Content: blog, news, recipe, announcement, landing page.
- Customer registration/login, password reset, email verification.

### 7.2 Customer account

- Order list/detail.
- Payment status and transfer proof upload.
- Shipment tracking/timeline (when shipping enabled).
- Profile and saved addresses.
- Return/refund request (policy based).
- Verified purchase reviews.
- FAQ and support ticket.

### 7.3 Admin panels

- Dashboard: sales, pending payment verification, fulfillment queue, low stock, integration status.
- Catalog: products, variants, media, categories.
- Pricing and promotions.
- Inventory: balances, movements, transfers, adjustments.
- Orders: state transition, payment verification, fulfillment.
- Purchasing: suppliers, purchase orders, receiving.
- Manufacturing: BOM, production orders, consumption, output.
- Accounting: chart of accounts, journal, ledger, reports, reconciliation.
- Integrations: Accurate, Mekari, RajaOngkir, gateway, marketplace.
- CMS, SEO, customer care, users/roles, audit log.

---

## 8. Product, Pricing, Inventory, Purchasing, Costing

### 8.1 Product catalog

- Product, SKU, variant, barcode, category, brand, media, attributes.
- SKU unique per tenant.
- Variant dimensions/weight.
- `track_inventory`, `track_lot`, `track_expiry` configurable per product.
- External product IDs mapped in integration tables; do not use external ID as internal primary key.

### 8.2 Pricing

Resolution order:
1. Customer-specific price.
2. Customer group price.
3. Channel price.
4. Default price list.
5. Product fallback.

Support wholesale tiers, validity dates, promotion breakdown, and channel pricing. Store resolved price snapshot on order line.

### 8.3 Inventory

- Multi-warehouse and warehouse locations.
- `on_hand`, `reserved`, `available = on_hand - reserved`.
- Immutable inventory movements; balances are projections.
- Reservation atomically allocated using row lock/transaction.
- FEFO for expiry-tracked products; FIFO otherwise.
- Warehouse fulfillment priority configurable.
- Lot/expiry optional per product.
- Raw material lot traceability to finished goods and customer order.
- Stock transfer includes source, in-transit, destination receipt; never directly rewrite warehouse ID.
- Adjustment requires permission, reason, and audit.

### 8.4 Purchasing

- Supplier master.
- Purchase order and lines.
- Goods receipt and received quantities.
- Cost and lot details.
- Receipt generates inventory movements and updates weighted average cost.
- Purchase payable is reflected in internal accounting ledger.

### 8.5 Costing

MVP costing: perpetual weighted average.

```text
Average Cost = Total Inventory Value / Total Inventory Quantity
```

Manufacturing cost:
`Material Cost + Direct Labor + Production Overhead = Total Production Cost`

Finished goods unit cost:
`Total Production Cost / Good Output Quantity`

Maintain lot-level material cost for traceability even when valuation uses configured weighted-average scope.

---

## 9. Orders and Payments

### 9.1 Order state

```text
draft
  → pending_payment
  → payment_review
  → paid
  → processing
  → ready_to_ship
  → shipped
  → delivered
  → completed
```

Alternative terminal/exception states:
`cancelled`, `payment_rejected`, `expired`, `return_requested`, `returned`, `refunded`.

All state transitions are validated by server-side state machine and logged.

### 9.2 Transfer bank flow (default)

1. Customer places order; stock is reserved with expiry.
2. System displays bank account, amount, unique payment reference, and deadline.
3. Customer uploads transfer proof to private object storage.
4. Order enters `payment_review`.
5. Admin verifies proof and amount; approve or reject with reason.
6. On approval: payment recorded as paid, journal posted, order moves to processing.
7. On rejection: customer receives reason and can re-upload before deadline.
8. On timeout/cancel: reservation released and order status updated.

**Important:** uploaded proof is evidence, not automatic payment confirmation. Admin verification is required unless a future bank reconciliation module is explicitly implemented.

### 9.3 Optional payment gateway

Gateway module OFF by default. When ON:
- choose provider adapter and configure credentials;
- create payment session/intent;
- verify signed webhook;
- reconcile provider transaction;
- idempotently update payment;
- handle expiration, refund, partial refund where provider supports it.

Never store card PAN/CVV. Use provider-hosted checkout/tokenization.

### 9.4 Payment module data

- `payment_methods`: type, enabled, config.
- `payments`: order, method, provider, amount, status, external reference.
- `payment_proofs`: object key, uploaded by, verification status, reviewer, reviewed at.
- `payment_events`: immutable event history.
- `refunds`: amount, reason, status, external ref.

---

## 10. Shipping Module — RajaOngkir

### 10.1 Module behavior

Shipping is a module with independent enabled state:
- `shipping.enabled=false`: hide courier/rate selection; use pickup, flat fee, or admin-managed shipping method.
- `shipping.enabled=true`: show configured delivery methods.
- `shipping.rajaongkir.enabled=true`: call RajaOngkir adapter for rate and tracking where supported.

RajaOngkir is the provider adapter name in this blueprint (the earlier source blueprint uses RajaOngkir). Final API endpoints, plan limits, tracking capability, and payload schema must be checked against the active RajaOngkir account/API documentation before implementation.

### 10.2 Shipping capabilities

- Origin/destination address and postal code.
- Package weight/dimensions.
- Rate quote with provider, service, price, ETA, quote timestamp.
- Store quote snapshot on order.
- Create shipment/waybill if provider plan supports it; otherwise admin enters tracking number.
- Tracking events timeline.
- Cancel shipment when supported.
- Manual shipment fallback.

### 10.3 Shipping adapter

```ts
export interface ShippingAdapter {
  getRates(input: RateRequest): Promise<RateOption[]>;
  createShipment?(input: ShipmentRequest): Promise<ShipmentResult>;
  getTracking?(trackingNumber: string): Promise<TrackingResult>;
  cancelShipment?(externalShipmentId: string): Promise<void>;
}
```

Provider capability flags must be explicit. Do not expose unsupported actions in UI.

### 10.4 Shipment lifecycle

`draft → quoted → booked → packed → shipped → in_transit → delivered`

Exceptions: `failed`, `cancelled`, `returned`.

Shipment cost and selected service are immutable snapshots on order/fulfillment record; later provider rate changes do not rewrite historical order totals.

---

## 11. Accounting Basic dan Integrasi Accurate/Mekari

### 11.1 Accounting basic internal

Accounting basic is always available in the web app:
- Chart of Accounts (COA).
- Journal entries and journal lines.
- General ledger.
- Trial balance.
- Profit & Loss.
- Balance Sheet (basic).
- Cash/bank accounts and payment receipts.
- Accounts receivable/payable basic.
- Sales and purchase posting.
- Inventory valuation and COGS.
- Reversal journal; posted journal is immutable.
- Period close/lock and audit trail (phased).

Every journal must balance: `SUM(debit) = SUM(credit)`.

### 11.2 Example posting rules

| Transaction | Debit | Credit |
|---|---|---|
| Transfer received / payment approved | Bank/Cash or payment clearing | Accounts Receivable |
| Sales invoice | Accounts Receivable | Sales Revenue / Tax Payable |
| COGS | Cost of Goods Sold | Inventory |
| Purchase receipt (on bill/receipt policy) | Inventory/Expense | Accounts Payable or GR/IR |
| Customer refund | Sales Return/Refund liability | Bank/Cash or payment clearing |
| Production material issue | Work in Process | Raw Material Inventory |
| Production completion | Finished Goods Inventory | Work in Process |

Exact tax and posting policy must be configurable and reviewed by finance/accountant before production use.

### 11.3 Optional integrations

- Accurate Online adapter.
- Mekari Jurnal adapter.
- Each provider has separate enabled state, OAuth/API credentials, mapping, sync jobs, health status, reconciliation.
- Provider OFF means no outbound sync; internal accounting continues.
- Use transactional outbox and worker.
- Store payload snapshot, attempts, external document ID, last error.
- Retry must be idempotent and must not create duplicate documents.
- External provider data import requires mapping and conflict policy; no silent overwrite of internal ledger.

### 11.4 Integration flow

```text
Commerce / Inventory / Purchasing / Manufacturing transaction
        ↓
Internal Operational Ledger + Accounting Basic
        ↓
Accounting Outbox (only if provider enabled and sync policy allows)
        ↓
Worker → Accurate Adapter OR Mekari Adapter
        ↓
External document ID + status + reconciliation
```

### 11.5 Provider setup

Admin enters credentials through secure form; secret values are encrypted at rest and never returned after save. OAuth callback uses state/PKCE where provider supports it. Refresh tokens are rotated/stored securely. Connection test and sync dry-run required before enabling live posting.

---

## 12. Manufacturing dan Traceability

### 12.1 Manufacturing module

- BOM header/version and components.
- Production order.
- Material reservation.
- Actual material consumption by lot/location.
- Finished goods output lot.
- Production cost calculation.
- Waste/scrap and yield.
- Production close and audit.

Workflow:
`Draft → Planned → Materials Reserved → Released → In Progress → Completed → Closed`

### 12.2 Traceability

```text
Supplier Lot
 → Goods Receipt
 → Raw Material Inventory Lot
 → Production Consumption
 → Production Order
 → Finished Goods Lot
 → Shipment
 → Customer Order
```

Lot tracking is configurable by product. Expiry date is optional but required for products configured to track expiry.

---

## 13. CMS, SEO, Promotion, Customer Care

### 13.1 CMS

Content types: blog, recipe, news, announcement, landing page, campaign, social post.

Workflow: `draft → review → approved → scheduled → published`.

Features:
- media library;
- SEO title/description;
- slug and canonical URL;
- content calendar;
- approval and audit;
- recipe-to-product links.

### 13.2 SEO

- SSR/SSG for indexable public pages using Vite SSR entry.
- Canonical URLs, sitemap, robots, Open Graph.
- Product, Offer, Breadcrumb, Organization, WebSite schema.
- Structured data uses actual product and price records.
- Redirect management and image alt text.
- Search engine crawlable product/category/content pages.

### 13.3 Promotion engine

- percentage/fixed discount;
- voucher code;
- minimum purchase;
- bundle / Buy X Get Y;
- free shipping (only when shipping capability enabled);
- flash sale;
- stacking priority and usage limits;
- per-customer and per-order limits.

Promotion calculation occurs server-side and its breakdown is stored in order snapshot.

### 13.4 AI Customer Care (future phase)

- RAG over approved FAQ/product/policy content.
- Order status lookup only after customer identity verification.
- Tool access via scoped application services.
- No autonomous refund, stock adjustment, price change, or accounting posting.
- Escalation to human ticket when confidence is low.

---

## 14. Data Model Overview

All business tables include `id`, `tenant_id`, `created_at`, `updated_at` where applicable. UUIDv7/UUIDv4. Monetary values use `NUMERIC(19,4)` or integer minor units.

Core tables (logical groups):

```text
organizations
users
organization_members
roles
permissions
sessions

products
product_variants
product_categories
product_media
brands
price_lists
price_list_items

warehouses
warehouse_locations
inventory_lots
inventory_balances
inventory_movements
inventory_reservations
stock_transfers

customers
customer_addresses
carts
cart_lines
orders
order_lines
order_status_history

payment_methods
payments
payment_proofs
payment_events
refunds

shipping_methods
shipping_quotes
shipments
shipment_events

suppliers
purchase_orders
purchase_order_lines
goods_receipts
goods_receipt_lines

accounts
journal_entries
journal_lines
accounting_periods
cash_bank_accounts
accounting_mappings
accounting_sync_jobs

bom_headers
bom_components
production_orders
production_material_consumptions
production_output_lots

promotions
promotion_rules
vouchers
voucher_redemptions

content_items
content_schedules
content_publications
media_assets

integration_connections
integration_external_ids
module_settings
outbox_events
job_runs
audit_logs
```

### Database invariants

- Unique `(tenant_id, sku)` for SKU.
- Unique `(tenant_id, order_number)`.
- Stock balance cannot be negative unless explicitly allowed by policy (default no).
- Reservation quantity must not exceed available stock.
- Posted journals immutable and balanced.
- Idempotency key unique by tenant + operation.
- External document ID unique by tenant + provider where present.
- No cross-tenant FK/query leakage.
- Migrations are versioned; production `schema sync` is prohibited.

---

## 15. tRPC API Design

### 15.1 API contract

First-party app uses tRPC router/procedures, with Zod validation and inferred types. Do not create duplicate REST endpoints for internal frontend actions unless required by external consumers.

Example router structure:

```ts
export const appRouter = router({
  auth: authRouter,
  organization: organizationRouter,
  catalog: catalogRouter,
  pricing: pricingRouter,
  cart: cartRouter,
  order: orderRouter,
  payment: paymentRouter,
  inventory: inventoryRouter,
  purchasing: purchasingRouter,
  fulfillment: fulfillmentRouter,
  shipping: shippingRouter,
  accounting: accountingRouter,
  manufacturing: manufacturingRouter,
  promotion: promotionRouter,
  cms: cmsRouter,
  marketplace: marketplaceRouter,
  integrations: integrationsRouter,
  modules: modulesRouter,
  reports: reportsRouter,
});
export type AppRouter = typeof appRouter;
```

Procedure conventions:
- `publicProcedure`: public catalog/content.
- `protectedProcedure`: authenticated user.
- `tenantProcedure`: tenant membership verified.
- `adminProcedure`: admin role/permission.
- `financeProcedure`, `inventoryProcedure`, etc. enforce granular permission.

### 15.2 Sample tRPC procedures

```ts
catalog.list
catalog.bySlug
catalog.search
catalog.admin.create
catalog.admin.update

cart.get
cart.addItem
cart.updateQuantity
cart.removeItem

order.checkout
order.myOrders
order.admin.list
order.admin.transitionStatus

payment.createTransferInstruction
payment.uploadProof
payment.admin.verifyProof
payment.admin.rejectProof
payment.gateway.createIntent       // MODULE_DISABLED if gateway OFF
payment.gateway.handleWebhook      // provider HTTP callback route, not tRPC

inventory.getAvailability
inventory.reserve
inventory.adjust
inventory.transfer

shipping.getRates                 // MODULE_DISABLED or fallback if shipping OFF
shipping.createShipment
shipping.getTracking

accounting.getTrialBalance
accounting.getGeneralLedger
accounting.postJournal
accounting.integration.sync
accounting.integration.retry

modules.getSettings
modules.setEnabled
integrations.testConnection
```

### 15.3 tRPC errors

Use stable error codes:
- `UNAUTHORIZED`
- `FORBIDDEN`
- `NOT_FOUND`
- `CONFLICT`
- `BAD_REQUEST`
- `MODULE_DISABLED`
- `INTEGRATION_NOT_CONFIGURED`
- `PROVIDER_UNAVAILABLE`
- `IDEMPOTENCY_CONFLICT`
- `VALIDATION_FAILED`

Do not leak provider secrets or raw sensitive payloads in errors.

### 15.4 External HTTP routes

Only for:
- OAuth callback Accurate/Mekari.
- Payment gateway webhook.
- RajaOngkir webhook if supported.
- Marketplace webhook.
- Health/readiness endpoints.
- Signed media upload/download endpoints.

Each external route must validate signature/state, rate limit, log correlation ID, and process idempotently.

---

## 16. Events and Background Jobs

Use transactional outbox. Event envelope:

```json
{
  "event_id": "uuid",
  "event_type": "order.paid",
  "event_version": 1,
  "tenant_id": "uuid",
  "occurred_at": "ISO-8601",
  "correlation_id": "uuid",
  "payload": {}
}
```

Core events:
- `product.created`, `product.updated`
- `price.changed`
- `inventory.stock_changed`, `inventory.reserved`, `inventory.released`
- `order.created`, `order.cancelled`, `order.paid`
- `payment.proof_uploaded`, `payment.verified`, `payment.rejected`
- `shipment.created`, `shipment.shipped`, `shipment.delivered`
- `purchase.received`
- `production.released`, `production.completed`
- `journal.posted`
- `accounting.sync_succeeded`, `accounting.sync_failed`
- `content.approved`, `content.published`
- `module.enabled`, `module.disabled`

Job requirements:
- at-least-once delivery;
- idempotent consumers;
- exponential backoff with jitter;
- dead-letter queue;
- retry and manual replay;
- per-tenant/provider rate limit;
- correlation ID and job audit;
- financial/inventory errors cannot be silently dropped.

---

## 17. Security, RBAC, and Audit

### 17.1 Roles

- Owner
- Super Admin
- Administrator
- Finance
- Inventory Manager
- Warehouse Operator
- Production Manager
- Marketing / Content Editor
- Customer Support
- Read-only Auditor

### 17.2 Security controls

- Secure session or OIDC; short-lived session and rotation.
- Argon2id if password authentication is local.
- MFA for privileged accounts.
- RBAC plus resource ownership checks.
- Tenant context derived from authenticated membership.
- PostgreSQL row-level security where practical.
- TLS, encryption at rest, encrypted backups.
- Secrets manager / encrypted integration credentials.
- Rate limits on login, checkout, upload, and provider endpoints.
- Private storage for payment proofs.
- Audit log for payment verification, stock adjustment, journal posting, module toggle, credentials, and user permission changes.
- CSRF protection for cookie sessions; strict CORS.
- File upload validation, malware scan where available, size/type limits.
- No secrets in logs or client bundle.

### 17.3 Audit event

```text
audit_logs(
  id, tenant_id, actor_user_id, action, resource_type, resource_id,
  before_snapshot, after_snapshot, ip_address, user_agent,
  correlation_id, created_at
)
```

Sensitive snapshots must be redacted.

---

## 18. Observability and Operations

- Structured JSON logs.
- Metrics: request latency, error rate, queue depth, failed jobs, payment verification time, stock discrepancy, integration sync status.
- Distributed trace/correlation ID across tRPC, database, and workers.
- Health/readiness endpoints.
- OpenTelemetry + Grafana stack or equivalent.
- Daily backup + WAL/PITR policy; target RPO ≤ 15 minutes and RTO ≤ 2 hours (verify infrastructure).
- Restore drill quarterly.
- Alert on integration token expiry, sync backlog, failed payment processing, stock reservation anomalies, unbalanced journal attempt, and queue dead-letter growth.
- Deployment via Docker and CI/CD; migration must be reviewed and tested before production.

---

## 19. Roadmap

Roadmap is capability-based; duration is estimated after team sizing and provider access. Do not promise the accelerated three-week timeline from the prior blueprint without validating scope and delivery capacity.

### Phase 0 — Foundation
- Repo, CI/CD, environment config, PostgreSQL/Drizzle migrations.
- Auth, tenant, RBAC, audit, module registry.
- tRPC context/procedure conventions.
- Outbox and worker foundation.

### Phase 1 — D2C Commerce MVP
- Catalog, pricing, storefront, cart, checkout.
- Order state machine.
- Transfer bank manual and proof verification.
- Inventory multi-warehouse and reservation.
- Shipping OFF/manual mode; RajaOngkir adapter behind feature toggle.
- CMS basics, promotion basics, SEO SSR/SSG.
- Accounting basic: COA, journal, ledger, trial balance.
- Admin/customer panels.

### Phase 2 — Operations and Finance
- Purchasing and goods receipt.
- Costing and COGS.
- Accounting reports (P&L, balance sheet basic, AR/AP).
- Accurate Online optional adapter and reconciliation.
- Mekari Jurnal optional adapter.
- Return/refund workflow and period close controls.

### Phase 3 — Fulfillment and Growth
- RajaOngkir rate/tracking capabilities after API verification.
- Optional payment gateway adapter.
- Marketplace connector framework and initial connector.
- Loyalty, verified reviews, analytics.
- AI customer care and ticketing.

### Phase 4 — Manufacturing and Scale
- BOM, production order, lot traceability, manufacturing costing.
- Advanced purchasing, reorder point, QC/recall.
- Multi-entity/multi-currency readiness.
- Advanced warehouse and demand forecasting.

---

## 20. Acceptance Criteria

### 20.1 Payments
- A customer can checkout and select manual bank transfer.
- Transfer instructions and payment deadline are shown.
- Proof upload is private and linked to payment.
- Admin can approve/reject with audit and reason.
- Approval updates payment/order exactly once.
- Gateway OFF means gateway procedures/UI are unavailable and return `MODULE_DISABLED`.
- Gateway can be enabled with valid provider config without redesigning order/payment domain.

### 20.2 Shipping
- Shipping module OFF allows checkout through configured non-carrier mode.
- Shipping ON allows rate selection through enabled adapter.
- RajaOngkir can be configured/tested and disabled without affecting order history.
- Quote and selected service are snapshotted.
- Tracking displays provider events or manual status.

### 20.3 Accounting
- Basic accounting remains usable without Accurate/Mekari credentials.
- Every posted journal balances.
- General ledger and trial balance reconcile.
- Accurate and Mekari toggles are independent and OFF by default.
- Sync retry is idempotent.
- Provider outage does not block order creation or internal journal posting.

### 20.4 Inventory and orders
- Stock reservation is atomic and cannot oversell under concurrent checkout.
- Cancellation/expiry releases reservation exactly once.
- Movements are immutable and auditable.
- Lot/expiry is enforced only for configured products.
- Multi-warehouse transfer records in-transit state.

### 20.5 API and security
- Frontend uses typed tRPC procedures for first-party operations.
- Input validation is server-side.
- Tenant isolation tests pass.
- Permission tests cover all admin procedures.
- External webhooks validate signatures/state and are idempotent.
- Production migrations are versioned and tested.

---

## 21. Risk Register

| Risiko | Dampak | Mitigasi |
|---|---|---|
| Accurate/Mekari API berubah/limit | Sync gagal | Adapter, contract tests, retries, reconciliation |
| RajaOngkir plan/API capability berbeda | Rate/tracking tidak tersedia | Capability-based adapter, verify provider plan before launch |
| Transfer proof palsu/kurang jelas | Order fraud | Manual review, amount/reference check, audit |
| Stock race/oversell | Kerugian dan komplain | DB transaction, row lock, reservation expiry |
| Toggle module memutus order berjalan | Order stuck | Snapshot provider/config per transaction; graceful drain |
| Internal accounting salah mapping | Laporan tidak akurat | Review accountant, test posting rules, period close |
| tRPC coupling dengan frontend | Integrasi eksternal sulit | External HTTP routes + domain application services |
| SEO SPA tidak terindeks optimal | Organic traffic turun | Vite SSR/SSG untuk public routes, verify crawlability |
| Scope terlalu besar untuk MVP | Delay | Phase gates, prioritize D2C + core operations |

---

## 22. Definition of Done

Sebuah modul dianggap selesai jika:
1. Domain rules dan validation tersedia.
2. tRPC procedures atau external HTTP route sesuai use case.
3. Schema Drizzle dan migration diuji.
4. RBAC dan tenant isolation diuji.
5. Unit + integration tests lulus.
6. Audit/observability ditambahkan untuk operasi sensitif.
7. Error handling dan idempotency diterapkan jika menyentuh uang/stok/integrasi.
8. Admin UI memiliki loading, empty, success, error, dan disabled states.
9. Feature toggle bekerja dan tidak menghapus histori.
10. Dokumentasi setup, configuration, operational runbook, dan acceptance test diperbarui.

---

## 23. Catatan Implementasi dan Validasi Provider

Dokumen ini merupakan blueprint gabungan berdasarkan SPEC-001 dan Blueprint Platform E-Commerce Terintegrasi Accurate Online, dengan revisi pembayaran, shipping, accounting toggle, serta stack yang diminta.

Sebelum implementasi production, tim wajib memverifikasi dokumentasi API provider yang aktif:
- Accurate Online OAuth, scopes, token refresh, endpoint dan payload.
- Mekari Jurnal authentication, API availability, mapping dan limits.
- RajaOngkir account plan, endpoint tarif, shipment creation dan tracking.
- Payment gateway provider, webhook signature, refund support, dan eligibility.

Detail provider tidak boleh diasumsikan sama antar-plan/versi API. Simpan konfigurasi provider di server, pisahkan DTO provider dari domain model, dan buat contract tests.

---

## Appendix A — Technology Stack

| Layer | Technology |
|---|---|
| Language | TypeScript |
| Web build | Vite |
| UI | React |
| Public SEO | Vite SSR/SSG entry for indexable routes |
| App API | tRPC |
| Validation | Zod |
| ORM | Drizzle ORM |
| Migration | Drizzle Kit |
| Database | PostgreSQL |
| Queue | Redis + BullMQ (or compatible job runner) |
| Cache | Redis |
| Search | PostgreSQL FTS initially; Meilisearch optional |
| Media | S3-compatible object storage |
| Auth | Secure session/OIDC; Argon2id if local passwords |
| Testing | Vitest, integration tests, Playwright |
| Observability | OpenTelemetry + Grafana-compatible stack |
| Deployment | Docker + CI/CD |

## Appendix B — Implementation Notes

- tRPC is the internal application API; it is not a public third-party API format.
- Use domain services so tRPC routers remain thin.
- Drizzle schema is the database definition source; migrations are reviewed, not auto-applied in production.
- For long-running operations, return job IDs and expose job status via tRPC.
- Do not run provider API calls inside a database transaction; enqueue after transaction commit through outbox.
- Use `NUMERIC` or integer minor units for money; define rounding policy centrally.
- The initial tenant may be single-company operationally, but schema and authorization are tenant-ready.
