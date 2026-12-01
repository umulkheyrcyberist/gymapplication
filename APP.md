# GymBill
- Version: v1.3 · Level: 1 Prototype · Updated: 2026-11-28
- File: index.html · Working style: Pair · Git: local
- Gate 1: approved 2026-11-28 ("use defaults")
- Gate 2 (v1.1): approved 2026-11-28 (staff payments plus demo Pay now)
- Gate 3: v1.1, v1.2 and v1.3 accepted 2026-11-28 · Gate 4: initial commit 9a6228a holds v1.2; v1.3 not yet committed

## Idea and users
Billing for a gym. Roles: Admin (everything), Front desk (members, plan sales, manual invoices, payments), Viewer (read-only), Subscriber (own issued invoices and payments only; demo Pay now).
Sample member names are Somali.

## Main journey
Add a member → sell a plan → invoice is created → record a payment → dashboard revenue and dues update.
Also: staff create a manual invoice → the subscriber sees it → it is paid (staff-recorded, or demo Pay now).

## Screens and routes
| Screen | Hash route | Roles |
| --- | --- | --- |
| Sign in (simulated) | shown on any route while signed out | anyone |
| Dashboard | #/dashboard | all |
| Members, member detail | #/members, #/members/:id | all |
| Plans | #/plans | all (edit: admin) |
| Invoices, invoice detail (printable) | #/invoices, #/invoices/:id | all |
| Payments | #/payments | all |
| Settings | #/settings | all (edit: admin) |
| My invoices, invoice detail | #/invoices, #/invoices/:id | subscriber |
| My payments | #/payments | subscriber |
| Self-tests | #/__tests | all |

The staff screens above are closed to subscribers ("all" means all staff roles).

## Data model
| Entity | Fields | Notes |
| --- | --- | --- |
| Member | name, phone, email, joinDate | status is derived: active, upcoming, expired, no plan |
| Plan | name, kind (membership/addon), priceCents, days, active | membership periods cannot overlap |
| Subscription | memberId, planId, startDate, endDate, cancelled | one per invoice |
| Invoice | number, memberId, subscriptionId (null for manual), source (sale/manual), createdBy, description, subtotalCents, discountCents, taxBp, taxCents, totalCents, issueDate, dueDate, state (draft/issued/void) | unpaid, partly paid, paid and overdue are derived |
| Payment | invoiceId, amountCents, method (cash, card, bank, online = demo), paidOn, reference | cannot exceed the balance |
| Settings | gymName, currency, taxBp, dueDays, nextInvoiceNo | |

All records have id, createdAt, updatedAt. Calendar dates are YYYY-MM-DD in local time.

## Key figures
| Figure | Formula | Period |
| --- | --- | --- |
| Revenue | sum of payments | this month to date vs same days last month |
| Outstanding | sum of balances of issued invoices | now |
| Overdue | issued, balance > 0, due date before today (count and sum) | now |
| Active members | members with a membership covering today | now |
| Expiring soon | active members whose cover ends within 7 days with no renewal | next 7 days |
| Collection rate | paid ÷ billed on issued invoices | invoices issued in the last 90 days |

## Features
| ID | Feature | Status | Version |
| --- | --- | --- | --- |
| F1 | Members: add, edit, search, status filter | Done | v1.0 |
| F2 | Plans: add, edit, retire | Done | v1.0 |
| F3 | Sell plan, creating an invoice (or draft) with discount and tax | Done | v1.0 |
| F4 | Invoices: filter, print, issue draft, void | Done | v1.0 |
| F5 | Full or part payments, reverse a payment (admin) | Done | v1.0 |
| F6 | Dashboard figures, charts, overdue and expiring lists | Done | v1.0 |
| F7 | Light/dark, demo roles, settings, reset data | Done | v1.0 |
| F16 | Subscriber view: own invoices and payments | Done | v1.1 |
| F17 | Manual invoices (no plan), invoice type filter | Done | v1.1 |
| F18 | Demo Pay now (simulated, no money moves) | Done | v1.1 |
| F19 | Real sign-in and real online payments (needs Level 3) | Backlog | |
| F20 | Simulated login (any email and password) and Sign out | Done | v1.3 |
| F8 | Batch renewal invoicing | Backlog | |
| F9 | Freeze membership | Backlog | |
| F10 | CSV export | Backlog | |
| F11 | Command palette (Ctrl+K) | Backlog | |
| F12 | Activity history | Backlog | |
| F13 | Check-ins | Backlog | |
| F14 | Receipts | Backlog | |
| F15 | Copyable payment reminder text | Backlog | |

## Decisions
| Date | Decision | Reason |
| --- | --- | --- |
| 2026-11-28 | Currency is a setting (default USD) | not specified in discovery |
| 2026-11-28 | Frozen status waits for F9 | freezing is in the backlog |
| 2026-11-28 | Online payment is simulated; no card fields | a single-file prototype cannot take real payments safely |
| 2026-11-28 | Subscriber separation is for the demo only | real privacy needs a backend with access rules (Level 3) |
| 2026-11-28 | Data schema 2, with migration from 1 | invoices gained source and createdBy |
| 2026-11-28 | Login accepts any values and always opens the Admin dashboard; the demo role menu stays | chosen by the user; the typed values identify nobody, and the subscriber view must stay testable |

## Versions
| Version | Date | Changes |
| --- | --- | --- |
| v1.0 | 2026-11-28 | First version |
| v1.1 | 2026-11-28 | Subscriber view, demo Pay now, manual invoices, Owner renamed Admin, Somali sample names |
| v1.2 | 2026-11-28 | Sample members saved by earlier versions are renamed to Somali names (data schema 3) |
| v1.3 | 2026-11-28 | Simulated login screen and Sign out |

## Feedback and open questions
- Which currency and tax rate does the gym use?
