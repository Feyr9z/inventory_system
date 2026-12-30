# PT Atha Anakhatulistiwa — Inventory Management System

Web-based inventory management information system designed for physical stock tracking, **FIFO (First In, First Out)** outbound lot allocation, physical stock opname audits, print-ready non-financial logistics documents, and multi-role transaction monitoring.

## Screenshots

![Inventory Dashboard](docs/screenshots/dashboard.png)
![Master Items & FIFO Stock](docs/screenshots/items.png)

## Features

- **FIFO Inventory Allocation**:
  - Every inbound entry creates an independent stock lot tracking remaining quantity (`sisa_jumlah`).
  - Outbound transactions automatically consume the oldest available lots (`ORDER BY tanggal ASC, id ASC`) and record lot consumption in `barang_keluar_detail` for full traceability.
  - Concurrency safety enforced with database transactions and pessimistic row-level locking (`lockForUpdate()`).
- **Multi-Role Dashboard & RBAC**:
  - Role-tailored analytics covering total items, total units, low-stock alerts, and monthly inbound/outbound/opname movements.
  - Centralized PHP Enum role control for **Admin**, **Warehouse Head (Kepala Gudang)**, **Warehouse Staff**, and **Management**.
- **Stock Transactions & Physical Stock Opname**:
  - Inbound stock receiving, FIFO outbound issuance with lot availability validation, and physical stock opname reconciliation (surpluses create new lots; deficits deduct from oldest lots).
- **Print-Ready Logistics Documents**:
  - Goods Receiving Slip (`IN-YYYYMMDD-XXXX`), Outbound Delivery Slip (`OUT-YYYYMMDD-XXXX`) with FIFO lot breakdown, and Stock Opname Audit Report (`OPN-YYYYMMDD-XXXX`) styled with `@media print`.
- **Personal Staff Transaction History ("My Transactions")**:
  - Dedicated view for warehouse staff to track personal operational activity, summary stats, filters, and document reprints.
- **Reports, CSV Export & Activity Logs**:
  - Filterable and sortable tables (newest-first by default) across master items, stock positions, transactions, opname history, and activity logs, with CSV export and automatic Eloquent Observer audit logging.

### Role Permissions Overview

| Module | Admin | Warehouse Head | Warehouse Staff | Management |
|---|:---:|:---:|:---:|:---:|
| Dashboard | Full | Supervision | Operational | Monitoring |
| Master Items & FIFO Lots | Full | Full (no delete) | Read-only | Read-only |
| Categories | Full | Full | — | — |
| User Management | Full | — | — | — |
| Inbound & Outbound (FIFO) | Full | — | Full | — |
| Personal Transactions | Full | — | Full | — |
| Stock Opname Input | Full | Full | — | — |
| Reports, Audit & CSV Export | Full | Full | — | Full |
| Print Transaction Slips | Full | Full | Own only | Full |
| Activity Logs | Full | Full | — | Full |

## Tech Stack

- **Backend**: PHP 8.3+, Laravel 13, Blade
- **Frontend**: Tailwind CSS v4, Vite
- **Database**: PostgreSQL 12+ (or SQLite for local testing)
- **Testing**: PHPUnit

## Getting Started

### Prerequisites
- PHP 8.3+ (with `pdo_pgsql` or `pdo_sqlite` extension)
- PostgreSQL 12+
- Composer
- Node.js & npm

### 1. Clone and install dependencies
```bash
git clone https://github.com/Feyr9z/inventory_system.git
cd inventory_system
composer install
npm install
```

### 2. Configure environment and database
```bash
cp .env.example .env
php artisan key:generate
```
Create a PostgreSQL database named `inventory_db`, then update `.env`:
```env
DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=inventory_db
DB_USERNAME=postgres
DB_PASSWORD=your_password
```

### 3. Run migrations, seeders, and build assets
```bash
php artisan migrate --seed
npm run build
```

### 4. Run the application & tests
```bash
php artisan serve
```
Open `http://127.0.0.1:8000`.

To run the automated test suite:
```bash
php artisan test
```

## Default Demo Credentials (from `UserSeeder`)

| Role | Email | Password |
|---|---|---|
| Admin | `admin@inventory.test` | `password` |
| Warehouse Head | `kepala@inventory.test` | `password` |
| Warehouse Staff | `staff@inventory.test` | `password` |
| Management | `management@inventory.test` | `password` |

---

Built by Muhammad Arief Prasmari — https://prasmari.my.id
