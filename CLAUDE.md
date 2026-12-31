# IceSaathi: Complete Project Guide

Features, business analysis, verified risks and developer guide in one file. Merged on 31 December 2026 from the repository's `CLAUDE.md` and a separate code review of `main` at commit `b17b9e0`.

> **Keep this file private until the security items in B1 are fixed.** The repository is public, and this file describes open weaknesses.

**How far to trust it:** findings come from reading the main code paths. The app was not run and the live site was not tested. Part C comes mostly from the original `CLAUDE.md` and was not all re-checked. Where the two disagreed on a checked point, the code was followed.

- Part A: product and business
- Part B: bugs, risks and action plan
- Part C: developer guide
- For coding agents: read Part B before changing anything, then follow Part C.

---

# Part A: Product and business

## A1. Summary

IceSaathi is a subscription web application that helps Indian ice cream wholesalers, distributors and shops manage stock, customers, credit, orders, bills and delivery. The core workflow is real and fairly broad. **It is not yet safe or accurate enough to scale sales.** The main problems are security gaps, advertised features that do not exist, no GST tax invoice, a subscription pricing loophole and incomplete reports.

## A2. Users

| User               | What they do                                                                  |
| ------------------ | ----------------------------------------------------------------------------- |
| Shop owner (admin) | Runs the business and pays for the plan                                       |
| Manager            | Works inside the owner's account                                              |
| Delivery partner   | Uses a separate mobile app (not in this repository) through the server routes |
| Super-admin        | Manages all shops, plans, payments and add-ons                                |

## A3. Complete feature list

**Accounts and security**

- Registration with email OTP and mandatory terms acceptance.
- Temporary lock after 5 wrong passwords, and "remember me" for 90 days.
- Forgot and change password; list of active devices with sign-out.
- Business profile: GSTIN, logo, payment QR code, signature, bank details.
- Custom product categories, units and invoice serial number.

**Products and stock**

- Add, edit, delete: category, unit, pack size, selling price, MRP, quantity, minimum stock.
- Bulk product upload from CSV or Excel.
- Low-stock alerts and popular-product widgets.
- Single and bulk restock, restock history and PDF export.
- "Empty all stock", protected by an email OTP.

**Customers and credit**

- Shop name, several phone numbers, area, address and map location.
- Automatic debit, credit and total-sales balances.
- Bulk upload (latitude and longitude are required there).
- Customer history page, ledger and PDF report.

**Orders and collections**

- Paid items, free items (schemes) and percentage discount.
- Cash or Bank/UPI payment, part payment, or mark as Debt.
- Tabs for Unsettled, Debt, Settled and Discarded orders.
- Discarding returns stock and reverses the customer balance.
- Delivery states Pending, On the Way, Delivered, with revert.
- PDF order reports.

**Billing**

- Separate billing and shipping customer.
- Server-side totals and monthly serial numbers (YYMMXXXX).
- Bill of Supply PDF with logo, GSTIN, composition line, QR code and signature.
- Saving a bill creates the order, reduces stock and adds to the customer's debt.

**Sales reports**

- Sales and order count by date range, cash and bank received, outstanding dues.
- Daily figures, quantity by unit, product sales and customer ledger.

**Delivery**

- Partner sign-up, owner approval or rejection, password plus OTP login.
- Partners claim open orders and mark them On the Way, then Delivered.
- Live GPS map and location trail (kept about 7 days).
- Push notification for new bills.
- Sticky notes for dispatch planning; customer and product search.

**Staff and audit**

- Manager accounts and a filterable activity log (kept 90 days).

**Subscriptions and administration**

- Free trial, Launch, Scale, Business and Custom plans with usage limits.
- Add-ons and Razorpay checkout with server verification and webhook.
- Super-admin pages for users, subscriptions (currently broken), payments and add-ons.

**Public site**

- Landing page, pricing, search engine metadata, terms, privacy and refund pages.

## A4. Advertised compared with built

| Claim                                                       | What the code does                             |
| ----------------------------------------------------------- | ---------------------------------------------- |
| Route optimization                                          | Not found                                      |
| Advanced delivery analytics                                 | Not found                                      |
| Bulk billing                                                | Not found                                      |
| Custom workflows                                            | Not found                                      |
| Data export and backup                                      | PDF reports only                               |
| Advanced Reports add-on                                     | Sets a flag that unlocks no report             |
| Assign orders to specific partners                          | No owner assignment; partners claim orders     |
| Manager permissions "you control"                           | No permission settings                         |
| Free trial with all features                                | No delivery or managers; tight limits          |
| Auto-renewal, reminder 3 days before, cancel from dashboard | None found; payments are one-time              |
| Prorated upgrade credit (refund policy)                     | Full price is charged                          |
| GST-compliant invoices                                      | Bill of Supply only; no tax rates or HSN codes |

The search engine data also hard-codes a 4.8 rating from 50 reviews, and the landing page has three fixed testimonials. Remove them if they are not from real customers. That data also uses the plan names "Starter" and "Growth" instead of "Launch" and "Scale".

## A5. Business model

| Plan                 | Monthly            | 6 months | Yearly  | Bills per month                     | Customers | Products | Managers / partners |
| -------------------- | ------------------ | -------- | ------- | ----------------------------------- | --------- | -------- | ------------------- |
| free_trial (30 days) | ₹0                 | -        | -       | 50 in total                         | 20        | 30       | 0 / 0               |
| launch               | ₹499               | ₹2,499   | ₹4,999  | 120                                 | 60        | 50       | 0 / 0               |
| scale                | ₹1,499             | ₹7,999   | ₹14,999 | 400                                 | 100       | 120      | 3 / 5               |
| business             | ₹2,499             | ₹13,499  | ₹24,999 | 1,500                               | Unlimited | 300     | 10 / 15              |
| customize            | Set by super-admin |          |         | Inherits business unless overridden |           |          |                     |

| Add-on SKU        | Price     | Effect                     |
| ----------------- | --------- | -------------------------- |
| extra_invoice_100 | ₹199      | +100 bills per month       |
| extra_invoice_300 | ₹499      | +300 bills per month       |
| extra_manager     | ₹149      | +1 manager                 |
| extra_delivery    | ₹199      | +3 delivery partners       |
| advanced_reports  | ₹299      | Flag only; unlocks nothing |
| setup_migration   | ₹499 once | Onboarding service         |

- Revenue comes from subscriptions, add-ons and setup fees. Delivery is the main reason to move from Launch to Scale.
- Limits are tight: 120 bills is about 4 to 5 a day, and no add-on raises customer or product limits.
- Add-ons are not prorated and end at the next monthly reset.
- The 6-month label shows -17%, but the real saving is about 17% (Launch), 11% (Scale) and 10% (Business).
- Without auto-renewal or reminders, customers can lapse without noticing.

## A6. Market and competition

