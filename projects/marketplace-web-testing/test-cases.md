# Test Cases — Farm-to-Table Marketplace

Our acceptance test protocol has **276 test cases in 14 modules**. I wrote checklists for these modules, turned them into the test cases below, and ran every case between 21 September and 29 October 2026. Each tester on the team ran each case at least once; the shared tracker keeps only the last person who marked each case.

Below is a selection of 49 cases that show the test design: boundary values, negative input, role-based access, race conditions and data integrity. They are translated from Azerbaijani; internal links, test accounts and implementation details are left out.

**Final result:** the case's status in the team tracker after fixes and retests.
**Related defect:** a bug the case found or was blocked by (see [bug-reports.md](bug-reports.md) and [test-summary.md](test-summary.md#all-bug-reports)).

## Coverage of the full checklist

| # | Module | Cases | Blocker | Major | Minor |
| --- | --- | --- | --- | --- | --- |
| 01 | Authentication and account | 25 | 7 | 14 | 4 |
| 02 | Role-based access control | 15 | 14 | 1 | 0 |
| 03 | Shop, filters and search | 33 | 3 | 15 | 15 |
| 04 | Cart | 14 | 4 | 8 | 2 |
| 05 | Checkout and payment | 20 | 11 | 8 | 1 |
| 06 | Order lifecycle | 20 | 9 | 11 | 0 |
| 07 | Courier flow | 11 | 5 | 5 | 1 |
| 08 | Farmer panel | 30 | 6 | 19 | 5 |
| 09 | Admin panel | 30 | 3 | 16 | 11 |
| 10 | Notifications | 18 | 3 | 11 | 4 |
| 11 | Data integrity and edge cases | 15 | 7 | 3 | 5 |
| 12 | Security | 10 | 6 | 4 | 0 |
| 13 | UI, responsiveness and performance | 20 | 1 | 7 | 12 |
| 14 | Regression list | 15 | 7 | 5 | 3 |
| | **Total** | **276** | **86** | **127** | **63** |

## Selected test cases

### Authentication and account

| ID | Test case | Expected result | Severity | Technique | Final result | Related defect |
| --- | --- | --- | --- | --- | --- | --- |
| AUTH-02 | Register with a 5-character password | Error: "Password must be at least 6 characters." | Major | Boundary value | Pass | — |
| AUTH-04 | Register with an email that is already registered | Error: "This email is already registered."; no new account is created | Blocker | Negative | Pass | — |
| AUTH-08 | Enter only 5 digits of the OTP code and submit | Message: "Enter the 6-digit code." | Minor | Boundary value | Pass | — |
| AUTH-10 | Wait until the OTP code expires (1 hour), then enter it | The expired code is rejected with a clear error | Minor | Negative | Pass | — |
| AUTH-12 | Log in with a wrong password | A generic error that doesn't reveal whether the email exists | Major | Negative | Pass | — |
| AUTH-22 | Change the phone to a number used by another account | Error: "This phone number is used by another account." | Blocker | Negative | Pass | — |
| AUTH-23 | Phone: `0501234567` | Converted automatically to `+994501234567` | Minor | Equivalence partitioning | Pass | — |
| AUTH-24 | Phone: `+9945012345` (too short) | Error: "Phone must start with +994" | Major | Equivalence partitioning | Pass | — |
| AUTH-25 | Phone: `+1 555 0100` (foreign number) | Rejected: only +994 numbers are accepted | Major | Equivalence partitioning | Pass | — |

### Role-based access control

| ID | Test case | Expected result | Severity | Technique | Final result | Related defect |
| --- | --- | --- | --- | --- | --- | --- |
| RBAC-02 | Open `/admin` as a customer | Redirect to `/account`; no admin data shown | Blocker | Role-based | Pass | — |
| RBAC-08 | Open `/courier` as a customer | Redirect to `/account` | Blocker | Role-based | Pass | — |
| RBAC-11 | Customer A opens customer B's order link | The order doesn't open (404) | Blocker | Role-based, negative | Pass | — |
| RBAC-13 | A farmer opens an order that includes other farmers' products | The farmer sees only their own order lines | Blocker | Role-based | Pass | — |
| RBAC-14 | A courier tries to open a customer's payment receipt | No access: only the customer and admin can open it | Blocker | Role-based, negative | Pass | — |

### Shop, filters and search

| ID | Test case | Expected result | Severity | Technique | Final result | Related defect |
| --- | --- | --- | --- | --- | --- | --- |
| SHOP-08 | Price filter: min greater than max | Empty result; the page doesn't crash | Minor | Negative | Pass | — |
| SHOP-09 | Price filter: a negative number or letters | The filter doesn't break and no error is thrown | Minor | Negative | Pass | — |
| SHOP-11 | Filters, search and category together | All are applied in combination | Major | Combination | Pass | — |
| SHOP-17 | Search by farm name | Results appear in both the products and farmers sections | Major | Functional | Pass | [BR-06](bug-reports.md#br-06) |
| SHOP-20 | Very long search query (500+ characters) | The page doesn't crash | Minor | Boundary value | Pass | — |
| SHOP-25 | Click a product image | Opens full screen; the image isn't cropped | Major | Functional, UI | Pass | Bugs 6–7 in [test-summary.md](test-summary.md#all-bug-reports) |

### Cart

| ID | Test case | Expected result | Severity | Technique | Final result | Related defect |
| --- | --- | --- | --- | --- | --- | --- |
| CART-04 | Add more than the available stock | Quantity is limited to the stock | Blocker | Boundary value | Pass | — |
| CART-05 | A farmer adds their own product to the cart | Message: "You cannot order your own product." | Major | Role-based, negative | Pass | — |
| CART-12 | The stock runs out while the product is in the cart | A clear error at checkout; no order is created silently | Blocker | Edge case | Pass | — |

### Checkout and payment

| ID | Test case | Expected result | Severity | Technique | Final result | Related defect |
| --- | --- | --- | --- | --- | --- | --- |
| CHK-06 | Upload a 6 MB payment receipt | Error: "Receipt cannot be larger than 5 MB" (no raw 413 error) | Blocker | Boundary value | Pass | Limit later raised to 7 MB; boundaries to be rechecked |
| CHK-07 | Upload a 4.9 MB payment receipt | Upload succeeds | Blocker | Boundary value | Pass | — |
| CHK-08 | Upload a `.docx` or `.exe` file as the receipt | Format error | Major | Negative | Pass | — |
| CHK-12 | Place one order with products from 2–3 farmers | 1 order, a separate line per farmer, and 1 payment | Blocker | Business flow | Pass | — |
| CHK-13 | Check the order total | Lines + delivery = total, exact to 0.01 AZN | Blocker | Calculation | Pass | — |
| CHK-16 | Race test: 2 customers buy the last unit at the same time | Only one order succeeds; no double sale | Blocker | Concurrency | Pass | — |
| CHK-18 | Open the farmer panel right after an order is placed | The farmer doesn't see the order yet (payment not confirmed) | Blocker | Business rule | Pass | — |

### Order lifecycle

| ID | Test case | Expected result | Severity | Technique | Final result | Related defect |
| --- | --- | --- | --- | --- | --- | --- |
| ORD-04 | Admin confirms an already processed payment again | Message: "This payment has already been processed." | Blocker | Negative | Pass | — |
| ORD-06 | Send an order to the courier before all farmers are ready | Blocked | Blocker | State transition | Pass | — |
| ORD-07 | Send to the courier when all lines are ready | Status changes to "awaiting courier" | Major | State transition | Pass | Blocked by [BR-02](bug-reports.md#br-02) and CUR-02 until fixed |
| ORD-10 | Check stock after an order is cancelled | Stock is restored and the product is back on sale | Blocker | Data integrity | Pass | — |
| ORD-14 | A farmer tries to skip a status step | Blocked | Major | State transition, negative | Pass | Blocked by [BR-02](bug-reports.md#br-02) until fixed |

### Courier flow

| ID | Test case | Expected result | Severity | Technique | Final result | Related defect |
| --- | --- | --- | --- | --- | --- | --- |
| CUR-02 | A courier picks up an order | The order is assigned to the courier; customer and farmers are notified | Blocker | Cross-role | Pass | Bug 2 in [test-summary.md](test-summary.md#all-bug-reports) |
| CUR-03 | Race test: 2 couriers pick up the same order at the same time | Only one succeeds; the other sees "already picked up" | Blocker | Concurrency | Pass | Blocked by CUR-02 until fixed |

### Farmer panel

| ID | Test case | Expected result | Severity | Technique | Final result | Related defect |
| --- | --- | --- | --- | --- | --- | --- |
| FRM-08 | Try to upload 6 product images | The 5-image limit is enforced | Major | Boundary value | Pass | [BR-03](bug-reports.md#br-03) |
| FRM-09 | Create a product with 5 images | All 5 are saved in the right order | Major | Boundary value | Pass | — |
| FRM-10 | Upload a 6 MB product image | Error: "Image cannot be larger than 5 MB." | Major | Boundary value | Pass | — |
| FRM-16 | Edit an approved product | It goes back to pending approval and leaves the shop | Blocker | Business rule | Pass | — |

### Admin panel

| ID | Test case | Expected result | Severity | Technique | Final result | Related defect |
| --- | --- | --- | --- | --- | --- | --- |
| ADM-09 | Delete a farmer who has order history | Not deleted: "Use Deactivate" error; data is kept | Blocker | Data integrity | Pass | — |
| ADM-18 | Deactivate a bank | It can't be selected at checkout; existing orders are unaffected | Major | Business rule | Pass | — |

### Notifications

| ID | Test case | Expected result | Severity | Technique | Final result | Related defect |
| --- | --- | --- | --- | --- | --- | --- |
| NTF-09 | Create a new farmer, product, category and payment | Admin is notified, including in Telegram | Major | Integration | Pass | Bug 5 in [test-summary.md](test-summary.md#all-bug-reports) |
| NTF-11 | Click "Mark as read" on a notification awaiting approval (red border) | The red border stays until the admin actually approves | Major | Business rule | Pass | — |

### Data integrity and edge cases

| ID | Test case | Expected result | Severity | Technique | Final result | Related defect |
| --- | --- | --- | --- | --- | --- | --- |
| DAT-02 | Cancel the same order twice | Stock is not restored twice | Blocker | Negative, data integrity | Pass | — |
| DAT-03 | Prices with decimals (qəpik) | No rounding errors | Blocker | Calculation | Pass | — |
| DAT-10 | Azerbaijani letters (ə, ğ, ı, ö, ş, ü, ç) | Correct everywhere: names, search, notifications, email | Major | Localization | Pass | [BR-01](bug-reports.md#br-01), found later in search |
| DAT-12 | Enter HTML or a script into text fields | Shown as plain text, not executed (XSS) | Blocker | Negative, security | Pass | — |
