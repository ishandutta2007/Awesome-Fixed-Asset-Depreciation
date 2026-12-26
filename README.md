# Awesome-Fixed-Asset-Depreciation
# Awesome-Fixed-Asset-Depreciation

# Top Fixed Asset Depreciation Tools Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Automated Depreciation Schedules, GAAP/IFRS/Tax Compliance & General Ledger Reconciliation*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Fixed Asset Depreciation**. These tools automate depreciation schedules (Straight-Line, Declining Balance, MACRS, Sum-of-the-Years'-Digits, Units of Production), manage multi-book tax and GAAP reporting, handle asset disposals/impairments, and post recurring journal entries directly to the general ledger.

**Examples** include Xero Fixed Asset Depreciation, Sage Fixed Assets, Asset Panda, Bloomberg Fixed Assets, BNA Fixed Assets, NetSuite Fixed Assets, EZOfficeInventory, BlackLine, FloQast, and Numeric (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted fixed asset accounting, automated depreciation engines, and plaintext/developer-friendly financial ledgers — ideal for finance teams, accountants, startups, and developers building auditable, vendor-lock-in-free accounting systems.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Xero Fixed Asset Depreciation](https://www.xero.com/accounting-software/manage-fixed-assets/)**  
  Cloud accounting fixed asset register supporting straight-line, declining balance, and full write-off methods with automated journal entries and disposal tracking.

- **[Sage Fixed Assets](https://sage.com)**  
  Enterprise-grade depreciation and asset lifecycle solution supporting over 50 depreciation methods, complex US/global tax rules, and ERP integrations.

- **[Asset Panda](https://www.assetpanda.com/)**  
  Cloud-native asset tracking platform with custom depreciation templates, mobile barcode/RFID auditing, and direct journal syncs to ERPs like Xero and NetSuite.

- **[Bloomberg Fixed Assets](https://bloombergtax.com)**  
  Tax-focused fixed asset software designed for complex federal, state, and international depreciation compliance, bonus depreciation, and multi-book calculations.

- **[BNA Fixed Assets](https://bloombergtax.com)**  
  Legacy enterprise tax and GAAP depreciation engine (now part of Bloomberg Tax) built for high-volume corporate asset registers and regulatory tax audits.

- **[NetSuite Fixed Assets Management](https://netsuite.com)**  
  Native ERP module automating multi-book depreciation schedules, lease accounting, asset splits/transfers, and general ledger postings.

- **[EZOfficeInventory (EZO EAM)](https://ezo.io)**  
  Equipment and asset management platform linking physical barcode/RFID verification and maintenance history with straight-line and declining-balance depreciation schedules.

- **[BlackLine](https://blackline.com)**  
  Financial close automation platform that reconciles fixed asset subledgers against general ledger accounts and automates month-end depreciation journal substantiation.

- **[FloQast](https://floqast.com)**  
  Accounting workflow and close management software featuring automated fixed asset roll-forward reconciliations and tie-outs between depreciation schedules and the GL.

- **[Numeric](https://www.numeric.io/)**  
  AI-powered month-end close and reconciliation platform that monitors fixed asset subledger variances, flags anomalies, and streamlines depreciation close checklists.


## Open-Source GitHub Projects

- **[ERPNext (Frappe)](https://github.com/frappe/erpnext)**  
  Full-featured open-source ERP with an enterprise fixed asset module supporting multiple finance books, automated depreciation schedules, CWIP accounting, and asset value adjustments.

- **[Odoo Community Edition](https://github.com)**  
  Open-source business suite offering modular asset registers, automated straight-line/degressive depreciation boards, and direct general ledger journal integration.

- **[Snipe-IT](https://github.com)**  
  Popular open-source IT asset management system featuring built-in asset depreciation schedules, custom category rates, and book value tracking.

- **[Akaunting](https://github.com)**  
  Free, self-hosted online accounting software with fixed asset tracking extensions for calculating periodic depreciation and posting expense entries.

- **[FrontAccounting](https://github.com/FrontAccountingERP/FA)**  
  Open-source web-based ERP and double-entry accounting system with native fixed asset classes, valuation, and automated period depreciation processing.

- **[Moqui Framework / MR-Boss](https://github.com/moqui/mr-boss)**  
  Open-source enterprise automation framework featuring fiscal-month depreciation runs, net book value tracking, asset capitalization, and GL postings.

- **[LedgerSMB](https://github.com)**  
  Open-source double-entry accounting and ERP system supporting fixed asset registers, straight-line depreciation calculations, and audit-ready financial statements.

- **[iDempiere](https://github.com)**  
  Enterprise-grade open-source ERP/CRM with comprehensive fixed asset accounting, multi-book depreciation methods, revaluation, and disposal workflows.

- **[Dolibarr ERP & CRM](https://github.com)**  
  Modular open-source ERP suite offering community accounting and fixed asset modules for tracking capital expenditures and yearly depreciation.

- **[Beancount Auto-Depreciation](https://github.com/hktkzyx/auto-depreciation)**  
  Open-source Python plugin for Beancount plain-text accounting that automatically generates periodic depreciation postings from asset useful life and residual value metadata.

- **[Liberu Accounting Depreciation Module](https://github.com/liberusoftware/module-accounting-depreciation)**  
  Provider-neutral PHP/Laravel package owning depreciation methods, conventions, useful life, residual values, tax books, and forecast read models.

- **[QuickSheet Depreciation Extension](https://github.com)**  
  Open-source .NET extension for generating straight-line and MACRS tax depreciation schedules directly inside spreadsheet workflows.

- **[MCP Asset Register](https://github.com)**  
  TypeScript Model Context Protocol (MCP) server managing a fixed asset register with tax-authority depreciation schedules, journal entries, and gain-on-sale calculations.

- **[TPT Free ERP](https://github.com/tpt-solutions/tpt-free-erp)**  
  MIT-licensed Laravel and PostgreSQL ERP featuring a dedicated REST API module for asset lifecycle management and straight-line depreciation.

- **[My Depreciation Calculator](https://github.com)**  
  Open-source Next.js and TypeScript web calculator for quickly modeling MACRS and Straight-Line depreciation schedules.

### Additional Strong Open-Source Options

- **[ZeraBooks Month-End Adjusting Entries](https://github.com)** for generating depreciation journal entries directly from CSV schedules.
- **[Cashflows Python Library](https://github.com)** for programmatic straight-line, declining-balance, and sum-of-the-years'-digits modeling.
- **[FinTessera Fixed Assets](https://github.com/saifmodan2006/FinTessera)** for approval-controlled fixed asset accounting and reconciliation workflows.
- **[APPNEURAL Asset Tracking ERP](https://github.com)** for IT equipment assignment, lifecycle tracking, and depreciation.
- Many community **Plain-Text Accounting (hledger / Beancount)** scripts and **Python/R financial modeling** libraries for custom tax-book schedules.

**Frameworks for building custom systems**: Combine **ERPNext** or **Odoo** (core ledger & asset register) with **PostgreSQL**, **Python (Pandas/Cashflows)**, and **Metabase** or **Apache Superset** for real-time depreciation forecasting and audit reporting.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Fixed asset depreciation schedules must comply with applicable accounting standards and tax laws (GAAP, IFRS, IRS MACRS, local statutory rates).
- Self-hosted open-source accounting solutions require proper access controls, audit trails, and backup procedures.

---

**Made for accountants, controllers, finance teams, and open-source developers.**  
Let's make fixed asset depreciation more transparent, automated, and auditable.
