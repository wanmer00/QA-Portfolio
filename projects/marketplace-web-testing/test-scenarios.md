# Test Scenarios — Farm-to-Table Marketplace

These are the scenarios I ran during testing, rebuilt from my bug reports with the same inputs, steps and observed results. The original test-case suite (ID prefixes NTF, ORD, CUR, SHOP) belongs to the team and is not published.

The **Observed** column shows what I recorded when I ran each scenario. Every listed defect was later fixed or closed (see [test-summary.md](test-summary.md)).

## Scenarios

| ID | Scenario | Technique | Roles / preconditions | Steps and inputs | Expected | Observed | Related bug |
| --- | --- | --- | --- | --- | --- | --- | --- |
| TS-01 | Approved order reaches the farmer | End-to-end, cross-role | Customer, admin and farmer accounts exist | Customer places an order → admin approves it → farmer opens Notifications → clicks "View orders" | The farmer's orders page lists the approved order | Notification arrives, but the orders page is empty or returns 404 (2 of 2 orders) | [BR-02](bug-reports.md#br-02) |
| TS-02 | Admin is notified about new entities | Functional, integration (Telegram) | Admin account active; in-app and Telegram notifications enabled | Create a new farmer, product, category and payment; after each one, check the admin panel and Telegram | Admin gets a notification for each, including in Telegram | No admin notification, in-app or in Telegram | Bug 5 in [test-summary.md](test-summary.md#all-bug-reports) |
| TS-03 | Product photo upload limit (max 5) | Boundary value | Active farmer account; Create product page | Select 6 photos; test data: 7 photos | A clear limit message; no photo silently dropped | Only the last 5 are kept; the first photos are lost with no message | [BR-03](bug-reports.md#br-03) |
| TS-04 | Search is case-insensitive for Azerbaijani letters | Equivalence partitioning, localization | Products "İnək südü" and "Ləvəngi" exist | See the input table below | Same results regardless of letter case | Queries fail when the case of İ/i or Ə differs | [BR-01](bug-reports.md#br-01) |
| TS-05 | Both search fields behave the same | Consistency check | Products from one farm exist | Search the same farm name on `/shop` and on `/search` | Identical results | 18 products vs 0 products | [BR-06](bug-reports.md#br-06) |
| TS-06 | "Similar products" relevance | Business logic | A product in the dairy category | Open a dairy product, check "Similar products" and the "See all" link | Products and link from the same category | Same farmer's products from other categories; link goes to the farmer's profile | [BR-05](bug-reports.md#br-05) |
| TS-07 | Category carousel at different widths | Responsive | Home page with 13 categories | Open at 1534 px and at 768 px; count tiles; look for arrows or a scrollbar | All categories reachable, with a visual scroll cue | 9 of 13 tiles at 1534 px, 6 at 768 px; no cue | [BR-04](bug-reports.md#br-04) |
| TS-08 | Product card alignment | Responsive, UI | Cards with names of different length in one row | Compare price rows at 1534 px, 390 px and 360 px | Prices line up across the row | Price drops by about 20 px on cards with 2-line names (276 vs 256 px at 390 px) | [BR-07](bug-reports.md#br-07) |

## TS-04 inputs and results

Several letter-case variants of the same words were tested, plus a word without special letters for comparison.

| Page | Query | Results | Partition |
| --- | --- | --- | --- |
| `/search` | `inək` | 0 | Lowercase **i** for **İ** (invalid case variant) |
| `/search` | `İnək` | 1 | Exact case (valid) |
| `/shop` | `inək` | 0 | Lowercase **i** for **İ** (invalid case variant) |
| `/shop` | `İnək` | 1 | Exact case (valid) |
| `/search` | `LƏVƏNGİ` | 0 | All capitals, including **Ə** and **İ** |
| `/search` | `Ləvəngi` | 4 | Exact case (valid) |
| `/search` | `limon` | 3 | Control: no special Azerbaijani letters |

The control query confirms the problem is limited to the Azerbaijani letters İ/I and Ə.
