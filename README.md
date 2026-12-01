# Company Management System

A cross-platform desktop and multi-device **Company Management System** built with **.NET MAUI, C#, XAML, CommunityToolkit.Mvvm, SQLite, Supabase, QuestPDF, and Syncfusion**. Designed primarily for Windows desktop, it centralizes company finances, client projects, team operations, attendance tracking, asset management, hierarchical documents, admin credentials, and equity exit reporting — with runtime switching between **Local SQLite**, **Supabase Cloud**, and **Hybrid (Dual-Write + Sync)** storage modes.

> **Repository Notice:** This public repository serves as a **documentation and architecture showcase** only. To protect proprietary business logic, database configurations, and sensitive company workflows, the full source code is maintained in a private repository.

---

## Screenshots

<!-- Add sanitized screenshots (without private branding or real company data) and uncomment below:
![Dashboard](./screenshots/dashboard.png)
![Workflow](./screenshots/workflow.png)
-->

*Screenshots can be added to a `screenshots/` folder and linked here once sanitized.*

---

## Overview

- Switch dynamically at runtime between **Local SQLite**, **Supabase Cloud**, and **Hybrid (Both)** storage modes
- Monitor capital, active asset worth, expenses, remaining cash, project profit, headcount, and daily attendance on a real-time **Executive Dashboard**
- Manage client projects with spending, received revenue, and automatic net profit calculation
- Track capital injections, investor contributions, and categorized company expenses with date-range filtering
- Maintain an active and alumni **Team Directory** with role-based access (`Admin` / `Member`)
- Record daily **Attendance** (`Present`, `Leave`, `Absent`) with check-in/check-out timestamps and worked hours
- Manage **Company Assets** and calculate automated monthly depreciation
- Organize **Company Documents** inside hierarchical virtual folders backed by local disk and Supabase Storage
- Secure confidential accounts inside an Admin-only **Company Credentials Vault**
- Generate A4 **Share Value & Exit Statement** PDF reports using **QuestPDF** with built-in financial audit verification
- Track system-wide changes through date-filtered **Daily Activity Logs**

---

## Key Features

### 1. Multi-Mode Database & Sync Engine
- **Local SQLite Mode:** Offline-first storage inside local application data directories for standalone operation.
- **Supabase Cloud Mode:** Cloud PostgreSQL persistence and file storage via Supabase Postgrest and Storage APIs.
- **Hybrid Mode (Both):** Dual-write operations across SQLite and Supabase with live database health monitoring and automatic cloud-to-local synchronization.
- **Runtime Switching & Setup Guide:** Administrators can switch database backends, test Supabase connections, and trigger manual synchronization directly from Database Settings.

### 2. Authentication, Approvals & Role-Based Security
- **First-User Admin Bootstrap:** The first registered user automatically receives `Admin` privileges; subsequent users register as `Member` and remain pending until approved in **User Approvals**.
- **Cryptographic Hashing:** Passwords and Security Recovery PINs use salted **PBKDF2-SHA256** (100,000 iterations, 16-byte random salt) with constant-time verification, plus seamless upgrade support for legacy SHA-256 hashes.
- **PIN-Based Password Recovery & Admin Reset:** Users can reset passwords offline or online using their secret Security PIN, and Admins can reset member passwords from User Approvals.
- **Admin-Only Guards:** Sensitive modules (User Approvals, Company Credentials, Database Settings, Edit/Delete actions, and Exit Statements) are strictly restricted to Administrators.

### 3. Executive Dashboard & Activity Logs
- Real-time KPI summary cards:
  - **Total Initial Capital**
  - **Active Asset Worth** (excluding `Disposed` assets)
  - **Total Expenses**
  - **Remaining Cash** (`Total Initial Capital - Total Expenses - Active Asset Worth`)
  - **Team Summary** (Co-Founders vs. Members, excluding `Left Company`)
  - **Today's Attendance Breakdown** (`Present`, `Leave`, `Absent`)
  - **Projects Summary** (Total Projects, Received Earnings, Total Spent, Net Profit)
- **Daily Activity Logs:** Date-filtered audit trail across modules with automatic 7-day log cleanup.

### 4. Client Projects, Capital & Expenses
- **Client Projects:** Manage project details, client contact records, status tracking, spending, earnings, and computed net profit.
- **Company Capital:** Track capital injections by source type (`Project`, investor, or member contributions) with date filtering and individual member investment summaries.
- **Finance & Expenses:** Record categorized expenses with payer attribution, overall and current-month totals, and date-range filters.

