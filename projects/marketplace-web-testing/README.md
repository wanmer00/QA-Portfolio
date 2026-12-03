# Farm-to-Table Marketplace — Manual Web Testing

**Role:** QA Engineer Intern (manual testing) · **Since:** September 2026 · **Documented here:** 24 Sep – 7 Nov 2026 · **Tracker:** Trello

## The application

A live e-commerce marketplace in Azerbaijan where local farmers sell produce directly to customers. It has four user roles:

| Role | What the role does |
| --- | --- |
| Customer | Browses and searches the catalog, places orders, pays |
| Farmer | Registers, adds products with photos, receives and prepares orders |
| Admin | Approves farmers and products, confirms payments and orders, receives notifications (including Telegram) |
| Courier | Picks up prepared orders and delivers them |

The company name, domain, farm names and screenshots are left out of this portfolio. The site is a real product with real farmers and customers.

## What I tested

| Area | What I covered |
| --- | --- |
| Order flow | Customer → admin approval → farmer → courier, checked from each role's account |
| Farmer panel | Product creation, photo upload, order list |
| Courier panel | Order list for orders awaiting pickup |
| Admin notifications | In-app and Telegram notifications for new farmers, products, categories and payments |
| Search and catalog | Search on two pages, letter case, Azerbaijani letters, category carousel |
| Product page | Image zoom viewer, "Similar products" block |
| Responsive layout | 1920, 1534, 768, 390 and 360 px widths |
| Admin panel design | Checked screen by screen against Figma |
| Retesting | Verified teammates' fixes and new features, reopened unfixed items |

## Testing types and techniques

- Functional and end-to-end testing across roles
- Boundary value analysis: the 5-photo upload limit
- Equivalence partitioning: letter-case variants in search, with a control query
- Consistency checks: the same data or behaviour compared across pages
- Localization testing: Azerbaijani letters İ/I and Ə
- Responsive testing with Chrome DevTools device emulation
- UI and design verification against Figma
- Retesting of fixes (confirmation testing)

## Tools

Firefox, Chrome, Chrome DevTools (device emulation), Trello (bug tracking and task workflow), Figma (design reference).

## Documents

| File | What it shows |
| --- | --- |
| [bug-reports.md](bug-reports.md) | 7 selected bug reports in one template |
| [test-scenarios.md](test-scenarios.md) | 8 scenarios I ran, with inputs and observed results |
| [design-qa-checklist.md](design-qa-checklist.md) | 30 design checks of the admin panel against Figma, with the team's decisions |
| [test-summary.md](test-summary.md) | All 14 bug reports, activity numbers and retesting work |

## What this work demonstrates

- **Cross-role thinking:** two Blocker bugs were found only by following one order through several accounts ([BR-02](bug-reports.md#br-02)).
- **Test design:** a boundary case caused silent data loss ([BR-03](bug-reports.md#br-03)); letter-case partitions with a control query isolated a localization defect ([BR-01](bug-reports.md#br-01)).
- **Clear reporting:** exact inputs, measured results (pixel sizes, result counts) and the user impact.
- **Process:** bugs tracked from report to retest; unfixed work reopened with evidence.
