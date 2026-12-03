# Test Summary — Farm-to-Table Marketplace

**Period:** 21 September – 7 November 2026
**Scope:** manual testing of the public website and the farmer, courier and admin panels
**Tracker:** Trello (lists: To Do → In Progress → Testing → Done)

Numbers come from the team's Trello board and the shared acceptance-checklist tracker. Nothing here is estimated.

## Activity

| Metric | Value |
| --- | --- |
| Acceptance checklist and test cases | Wrote checklists and test cases for the 276-case protocol (14 modules) and ran every case; each tester ran each case at least once ([test-cases.md](test-cases.md)) |
| Bug reports written | 14 (2 Blocker, 5 Major, 7 Minor) |
| Design QA items logged against Figma | 20 mismatch cards + 4 screen summaries (30 checks, see [design-qa-checklist.md](design-qa-checklist.md)) |
| Teammates' tasks I retested and closed | 17 |
| Tasks I reopened with evidence | 3 |
| User roles covered | 4 (customer, farmer, admin, courier) |
| Browsers | 2 (Firefox 156, Chrome 155) |
| Screen widths | 5 (1920, 1534, 768, 390, 360 px; mobile and tablet widths via Chrome DevTools emulation) |

## All bug reports

The 7 bugs marked ★ are written up in full in [bug-reports.md](bug-reports.md).

| # | Bug | Area | Severity | Priority | Outcome |
| --- | --- | --- | --- | --- | --- |
| 1 | ★ Farmer cannot see approved orders: notification arrives, orders page empty | Farmer panel, orders | Blocker | Blocker | Fixed; closed by me |
| 2 | Orders awaiting courier pickup do not appear in the courier's order list | Courier panel, orders | Blocker | Blocker | Fixed; retested and closed by me |
| 3 | ★ Search does not find products when the case of İ/I or Ə differs | Search | Major | High | Fixed; retested and closed by me |
| 4 | ★ Selecting more than 5 photos: no limit warning, first photos silently lost | Farmer panel, products | Major | High | Fixed; closed by me |
| 5 | Admin gets no notification (in-app or Telegram) for a new farmer, product, category or payment | Admin notifications | Major | Low | Closed by me |
| 6 | Product image zoom: the page behind the viewer can still be scrolled | Product page | Major | Minor | Closed by me |
| 7 | Product image zoom: the header covers part of the image | Product page | Major | Minor | Closed by me |
| 8 | ★ Home page category carousel hides 4 of 13 categories | Home page | Minor | Low | Fixed; retested and closed by me |
| 9 | ★ "Similar products" shows the same farmer's products from other categories | Product page | Minor | Low | Fixed; retested and closed by me |
| 10 | ★ The two search fields return different results for the same farm name | Search | Minor | Low | Closed by the product owner (farm-name field removed) |
| 11 | ★ Prices and cart buttons on product cards in one row at different heights | Product card | Minor | Low | Fixed; retested and closed by me |
| 12 | A farm name is spelled two different ways on the site | Farmers page | Minor | Low | Fixed; retested and closed by me |
| 13 | The farmers page title uses a different font and height from other pages | Farmers page | Minor | Low | Fixed; retested and closed by me |
| 14 | Low image quality and cropping on the login and home pages at tablet width (768×1024) | Login, home page | Minor | Low | Closed by the developer: recommended image size documented for admins |

Bug 7's original report gave its priority twice: MAJOR at the top and Minor further down. The table uses the later value.

## Retesting of teammates' work

Examples of features and fixes I verified on the live site and moved to Done:

- Order page masks the card number after payment.
- Delivery date rule: orders placed before Friday 14:00 are delivered this Sunday, later orders the next Sunday.
- Search works regardless of Azerbaijani letters (for example "badimcan tutmasi").
- Product variants: choosing a pack size inside one product card.
- Farmer registration shows an "awaiting approval" message after the OTP step.
- Product images load again after an image-hosting quota problem was fixed.

Reopened, with a screenshot each time:

- The catalog filter still showed categories with no products ("not fixed").
- The password-recovery email still had the old design ("design still same").
- The product photo preview before upload: reopened once, then closed after the fix.