### 5. Team Directory, Attendance & Assets
- **Team Members & Alumni:** Separate views for active team members and former (`Left Company`) members, including roles, contact records, and social/freelance platform profiles.
- **Attendance Tracking:** Daily check-in/check-out logging, calculated work duration, status tracking, and member-wise monthly/date-range attendance history.
- **Asset Inventory:** Track asset categories, purchase prices, purchase dates, assigned team members, and operational status (`In Use` / `Disposed`).

### 6. Documents Manager, Credentials Vault & QuestPDF Reports
- **Company Documents:** Hierarchical virtual folder navigation with breadcrumb trails, safe relative path validation (preventing path traversal), file type indicators, and local/cloud storage integration.
- **Company Credentials Vault (Admin Only):** Role-gated operational vault for categorized company accounts (Social Media, Ad Manager, Bank, Email, etc.).
- **Share Value & Exit Statement (QuestPDF):** Generates formatted A4 PDF reports computing:
  - Remaining cash in hand
  - 1% per month asset depreciation from purchase date
  - Current total company valuation (`Remaining Cash + Depreciated Assets Value`)
  - Per-stakeholder exit share split
  - Automated cross-check balance audit (`Original Assets + Total Expenses + Remaining Cash == Total Capital`)

---

## Tech Stack

- **Framework:** .NET 10 / .NET MAUI (Multi-platform App UI)
- **Language & UI:** C#, XAML
- **Architecture & Toolkits:** MVVM (`CommunityToolkit.Mvvm`), `CommunityToolkit.Maui`, `Syncfusion.Maui.Toolkit`
- **Local Database:** SQLite (`sqlite-net-pcl`, `Microsoft.Data.Sqlite.Core`, `SQLitePCLRaw.bundle_green`)
- **Cloud Backend & Storage:** Supabase (PostgreSQL, Postgrest, Auth, Storage)
- **PDF Reporting:** QuestPDF
- **Cryptography:** `System.Security.Cryptography` (PBKDF2-SHA256, `RandomNumberGenerator`, `CryptographicOperations.FixedTimeEquals`)
- **Desktop Packaging:** Inno Setup (Windows `.exe` Installer)

---

## System Architecture & Application Flow

```text
Database Mode Setup (Local SQLite / Supabase Cloud / Hybrid)
   ↓
Authentication & Role Verification (Admin Bootstrap / User Approval)
   ↓
MVVM Presentation Layer (XAML Pages + CommunityToolkit.Mvvm PageModels)
   ↓
Unified IDatabaseService & DatabaseService Dispatcher
   ├── LocalDatabaseService    (Offline SQLite + Local Document Storage)
   ├── SupabaseDatabaseService (Cloud PostgreSQL + Supabase Storage)
   └── HybridDatabaseService   (Dual-Write + Health Probes + SyncService)
   ↓
Daily Activity Logs & QuestPDF Exit Valuation Export
```

---

## Database Schema Overview

Both local SQLite and cloud Supabase backends share a unified 10-table domain model:

| Table | Purpose |
| :--- | :--- |
| `app_users` | User accounts, salted PBKDF2 password hashes, roles (`Admin`/`Member`), approval status, and Security PIN |
| `members` | Active & alumni team profiles, roles, contact info, and platform details |
| `projects` | Client projects, status, client contact info, spending, earnings, and net profit |
| `capital_records` | Capital injections by source, contributor, amount, and date |
| `expenses` | Categorized company expenses, payer attribution, and timestamps |
| `assets` | Company asset inventory, purchase price, assignment, and disposal status |
| `attendance_records` | Daily attendance status, check-in/check-out timestamps, and worked duration |
| `company_documents` | Hierarchical virtual folders, file metadata, sizes, and storage paths |
| `company_credentials` | Admin-only categorized operational account credentials |
| `activity_logs` | Date-indexed audit logs across all modules |

---

## Future Improvements

- Encrypted local SQLite storage using SQLCipher
- Automated CSV/Excel financial and attendance report exports
- Fine-grained per-module role permissions beyond Admin/Member
- Automated unit and integration tests for hybrid sync conflict resolution

---

## Author

**Anas Waqas**  