One [IMARC estimate](https://thelogicalindian.com/?p=126513) puts India's ice cream market at ₹24,350 crore in 2025, growing about 11% a year. Other firms give quite different figures. This is consumer sales, not the software market.

| Product                     | Listed yearly price    | Type                      |
| --------------------------- | ---------------------- | ------------------------- |
| Vyapar (desktop and mobile) | about ₹4,000 to ₹4,300 | General billing and stock |
| myBillBook                  | ₹3,490 to ₹3,990       | General billing and stock |
| IceSaathi                   | ₹4,999 to ₹24,999      | Ice cream distribution    |

Competitor prices come from a [third-party comparison](https://vrikso.com/blog/best-billing-software-india) dated December 2026. IceSaathi should compete on the distribution workflow, not on price.

| SWOT          |                                                                                                 |
| ------------- | ----------------------------------------------------------------------------------------------- |
| Strengths     | Clear niche; stock, credit and delivery in one place; free-item schemes; live tracking          |
| Weaknesses    | Security gaps; no tax invoice; no purchase or profit tracking; no tests                         |
| Opportunities | Replacing paper registers; Gujarati and Hindi; WhatsApp bills; selling through ice cream brands |
| Threats       | Cheap general billing apps; off-season cancellations; loss of trust after a data leak           |

**Likely missing features** (judgement; confirm with 5 to 10 distributors): cost price, purchases, suppliers and profit; returns and melted stock; batch and expiry; deep-freezer tracking; payment reminders; WhatsApp sharing; local languages; offline use.

---

# Part B: Bugs, risks and action plan

## B1. Security (fix immediately)

| Problem                                                                                         | Where                                                     | Fix                                                     |
| ----------------------------------------------------------------------------------------------- | --------------------------------------------------------- | ------------------------------------------------------- |
| A shop's open orders, with customer names, addresses and phones, can be read without signing in | `api/delivery/orders`                                     | Reject failed logins; take the shop ID from the partner |
| Reset and login codes share one field with no attempt limit, allowing account takeover          | `api/delivery/forgot-password`, `verify-otp`, `profile/*` | Separate codes by purpose, limit attempts, rate-limit   |
| Customer details and order updates are not limited to the partner's shop                        | `api/delivery/customer-details`, `update-order-status`    | Filter every query by shop                              |
| Managers can change bank and seller details                                                     | `api/bank-details`, `api/seller-details`                  | Allow only the owner                                    |

## B2. Data accuracy and function

- Partner-completed deliveries write no ProductSalesLog, so Product Sales misses them.
- Restock sends a final quantity calculated in the browser and can overwrite sales made meanwhile.
- Delivery product search selects `price`, but the field is `sellingPrice`.
- Stock can go negative; billing only warns.
- `POST /api/orders` trusts totals sent by the browser.
- A failed bill or order can still use up the monthly quota (counter rises before validation). A simple decrement on error can create race conditions.
- Sales summary counts only orders that are settled (including Debt) and Delivered.
- `/admin/subscriptions` calls a route that returns one user's subscription, not the platform list.

## B3. Revenue

- **Plan stacking:** a new plan starts at once but its time is added after the old end date. Launch yearly (₹4,999) then Business monthly (₹2,499) gives Business for about 13 months for ₹7,498. Fix in `api/payment/verify` and `webhook` together.
- Stop selling `advanced_reports` until it unlocks something.

## B4. Legal and compliance

- Make the refund and terms pages match real renewal, cancellation and proration behavior.
- Check GST with a chartered accountant. The [composition scheme](https://razorpay.com/learn/gst-composition-scheme-benefits/) excludes ice cream manufacturers. Regular-scheme dealers need tax invoices; ice cream is [reported at 5% GST](https://razorpay.com/learn/gst-on-ice-cream/) since September 2025.
- Customer and GPS data need consent, access control and a working deletion process.

## B5. Maintenance items

- Activity timelines per bill or order (`logs_implementation.md`) are not built: no `entityId` or `entityType`.
- The activity log UI sends `actorName`, but the API ignores it; text search covers only the current page.
- `LocationHistory` has an index on `userId` and `deliveryPartnerId`, which are not in its schema. The 7-day expiry itself is on `createdAt`.
- The bulk customer upload requires coordinates, while the Customer model does not.
- Rate limits are held in one server's memory, which is weak on Vercel.
- `layout.tsx` references `/og-image.png`, which is not in `public/`.
- README is effectively empty, there is no `.env.example` and no automated tests.

## B6. What is done well

- Bill and order creation use database transactions.
- Bill totals are calculated on the server.
- Serial numbers use an atomic counter.
- Razorpay payments are verified on the server, with protection against double activation.
- Device sessions, activity logs and plan limits are in place.

## B7. Action plan

| When          | Action                                                                                                                                          |
| ------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| This week     | Fix B1. Remove unbuilt features and unverified ratings. Stop selling the Advanced Reports add-on.                                               |
| Next 30 days  | Fix plan stacking, delivery sales records, restock and negative stock. Correct legal pages. Add tests for billing, payments and access control. |
| 1 to 3 months | GST tax invoices, renewal reminders or auto-pay, purchases and profit, WhatsApp bills, higher customer limits.                                  |
| 3 to 6 months | Freezer tracking, returns and expiry, local languages, delivery assignment, route optimization.                                                 |

**Track:** trial-to-paid conversion, weekly bills per shop, monthly recurring revenue, revenue per shop, renewal rate after summer, and what shops do when they hit a limit.

---

# Part C: Developer guide

### 1. Repository snapshot and source of truth

- Repository: [https://github.com/softvibeservices/ice-inventory](https://github.com/softvibeservices/ice-inventory)
- Product: IceSaathi (also referred to as Ice Saathi).
- Default/deployment branch: main.
- Main head checked for this merged file: b17b9e0 (31 December 2026).
- Visibility: public GitHub repository.
- Primary application domain configured in source: [https://www.icesaathi.co.in](https://www.icesaathi.co.in).
- Hosting configuration: Vercel.
- Main implementation language: TypeScript / TSX.
- The repository contains 263 tracked files.
- README.md is effectively empty. This file is the consolidated developer/agent guide; update it when architecture or operational behavior changes.
- No test script or test runner configuration was found in package.json or the inspected repository tree. Do not claim tests have passed unless you add/run them.
- No checked-in GitHub Actions workflow directory was found. Vercel Git integration is configured separately.
- The root implementation documents are valuable design/history records, but they are not always aligned with the current code. Actual route handlers, models, and components are the source of truth.

When documenting or changing behavior, inspect the relevant implementation rather than assuming that an older implementation plan was fully completed. In particular, see “Verified caveats and follow-up checks” below.

### 2. Product overview

IceSaathi is a multi-tenant SaaS application for ice-cream wholesalers, distributors, and shop owners. It brings together inventory/stock tracking, customer records and ledgers, order capture, GST-oriented billing, delivery partner workflows, sales reporting, subscriptions, and platform administration.



The central tenant is a shop-owner/admin account. Most business records are scoped by that admin's User ID. Managers operate within a shop owner's tenant and do not own a separate subscription. Delivery partners have a separate approval and session workflow.



The full feature list is in Part A, section A3.

### 3. Technology stack

| Area               | Current implementation                                               |
| ------------------ | -------------------------------------------------------------------- |
| Web framework      | Next.js App Router, declared as Next 14.2.x                          |
| UI                 | React 18.3.x, TypeScript, TSX                                        |
| Styling            | Tailwind CSS 4 plus a large shared stylesheet in src/app/globals.css |
| Database / ODM     | MongoDB with Mongoose 8                                              |
| Authentication     | JWT, bcryptjs, device fingerprint/session records                    |
| Email              | Nodemailer using Gmail transport                                     |
| Payments           | Razorpay Node SDK and HMAC signature verification                    |
| Image hosting      | Cloudinary                                                           |
| Push notifications | Firebase Admin SDK / FCM                                             |
| Maps               | Leaflet and React-Leaflet                                            |
| Charts             | Recharts                                                             |
| PDF generation     | jsPDF and jspdf-autotable                                            |
| CSV / Excel        | PapaParse and xlsx                                                   |
| UI feedback        | react-hot-toast and react-toastify                                   |
| Icons              | lucide-react and react-icons                                         |
| Hosting            | Vercel                                                               |

Package/configuration details worth preserving:

- TypeScript strict mode is enabled; the import alias @/\\* maps to src/\\*.
- Next.js image optimization permits HTTPS images from res.cloudinary.com.
- next.config.mjs enables React strict mode and configures the canonical host redirect and response headers.
- The project currently declares Next 14.2.x, while eslint-config-next is 15.5.0 and the React type packages are version 19 while the runtime is React 18.3.x. Review this version alignment before dependency upgrades.
- ESLint has several important rules disabled, including no-explicit-any, no-unused-vars, react-hooks/exhaustive-deps, and react-hooks/rules-of-hooks. Passing lint is therefore not equivalent to strong type or runtime validation.

### 4. Local development and validation

Use the package scripts already defined:

- npm install — install dependencies from package-lock.json.
- npm run dev — start the local Next.js development server.
- npm run build — production build and Next.js/TypeScript build checks.
- npm start — serve the production build.
- npm run lint — run ESLint.

There is no npm test script in package.json. No dedicated Jest, Vitest, Playwright, Cypress, or other automated test setup was found in the inspected tree.



Before completing a code change:

1. Run the narrowest relevant manual/API verification that is possible.
2. Run npm run lint.
3. Run npm run build for changes affecting TypeScript, routes, configuration, or shared components.
4. Report commands that were not run. Do not imply that a deployment or payment flow was tested merely because the code compiled.
5. Never run production payment operations with live Razorpay credentials during ordinary development.

Use the existing package manager lockfile. Do not casually regenerate or delete package-lock.json.

### 5. Environment variables and integrations

No checked-in .env.example file was found. The source reads the following environment variables. Configure values in local .env.local and in the Vercel project settings; do not commit secrets.

| Variable                    | Purpose                                                                            | Exposure                                  |
| --------------------------- | ---------------------------------------------------------------------------------- | ----------------------------------------- |
| MONGODB_URI                 | MongoDB connection string used by connectDB().                                     | Server only; secret                       |
| JWT_SECRET                  | Signs/verifies admin/manager/super-admin JWTs.                                     | Server only; secret                       |
| EMAIL_USER                  | Gmail account used by Nodemailer and message sender.                               | Server only                               |
| EMAIL_PASS                  | Gmail app password / SMTP credential.                                              | Server only; secret                       |
| APP_NAME                    | Optional name used in transactional email templates; defaults to Ice Saathi.       | Server only                               |
| SUPPORT_EMAIL               | Optional support address in email templates; currently has a placeholder fallback. | Server configuration                      |
| CLOUDINARY_CLOUD_NAME       | Cloudinary cloud name.                                                             | Server configuration                      |
| CLOUDINARY_API_KEY          | Cloudinary API key.                                                                | Server configuration                      |
| CLOUDINARY_API_SECRET       | Cloudinary API secret.                                                             | Server only; secret                       |
| FIREBASE_SERVICE_ACCOUNT    | JSON-encoded Firebase service-account credentials, parsed by firebase-admin.ts.    | Server only; secret                       |
| RAZORPAY_KEY_ID             | Razorpay server SDK key ID.                                                        | Server configuration                      |
| RAZORPAY_KEY_SECRET         | Razorpay order creation and checkout signature secret.                             | Server only; secret                       |
| RAZORPAY_WEBHOOK_SECRET     | Razorpay webhook HMAC secret.                                                      | Server only; secret                       |
| NEXT_PUBLIC_RAZORPAY_KEY_ID | Public Razorpay key ID passed to the browser checkout SDK.                         | Public by design; never put a secret here |

Integration-specific notes:

- MongoDB: src/lib/mongodb.ts lazily reads MONGODB_URI and caches a Mongoose connection across warm serverless invocations. Keep database connections in the shared helper rather than creating a new connection in each route.
- Email: src/lib/nodemailer.ts configures Gmail transport. OTP, account, manager, delivery-partner, password, and notification workflows use this shared transporter. Configure an app password where required by the Gmail account.
- Razorpay: src/lib/razorpay.ts lazily creates a singleton. Checkout verification uses RAZORPAY_KEY_SECRET; webhook verification uses RAZORPAY_WEBHOOK_SECRET and the exact raw request body. Do not parse/re-serialize the webhook body before HMAC verification.
- Cloudinary: src/lib/cloudinary.ts configures the SDK. The authenticated image upload route is src/app/api/uploads/image/route.ts and explicitly uses the Node.js runtime.
- Firebase: src/lib/firebase-admin.ts parses FIREBASE_SERVICE_ACCOUNT and initializes firebase-admin once. Bill/order creation attempts FCM delivery-partner notification as a non-fatal side effect.
- Maps: Leaflet CSS is imported globally; the detailed partner map page dynamically loads map-related client code to avoid server-side window/document errors.

Do not print, log, copy into documentation, or expose secret values. Never prefix server secrets with NEXT_PUBLIC\\_.

### 6. Repository layout

- src/app — Next.js App Router pages and API handlers.&#x20;
  - src/app/api — server-side route handlers.
  - src/app/dashboard — shop-owner dashboard pages and dashboard feature components.
  - src/app/admin — super-admin console pages and layout.
  - src/app/components — shared marketing, navigation, pricing, and subscription components.
  - src/app/terms, privacy, refund — public legal pages.
- src/lib — shared server utilities: DB, authentication, subscription limits, payments, email, uploads, FCM, rate limiting, cache keys, and logging.
- src/models — Mongoose schemas and indexes.
- src/services — domain services such as monthly serial-number generation.
- src/types — shared TypeScript domain/API types.
- src/hooks — client hooks such as subscription status.
- src/utils — browser utilities such as device fingerprinting.
- public — static public assets, robots.txt, sitemap.xml, and logo.
- Root implementation notes — phased UI, legal, SEO, activity-log, and UX implementation documents.
- next.config.mjs — redirects, headers, image configuration.
- vercel.json — Git deployment branch configuration.
- package.json / package-lock.json — dependencies and scripts.

There is no src/app/dashboard/layout.tsx in the current tree. The stocks routes share src/app/dashboard/stocks/layout.tsx. Other dashboard pages generally render DashboardNavbar and Footer in their own page components. Do not assume there is a single dashboard root layout.

### 7. User-facing page map

#### Public and account pages

- / — marketing/landing page and pricing content.
- /login — account login with required terms acceptance.
- /register — shop-owner registration and email OTP initiation.
- /verify-otp — registration OTP verification UI.
- /verify-account — account verification flow/page.
- /forgot-password — password-recovery UI.
- /terms — terms and conditions.
- /privacy — privacy policy.
- /refund — refund policy.

#### Shop dashboard

- /dashboard — overview widgets, low-stock alerts, customer/delivery summaries, activity log, sticky notes, and popular products.
- /dashboard/products — product catalogue, create/edit/delete, template download and bulk upload.
- /dashboard/stocks — stock overview and protected stock reset.
- /dashboard/stocks/restock — restock form and bulk restock.
- /dashboard/stocks/history — restock history and PDF export.
- /dashboard/customers — customer directory, form, detail modal/report, and bulk import.
- /dashboard/customers/[customerId]/history — customer transaction/history view.
- /dashboard/orders — order list, settlement tabs/actions, delivery state, discard/revert flows, and reports.
- /dashboard/billing — invoice/bill creation and editing, billing/shipping customer details, item list, and PDF export.
- /dashboard/sales — sales overview, customer ledger, product sales, date filters, and charts.
- /dashboard/delivery-requests — review pending delivery partner applications.
- /dashboard/delivery/live-map — approved delivery partner list and tracking entry point; feature-gated.
- /dashboard/delivery/live-map/[partnerId] — individual live map and location trail.
- /dashboard/profile — shop profile, seller/billing/bank details, product settings, serial number settings, manager, delivery-partner, and active-session settings.
- /dashboard/profile/delivery-partners — delivery partner management.
- /dashboard/subscription — plan, usage, add-ons, payment history, upgrades, and Razorpay checkout.

#### Super-admin console

- /admin — platform overview.
- /admin/users — tenant/admin accounts and subscription summaries.
- /admin/users/[userId] — a tenant detail page with subscription, add-on, and payment management.
- /admin/subscriptions — platform subscription list UI.
- /admin/payments — platform payment records.
- /admin/addons — platform add-on administration.

Admin layout validates access through GET /api/admin/verify-access. Do not rely on the client-side presence of a role string alone; the server must verify the JWT signature and role.

### 8. API route inventory

All handlers live under src/app/api. Unless explicitly identified as public below, preserve the current server-side authentication guard. Protected browser requests generally send Authorization: Bearer \\<token>. Never trust tenant/user IDs from request bodies when the authenticated identity can supply them.

#### Account and authentication

| Endpoint                     | Methods | Access / behavior                                                                                                                                                 |
| ---------------------------- | ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| /api/auth/check-email        | POST    | Public email-existence check used by pricing/signup routing.                                                                                                      |
| /api/register                | POST    | Public shop-owner registration; validates/sanitizes fields, creates pending verification state, sends email OTP.                                                  |
| /api/register/resend         | POST    | Public resend-registration-OTP flow with validation and rate limiting.                                                                                            |
| /api/verify                  | POST    | Public registration OTP verification; marks user verified and creates the default free_trial subscription.                                                        |
| /api/verify-account          | POST    | Public account/email verification support route. Inspect this handler before changing account verification; do not assume it is interchangeable with /api/verify. |
| /api/login                   | POST    | Public login; checks password, account state, terms acceptance, lockout/device rules, and issues JWT.                                                             |
| /api/forgot-password/request | POST    | Public password-reset OTP request.                                                                                                                                |
| /api/forgot-password/verify  | PUT    | Public OTP/password-reset verification/update.                                                                                                                    |

#### Shop data: products, customers, stock, orders, bills

| Endpoint                    | Methods                | Access / behavior                                                                                                                                                                                                              |
| --------------------------- | ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| /api/products               | GET, POST, PUT, DELETE | Admin/manager Bearer JWT; tenant product CRUD; POST checks product limit and logs actions.                                                                                                                                     |
| /api/products/bulk          | POST                   | Authenticated bulk product upload; checks plan capacity.                                                                                                                                                                       |
| /api/products/empty-otp     | POST                   | Authenticated request to email a destructive stock-reset OTP.                                                                                                                                                                  |
| /api/products/empty         | GET, POST              | Authenticated stock summary/reset workflow; POST requires the OTP from the previous endpoint.                                                                                                                                  |
| /api/customers              | GET, POST, PUT, DELETE | Authenticated tenant customer CRUD; create path checks customer limit and relevant actions are logged.                                                                                                                         |
| /api/customers/bulk         | POST                   | Authenticated bulk customer create; validates required latitude/longitude ranges and checks remaining customer capacity.                                                                                                       |
| /api/restockHistory         | GET, POST              | Authenticated restock history listing/creation; ties history to tenant and product records.                                                                                                                                    |
| /api/orders                 | GET, POST, PATCH       | Authenticated order listing/create/update. POST atomically checks/increments invoice usage, creates the order and adjusts stock/customer balances in a MongoDB transaction. PATCH handles settlement/delivery-related actions. |
| /api/orders/revert-delivery | PATCH                  | Authenticated manager/admin delivery-revert action; inspect related order and sales-log behavior before changing.                                                                                                              |
| /api/bills                  | GET, POST, PUT         | Authenticated bill creation/read/update. POST calculates totals server-side, creates bill + order transactionally, reduces stock, updates customer balances, and sends non-fatal FCM notifications.                            |
| /api/bills/next-serial      | GET                    | Authenticated serial-number preview/counter endpoint.                                                                                                                                                                           |
| /api/sales/summary          | GET                    | Authenticated sales aggregates.                                                                                                                                                                                                |
| /api/sales/customer-ledger  | GET                    | Authenticated customer ledger/transaction history.                                                                                                                                                                             |
| /api/sales/product-sales    | GET                    | Authenticated delivered-product-sales query.                                                                                                                                                                                   |
| /api/sticky-notes           | GET, POST, PUT, DELETE | Authenticated shop/manager sticky-note CRUD and activity logging.                                                                                                                                                              |
| /api/activity-logs          | GET                    | Authenticated admin/manager audit log query; server restricts manager visibility to delivery-partner activity.                                                                                                                 |
| /api/seller-details         | GET, POST              | Authenticated seller identity/details used in invoice PDFs.                                                                                                                                                                    |
| /api/bank-details           | GET, POST              | Authenticated bank details linked to seller details.                                                                                                                                                                           |
| /api/user-settings          | GET, PUT, POST         | Authenticated shop-specific product category/unit preferences.                                                                                                                                                                 |

#### Manager and shop profile/session management

| Endpoint                                 | Methods                       | Access / behavior                                                               |
| ---------------------------------------- | ----------------------------- | ------------------------------------------------------------------------------- |
| /api/profile                             | GET                           | Authenticated current user profile.                                             |
| /api/profile/update                      | PUT                           | Authenticated profile update.                                                   |
| /api/profile/change-password/request-otp | POST                          | Authenticated password-change OTP request.                                      |
| /api/profile/change-password/verify      | PUT                           | Authenticated OTP verification stage for password change.                       |
| /api/profile/change-password             | PUT                           | Authenticated password change.                                                  |
| /api/profile/devices                     | GET, PATCH                    | Authenticated active-session/device list and session revocation controls.       |
| /api/profile/update-serial               | PUT                           | Authenticated invoice serial-number settings/update.                            |
| /api/manager                             | POST, GET, PUT, PATCH, DELETE | Authenticated admin/manager management; role and ownership checks are required. |
| /api/manager/send-verification-otp       | POST                          | Authenticated manager invitation/verification OTP initiation.                   |
| /api/manager/request-password-otp        | POST                          | Authenticated manager password-reset OTP flow.                                  |
| /api/manager/change-password             | PUT                           | Authenticated manager password update.                                          |
| /api/manager/devices                     | GET, PATCH                    | Authenticated manager device/session controls.                                  |

#### Delivery-partner workflows

| Endpoint                                   | Methods                | Access / behavior                                                                                                                     |
| ------------------------------------------ | ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| /api/delivery/register                     | POST                   | Public delivery partner application/registration; validates shop association and plan capacity.                                       |
| /api/delivery/check-status                 | POST                   | Public pending/approval status lookup.                                                                                                |
| /api/delivery/login-otp                    | POST                   | Public partner password check and login OTP delivery.                                                                                 |
| /api/delivery/verify-otp                   | POST                   | Public OTP verification; creates a random opaque partner session token.                                                               |
| /api/delivery/forgot-password              | POST                   | Public delivery-partner password-reset OTP request.                                                                                   |
| /api/delivery/profile/request-password-otp | POST                   | Partner password-change OTP request.                                                                                                  |
| /api/delivery/profile/change-password      | PATCH                  | Partner password update flow; inspect OTP/session validation in this handler before modifying.                                        |
| /api/delivery/profile                      | GET                    | Delivery-partner profile via verifyDeliveryAuth.                                                                                      |
| /api/delivery/profile/update               | PATCH                  | Delivery-partner profile update via verifyDeliveryAuth.                                                                               |
| /api/delivery/orders                       | GET                    | Open orders that are unclaimed or claimed by the partner. **Flaw: continues when authentication fails (see B1).**                     |
| /api/delivery/delivered-orders             | GET                    | Delivery partner's completed orders.                                                                                                  |
| /api/delivery/customer-details             | GET                    | Customer details by ID. **Not restricted to the partner's shop (see B1).**                                                            |
| /api/delivery/search-customers             | GET                    | Partner-scoped customer search.                                                                                                       |
| /api/delivery/search-products              | GET                    | Partner-scoped product search.                                                                                                        |
| /api/delivery/search-history               | GET, POST              | Partner search history.                                                                                                               |
| /api/delivery/update-location               | POST                  | Partner GPS update; validates latitude/longitude and writes current location plus history.                                            |
| /api/delivery/update-order-status          | PATCH                  | Partner delivery-status update and activity logging. **Does not check the order's shop, and writes no ProductSalesLog (see B1, B2).** |
| /api/delivery/update-fcm-token             | PATCH                  | Partner FCM token update.                                                                                                             |
| /api/delivery/sticky-notes                 | GET, POST, PUT, DELETE | Partner sticky-note CRUD and activity logging.                                                                                        |
| /api/delivery/notifications                | GET                    | Authenticated shop-side delivery notification/order summary.                                                                          |
| /api/delivery/list                         | GET                    | Authenticated shop-side partner list; delivery plan feature guard applies.                                                            |
| /api/delivery/live-location                | GET                    | Authenticated shop-side current location and optional trail; requires hasLiveTracking and verifies partner belongs to the tenant.     |
| /api/delivery/approve                      | PATCH                  | Authenticated shop admin approval and email notification.                                                                             |
| /api/delivery/reject                       | PATCH                  | Authenticated shop admin rejection and email notification.                                                                            |
| /api/delivery/delete                       | DELETE                 | Shop-side partner removal. Managers are not blocked.                                                                                  |
| /api/delivery/update                       | PATCH                  | Shop-side partner profile/status update. Managers are not blocked. It does not assign orders.                                         |

#### Subscription, payments, uploads, and platform administration

| Endpoint                        | Methods          | Access / behavior                                                                                                                                             |
| ------------------------------- | ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| /api/subscription               | GET              | Admin-only tenant subscription status, current usage/capabilities, active add-ons, and recent payments. Uses lazy reset/expiry handling and is force-dynamic. |
| /api/payment/create-order       | POST             | Authenticated admin creates Razorpay subscription-payment order and pending PaymentRecord.                                                                    |
| /api/payment/verify             | POST             | Authenticated admin verifies checkout HMAC and activates subscription payment with concurrency/idempotency safeguards.                                        |
| /api/payment/webhook            | POST             | Public Razorpay webhook; verifies the raw-body HMAC using RAZORPAY_WEBHOOK_SECRET; handles payment event fallback/activation.                                 |
| /api/payment/addon/create-order | POST             | Authenticated admin creates Razorpay add-on payment order.                                                                                                    |
| /api/payment/addon/verify       | POST             | Authenticated admin verifies and activates add-on payment.                                                                                                    |
| /api/uploads/image              | POST             | Authenticated Cloudinary image upload; Node.js runtime.                                                                                                       |
| /api/admin/verify-access        | GET              | Super-admin JWT/role validation for the admin layout.                                                                                                         |
| /api/admin/users                | GET              | Super-admin paginated tenant/user listing.                                                                                                                    |
| /api/admin/users/[userId]       | GET, PATCH       | Super-admin tenant detail and subscription/configuration updates.                                                                                             |
| /api/admin/payments             | GET              | Super-admin global payment history and summary.                                                                                                               |
| /api/admin/addons               | GET, POST, PATCH | Super-admin global add-on listing/manual grant/deactivate/extend actions.                                                                                     |
| /api/admin/subscriptions        | GET              | See the confirmed route mismatch in B2. Do not treat this route as a correct global subscription-list API until fixed.                                        |

The API inventory above is based on the route files present in the current main tree. Before adding an endpoint, inspect the adjacent handlers for request/response conventions, ownership checks, and existing model helpers.

### 9. Authentication, roles, and tenant boundaries

#### Shop-owner/admin and manager JWTs

- src/lib/userAuth.ts exports verifyUserRequest().
- Protected shop API routes typically call verifyUserRequest(req) and immediately return the NextResponse if it is an auth error.
- JWTs are sent using the Authorization: Bearer \\<token> header.
- The database user is checked on authenticated requests for existence, verification, pending setup, blocked status, tokenVersion, and device/session revocation.
- Device-aware JWTs carry a deviceId. A device record must still exist and not be banned/revoked; deleting a device session is intended to invalidate that device's current token.
- Admin JWT userId is the shop-owner User.\\_id.
- Manager JWT userId is deliberately the shop owner's adminId so existing tenant queries continue to work. The actual manager User.\\_id is stored separately as managerId. This is intentional: tenant data filters use auth.userId; actor attribution uses auth.managerId.
- Keep tenant ownership based on the authenticated payload. Do not accept arbitrary userId/adminId from a client body as the source of authorization.
- Some actions must explicitly restrict roles in addition to verifying a token. Preserve admin-only billing/subscription and super-admin guards.

#### Delivery-partner session

- src/lib/deliveryAuth.ts exports verifyDeliveryAuth().
- Partner authentication looks up the opaque sessionToken stored on DeliveryPartner and requires status === approved.
- The partner login flow checks the stored bcrypt password, emails an OTP, then verifies it before issuing a random 32-byte token.
- The partner token is not the same JWT scheme as the shop-owner/manager token.
- Partner-only endpoints should derive partnerId from verifyDeliveryAuth(), not from a client-supplied partner ID.
- Shop-side delivery management endpoints use verifyUserRequest() instead.

#### Super-admin

- src/lib/superAdminAuth.ts exports superAdminAuth() and verifySuperAdminRequest().
- Super-admin endpoints should use verifySuperAdminRequest() and reject all non-superAdmin JWT roles.
- /admin layout invokes /api/admin/verify-access to validate the token server-side.
- Do not weaken a super-admin check to a generic “token exists” client-side check.

#### Registration, OTP, terms, and sessions

- User registration sends a six-digit email OTP; the normal OTP lifetime is ten minutes.
- /api/verify verifies registration OTP and creates a free_trial Subscription for the verified shop owner.
- Login and registration forms include mandatory Terms & Conditions acceptance.
- User stores termsAcceptedAt and termsVersion; current acceptance version is 1.0 in the inspected login/registration routes.
- User passwords are hashed by the User model's pre-save hook using bcryptjs.
- Login includes a temporary failed-attempt lockout and tokenVersion support for global session invalidation.
- Device fingerprinting is client-side only in src/utils/deviceFingerprint.ts. Do not import it into a server component or API route.
- When changing password/session logic, review userAuth.ts, login, profile/device routes, manager routes, and the frontend's token/device storage together.

### 10. Data model guide

All models use Mongoose and are under src/models. Many tenant-owned records include userId that points to the shop-owner/admin User document. Preserve the tenant key in every list/read/update/delete query.

| Model           | Purpose and important fields                                                                                                                                                                      |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| User            | Shop owner, manager, or superAdmin. Role, verification OTP, shop profile, terms acceptance, tokenVersion, failedAttempts/blockedUntil, adminId for managers. Password hashing is a pre-save hook. |
| Product         | Tenant-owned catalogue: name, category, unit, packQuantity/packUnit, sellingPrice, MRP, quantity, minStock, notes.                                                                                |
| Customer        | Tenant-owned shop/customer identity, contact array, address/area, optional latitude/longitude, credit, debit, totalSales, remarks.                                                                |
| Order           | Tenant order with serial/order IDs, customer snapshot, items/freeItems, amounts/discount, Unsettled/settled state, settlement history, delivery partner/status/timestamps.                        |
| Bill            | Invoice record linked by orderId; serial number/date, billing and shipping customer snapshots, line items/free flags, subtotal/discount/grand total.                                              |
| Counter         | Per-user, per-year, per-month serial sequence with unique compound key.                                                                                                                           |
| RestockHistory  | Tenant-owned stock movement documents containing product, quantity, and note entries.                                                                                                            |
| DeliveryPartner | Partner profile, bcrypt password, pending/approved/rejected status, OTP, shop/admin references, sessionToken, FCM token, and lastLocation.                                                        |
| LocationHistory | Partner GPS samples, timestamp, accuracy, speed, battery level. TTL index keeps history for about seven days.                                                                                     |
| Device          | Per-user device fingerprint/session metadata, status, revokedAt, lastSeen and unique userId+deviceId key.                                                                                         |
| ActivityLog     | Shop/admin/actor attribution, action/category/message/metadata, 90-day TTL.                                                                                                                       |
| ProductSalesLog | One delivered-order sales record, product and customer snapshots, soldDate and order total.                                                                                                       |
| Subscription    | One per shop-owner admin; plan, billing period/status, dates, monthly and total invoice usage, reset anchor and optional custom limits.                                                           |
| PaymentRecord   | Subscription/add-on payments, INR amount in paise, status, Razorpay identifiers/signature, references to activated subscription/add-on.                                                           |
| AddOn           | Tenant add-on SKU, quantity, active/expiry/billing anchor, payment reference.                                                                                                                     |
| SellerDetails   | Invoice seller identity, GST/address, logo/QR/signature media URLs and composition text.                                                                                                          |
| StickyNote      | Shop/customer/delivery note, line items, delivery partner and creator attribution.                                                                                                                |
| UserSettings    | Per-user product categories and units.                                                                                                                                                            |
| SearchHistory   | Delivery partner's customer search history.                                                                                                                                                       |
| BankDetails     | Seller bank name, IFSC, branch, account holder, account number.                                                                                                                                   |

Additional notes:

- Most tenant collections are indexed for the common userId + date/status/customer/product query patterns. Review indexes when changing high-volume access paths.
- Order and Bill contain customer/product snapshots as well as references. Keep snapshots consistent for historical documents.
- Bill.orderId is unique. ProductSalesLog.orderId is unique, supporting one sales-log record per delivered order.
- ActivityLog expires records after 90 days; LocationHistory expires records after seven days. These are deliberate retention windows in the current schema.
- Customer coordinates are optional in the core Customer model but mandatory in the current bulk customer import contract.
- Amount fields in business order/bill data are numeric currency values; PaymentRecord.amount is explicitly stored in paise for Razorpay compatibility. Do not mix those units.

### 11. Important business flows and invariants

#### Product and stock

- Product create/update/delete paths are tenant-scoped and should preserve product limits.
- Order/bill creation deducts sold quantities from products in the same MongoDB transaction as the order/bill operation.
- Free items are represented separately from paid items on Order; billing lines preserve the free flag and use zero charge for free lines.
- Restock operations should record both stock changes and RestockHistory so historical stock movement is explainable.
- Empty-all-stock is destructive and protected by an email OTP. Keep the confirmation/OTP step; do not replace it with a single-click reset.

#### Customer balances

- Customer has credit, debit, and totalSales fields.
- Order/bill creation increases customer debit and totalSales based on the server-calculated total.
- Settlement/debt actions update order settlement history and related balances. Review the existing order PATCH action logic before changing a balance rule.
- Customer ledger/reporting is derived from order/bill activity; keep calculations aligned with persisted order and settlement data.

#### Orders, billing, and serial numbers

- Order delivery states: Pending, On the Way, Delivered.
- Order settlement states: Unsettled and settled; settlement history captures the sequence/method/amount.
- Orders marked Delivered from the shop dashboard are added to ProductSalesLog if not already recorded; partner-app deliveries are not (see B2). Reverting a delivery must also consider that sales-log row.
- Bill generation creates both Bill and its corresponding Order in a MongoDB transaction.
- Bill totals are computed server-side from item quantity/price/free flags and discount percentage. Never trust client-supplied subtotal/discountAmount/grandTotal. POST /api/orders does not yet follow this rule.
- Bill date input currently expects DD-MM-YYYY and is parsed to a UTC date.
- Serial numbers are generated by src/services/serialNumber.service.ts using an atomic Counter increment. Format: YYMMXXXX (two-digit year, two-digit month, four-digit sequence). Sequence is per shop-owner/user and calendar month.
- Do not manually calculate serial numbers in UI or use a read-then-write counter. Use getNextSerialNumber() or the route designed for preview.

#### Delivery workflow

- Partner status starts pending and must be approved by the shop owner before normal partner-authenticated access.
- Partner sign-in verifies password, sends OTP, verifies OTP, then stores an opaque session token.
- Delivery partner APIs identify the partner from that token.
- Partner GPS updates validate latitude [-90, 90] and longitude [-180, 180], update DeliveryPartner.lastLocation, and append LocationHistory.
- Shop live-location reads verify tenant ownership and subscription capability.
- Bill creation sends FCM “new order” notifications to approved partner device tokens where available. FCM failure is intentionally non-fatal to a successful bill/order.
- Delivery state transitions and sticky-note changes are logged.

#### Activity log

- createLog.ts provides actor resolution helpers and log creation. Use getActor/getManagerActor for admin/manager operations and getDeliveryActor for partner actions.
- ActivityLog actor roles in the schema are admin, manager, and delivery_partner.
- Admin users can see all shop activity. Manager visibility is server-restricted to delivery-partner activity.
- GET /api/activity-logs supports pagination, category, actorRole (admin view), actorId, action, startDate, and endDate. The maximum page size is 100 and default is 30.
- ActivityLog messages should be readable sentences and metadata should be structured, not a debug dump.
- Current code is a paginated/filterable activity feed, not a complete entity timeline implementation. See B5.

#### Subscription and plan enforcement

- src/lib/planConfig.ts is the canonical base plan limits/feature-flag definition. PricingSection.tsx presents the plans; keep the UI and planConfig.ts synchronized.
- src/lib/subscriptionGuard.ts centralizes runtime capability resolution and resource checks. Use it rather than duplicating hardcoded plan checks in API routes.
- Subscription invoice usage has two counters: monthly and lifetime. The free trial uses lifetime count; paid plans use monthly count.
- Monthly counters reset lazily when invoiceCountResetAt is reached; no scheduled cron is required by this design.
- Subscription expiry and add-on expiry are also checked lazily on read/guard paths.
- grace is treated as access-eligible by the subscription guard to avoid immediate lockout while in grace.
- For add-on numeric bonuses and feature unlocks, use ADDON_BONUS_MAP and ADDON_FEATURE_UNLOCK_MAP from AddOn.ts.
- Add-on recurring expiry aligns with the tenant invoice reset anchor. setup_migration is one-time and has no expiry.

Plan limits, prices and add-on SKUs are listed in Part A, section A5. Free trial also has a 30-day trialEndsAt date. Six-month and yearly billing periods affect payment frequency; invoice caps still reset monthly.

#### Payments

- PaymentRecord rows are created pending when Razorpay orders are created.
- Subscription payments and add-on payments are distinct payment types.
- Client callback verification and server webhook can race; keep payment claiming/activation idempotent and atomic.
- Checkout signatures use HMAC-SHA256 based on orderId|paymentId, compared with timingSafeEqual.
- Webhooks use a different secret and HMAC the exact raw body. Never use the checkout secret for webhook verification.
- Amounts persisted on PaymentRecord are in paise. Currency currently defaults to INR.
- Use test keys and Razorpay test mode during development.

### 12. Shared UI and code conventions

- Most dashboard pages are client components and render DashboardNavbar/Footer themselves.
- Stocks uses src/app/dashboard/stocks/layout.tsx as a shared shell for Overview, Restock, and History tabs.
- Dashboard navigation is implemented in src/app/components/DashboardNavbar.tsx. It includes responsive mobile navigation, collapsible desktop sidebar, grouped navigation, session/subscription display, notification polling, role visibility, and logout confirmation.
- Shared visual system and page utility classes live in src/app/globals.css. Reuse existing page-header, page-wrapper, saas-card, stat-card, saas-table, badge, and btn classes rather than creating a second design system.
- Primary actions should use the existing primary button classes; secondary/cancel actions use secondary styles; destructive actions use danger styles. Preserve disabled, loading, focus, and touch target behavior.
- Keep existing action handlers intact when changing only copy/styling.
- Use lucide-react icons consistently with nearby components.
- Use react-hot-toast where the page already uses it; avoid mixing toast libraries within one flow.
- Existing modal and report components are generally colocated with their feature page. Do not move/extract them without a reason.
- Preserve responsive behavior at phone, tablet, and desktop widths. The dashboard sidebar changes behavior at the desktop breakpoint and the stocks layout owns the stocks content shell.
- Keep accessibility labels, tooltips, confirmation flows, and focus behavior.

### 13. File ownership and change guidance

- Authentication or token rules: inspect src/lib/userAuth.ts, src/lib/deliveryAuth.ts, src/lib/superAdminAuth.ts, login/register/OTP endpoints, device routes, and the matching client page.
- Tenant data access: inspect the route, model schema/indexes, and whether manager JWT userId represents the admin tenant.
- Product/customer limits: inspect src/lib/planConfig.ts and src/lib/subscriptionGuard.ts; keep plan UI consistent.
- Orders/bills/stock: inspect Order.ts, Bill.ts, Product.ts, Customer.ts, Counter.ts, order/bill handlers, serial service, settlement/revert paths, and sales-log creation.
- Delivery: inspect DeliveryPartner.ts, LocationHistory.ts, deliveryAuth.ts, delivery routes, and live map UI together.
- Subscription/payment: inspect Subscription.ts, PaymentRecord.ts, AddOn.ts, planConfig.ts, subscriptionGuard.ts, addonAlignment.ts, razorpay.ts, all create/verify/webhook routes, and subscription UI.
- Activity logging: inspect ActivityLog.ts, createLog.ts, activity-logs API, dashboard ActivityLog component, and action call sites.
- SEO/public pages: inspect app/layout.tsx, app/page.tsx, Navbar/Footer/PricingSection, robots.txt, sitemap.xml, next.config.mjs, and legal pages.
- Before adding a dependency, check whether an existing dependency already covers the need.
- Prefer targeted changes over sweeping rewrites. Keep route contracts and persisted schemas backward-compatible unless a deliberate migration is part of the task.
- If changing a Mongoose schema, inspect every route/component that reads/writes the field and consider existing documents, unique indexes, and TTL indexes.

### 14. Deployment and SEO configuration

- Vercel Git deployment is configured in vercel.json with deployment enabled for main and disabled for other branches.
- A commit to main is therefore the configured production deployment trigger. A feature branch is not configured for deployment by this file.
- next.config.mjs permanently redirects the bare host icesaathi.co.in to [www.icesaathi.co.in](http://www.icesaathi.co.in).
- Global response headers include X-Frame-Options SAMEORIGIN, X-Content-Type-Options nosniff, Referrer-Policy strict-origin-when-cross-origin, X-XSS-Protection, and Permissions-Policy. Geolocation is allowed for self.
- Static image/font asset extensions receive a one-year immutable cache policy.
- Remote Next Image loading is restricted to res.cloudinary.com.
- app/layout.tsx and app/page.tsx contain metadata and JSON-LD SoftwareApplication/FAQ structured data.
- public/robots.txt and public/sitemap.xml are tracked.
- app/layout.tsx references an OG image at /og-image.png; the current public asset tree does not contain og-image.png. Verify/add the intended image before relying on social preview metadata.
- Do not alter canonical host/redirect behavior without considering SEO, deployed domains, and the matching metadata URLs.

### 15. Security and reliability guardrails

1. Authorization is enforced in route handlers. Do not add a page-only/client-only role check as a substitute.
2. Derive tenant and actor identity from verified auth. Do not trust tenant IDs passed by the browser.
3. Keep passwords hashed with bcryptjs. Do not return password, OTP, sessionToken, JWT secret, payment secrets, or full Firebase service-account data in API responses.
4. Treat email OTP, partner session token, admin JWT, and device session as different credential types.
5. Keep rate limits on authentication, OTP, and payment endpoints (most delivery routes currently have none). However, understand the current store is process-local (see caveats).
6. Use server-side validation and normalize/sanitize incoming strings and numeric data. The frontend is not a trust boundary.
7. Validate ObjectIds before constructing them or querying by them.
8. Keep payment verification on the server. A frontend “success” callback alone must never activate a subscription/add-on.
9. Validate Razorpay webhook signature over the exact raw body. Use timing-safe signature comparison.
10. Preserve transaction boundaries for coupled bill/order/stock/customer writes. A partial write can corrupt inventory or financial balances.
11. Keep destructive operations behind explicit confirmation and server-side OTP/authorization.
12. Avoid leaking account existence or internal roles in public auth errors. Use generic, stable client-facing errors where practical.
13. Avoid storing the full subscription payload in browser storage. The subscription hook intentionally caches only a small display-oriented freshness marker/summary.
14. Location data is sensitive. Keep partner GPS history tenant-scoped and do not broaden retention or visibility without a product/privacy decision.
15. Never add secrets to source control, CLAUDE.md, sample data, screenshots, test fixtures, or logs.

### 16. Existing implementation notes

These root files preserve detailed project history and phase-by-phase specifications:

- ui_implementation.md — dashboard top navigation to sidebar migration, grouped/sub-navigation, and stocks tabs.
- implementation_second.md — professional dashboard design-system and page consistency work.
- implementation_third.md — further page polish, headers, cards, tabs, and regression checklist.
- implementation_fourth.md — production-SaaS visual polish, interaction states, and page consistency.
- implementation_fifth.md — user-flow clarity, empty states, confirmations, registration guidance, and UX copy.
- logs_implementation.md — proposed entity-centric audit trail/timeline work.
- seo_impementation.md — landing page, metadata, structured data, sitemap, robots, canonical domain, and search checklist.
- Icesaathi_legal_pages_implementation.md — legal pages and mandatory terms acceptance.

These files include checklists and sometimes describe target states or proposed code rather than current code. Their unchecked boxes are not proof that features are absent, and their statements are not proof that every step exists. Confirm the current implementation before relying on them.

### 17. Suggested workflow for future Claude changes

Before implementation:

1. Read this file and inspect the exact branch/head.
2. Identify the authoritative page, API handler, model, helper, and type for the requested behavior.
3. Trace both caller and callee contracts. Search all call sites when changing an API, model field, or helper.
4. Check tenant scoping and role-specific behavior before touching queries.
5. Check plan/feature guards for resource creation and restricted features.
6. Review whether a MongoDB transaction, unique index, TTL index, or atomic operation is required.
7. Inspect the related implementation plan only as supporting context.

During implementation:

- Keep the change narrowly scoped.
- Preserve response shapes unless intentionally versioning/updating all callers.
- Validate on the server.
- Keep existing transaction boundaries and idempotency guarantees.
- Avoid unbounded queries and unindexed tenant reads.
- Do not introduce new environment variables without documenting them here.
- Never log secrets, raw OTPs, password hashes, or complete payment credentials.
- When a bug is discovered outside the requested scope, report it clearly rather than silently expanding the task.

Before finishing:

1. Run npm run lint.
2. Run npm run build for non-trivial changes.
3. Exercise the changed endpoint and relevant user flow where practical.
4. Review git diff for accidental generated files/secrets and confirm only intended files changed.
5. Update this CLAUDE.md when architecture, configuration, routes, data models, scripts, or verified caveats change.
6. In the final report, state the files changed, tests actually run, and any known remaining limitations.

### 18. Documentation maintenance

Keep this file concise enough to remain useful but complete enough to prevent architectural mistakes. Prefer updating the relevant section over adding another standalone implementation plan. When a feature changes, update all affected route/model/flow entries and remove Part B items only after the relevant code and verification confirm that they are resolved.



End of file.











































# UPDATE THE CLAUDE.MD FILE