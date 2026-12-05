<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0D0D1F,35:1E1B4B,70:312E81,100:4F46E5&height=210&section=header&text=KaTinda%20%E2%80%94%20B2B%20Wholesale%20ERP&fontSize=38&fontColor=FFFFFF&fontAlignY=38&desc=End-to-End%20Enterprise%20Resource%20Planning%20Simulation%20in%20Flectra%20ERP&descSize=16&descAlignY=60&descColor=C4B5FD" width="100%"/>

<br>

[![ERP Platform](https://img.shields.io/badge/Platform-Flectra%20ERP-4F46E5?style=for-the-badge&logo=odoo&logoColor=white)](#)
[![Modules](https://img.shields.io/badge/Integrated%20Modules-4%20Core%20Suites-312E81?style=for-the-badge)](#)
[![Currency](https://img.shields.io/badge/Localization-PHP%20%7C%20VAT%2012%25-1E1B4B?style=for-the-badge)](#)
[![Role](https://img.shields.io/badge/Role-Project%20%26%20ERP%20Operations%20Lead-0D0D1F?style=for-the-badge&labelColor=312E81)](#)

<br>

[![Technical Documentation](https://img.shields.io/badge/Read_Full_Documentation-PDF-1E1B4B?style=for-the-badge&logo=adobeacrobatreader&logoColor=A78BFA)](./KaTinda_ERP_Documentation.pdf)
[![Executive Slide Deck](https://img.shields.io/badge/Executive_Slide_Deck-PDF-4F46E5?style=for-the-badge&logo=googleslides&logoColor=white)](./KaTinda_Executive_Deck.pdf)

</div>

---

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0D0D1F,100:4F46E5&height=3" width="100%"/>

## 🏢 `01` · Business Scenario & Executive Overview

**KaTinda** (operating under parent enterprise **Danila & Sons Co.**) is a Philippine B2B online wholesale commerce platform that connects manufacturers and regional logistics providers directly with small retail owners—primarily **sari-sari stores** and neighborhood mini-groceries—for bulk inventory replenishment. Rather than competing on retail markups, KaTinda generates revenue through **Bulk Order Processing Fees (`₱150.00`)** and **Regional Logistics & Delivery Fees (`₱350.00` Visayas / `₱550.00` Luzon & Mindanao)**.

Developed for **CIS 210 — Enterprise Systems** (BSIS 3B, West Visayas State University – CICT), this project replaces fragmented departmental spreadsheets with a unified, single-source-of-truth **Flectra ERP** deployment localized in **Philippine Peso (`PHP`)**.

### Headline Operational Scope

| Operational Dimension | Configured Scale | Verified ERP Output |
| :--- | :--- | :--- |
| **B2B Customer Accounts** | **15 Retail Stores** across Luzon, Visayas & Mindanao | **5 Active Accounts** generating **₱24,116.00** untaxed March 2026 revenue |
| **Product & Service Catalog** | **26 Master SKUs** (Food Commodities + Platform Fees) | Top customer **Aling Nena General Store** (`₱7,848.00` / `32.5%` share) |
| **General Ledger & Accounting** | **104 Default Accounts** (Philippine Chart of Accounts) | Automated `DR/CR` postings + **12% Input VAT** tracking & cash/bank settlement |
| **Human Resources & Org Chart** | **25 Employees** across **5 Departments** (`10` Roles) | Automated manager approval routing + **15-employee** attendance tracking |
| **Procurement & Inventory** | **5 Confirmed Purchase Orders** (`P00017`–`P00021`) | **₱44,709.00** total PO volume with **5 validated receipts** (`WH/IN/00010`–`00014`) |

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0D0D1F,100:4F46E5&height=3" width="100%"/>

## 🔗 `02` · Cross-Module ERP Integration Architecture

Rather than operating isolated departmental databases, every transaction executed in KaTinda triggers real-time downstream updates across all four Flectra ERP modules:

```text
┌─────────────────────────────┐         Auto-Generates         ┌─────────────────────────────┐
│        SALES MODULE         │ ─────────────────────────────► │     ACCOUNTING & FINANCE    │
│ • 15 B2B Store Accounts     │   Customer Invoice & Journal   │ • 104-Account Philippine GL │
│ • 26 Product & Fee SKUs     │   DR 110000 AR / CR 430400 Rev │ • 12% Input VAT & Vendor Bills│
└─────────────────────────────┘                                └──────────────┬──────────────┘
               │                                                              │
               │ Demand & Fulfillment                                         │ 3-Way Match
               ▼                                                              ▼
┌─────────────────────────────┐         Auto-Triggers          ┌─────────────────────────────┐
│       HUMAN RESOURCES       │ ◄───────────────────────────── │   SUPPLY CHAIN & INVENTORY  │
│ • 5 Depts / 25 Employees    │   Manager Approval Routing &   │ • 5 Confirmed POs (₱44,709) │
│ • Timestamped Attendance    │   Perpetual Stock Updates      │ • Warehouse Receipts (Done)   │
└─────────────────────────────┘                                └─────────────────────────────┘
```

### End-to-End Transaction Lifecycle (Verified Live Execution)
1. **Quote-to-Cash (`Sales → Accounting`):** Customer quotation **`S00028`** (Dela Paz Variety Store) is confirmed into a Sales Order and posted as Invoice **`INV/2026/00007`** (`₱4,840.00` including `₱350.00` Visayas delivery and `₱150.00` processing fee). For Kapit-Bahay Grocery (`INV/2026/00008`, `₱3,150.00`), posting automatically debits **`110000 Accounts Receivable`** and credits **`430400 Sales/Revenues`**, clearing to **`IN PAYMENT`** upon Cash settlement.
2. **Procure-to-Pay & Three-Way Matching (`Supply Chain → Inventory → Accounting`):** Confirming Purchase Orders **`P00017`–`P00021`** automatically generates pending warehouse receipts **`WH/IN/00010`–`WH/IN/00014`**. Validating physical arrival transitions receipts from `Ready → Done`, immediately updating `On Hand` stock quantities and linking to Vendor Bills (e.g., **`BILL/2026/03/0001`** to Unifrutti Philippines for `₱8,512.00`, splitting `₱7,600.00` Admin Expense + `₱912.00` `12% Input VAT` against `200000 Accounts Payable`).
3. **Hierarchy-Driven Governance (`HR → All Operational Modules`):** Configuring reporting lines across **HR, Sales, Accounting & Finance, Warehouse & Logistics, and IT & Support** (`5` managers + `20` staff) enforces automatic approval routing for leave requests, expense validations, and operational task assignments.

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0D0D1F,100:4F46E5&height=3" width="100%"/>

## 📊 `03` · Module Execution & Visual Walkthrough

### `3.1` Sales Module — B2B Revenue & Customer Mix (`₱24,116.00`)
Evaluated March 2026 bulk order performance across **15 configured sari-sari store accounts** and **26 SKUs** via Flectra's Pivot Table, Pie Chart, and Stacked Bar Sales Analysis views:

| Rank | B2B Retail Customer | Location | Untaxed Revenue (PHP) | Revenue Share |
| :---: | :--- | :--- | :---: | :---: |
| **1** | **Aling Nena General Store** | Iloilo City | `₱7,848.00` | **32.5%** |
| **2** | **TindaPlus Store** | Davao City | `₱4,870.00` | **20.2%** |
| **3** | **Dela Paz Variety Store** | Iloilo City | `₱4,340.00` | **18.0%** |
| **4** | **Magtoto Mart** | Cebu City | `₱4,182.00` | **17.3%** |
| **5** | **Rosario Mini Grocery** | Bacolod City | `₱2,876.00` | **11.9%** |
| — | **Total Active B2B Sales** | **5 Ordering Stores** | **`₱24,116.00`** | **100.0%** |

![KaTinda Sales Analysis Stacked Bar Chart](01_katinda_sales_analysis.png)

---

### `3.2` Accounting & Finance — Automated Double-Entry General Ledger
Every posted customer invoice and vendor bill automatically generates balanced double-entry journal lines mapped to Danila & Sons Co.'s **104-account Chart of Accounts**:

| Document Reference | Counterparty | Account Mapping (`DR` / `CR`) | Amount (PHP) | Settlement Status |
| :--- | :--- | :--- | :---: | :---: |
| **`INV/2026/00008`** | Kapit-Bahay Grocery | **DR** `110000 Accounts Receivable` / **CR** `430400 Sales/Revenues` | `₱3,150.00` | **IN PAYMENT** (Cash) |
| **`INV/2026/00007`** | Dela Paz Variety Store | **DR** `110000 Accounts Receivable` / **CR** `430400 Sales/Revenues` | `₱4,840.00` | **PAID** |
| **`BILL/2026/03/0001`** | Unifrutti Philippines | **DR** `620000 Admin Expense` (`₱7,600`) + `110201 Input VAT 12%` (`₱912`) / **CR** `200000 Accounts Payable` | `₱8,512.00` | **IN PAYMENT** (Bank) |

![KaTinda Accounting Journal Items](02_katinda_accounting_gl.png)

---

### `3.3` Human Resources — Organizational Structure & Attendance Governance
Configured **5 functional departments**, **10 job positions**, and **25 employee profiles** (`1` Manager + `4` Staff per department) alongside timestamped attendance logs on `03/17/2026` (`15` tracked employees: `10` on-time `9h 00m` shifts and `5` flagged late arrivals ranging from `8h 30m` to `8h 55m`):

![KaTinda HR Organizational Chart](03_katinda_hr_org_chart.png)

---

### `3.4` Supply Chain & Inventory — Procurement & Perpetual Stock Validation
Executed **5 bulk Purchase Orders** (`₱44,709.00` combined total) with automated warehouse receipt generation and validation (`Ready → Done`):

| PO Reference | Supplier / Partner Source | Receipt Ref | Key Bulk Commodities Ordered | Total (PHP) | Status |
| :---: | :--- | :---: | :--- | :---: | :---: |
| **`P00017`** | Liwanag Sari-Sari Store | `WH/IN/00010` | Gardenia Bread, Century Tuna Kaldereta, PureFoods Corned Beef | `₱2,960.00` | **Done** |
| **`P00018`** | Mang Toto Sari-Sari Store | `WH/IN/00011` | 555 Sardines, Tuna Adobo Flakes, Angelika Rice, Baguio Oil, Carnation Milk | `₱13,813.00` | **Done** |
| **`P00019`** | Aling Nena General Store | `WH/IN/00012` | Cavendish Banana, Tuna Kaldereta, Datu Puti Soy, Del Monte Sauce, Eden Cheese | `₱6,643.00` | **Done** |
| **`P00020`** | TindaPlus Store | `WH/IN/00013` | Binondo Brown Rice, Doña Maria Special Rice, Harvester Long Grain Rice | `₱14,400.00` | **Done** |
| **`P00021`** | Sunrise Sari-Sari Store | `WH/IN/00014` | Mega Sardines, La Pacita Crackers, Lucky Me Noodles, Ligo Bangus, Lakatan Banana | `₱6,893.00` | **Done** |

![KaTinda Validated Inventory Receipt](04_katinda_inventory_receipt.png)

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0D0D1F,100:4F46E5&height=3" width="100%"/>

## 🛠️ `04` · Repository Structure

```text
katinda-flectra-erp/
├── README.md                          # Executive ERP case study & module walkthrough
├── KaTinda_ERP_Documentation.pdf      # Complete 36-page technical ERP documentation
├── KaTinda_Executive_Deck.pdf         # 17-slide live demo & defense presentation
├── 01_katinda_sales_analysis.png      # Sales Analysis stacked bar chart (₱24,116 revenue)
├── 02_katinda_accounting_gl.png       # Double-entry GL journal items (INV/2026/00008)
├── 03_katinda_hr_org_chart.png        # 5-department organizational hierarchy (25 staff)
└── 04_katinda_inventory_receipt.png   # Validated warehouse stock receipt (WH/IN/00011)
```

---

## 👥 `05` · Project Team & Academic Context

* **Course:** CIS 210 — Enterprise Systems (`BSIS 3B`, Academic Year 2025–2026)
* **Institution:** West Visayas State University – College of Information and Communications Technology (Iloilo City, Philippines)
* **Project & ERP Operations Lead:** **Ebenezer C. Danila**
* **Project Contributors:** Anton Gerald T. Añes · Miguel Jacob A. Artillero · Mhel B. Bustamante
* **Faculty Adviser:** Mr. Jhon Anthony Eleccion

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-ebenezerdanila--lgtm-0D0D1F?style=for-the-badge&logo=github&logoColor=A78BFA&labelColor=1E1B4B)](https://github.com/ebenezerdanila-lgtm)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ebenezer%20C.%20Danila-0D0D1F?style=for-the-badge&logo=linkedin&logoColor=C4B5FD&labelColor=1E1B4B)](https://www.linkedin.com/in/danila-ebenezer-c-8a2296427)

<br>

[![Footer](https://capsule-render.vercel.app/api?type=waving&color=0:4F46E5,30:312E81,70:1E1B4B,100:0D0D1F&height=120&section=footer)](https://github.com/ebenezerdanila-lgtm)

</div>
