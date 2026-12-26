---
company: "HashiCorp, an IBM Company"
role: "Software Engineer Intern, HCP Billing"
dateStart: "06/15/2026"
dateEnd: "09/04/2026"
---

- Built **Go gRPC endpoints** managing HCP Billing contract orders, dates, and renewals, powering migration of **300+ contracts** from Salesforce to in-house contract management
- Redesigned the PostgreSQL schema from a 1:1 to 1:N contract-to-billing-account relationship; shipped the migration with **concurrent index builds and staged constraint validation**, keeping tables writable throughout
- Investigated **Cadence billing workflow failures**, identifying how mutex queueing, 3-hour execution deadlines, and repeated processing of partial work could amplify database contention
- Shipped an **Ember admin interface** for adding and updating billing contracts; wrote **17 acceptance tests** covering creation, updates, field validation, and duplicate-order errors
