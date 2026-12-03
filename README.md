# Elchin Abdullaev — QA Portfolio

Junior Manual QA Engineer. Examples of my work testing a live four-role e-commerce marketplace.

## About me

I am a Junior QA Engineer based in Baku. I completed a QA Diploma at Xploit Academy (Dec 2025 – May 2026) and I am studying Computer Science at Odlar Yurdu University.

Since September 2026 I have been working as a QA Engineer Intern (my second QA internship) on a live farm-to-table marketplace with four user roles: customer, farmer, admin and courier. The documents here cover my work from 21 September to 7 November 2026. In that time I went through the full test cycle:

- wrote checklists for the team's 276-case acceptance protocol and turned them into test cases;
- ran every case (each tester on the team ran each case at least once);
- wrote 14 bug reports, including 2 Blockers in the order flow;
- checked the admin panel against its Figma designs;
- retested the team's fixes before they were closed and ran the regression list.

## QA skills

| Area | Skills |
| --- | --- |
| Testing types | Functional, end-to-end across roles, UI/visual, responsive, localization, confirmation (retesting) |
| Test design | Boundary value analysis, equivalence partitioning, state transitions, role-based access checks, race-condition (concurrency) checks, negative testing |
| Documentation | Test cases, bug reports (steps, expected/actual, environment, severity/priority), test scenarios, design QA checklists |
| Process | Full test cycle: checklist → test cases → execution → bug report → retest → regression; defect lifecycle in Trello (report → fix → retest → close or reopen) |
| Tools | Chrome DevTools (device emulation), Firefox, Chrome, Trello, Figma |

## Featured project

### [Farm-to-Table Marketplace — Manual Web Testing](projects/marketplace-web-testing/README.md)

| | |
| --- | --- |
| Application | Live e-commerce marketplace: customers buy directly from local farmers |
| Roles tested | Customer, farmer, admin, courier |
| Features tested | Registration and login, role-based access, catalog search and filters, cart, checkout and payment, order lifecycle, farmer, courier and admin panels, notifications (in-app and Telegram), admin panel design |
| Testing types | Functional, end-to-end, responsive (5 widths), localization (Azerbaijani letters), design verification, retesting |
| Tools | Chrome DevTools, Firefox, Chrome, Trello, Figma |
| Results | Wrote checklists and test cases for the 276-case acceptance protocol and ran every case, 14 bug reports (2 Blocker, 5 Major, 7 Minor), 30 design checks, 17 teammates' tasks retested and closed, 3 reopened with evidence |

Documents: [test cases](projects/marketplace-web-testing/test-cases.md) · [bug reports](projects/marketplace-web-testing/bug-reports.md) · [test scenarios](projects/marketplace-web-testing/test-scenarios.md) · [design QA checklist](projects/marketplace-web-testing/design-qa-checklist.md) · [test summary](projects/marketplace-web-testing/test-summary.md)

## Featured bug reports

### Farmer cannot see approved orders — Blocker

The farmer gets a "new order" notification, but the order never appears on the orders page. This blocked the rest of the order and courier tests.

- **Environment:** Firefox 156.0, Windows 11, 1920×1080 · reproduced on 2 of 2 orders
- **Steps:**
    1. The customer places an order.
    2. The admin approves it.
    3. The farmer opens Notifications and clicks "View orders".
- **Expected:** the farmer's orders page lists the approved order.
- **Actual:** "There are no orders at the moment", or a 404 error.
- **Severity / Priority:** Blocker / Blocker

[Full report →](projects/marketplace-web-testing/bug-reports.md#br-02)

### Search fails when the case of Azerbaijani İ/I or Ə differs — Major

Searching `inək` returns nothing, while `İnək` finds the product. Phone keyboards type a lowercase "i" by default, so many users would get empty results.

- **Environment:** Chrome 155, Windows, 1534×881
- **Steps:** search for `inək`, `İnək`, `LƏVƏNGİ`, `Ləvəngi`, and `limon` as a control.
- **Expected:** the same results regardless of case (İ↔i, I↔ı, Ə↔ə).
- **Actual:** 0 vs 1, and 0 vs 4 results; the control query `limon` works (3).
- **Severity / Priority:** Major / High

[Full report →](projects/marketplace-web-testing/bug-reports.md#br-01)

### Selecting more than 5 photos silently drops the first ones — Major

When a farmer selects more photos than the limit allows, the first photos disappear without any message.

- **Environment:** Firefox 156.0, Windows 11, 1920×1080
- **Steps:** Create product → "Choose image" → select 6 photos.
- **Expected:** a clear limit message; no photo removed without warning.
- **Actual:** only the last 5 photos are kept; the first one is lost silently.
- **Severity / Priority:** Major / High

[Full report →](projects/marketplace-web-testing/bug-reports.md#br-03)

[See all 7 featured bug reports →](projects/marketplace-web-testing/bug-reports.md)

## Test documentation

- [Test cases](projects/marketplace-web-testing/test-cases.md): coverage of the 276-case acceptance checklist and 49 selected cases (boundary values, role-based access, race conditions, data integrity).
- [Test scenarios](projects/marketplace-web-testing/test-scenarios.md): 8 scenarios, including a cross-role order flow, a boundary-value upload test and a letter-case search table.
- [Design QA checklist](projects/marketplace-web-testing/design-qa-checklist.md): 30 checks of the admin panel against Figma, with the team's decisions.
- [Test summary](projects/marketplace-web-testing/test-summary.md): all 14 bug reports and the retesting work.

## Contact

- Email: [abdullaevelchin@protonmail.com](mailto:abdullaevelchin@protonmail.com)
- LinkedIn: [linkedin.com/in/elchin-abdullaev](https://www.linkedin.com/in/elchin-abdullaev)
- Location: Baku, Azerbaijan
- GitHub: [@wanmer00](https://github.com/wanmer00)
