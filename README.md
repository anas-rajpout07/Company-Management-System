<div align="center">

<img src="banner.png" alt="Company Management System Banner" width="100%" />

<br />

<h3>⚡ One Platform · Dual Databases · Audited Company Operations</h3>

[![.NET 10](https://img.shields.io/badge/.NET%2010-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![.NET MAUI](https://img.shields.io/badge/.NET%20MAUI-6C38FF?style=for-the-badge&logo=dotnet&logoColor=white)](https://learn.microsoft.com/dotnet/maui/)
[![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white)](https://learn.microsoft.com/dotnet/csharp/)
[![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=black)](https://supabase.com/)
[![QuestPDF](https://img.shields.io/badge/QuestPDF-1E293B?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](https://www.questpdf.com/)
[![Windows Desktop](https://img.shields.io/badge/Windows%20Desktop-0F766E?style=for-the-badge&logo=windows&logoColor=white)](#)

[Overview](#overview) · [The Problem](#the-problem) · [Architecture](#system-architecture) · [Workflow](#application--sync-pipeline) · [Features](#key-features--modules) · [Screenshots](#screenshots) · [Database](#database-schema) · [Connect](#lets-work-together)

</div>

> [!NOTE]
> **Public Showcase Repository:** This repository presents the architecture, system design, interactive diagrams, and UI showcase of the **Company Management System**. To protect proprietary business logic, database configurations, and sensitive company workflows, the full source code is maintained in a private repository.

---

## 📌 Table of Contents

- [🔭 Overview](#overview)
- [❗ The Problem](#the-problem)
- [🏗️ System Architecture](#system-architecture)
- [🔄 Application & Sync Pipeline](#application--sync-pipeline)
- [✨ Key Features & Modules](#key-features--modules)
- [📸 Screenshots](#screenshots)
- [🗄️ Database Schema](#database-schema)
- [🔐 Security & Valuation Audit](#security--valuation-audit)
- [🚀 Future Improvements](#future-improvements)
- [🤝 Let's Work Together](#lets-work-together)

---
<div align="center">
<table>
  <tr>
    <td align="center" width="30%">
      <img src="1.png" alt="Company Management System Login" width="100%" /><br />
      <b>Secure Login &amp; Cloud Status</b>
    </td>
    <td align="center" width="70%">
      <img src="2.png" alt="Company Management System Dashboard" width="100%" /><br />
      <b>Executive Dashboard &amp; Live Sync</b>
    </td>
  </tr>
  <tr>
    <td align="center" colspan="2">
      <img src="flow.jpg" alt="Company Management System Workflow" width="100%" /><br />
      <b>End-to-End System Architecture &amp; Workflow</b>
    </td>
  </tr>
</table>
</div>
<a id="overview"></a>
## 🔭 Overview

**Company Management System** is a cross-platform desktop and multi-device operations suite built with **.NET 10, .NET MAUI, C#, XAML, CommunityToolkit.Mvvm, SQLite, Supabase, QuestPDF, and Syncfusion**. Designed primarily for Windows desktop, it unifies company finances, client projects, team operations, daily attendance, asset inventory, hierarchical documents, admin credentials, and equity exit reporting in a single application.

The system is built around one core principle: **offline speed when disconnected, cloud authority when online, and mathematically audited financials at every step.**

| | |
| :--- | :--- |
| 🏢 **Domain** | Company Finance, Client Projects, HR Attendance, Asset Inventory, Document Storage & Equity Valuation |
| 👥 **Users** | Company Administrators, Co-Founders, Team Members & Project Managers |
| 🎯 **Goal** | Replace fragmented spreadsheets with a role-gated, dual-database desktop & cross-platform operations suite |

---

<a id="the-problem"></a>
## ❗ The Problem

Growing teams and agencies often manage daily operations across disconnected tools, creating serious bottlenecks:

- **Scattered Data:** Project budgets, expenses, attendance logs, and asset purchases live in separate spreadsheets with no single source of truth.
- **Offline vs. Cloud Trade-offs:** Pure cloud tools stall during internet outages, while local-only software prevents real-time team synchronization.
- **Manual Equity & Depreciation Math:** Calculating asset depreciation and stakeholder exit shares manually is error-prone and lacks an automated audit check.
- **Uncontrolled Credential Access:** Operational logins and internal company documents are often shared without role-based access control.

---

<a id="system-architecture"></a>
## 🏗️ System Architecture

The application follows a decoupled **MVVM** architecture routed through a unified `IDatabaseService` contract and `DatabaseService` runtime dispatcher, supporting three selectable storage modes.

```mermaid
flowchart TB
    UI["🖥️ .NET MAUI Presentation Layer<br/>XAML Pages · CommunityToolkit.Mvvm · Syncfusion"]
    AUTH["🔐 Security & Validation Layer<br/>PBKDF2-SHA256 · PIN Recovery · Role Gate · Path Guard"]
    DISP["⚙️ DatabaseService Dispatcher<br/>Runtime Storage Mode Switching"]

    subgraph BACKENDS["💾 Multi-Mode Storage & Sync Engine"]
        direction LR
        SQL["🗄️ LocalSQLite<br/>Offline .db3 + Local Docs"]
        HYB["🔄 Hybrid Engine<br/>Dual-Write · Live Health Probes · SyncService"]
        SUP["☁️ Supabase Cloud<br/>PostgreSQL · Postgrest · Storage Bucket"]
    end

    PDF["📄 QuestPDF Reporting Engine<br/>A4 Exit Valuation & Balance Audit"]

    UI --> AUTH
    UI --> DISP
    UI --> PDF
    DISP --> SQL
    DISP --> HYB
    DISP --> SUP
    HYB <--> SQL
    HYB <--> SUP
```

### Runtime Database Modes

| Mode | Behavior | Best For |
| :--- | :--- | :--- |
| 💾 **Local SQLite** | Stores all database tables and document files locally on disk | Single-machine offline use & air-gapped setups |
| ☁️ **Supabase Cloud** | Connects directly to Supabase PostgreSQL and the `company-documents` bucket | Multi-user cloud teams with continuous internet |
| 🔄 **Both (Hybrid)** | Dual-writes across SQLite & Supabase with live health monitoring and `SyncService` reconciliation | Offline resilience with cloud synchronization |

---

<a id="application--sync-pipeline"></a>
## 🔄 Application & Sync Pipeline

```mermaid
flowchart LR
    S1["1. Storage Setup<br/>SQLite · Supabase · Both"] --> S2["2. Auth & Role Gate<br/>Admin Bootstrap · Approvals"]
    S2 --> S3["3. Operations Hub<br/>Dashboard · 9 Modules"]
    S3 --> S4["4. Dual-Write & Sync<br/>Health Check · Reconcile"]
    S4 --> S5["5. Audit & Reports<br/>Activity Logs · QuestPDF"]
```

| Stage | Component | Responsibility |
| :--- | :--- | :--- |
| **1. Storage Setup** | `DatabasePreferencePage` & `AppSettings` | Selects backend mode, validates Supabase URL/Anon Key, and tests connectivity |
| **2. Auth & Role Gate** | `LoginPage`, `UserApprovalsPage`, `ValidationHelper` | First user becomes `Admin`; subsequent users await approval; verifies salted PBKDF2 hashes |
| **3. Operations Hub** | MVVM `PageModels` & `Pages` | Manages Projects, Capital, Expenses, Members, Attendance, Assets, Docs & Credentials |
| **4. Dual-Write & Sync** | `HybridDatabaseService` & `SyncService` | Monitors SQLite/Supabase health and reconciles cloud-to-local data and user approvals |
| **5. Audit & Reports** | `ActivityLog` & `QuestPDF` | Logs module actions with 7-day retention and generates audited A4 Exit Statement PDFs |

---

<a id="key-features--modules"></a>
## ✨ Key Features & Modules

Click any module below to expand details:

<details>
<summary><b>📊 1. Executive Dashboard & Daily Activity Logs</b></summary>

- Real-time KPI summary cards across all company operations:
  - **Total Initial Capital**, **Active Asset Worth** (excluding `Disposed` assets), **Total Expenses**, and **Remaining Cash** (`TotalInitialCapital - TotalExpenses - TotalAssetWorth`)
  - **Team Headcount Breakdown:** Co-Founders vs. Members (excluding `Left Company`)
  - **Today's Attendance:** Live counts for `Present`, `Leave`, and `Absent`
  - **Projects Summary:** Total Projects, Received Earnings, Total Spent, and Net Profit
- Live **Database Health Panel** when running in Hybrid (`Both`) mode (`IsSQLiteHealthy`, `IsSupabaseHealthy`).
- Date-filtered **Daily Activity Logs** tracking create/update/delete events across modules with automatic 7-day log cleanup.

</details>

<details>
<summary><b>💼 2. Client Projects, Capital & Finance Tracking</b></summary>

- **Client Projects:** Track project status (`Ongoing`, etc.), client contact details, project scope, total money spent, received earnings, and automatic `NetProfit` (`TotalReceivedEarning - TotalMoneySpent`).
- **Company Capital:** Record capital injections by source type (`Project`, investor, or team member contributions) with date-range filtering and per-member investment breakdowns.
- **Finance & Expenses:** Log categorized company expenses with payer attribution, overall totals, current-month totals, and date-range filtering.

</details>

<details>
<summary><b>👥 3. Team Directory, Attendance & Asset Inventory</b></summary>

- **Team Members & Alumni:** Separate views for Active members and Former (`Left Company`) alumni, storing roles, contact info, and social/freelance platform profiles (with admin-masked credentials in profile view).
- **Attendance Tracking:** Daily `Present`, `Leave`, and `Absent` marking with check-in/check-out timestamps, worked duration calculation, and per-member attendance history filters.
- **Company Assets:** Track asset categories, purchase price, purchase date, assigned team member, and operational status (`In Use` / `Disposed`).

</details>

<details>
<summary><b>📁 4. Hierarchical Documents, Credentials Vault & QuestPDF Reports</b></summary>

- **Company Documents & Media:** Virtual folder hierarchy (`ParentFolderPath`) with breadcrumb navigation, file-type icons, formatted sizes, path traversal rejection (`IsSafeRelativePath`), and local + Supabase Storage (`company-documents` bucket) support.
- **Company Credentials Vault (Admin Only):** Role-restricted management of categorized company accounts (Social Media, Ad Manager, Bank, Email, etc.).
- **Share Value & Exit Statement (QuestPDF):** Generates formatted A4 PDF valuation reports calculating monthly asset depreciation, remaining cash, total company valuation, stakeholder share split, and a balance audit check.

</details>

<details>
<summary><b>🔐 5. Role-Based Access, User Approvals & Recovery</b></summary>

- **Admin Bootstrap:** First registered account automatically receives `Admin` privileges; subsequent registrations stay pending (`IsApproved = false`) until approved by an Admin.
- **PIN-Based Recovery & Admin Reset:** Users can recover passwords using their secret Security PIN (offline or cloud), or Admins can issue temporary password resets via **User Approvals**.
- **Strict Role Enforcement:** Admin-only screens and destructive operations (User Approvals, Company Credentials, Database Settings, Edit/Delete, Exit Statements) are guarded at both UI and navigation levels.

</details>

---

<a id="screenshots"></a>
## 📸 Screenshots

> Upload your sanitized application screenshots (with private logos/data hidden) into a `screenshots/` folder in this repository, then remove the `<!--` and `-->` comment markers below to display the interactive 2-column gallery.

<!--
<div align="center">
<table>
  <tr>
    <td align="center" width="50%">
      <img src="./screenshots/dashboard.png" alt="Executive Dashboard" width="100%" /><br />
      <b>Executive Dashboard &amp; Live Metrics</b>
    </td>
    <td align="center" width="50%">
      <img src="./screenshots/database_mode.png" alt="Database Mode Selection" width="100%" /><br />
      <b>Multi-Mode Database Setup (SQLite / Supabase / Hybrid)</b>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="./screenshots/projects.png" alt="Client Projects" width="100%" /><br />
      <b>Client Projects &amp; Net Profit Tracking</b>
    </td>
    <td align="center" width="50%">
      <img src="./screenshots/capital_expenses.png" alt="Capital and Expenses" width="100%" /><br />
      <b>Company Capital &amp; Finance Tracking</b>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="./screenshots/members_attendance.png" alt="Team and Attendance" width="100%" /><br />
      <b>Team Members &amp; Attendance Logging</b>
    </td>
    <td align="center" width="50%">
      <img src="./screenshots/documents_vault.png" alt="Documents and Credentials" width="100%" /><br />
      <b>Hierarchical Documents &amp; Admin Vault</b>
    </td>
  </tr>
  <tr>
    <td align="center" colspan="2">
      <img src="./screenshots/exit_statement_pdf.png" alt="QuestPDF Exit Statement" width="75%" /><br />
      <b>QuestPDF Share Value &amp; Exit Statement Report</b>
    </td>
  </tr>
</table>
</div>
-->

---

<a id="database-schema"></a>
## 🗄️ Database Schema

Both local **SQLite** and cloud **Supabase (PostgreSQL)** share a unified 10-table domain model:

| Table | Purpose |
| :--- | :--- |
| `app_users` | User accounts, salted PBKDF2 password hashes, `Admin`/`Member` roles, approval status, and Security PIN |
| `members` | Active & alumni team profiles, roles, contact info, and platform links |
| `projects` | Client projects, status, client contact info, spending, earnings, and net profit |
| `capital_records` | Capital injections by source, contributor, amount, and date |
| `expenses` | Categorized company expenses, payer attribution, and timestamps |
| `assets` | Company asset inventory, purchase price, assignment, and disposal status |
| `attendance_records` | Daily attendance status, check-in/check-out timestamps, and worked duration |
| `company_documents` | Hierarchical virtual folders, file metadata, sizes, and storage paths |
| `company_credentials` | Admin-only categorized operational account credentials |
| `activity_logs` | Date-indexed audit logs across all modules |

---

<a id="security--valuation-audit"></a>
## 🔐 Security & Valuation Audit

<details>
<summary><b>🛡️ Cryptographic & Input Security Details</b></summary>

- **Salted PBKDF2-SHA256 Hashing:** Passwords and Security PINs are derived using `Rfc2898DeriveBytes.Pbkdf2` with `100,000` iterations, a `16`-byte `RandomNumberGenerator` salt, and a `32`-byte key.
- **Constant-Time Verification:** Uses `CryptographicOperations.FixedTimeEquals` to prevent timing attacks, with automatic transparent migration of legacy SHA-256 hashes upon login.
- **Input & Path Safety:** Enforces RFC 5322 compatible email validation, invariant decimal parsing, calendar date normalization, and path traversal rejection (`IsSafeRelativePath`) for document/folder paths.

</details>

<details>
<summary><b>🧮 Equity Valuation & Cross-Check Audit Logic</b></summary>

When generating an A4 **Company Share Value & Exit Statement** (`ExitStatement_<Name>_<Timestamp>.pdf`) via QuestPDF:

1. **Remaining Cash:** `Total Capital - Total Expenses - Original Active Assets Value`
2. **Monthly Depreciation:** Active assets (`Status != "Disposed"`) depreciate at `1%` of purchase price per completed month since `PurchaseDate` (floored at `0`).
3. **Current Company Valuation:** `Remaining Cash + Depreciated Current Assets Value`
4. **Per-Member Exit Share:** `Current Company Valuation / Active Stakeholders Count`
5. **Cross-Check Audit:** Verifies `Original Assets + Total Expenses + Remaining Cash == Total Capital` (`PASSED` / `FAILED`).

</details>

---

<a id="future-improvements"></a>
## 🚀 Future Improvements

- Encrypted local SQLite storage using **SQLCipher**
- Automated **CSV / Excel** financial and attendance report exports
- Fine-grained per-module permissions beyond `Admin` / `Member` roles
- Automated unit and integration test suite for hybrid sync reconciliation

---

<a id="lets-work-together"></a>
## 🤝 Let's Work Together

<div align="center">

**Have an idea, a freelance project, or want to collaborate on software & AI engineering?**  
I'm always open to collaborations, freelance work, and full-time opportunities.

<br />

[![Email](https://img.shields.io/badge/Email-anaswaqas5393%40gmail.com-10B981?style=for-the-badge&logo=gmail&logoColor=white&labelColor=0F2318)](mailto:anaswaqas5393@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Anas%20Waqas-10B981?style=for-the-badge&labelColor=0F2318)](https://www.linkedin.com/in/anas-waqas-rajpout)
[![GitHub](https://img.shields.io/badge/GitHub-anas--rajpout07-10B981?style=for-the-badge&logo=github&logoColor=white&labelColor=0F2318)](https://github.com/anas-rajpout07)

<br /><br />

⭐ **If you like this project, please give it a star. It really helps!** ⭐

<br />

### *"Offline speed when disconnected. Cloud authority when online. Audited math at every step."*

<br />

<img src="footer_banner.png" alt="Footer Banner" width="100%" />

</div>
