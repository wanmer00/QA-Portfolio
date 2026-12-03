# Bug Reports — Farm-to-Table Marketplace

Seven selected bug reports, translated from Azerbaijani and reformatted into one template. Severity, priority, environment and steps are as in the original reports. Company, domain and farm names are anonymized.

Screenshots and screen recordings were attached in the team's tracker. They are not published because they show real farms and the internal admin panel.

| ID | Title | Severity | Priority |
| --- | --- | --- | --- |
| [BR-01](#br-01) | Search does not find products when the case of İ/I or Ə differs | Major | High |
| [BR-02](#br-02) | Farmer cannot see approved orders: notification arrives, but the orders page is empty | Blocker | Blocker |
| [BR-03](#br-03) | Selecting more than 5 photos shows no limit warning and the first photos are silently lost | Major | High |
| [BR-04](#br-04) | Home page category carousel hides 4 of 13 categories with no sign it can be scrolled | Minor | Low |
| [BR-05](#br-05) | "Similar products" shows the same farmer's products from other categories | Minor | Low |
| [BR-06](#br-06) | The two search fields return different results for the same farm name | Minor | Low |
| [BR-07](#br-07) | Prices and cart buttons on product cards in one row sit at different heights | Minor | Low |

---

<a id="br-01"></a>
## BR-01 — Search does not find products when the case of İ/I or Ə differs

| Field | Value |
| --- | --- |
| Module | Search: `/search` page and the search field on `/shop` |
| Environment | Chrome 155, Windows 10/11, 1534×881, zoom 100% |
| Reproducibility | Always |
| Severity | Major |
| Priority | High |

**Steps to reproduce**

1. Open `/search?q=inək` → 0 products.
2. Open `/search?q=İnək` → 1 product ("İnək südü", cow's milk).
3. On `/shop`, type `inək` in the search field → 0 results; type `İnək` → 1 result.
4. Open `/search?q=LƏVƏNGİ` → 0 results; open `/search?q=Ləvəngi` → 4 results.

**Expected result**

Search is case-insensitive according to Azerbaijani rules: İ↔i, I↔ı, Ə↔ə.

**Actual result**

- No results are found when the case of İ/i or Ə in the query differs from the product name.
- Case does not matter for other letters: `limon` → 3 results.
- Mobile keyboards type a lowercase "i" by default, so users will often get empty results.

**Analysis**

- In JavaScript, `'İnək'.toLowerCase()` returns `i̇nək` (i + U+0307 combining dot), so `includes('inək')` is `false`.
- `toLocaleLowerCase('az')` returns `inək`.
- Both searches probably use `toLowerCase()` or `ILIKE` without the locale.
- Suggested fix: `toLocaleLowerCase('az')`, or a normalized search column.

**Evidence:** screenshots of "inək — 0 results" and "İnək — 1 result", plus a screen recording (not published).

**Resolution:** fixed by the developer, then retested and closed by me.

---

<a id="br-02"></a>
## BR-02 — Farmer cannot see approved orders: notification arrives, but the orders page is empty

| Field | Value |
| --- | --- |
| Module | Farmer panel → Orders |
| Environment | Firefox 156.0, Windows 11, 1920×1080 |
| Reproducibility | Always; reproduced on 2 of 2 orders |
| Severity | Blocker |
| Priority | Blocker |

**Preconditions**

- A customer account exists.
- An admin account exists.
- A farmer account exists.

**Steps to reproduce**

1. Place an order from the customer account.
2. Approve the order from the admin account.
3. Log in as the farmer.
4. Open the Notifications page.
5. In the "New order is ready" notification, click "View orders" (`/farmer/orders`).

**Expected result**

- `/farmer/orders` opens successfully.
- The list of approved orders for this farmer is displayed.

**Actual result**

- `/farmer/orders` shows "There are no orders at the moment", or returns a 404 error.
- The farmer receives the order notification, but the order is not in the orders list.

**Blocked test cases:** ORD-07, ORD-13, ORD-14 and the tests in the courier (CUR) section of the acceptance checklist (see [test-cases.md](test-cases.md)).

**Evidence:** screen recording (not published).

**Resolution:** fixed by the developer, then closed by me.

---

<a id="br-03"></a>
## BR-03 — Selecting more than 5 photos shows no limit warning and the first photos are silently lost

| Field | Value |
| --- | --- |
| Module | Farmer panel → Create product (`/farmer/products/new`) |
| Environment | Firefox 156.0, Windows 11, 1920×1080 |
| Reproducibility | Always |
| Test data | 7 photos |
| Severity | Major |
| Priority | High |

**Preconditions**

- An active farmer account exists.
- The farmer can open the product creation page.

**Steps to reproduce**

1. Open the Create product page.
2. Click "Choose image".
3. Select more than 5 photos, for example 6.
4. Check which photos are selected.

**Expected result**

- When the user tries to select more than 5 photos, a clear message about the maximum limit is shown.
- Extra photos are not silently removed or replaced.
- If the limit is exceeded, the user can clearly see which photos were added and which could not be added.

**Actual result**

- The last 5 photos are selected and uploaded automatically.
- One or more of the photos selected first are lost without any message.
- For example, when 6 photos are selected, only the last 5 remain and the first one is removed.

**Evidence:** 4 screenshots (not published).

**Resolution:** fixed by the developer, then closed by me.

---

<a id="br-04"></a>
## BR-04 — Home page category carousel hides 4 of 13 categories with no sign it can be scrolled

| Field | Value |
| --- | --- |
| Module | Home page → "Shop by category" |
| Environment | Chrome 155, 1534×881; 768 px emulation (Chrome DevTools) |
| Reproducibility | Always, when the viewport is 768 px or wider |
| Severity | Minor |
| Priority | Low |

**Steps to reproduce**

1. Open the home page on a desktop screen.
2. Count the visible category tiles and look for arrows or a scrollbar.

**Expected result**

All categories can be reached. There is a visual cue that the row scrolls (arrows, a gradient, a partly cut-off tile), or the categories are shown as a grid.

**Actual result**

- At 1534 px, 9 of 13 tiles are visible: the row is 1800 px wide inside a 1136 px container.
- The scrollbar is hidden, and the last visible tile ends exactly at the container edge.
- With a regular mouse wheel the user cannot reach "Pickles", "Jams", "Oils" and other categories.
- At 768 px, 6 tiles are visible.

**Analysis**

- The scrollbar is hidden with `scrollbar-width: none` and `::-webkit-scrollbar`, and there is no other control.
- The problem will grow as more categories are added.
- Suggested fix: arrows or a gradient, and a grid at 1024 px and wider.

**Evidence:** desktop screenshot (9 categories) and 768 px screenshot (6 categories), not published.

**Resolution:** fixed by the developer, then retested and closed by me.

---

<a id="br-05"></a>
## BR-05 — "Similar products" shows the same farmer's products from other categories

| Field | Value |
| --- | --- |
| Module | Product page → "Similar products" block |
| Environment | Chrome 155, Windows 10/11, 1534×881, zoom 100% |
| Reproducibility | Always |
| Severity | Minor |
| Priority | Low |

**Steps to reproduce**

1. Open the product "Nehrə yağı" (churned butter, dairy category).
2. Scroll down to the "Similar products" block and hover over "See all".

**Expected result**

Similar products come from the same category (for example cow's milk or cottage cheese), and "See all" leads to that category.

**Actual result**

- The butter page shows feijoa and 3 kinds of lemon.
- The marinated tomatoes page previously showed chicken.
- "See all" leads to the farmer's profile.

**Analysis**

Products are picked by farmer, not by category. Two options: rename the block to "More from this farmer", or pick products by category.

The team's acceptance checklist (SHOP-30, SHOP-31) intended the block to show the same farmer's products first. So the problem was the mismatch between that logic and the block's name and "See all" link, rather than a coding error.

**Evidence:** screenshot (not published).

**Resolution:** fixed by the developer, then retested and closed by me.

---

<a id="br-06"></a>
## BR-06 — The two search fields return different results for the same farm name

| Field | Value |
| --- | --- |
| Module | Search: `/search` page and the search field on `/shop` |
| Environment | Chrome 155, Windows 10/11, 1534×881, zoom 100% |
| Reproducibility | Always |
| Severity | Minor |
| Priority | Low |

**Steps to reproduce**

1. On `/shop`, type a farm name (`[Farm A]`) in the search field → 18 products.
2. Open `/search?q=[Farm A]` → 0 products and 1 farmer.

**Expected result**

Both fields search the same way. They also share the same placeholder: "Search by product or farm name".

**Actual result**

- The two fields return different results.
- The farm name, spelled the way it is shown on the site (without Azerbaijani letters), is not found by either search.

**Analysis (my assessment)**

There seem to be two separate implementations: client-side on `/shop`, server-side on `/search`. They also search different fields. A single search backend for both fields is needed.

**Resolution:** closed by the product owner after the farm-name field was removed from the product.

---

<a id="br-07"></a>
## BR-07 — Prices and cart buttons on product cards in one row sit at different heights

| Field | Value |
| --- | --- |
| Module | Product card: home page, `/shop`, search, farmer profile, "Similar products" |
| Environment | Chrome 155, 1534×881; 390 px and 360 px emulation (Chrome DevTools) |
| Reproducibility | Always, when a row contains names of different length |
| Severity | Minor |
| Priority | Low |

**Steps to reproduce**

1. Open `/shop` and search for one farm's products (`[Farm A]`).
2. Compare the price row on the "Marinated tomatoes (1 kg jar)" and "Ajika (0.2 kg jar)" cards.

**Expected result**

The price and button row is pinned to the bottom of the card, and all prices in a row line up.

**Actual result**

- On a card whose name wraps to 2 lines, the price drops by about 20 px, and empty space remains under the neighbouring cards.
- At 390 px, the price is at 276 px on one card and at 256 px on the other.

**Analysis**

- The name has `line-clamp-2` without a `min-height`.
- In the flex column, the price row has no `margin-top: auto`.
- Suggested fix: `flex-direction: column` on the card and `margin-top: auto` on the price row.

**Evidence:** desktop and 390 px screenshots (not published).

**Resolution:** fixed by the developer, then retested and closed by me.
