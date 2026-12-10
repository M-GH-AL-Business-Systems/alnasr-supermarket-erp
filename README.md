# النصر | AL-NASR

**نظام متكامل لإدارة السوبرماركت وتجارة التجزئة والجملة**

AL-NASR is an independently branded supermarket and retail management product. The repository will contain the AL-NASR custom application, integration code, deployment configuration, documentation, and verified upstream components.

## Product scope

- Point of Sale (POS), cashier shifts, receipts, barcode scanning, returns, and promotions
- Product catalog with hierarchical item groups, variants, units of measure, and multiple barcodes
- Inventory, stock ledger, warehouses, batches, serial numbers, and stock transfers
- Purchasing, suppliers, purchase orders, goods receipt, and supplier invoices
- Sales, customers, credit limits, customer balances, and loyalty
- Accounting, cash management, payment reconciliation, and financial reports
- Multi-warehouse and multi-branch operations with role-based access control
- Arabic RTL and English LTR interfaces
- Local-network operation with a controlled offline workflow and later synchronization
- Desktop, tablet, and phone access

## Intended technical foundation

The current candidate foundation is:

- **ERPNext / Frappe v16** for ERP, inventory, purchasing, accounting, users, permissions, and APIs.
- **X POS v16** as the current POS candidate because its version-16 branch documents Electron desktop operation, local data storage, offline selling, and a hub-and-spoke multi-terminal mode.
- **AL-NASR custom Frappe app** for supermarket-specific workflows, Arabic product experience, configuration, integrations, and branding.

This is an engineering baseline under verification, not a declaration that every feature is already implemented or production-ready. The exact upstream revisions and compatibility matrix will be pinned before deployment.

## Architecture principles

1. Keep ERPNext core unmodified; implement AL-NASR-specific behavior in custom Frappe apps and supported extension points.
2. Keep upstream components identifiable and their original license/copyright notices intact.
3. Separate the AL-NASR commercial identity from upstream project names, logos, and trademarks.
4. Do not treat browser offline caching as equivalent to multi-terminal LAN synchronization.
5. Never silently discard queued offline sales; use idempotent synchronization, conflict review, and audit trails.
6. No production secrets, customer data, credentials, or database dumps belong in this repository.

## Product status and repository evidence

**Owner-confirmed product lifecycle status: completed.**

The status above is the project owner's classification of the AL-NASR product. It must not be reduced to "demo" or "prototype" based only on the repository snapshot.

**Repository evidence boundary:** the current `main` branch contains the README, ignore rules, and architecture baseline/import-status documentation; it does not contain the full ERPNext/X POS application source or a deployed AL-NASR custom app. The documentation describes the intended platform baseline and records upstream integration work that was not imported into this repository at the time of that review. Therefore, this repository snapshot alone cannot independently demonstrate the completed product's runtime features, test results, or deployment configuration.

The product may be complete in its actual delivery context, as confirmed by its owner; implementation-level evidence and any separate delivery repository or deployment reference should be linked when available. No feature, installation, offline recovery, LAN synchronization, hardware compatibility, or accounting result is inferred from the documentation alone.

## Upstream references

- [ERPNext](https://github.com/frappe/erpnext) — GNU GPL v3.0
- [X POS](https://github.com/kodlyft/xpos) — MIT License; candidate branch: version-16
- [Original POS Awesome](https://github.com/ucraft-com/POS-Awesome) — GNU GPL v3.0; its README advertises ERPNext v14, so it is not the default v16 choice.

See [docs/architecture/BASELINE.md](docs/architecture/BASELINE.md) for the initial platform decision and known limitations.

## License and attribution

This repository may contain components under different licenses. Their upstream LICENSE files, copyright notices, and attribution requirements must be preserved. Do not assume that the entire repository is covered by one license until the component and distribution model has been reviewed.

## M.GH.AL Technology Ecosystem

**Part of the M.GH.AL Technology Ecosystem**  
Project documentation and maintainer profile: **Mohammed Ghaleb Alaosimi**.

- [Portfolio](https://mghalaosimi-web.vercel.app)
- [GitHub](https://github.com/mghalaosimi-web)
- [LinkedIn](https://www.linkedin.com/in/mohammed-alaosimi-038155443/)
- [ORCID](https://orcid.org/0009-0000-6007-3170)
- [Credly](https://www.credly.com/users/mohammed-ghaleb-al-aosimi)
- [Instagram](https://www.instagram.com/q_v94/)
- [TikTok](https://www.tiktok.com/@m.gh.al.2006)


## Technical research

- [Fourteen-axis technical and research study](docs/research/PROJECT_STUDY.md)
