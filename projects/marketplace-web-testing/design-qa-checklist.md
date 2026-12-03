# Design QA Checklist — Admin Panel vs Figma

I compared the implemented admin panel with the Figma designs, screen by screen, and logged each mismatch as a separate item: 20 cards plus 4 screen summaries. The checklist below is built from those cards.

**Decision column:** what the team decided after my report.

- **Implemented, verified** — the developer fixed it and I retested it.
- **Not needed** — the product owner explicitly declined the change.
- **Closed** — the item was closed without a recorded decision.

## Farmers list

| # | Check | Figma design | Implemented build | Decision |
| --- | --- | --- | --- | --- |
| 1 | List layout | Compact table | Large cards | Closed |
| 2 | Table columns | 7 columns with grey headers | No columns | Closed |
| 3 | Farmer avatar | Round photo | Missing | Implemented, verified |
| 4 | Line under the name | "Since 2018" | Application date | Implemented, verified |
| 5 | Status filters | All / Approved / Pending / Rejected buttons | Two separate blocks | Closed |
| 6 | Search field | Present | Missing | Closed |
| 7 | Row actions | 3 icons | Reason fields and 2 buttons | Closed |
| 8 | Revenue | Bold green amount | Missing | Implemented, verified |
| 9 | Status badge | Filled, in a STATUS column | Outlined, at the top of the card | Closed |

## Statistics

| # | Check | Figma design | Implemented build | Decision |
| --- | --- | --- | --- | --- |
| 10 | Screen content | Revenue and delivery charts, 4 amount tiles | Visit statistics | Closed |
| 11 | Period selector | None | 3 period options | Closed |
| 12 | KPI card order | Number first, then the title | Title first, then the number | Closed |
| 13 | KPI card details | Coloured icon and growth % | Missing | Closed |
| 14 | Bar charts | Two colours (green and orange), axes, dashed grid | Green bars only, horizontal grid | Closed |
| 15 | Progress bars (page, city, country) | Not in the design | Present | Closed |
| 16 | "Category Split" donut chart | Present | Missing | Closed |
| 17 | Dashboard page | Present | Missing | Closed |

## Buttons and labels

| # | Check | Figma design | Implemented build | Decision |
| --- | --- | --- | --- | --- |
| 18 | Primary button | Green button with icon (checkmark on Approve) | Small green pill, text only | Closed |
| 19 | Destructive action | Red Reject button with × icon | Bright raspberry (#E8094A) wide "Delete farmer" button | Closed |
| 20 | Secondary action | Text link with eye icon (Review), no border | Outlined white buttons: "Deactivate" in orange text, "Delete" in red text | Closed |
| 21 | Status label | Light green fill, no border ("Approved") | Transparent background, green border and text | Closed |

## Navigation and layout

| # | Check | Figma design | Implemented build | Decision |
| --- | --- | --- | --- | --- |
| 22 | Sidebar background | Black | White | Closed |
| 23 | Active menu item | Solid green background, white text | Light mint background | Closed |
| 24 | Bottom menu item | "Sign Out" | "Back to site" with a divider line | Closed |
| 25 | Delivery menu icon | Bicycle | Truck | Closed |
| 26 | Notification bell and avatar in the header | Present | Missing | Closed |
| 27 | Page title | Size and font as designed | Different size and font | Closed |
| 28 | Empty-state card | Narrow, with an icon placeholder | Wide, no icon | Not needed |
| 29 | Settings section | Present | Missing | Not needed |
| 30 | Customers section | Present | Missing | Not needed (deferred) |

**Result:** 30 checks; 3 implemented and verified by me, 3 declined by the product owner, 24 closed without a recorded decision.
