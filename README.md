# KaTinda — B2B Wholesale ERP Simulation (Flectra ERP)

An integrated Enterprise Resource Planning (ERP) implementation for **KaTinda** (*Danila & Sons Co.*), a Philippine B2B wholesale distribution model connecting FMCG manufacturers with neighborhood retail (*sari-sari*) stores, configured and executed in **Flectra ERP**.

## Configured ERP Modules & Scope
| Module | Master Data & Configuration | Operational Outputs |
| :--- | :--- | :--- |
| **Sales** | 15 B2B retail customer accounts, 26 localized FMCG SKUs across 9 categories | Automated Quotation → Confirmed Sales Order → Customer Invoice (`₱24,116.00` March 2026 simulated revenue) |
| **Accounting & Finance** | 104-account Philippine Chart of Accounts (PHP), 12% VAT tax mapping, Cash & Bank journals | Automated AR/AP journal entries, customer invoice settlement, and vendor bill reconciliation |
| **Human Resources** | 25 employees across 5 departments (HR, Sales, Accounting, Warehouse, IT) | Manager-to-staff approval hierarchy and automated attendance hour calculations |
| **Supply Chain & Inventory** | Vendor master records, perpetual inventory valuation rules, warehouse receipt routing | End-to-end RFQ → Confirmed Purchase Order → Automated Receipt (`WH/IN`) → Real-time stock updates |

## End-to-End Cross-Module Workflow
1. **Order Capture (Sales):** Customer bulk order enters as a Quotation (`S00028`) and converts into a confirmed Sales Order.
2. **Automated Billing (Accounting):** Confirming the order triggers customer invoice generation (`INV/2026/00008`) and posts debit/credit entries to Accounts Receivable (`110000`) and Sales Revenue (`430400`).
3. **Procurement & Receiving (Supply Chain):** Replenishment Purchase Orders (`P00017`–`P00021`) auto-generate incoming warehouse receipts (`WH/IN/00010`), updating on-hand stock immediately upon validation.
4. **Approval & Settlement (HR & Finance):** Departmental hierarchies govern transaction approvals while cash/bank payments settle open AR/AP ledgers.

## Tech Stack & Core Competencies
- **ERP Platform:** Flectra ERP (Open-Source Enterprise Suite)
- **Functional Areas:** Order-to-Cash (O2C), Procure-to-Pay (P2P), Double-Entry GL Mapping, Organizational Hierarchy Design
