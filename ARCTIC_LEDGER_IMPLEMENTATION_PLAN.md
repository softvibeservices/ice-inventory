# Arctic Ledger · Frost Teal — Implementation Plan

**Repository:** softvibeservices/ice-inventory  
**Target branch:** feature/arctic-ledger-frost-teal  
**Base branch:** main  
**Base commit:** f6d8ed808145ce9087684bec16e7699cfb2e28c6  
**Status:** Planning baseline committed; implementation has not started  
**Scope:** Product-wide visual and interaction redesign, preserving existing business behaviour unless a separately approved functional change is required.

---

## 0. Purpose and execution contract

This plan defines how Arctic Ledger · Frost Teal will be implemented across the complete IceSaathi application. It is intentionally written before application-code changes.

The work is a redesign of the existing Next.js App Router product, not a replacement of its business system. The first objective is visual consistency and operational clarity. A visual change must not silently change how stock, customer balances, orders, bills, delivery status, subscription limits, payment verification, tenant isolation, or roles work.

### 0.1 Non-negotiable working rules

1. Work only on `feature/arctic-ledger-frost-teal`. Do not commit implementation changes to `main`.
2. Do not rebase, reset, force-push, or overwrite existing feature branches.
3. Do not infer missing product requirements. Inspect the current component, API contract, model, and existing documentation before changing a workflow.
4. Do not invent data, statuses, plan entitlements, taxes, GST fields, payment terms, user permissions, delivery states, or audit outcomes.
5. Keep a visual-only change visually scoped. If the new UX appears to require a backend/API/schema change, stop at that point, document the exact gap and ask for a decision before implementing it.
6. Preserve current routes, route parameters, query parameters, role checks, API payloads, and persisted data contracts.
7. Preserve server-side validation and calculation as the source of truth. Never replace it with client-side approximations.
8. Do not remove a current workflow because it appears redundant. Confirm usage, route ownership, and call sites first.
9. Do not add dependencies until the current dependencies and existing components have been inspected and the need has been demonstrated.
10. Report every command not run and every behaviour not verified. A successful build is not proof that a payment, GPS, email OTP, or business transaction works end to end.
11. Do not perform live Razorpay transactions or send real customer emails/notifications as part of visual verification.
12. Do not deploy to production as part of the branch implementation unless separately requested and explicitly authorised.

### 0.2 What “complete application coverage” means

The scope includes every current page route and its directly related UI components:

- Public landing and legal pages.
- Login, registration, verification, and password recovery.
- Tenant dashboard and every business module.
- Nested Stocks, Customer History, Live Map, and Delivery Partner management pages.
- Subscription and payment-facing screens.
- Super-admin console and detail pages.
- Shared navigation, footer, pricing, subscription, warning, and upgrade components.
- Shared CSS, global layout, PDF/print presentation, responsive states, and overlays.

The repository tree also contains 78 API route files. Those API files are not a visual redesign target. They are part of the regression surface: each changed UI workflow must continue calling the same API contracts and preserve the business invariants documented in the project guide.

The project documentation says the delivery-partner mobile app is separate from this repository. No delivery-partner web page route is present in the inspected App Router route inventory. This plan therefore covers the shop dashboard's partner management and GPS views, plus delivery API regression checks; it does not assume that the separate mobile app can be redesigned from this repository.

---

## 1. Repository baseline and verified architecture

### 1.1 Baseline checked

The current `main` branch points to:

- Commit: `f6d8ed808145ce9087684bec16e7699cfb2e28c6`
- Commit message: `docs: add Arctic Ledger design system guide`
- Existing design guide: `ARCTIC_LEDGER_DESIGN_SYSTEM.md`

The complete Git tree was checked recursively:

| Inventory | Count |
|---|---:|
| Total tree entries | 393 |
| Files | 264 |
| Directories | 129 |
| Route/layout files found under `src/app` | 34 |
| API route files under `src/app/api` | 78 |
| Shared components in `src/app/components` | 8 |
| Dashboard TS/TSX/CSS files in the feature inventory | 70+ |

The exact route files are listed in `2` below. Counts refer to the inspected branch tree at the planning baseline; re-check before each implementation phase because the branch may receive legitimate changes.

### 1.2 Current stack to preserve

The current repository declares:

- Next.js App Router, Next 14.2.x.
- React 18.3.x and TypeScript.
- Tailwind CSS 4 plus `src/app/globals.css`.
- Lucide React, Recharts, Leaflet/React-Leaflet.
- jsPDF and jspdf-autotable.
- PapaParse and xlsx.
- react-hot-toast, react-toastify, and react-toast packages.
- MongoDB/Mongoose, JWT, Razorpay, Cloudinary, Nodemailer and Firebase Admin.

Do not upgrade framework/library versions as part of this design migration. The project guide notes version alignment concerns between Next, React type packages, and ESLint config; those should be handled as a separate dependency-maintenance task with its own scope and verification.

### 1.3 Current shell architecture that must be respected

The inspected project guide explicitly states:

- There is no `src/app/dashboard/layout.tsx` at the current baseline.
- Most dashboard pages render `DashboardNavbar` and `Footer` in their own page components.
- Stocks has a dedicated `src/app/dashboard/stocks/layout.tsx` shared by Overview, Restock and History.
- `DashboardNavbar.tsx` already implements a collapsible desktop sidebar, mobile drawer, grouped navigation, subscription/session display, notification polling, role visibility, and logout confirmation.
- Super-admin has its own `AdminNavbar.tsx` and `src/app/admin/layout.tsx`.
- Existing modal/report components are generally co-located with their feature pages.

Therefore, do not assume a global root dashboard shell exists. Phase 1 must map every shell owner and wrapper before any shell consolidation. If a shared layout refactor is justified, it must preserve the Stocks layout, avoid duplicate navigation/footer rendering, and be tested on every dashboard route.

### 1.4 Existing documentation to use as reference, not as proof

The repository includes:

- `ARCTIC_LEDGER_DESIGN_SYSTEM.md` — approved visual direction and component/dialog principles.
- `CLAUDE.md` — product domain, current routes, API map, models, invariants, known risks, and developer workflow.
- `ui_implementation.md` — sidebar and grouped navigation history/specification.
- `implementation_second.md` through `implementation_fifth.md` — successive design and interaction notes.
- `logs_implementation.md` — activity-log design notes.
- `seo_impementation.md` — public landing, SEO, metadata and structured-data work.
- `Icesaathi_legal_pages_implementation.md` — public legal pages and acceptance requirements.

These documents may describe proposals or historical target states. The project guide itself warns that unchecked boxes and old notes are not proof of current runtime behaviour. Confirm the present code and route contract before changing any screen.

---

## 2. Complete page and route coverage matrix

Every current page route is included below. Shared components used by a route are included in the relevant phase. Dynamic route parameters must remain intact.

### 2.1 Public marketing and legal pages

| Route | Page file | Planned work |
|---|---|---|
| `/` | `src/app/page.tsx` | Align landing-page colour, typography, buttons, pricing section, navigation, footer, and real product screenshots with Arctic Ledger. Keep marketing hierarchy distinct from logged-in workspace. Audit claims against implemented capabilities. |
| `/terms` | `src/app/terms/page.tsx` | Align reading width, headings, links, lists, spacing, and legal-content surface. Preserve terms content and acceptance semantics. |
| `/privacy` | `src/app/privacy/page.tsx` | Apply the shared legal reading template; preserve the policy text and links. |
| `/refund` | `src/app/refund/page.tsx` | Apply the shared legal reading template; ensure payment/refund wording is not altered by visual work. |

Shared public components:
- `src/app/components/Navbar.tsx`
- `src/app/components/Footer.tsx`
- `src/app/components/PricingSection.tsx`

The public shell will use the same brand tokens but may retain a more expressive marketing layout. It must not create a second palette or use unverified review counts/testimonials. Existing product claims and pricing copy must be checked against current plan configuration and business behaviour before content changes are proposed.

### 2.2 Authentication and account pages

| Route | Page file | Planned work |
|---|---|---|
| `/login` | `src/app/login/page.tsx` | Align page frame, form, labels, focus/error states, remember-me control, device/security messaging, and toast treatment. Preserve login, lockout, device, terms-acceptance, and redirect logic. |
| `/register` | `src/app/register/page.tsx` | Align multi-field registration form, validation, shop identity, terms acceptance, OTP handoff, and mobile layout. Preserve all required-field and API contracts. |
| `/verify-otp` | `src/app/verify-otp/page.tsx` | Apply shared authentication shell and accessible OTP input treatment. Preserve verification/resend rules and expiry behaviour from the actual implementation. |
| `/verify-account` | `src/app/verify-account/page.tsx` | Align account verification state, progress and feedback. Preserve the underlying verification flow. |
| `/forgot-password` | `src/app/forgot-password/page.tsx` | Align request/verification/reset states and errors. Preserve existing OTP and password policy logic. |

Shared files:
- `src/app/layout.tsx`
- `src/app/components/Navbar.tsx`
- `src/app/components/Footer.tsx`
- `src/app/globals.css`

A split-screen 42/58 layout is a design option, not a fixed assumption. During implementation, inspect the actual content density, mobile behaviour, branding assets, and authentication flow. Choose the simplest layout that keeps the form clear and accessible; do not create a large decorative hero at the expense of usability.

### 2.3 Tenant dashboard — overview and operations

| Route | Page file | Planned work |
|---|---|---|
| `/dashboard` | `src/app/dashboard/page.tsx` | Establish owner/manager-appropriate hierarchy for sales, dues, orders, stock alerts and delivery. Standardise KPI cards, operational tabs, activity feed, sticky notes, loading and empty states. Keep existing data-fetch and tab behaviour. |
| `/dashboard/delivery-requests` | `src/app/dashboard/delivery-requests/page.tsx` | Standardise pending partner list, request details, counts, approval/rejection interaction, loading/error/empty states. Confirm actual API-supported reason fields before adding a rejection reason input. |
| `/dashboard/delivery/live-map` | `src/app/dashboard/delivery/live-map/page.tsx` | Align map frame, partner list, selected/available states and navigation to detail. Do not invent live status or map metrics. |
| `/dashboard/delivery/live-map/[partnerId]` | `src/app/dashboard/delivery/live-map/[partnerId]/page.tsx` | Align map detail, trail panel, timestamps, selected partner information, stale/no-location states and mobile layout. Preserve route param, map behaviour, data freshness semantics and location access checks. |
| `/dashboard/profile` | `src/app/dashboard/profile/page.tsx` | Standardise settings navigation, profile sections, forms, saved/unsaved feedback and tab/query handling. Preserve role-specific sections and current query parameters. |
| `/dashboard/profile/delivery-partners` | `src/app/dashboard/profile/delivery-partners/page.tsx` | Align partner management table/list and detail/edit actions. Preserve existing approval, status, session and tenant restrictions. |
| `/dashboard/subscription` | `src/app/dashboard/subscription/page.tsx` | Align plan comparison, current plan/usage, billing term selection, add-ons, payment history, and payment states. Display only current entitlements and actual one-time/recurring semantics. Preserve Razorpay verification/webhook outcomes. |

Dashboard supporting components:
- `src/app/dashboard/CustomerOverview.tsx`
- `src/app/dashboard/DeliveryOverview.tsx`
- `src/app/dashboard/DeliveryPartnerOverview.tsx`
- `src/app/dashboard/LowStockAlerts.tsx`
- `src/app/dashboard/MostPopularProducts.tsx`
- `src/app/dashboard/ActivityLog.tsx`
- `src/app/dashboard/sticky-notes.tsx`
- `src/app/dashboard/StickyNoteModal.tsx`
- `src/app/components/PlanLimitWarning.tsx`
- `src/app/components/SubscriptionBadge.tsx`
- `src/app/components/UpgradePromptModal.tsx`

### 2.4 Products

| Route | Page file | Planned work |
|---|---|---|
| `/dashboard/products` | `src/app/dashboard/products/page.tsx` | Standardise page header, search/filter/toolbar, list/table density, sorting, bulk action entry points, loading and empty states. Preserve product limits and current data flow. |

Related files:
- `products/ProductList.tsx`
- `products/ProductForm.tsx`
- `products/DeleteConfirmationModal.tsx`
- `products/BulkUploadModal.tsx`
- `products/BulkProductRow.tsx`
- `products/FileTemplateModal.tsx`

Interaction targets:
- Product create/edit: drawer only after confirming form state, validation, and page composition support it without changing behaviour.
- Product delete: compact danger confirmation showing the correct product identity.
- Bulk upload: staged wizard with file validation and preview, preserving exact import parser/validation semantics.
- Template help/download: retain current downloads and field contract; a visual redesign must not imply unsupported template fields.

### 2.5 Stocks and restock

| Route | Page file | Planned work |
|---|---|---|
| `/dashboard/stocks` | `src/app/dashboard/stocks/page.tsx` | Standardise overview, stock filters, low-stock state, stock table, restock entry point and empty-stock action. Preserve stock count logic. |
| `/dashboard/stocks/restock` | `src/app/dashboard/stocks/restock/page.tsx` | Align restock table, current/add/result quantity display, note and bulk workflow. Before UI changes, inspect the current route/API quantity contract and avoid changing concurrency behaviour. |
| `/dashboard/stocks/history` | `src/app/dashboard/stocks/history/page.tsx` | Align history filters, record table, date/quantity formatting, PDF export and empty states. Preserve history data and export behaviour. |

Shared route shell:
- `src/app/dashboard/stocks/layout.tsx`
- `stocks/StockHeader.tsx`
- `stocks/StocksTabStrip.tsx`
- `stocks/StockTable.tsx`
- `stocks/EmptyStockModal.tsx`
- `stocks/restock/BulkRestockModal.tsx`
- `stocks/restock/BulkRestockRow.tsx`
- `stocks/restock/RestockFormatModal.tsx`
- `stocks/restock/RestockPdfGenerator.tsx`
- `stocks/history/HistoryPdfGenerator.tsx`

Critical interaction:
- Empty all stock retains a two-step typed confirmation and email OTP.
- Bulk restock must show current quantity, proposed addition and resulting quantity, but the visual redesign must not silently change the existing API or persistence model.
- Stock history/PDF output must remain printable and independent from the app canvas theme.

### 2.6 Customers and ledger

| Route | Page file | Planned work |
|---|---|---|
| `/dashboard/customers` | `src/app/dashboard/customers/page.tsx` | Align customer list, search/filters, balance columns, toolbar, create/edit, detail access and bulk upload. Preserve current customer model and limit rules. |
| `/dashboard/customers/[customerId]/history` | `src/app/dashboard/customers/[customerId]/history/page.tsx` | Align customer identity header, ledger/history table, date/amount formatting, PDF export and empty states. Preserve route parameter and existing ledger calculations. |

Related files:
- `customers/CustomerForm.tsx`
- `customers/CustomerList.tsx`
- `customers/CustomerViewModal.tsx`
- `customers/BulkCustomerUploadModal.tsx`
- `customers/BulkCustomerRow.tsx`
- `customers/CustomerCSVFormatModal.tsx`
- `customers/CustomerReportPDF.tsx`

Interaction targets:
- Add/edit: drawer only if actual form lifecycle permits it; preserve current validations and GPS/location fields.
- Quick view: detail drawer or existing modal restyled; keep full ledger on its own route.
- Bulk upload: preview and validation before import, matching actual current parser and required coordinate fields.
- Credit/debit/total sales must not be visually conflated or recalculated on the client.

### 2.7 Orders

| Route | Page file | Planned work |
|---|---|---|
| `/dashboard/orders` | `src/app/dashboard/orders/page.tsx` | Standardise settlement tabs, delivery status, list/card/table presentation, filters, reporting and row actions. Preserve existing state transitions and role rules. |

Related files:
- `orders/DeliveryStatusBadge.tsx`
- `orders/OrderCard.tsx`
- `orders/OrderList.tsx`
- `orders/OrderRow.tsx`
- `orders/OrderModals.tsx`
- `orders/DiscardConfirmationModal.tsx`
- `orders/RevertDeliveryModal.tsx`
- `orders/DownloadReportButton.tsx`

Required design:
- Settlement state and delivery state remain two separate dimensions.
- Paid items and free/scheme items remain clearly differentiated.
- Settlement dialog displays order total, received amount and remaining amount based on actual state.
- Debt settlement records actual amount/method.
- Discard confirmation explains stock and customer-balance impact based on current business logic.
- Revert delivery confirms the exact target state and preserves reason/logging behaviour where currently supported.
- Report download remains direct unless code inspection finds a genuine destructive/external consequence.

### 2.8 Billing

| Route | Page file | Planned work |
|---|---|---|
| `/dashboard/billing` | `src/app/dashboard/billing/page.tsx` | Redesign bill-builder hierarchy, billing/shipping customer details, item entry, totals, save review, loading, validation and PDF workflow. Preserve serial-number and server-side calculation invariants. |

Related files:
- `billing/BillingHeader.tsx`
- `billing/BillingCustomerSection.tsx`
- `billing/BillingItemsTable.tsx`
- `billing/BillingConfirmDialog.tsx`
- `billing/PdfExportComponent.tsx`
- `billing/billing.types.ts`

The review dialog must clearly state the actual persisted side effects (Bill and Order creation, stock deduction, customer debit adjustment) only after verifying they match current route implementation. It must use a descriptive CTA, not “OK”.

The current project guide documents Bill of Supply generation and notes that GST tax-rate/HSN support is not implemented. The redesign must not label the generated document a full GST tax invoice or invent tax breakdown rows.

### 2.9 Sales and reports

| Route | Page file | Planned work |
|---|---|---|
| `/dashboard/sales` | `src/app/dashboard/sales/page.tsx` | Align date controls, KPI hierarchy, tabs, charts, report toolbar, tables and mobile layout. Verify metric definitions before changing labels. |

Related files:
- `sales/SalesInsights.tsx`
- `sales/ProductSalesTab.tsx`

Work:
- Standardise charts to the design system, with labels, axes, legends and restrained colour.
- Use tabular numerals for money/counts.
- Preserve current calculations and filters.
- Do not add profit, purchase, advanced analytics or export claims unless code and APIs support them.
- Keep customer/product report views readable at desktop and mobile widths.

### 2.10 Super-admin console

| Route | Page file | Planned work |
|---|---|---|
| `/admin` | `src/app/admin/page.tsx` | Align platform KPI hierarchy, plan/revenue summaries, recent activity, tables and loading/errors. Use indigo only as admin identity. |
| `/admin/users` | `src/app/admin/users/page.tsx` | Align shop/owner directory, search/filter, plan and account status presentation. Preserve server-authorised data and current route contracts. |
| `/admin/users/[userId]` | `src/app/admin/users/[userId]/page.tsx` | Align tenant detail, subscription/add-on/payment summaries and admin actions. Keep tenant identity explicit in every confirmation. |
| `/admin/subscriptions` | `src/app/admin/subscriptions/page.tsx` | Restyle the current page and verify the actual endpoint data shape before altering table content. Do not repair a backend endpoint silently within a visual phase. |
| `/admin/payments` | `src/app/admin/payments/page.tsx` | Align payment records, amount/status/reference/date and empty/loading states. Preserve paise/rupee formatting semantics. |
| `/admin/addons` | `src/app/admin/addons/page.tsx` | Align add-on catalogue and management controls, showing only real supported attributes/actions. |

Shared:
- `src/app/admin/layout.tsx`
- `src/app/components/AdminNavbar.tsx`

Important: the project guide records that the admin subscriptions page currently calls a route documented as returning one user's subscription rather than a platform list. This is a known functional issue to record separately. The visual implementation must not disguise incorrect data or invent a substitute list.

---

## 3. Shared components and cross-cutting files

The following components affect multiple routes and should be treated as shared design-system surfaces.

| File | Plan |
|---|---|
| `src/app/globals.css` | Token source of truth, typography, base controls, buttons, cards, badges, tables, responsive helpers, overlay foundations and removal of conflicting one-off styles after adoption. |
| `src/app/layout.tsx` | Global font setup, body/canvas, metadata theme colours, toast provider alignment and public/app shared root concerns. Preserve metadata, JSON-LD, PWA and legal/SEO behaviour. |
| `src/app/components/DashboardNavbar.tsx` | Tenant sidebar/topbar, role visibility, mobile drawer, pending requests, profile, subscription and logout dialog. Preserve route and state logic. |
| `src/app/components/AdminNavbar.tsx` | Admin navigation and indigo platform marker with shared tokens. |
| `src/app/components/Navbar.tsx` | Public nav using shared brand tokens. |
| `src/app/components/Footer.tsx` | Public footer alignment; dashboard use/removal must follow actual shell ownership. |
| `src/app/components/PricingSection.tsx` | Align pricing tables/cards with actual canonical plan config and supported billing terms. |
| `src/app/components/SubscriptionBadge.tsx` | Shared plan/status badge, with one semantic mapping. |
| `src/app/components/PlanLimitWarning.tsx` | Compact factual dismissible warning; accurate 80%/limit semantics from current usage inputs. |
| `src/app/components/UpgradePromptModal.tsx` | Shared plan-limit/feature gate modal; display only real plan/add-on options. |

Additional cross-cutting pieces:
- `src/app/dashboard/types.ts` and shared `src/types` are read for display semantics but are not styling targets.
- PDF generators are checked independently for print output.
- The root public logo/favicon/site assets are reused unless a confirmed design requirement and user-approved asset change require otherwise.
- `next.config.mjs`, `vercel.json` and SEO files are not changed solely for a visual redesign.
- API handlers, Mongoose models, auth libraries, subscription guards and payment utilities are not redesign targets.

---

## 4. Design-system implementation sequence

Implementation follows dependency order. Do not begin by restyling individual screens with raw Tailwind classes.

### Phase 0 — Branch baseline, screenshots, and page-shell audit

**Goal:** establish an auditable baseline before modifying UI.

Tasks:
1. Confirm branch is based on the intended main commit and working tree is clean.
2. Re-read the current design guide and project guide.
3. Inspect every page route listed in `2 and identify which components it renders.
4. Build a route-to-shell matrix: page-owned navbar/footer, stocks layout shell, admin layout shell, public navbar/footer.
5. Record page-level visual captures at representative desktop, tablet and mobile viewports where browser access/test infrastructure permits.
6. Inventory every modal, drawer, inline form, toast provider and table implementation.
7. Record raw colour/typography/radius use in key modules.
8. Map role/access expectations from current code and project docs; verify server checks remain the enforcement layer.
9. Identify components that may be shared versus merely visually similar. Do not extract components based only on matching appearance.
10. Record existing functional issues separately from design issues.

**Deliverables:**
- Baseline route/shell/component inventory.
- Modal/table/form/toast inventory.
- Known-risk and decision register.
- Before screenshots or explicit report if browser capture is unavailable.

**Exit gate:** no app-code change begins until current shells and workflow owners are understood.

### Phase 1 — Design tokens and primitives

**Goal:** establish one reusable visual foundation.

Primary files:
- `src/app/globals.css`
- `src/app/layout.tsx`

Tasks:
1. Implement approved Arctic Ledger tokens: surfaces, borders, text, Frost Teal, status colours, admin accent, radii, shadows, spacing, and sidebar metrics.
2. Verify the final rendered contrast of text, buttons, status badges and focus rings. Do not assume contrast merely from colour names.
3. Standardise Inter usage and ensure font imports do not block rendering unnecessarily. Keep monospace usage limited to identifiers/OTP.
4. Add tabular-number utility and apply only where numeric alignment matters.
5. Standardise base button variants: primary, secondary, danger, ghost, link/icon.
6. Standardise inputs/selects/textareas, labels, helper text, validation and disabled states.
7. Standardise cards, KPI surfaces, badges, page headers, table surfaces and empty/loading foundations.
8. Consolidate conflicting CSS definitions carefully; do not delete selectors until their use is confirmed.
9. Align browser theme/PWA metadata with the approved palette after checking all metadata values.
10. Keep print/PDF styles isolated from app canvas and dark shell styling.

**No-go:** no sweeping component migration in the same commit as tokens. First prove current screens continue to render with the token layer.

**Exit checks:** lint/build pass; representative public, dashboard and admin screens render; no obvious contrast/focus regression.

### Phase 2 — Dialog, drawer, import and notification foundation

**Goal:** implement reusable interaction shells before migrating all feature dialogs.

Recommended shared primitives (final names and location confirmed during Phase 0):
- ConfirmDialog.
- TransactionDialog.
- SlideOverDrawer.
- ImportWizardModal.
- PaywallModal/PaymentReview.
- Shared dialog base/focus management.
- Single toast presentation provider/configuration.

Tasks:
1. Inspect whether an existing dialog primitive is already used anywhere in the tree before choosing Radix or another dependency.
2. Design one base overlay with title/description semantics, focus trap, return focus, Escape policy, outside-click policy, viewport scroll and responsive sizing.
3. Ensure dialog shell does not own feature API calls or business state.
4. Support neutral, warning, danger, financial and security-confirmation treatments as semantic variants.
5. Build drawer with sticky header/footer, scrollable body and safe mobile full-screen treatment.
6. Build import wizard shell with upload/review/result steps; use actual importer outputs only.
7. Inspect all toast imports and providers, then standardise one visual configuration. Do not remove a dependency before every caller is migrated.
8. Support busy, failed, retry and success states without losing recoverable form input.
9. Add accessible icon labels, keyboard handling and minimum touch targets.

**Exit checks:** isolated component examples and one migrated low-risk dialog work without changing business behaviour.

### Phase 3 — Application shell and navigation

**Goal:** make the authenticated product feel like one coherent application.

Files:
- `src/app/components/DashboardNavbar.tsx`
- `src/app/components/AdminNavbar.tsx`
- `src/app/admin/layout.tsx`
- Affected page wrappers/layouts identified in Phase 0.

Tasks:
1. Standardise 240px expanded/72px collapsed tenant sidebar and 56px utility topbar using approved tokens.
2. Rework active, hover, focus, disabled and collapsed tooltip states.
3. Organise navigation using the approved business domains only after checking current role and route access.
4. Make delivery requests discoverable while retaining the current pending-count source.
5. Preserve Stocks submenu and its shared layout tabs.
6. Preserve mobile drawer behaviour and verify no body scroll/focus issue.
7. Align super-admin shell and add only a restrained indigo identity marker.
8. Verify subscription badge, notifications, profile and logout remain available to the correct roles.
9. Map all page wrappers so there is exactly one shell per route.
10. Only then decide whether a shared dashboard layout refactor is beneficial. If done, migrate route wrappers incrementally and verify every route, with Stocks and Admin treated separately.

**Exit checks:** every dashboard/admin route has one correct shell; active route and role visibility match current behaviour on desktop/mobile.

### Phase 4 — Dashboard, shared widgets, and operational overview

Routes/files:
- `/dashboard` — `src/app/dashboard/page.tsx`
- `CustomerOverview.tsx`, `DeliveryOverview.tsx`, `DeliveryPartnerOverview.tsx`
- `LowStockAlerts.tsx`, `MostPopularProducts.tsx`
- `ActivityLog.tsx`, `sticky-notes.tsx`, `StickyNoteModal.tsx`
- `PlanLimitWarning.tsx`, `SubscriptionBadge.tsx`, `UpgradePromptModal.tsx`

Tasks:
1. Reorder visual hierarchy only from verified available data: key sales/dues/orders/stock/delivery information.
2. Keep financial visibility appropriate to existing role rules.
3. Standardise neutral dashboard tabs and avoid module-specific rainbow buttons.
4. Standardise cards and widget section headers.
5. Apply semantic status badges and correct loading/empty/error states.
6. Convert Sticky Notes to a drawer only if the current composition and edit lifecycle support it.
7. Align activity feed and keep messages factual/readable.
8. Align plan limit warning and upgrade prompt without claiming unsupported features.
9. Test all dashboard tabs, count badges, fetch failures and responsive layouts.

### Phase 5 — Products and inventory

Routes:
- `/dashboard/products`
- `/dashboard/stocks`
- `/dashboard/stocks/restock`
- `/dashboard/stocks/history`

Files include ProductList/ProductForm/DeleteConfirmation/BulkUpload/BulkProductRow/FileTemplate; StockHeader/StockTable/EmptyStockModal/StocksTabStrip; BulkRestockModal/BulkRestockRow/RestockFormatModal and PDF generators.

Tasks:
1. Products page header, toolbar, search, category/unit filters and table density.
2. Product form in the approved drawer pattern if it preserves current form interactions and validation.
3. Delete product through ConfirmDialog with real record identity.
4. Bulk product import wizard that retains the current parsing and validation contract.
5. Stock overview and low-stock semantics.
6. Restock table displaying current, incoming and resulting values; inspect concurrency and route contract before changing any data flow.
7. Bulk restock import/preview wizard.
8. Empty stock danger flow with typed phrase and email OTP; preserve the actual backend OTP policy.
9. Restock/history tables and filters.
10. Verify PDF/print output independent of UI theme.
11. Run manual stock/product regression and compare backend persisted results.

**Exit gate:** create/edit/delete/import/restock/empty-stock/history paths remain functionally unchanged.

### Phase 6 — Customers and financial ledger

Routes:
- `/dashboard/customers`
- `/dashboard/customers/[customerId]/history`

Files include CustomerForm, CustomerList, CustomerViewModal, BulkCustomerUploadModal/BulkCustomerRow, CustomerCSVFormatModal and CustomerReportPDF.

Tasks:
1. Standardise customer toolbar and list table.
2. Align identity/contact fields and balance presentation.
3. Ensure debit, credit and total sales are distinct, right-aligned and tabular.
4. Decide whether customer quick view can safely be a drawer; full history remains on the dedicated route.
5. Apply consistent ledger/history page header, filters, table and PDF control.
6. Rework bulk import into preview/validation steps using the actual parser and schema requirements.
7. Keep address, area and coordinates in the appropriate form/detail sections.
8. Verify required latitude/longitude conditions against current import/API logic; do not make optional/required field assumptions.
9. Test customer create/edit/import/history and balance display against API data.

**Exit gate:** ledger values and history match the pre-redesign behaviour for the same records.

### Phase 7 — Orders and billing

Routes:
- `/dashboard/orders`
- `/dashboard/billing`

Files include OrderList/OrderCard/OrderRow/OrderModals/DiscardConfirmationModal/RevertDeliveryModal/DeliveryStatusBadge/DownloadReportButton and BillingHeader/BillingCustomerSection/BillingItemsTable/BillingConfirmDialog/PdfExportComponent.

Tasks:
1. Separate settlement and delivery state in all filters, badges, and detail views.
2. Standardise order table/cards and row actions.
3. Convert order details to an appropriate detail drawer/panel without losing item/free-item detail.
4. Migrate settle/debt dialogs to TransactionDialog and show actual resulting balance.
5. Migrate discard and delivery-revert flows to their correct semantic confirmations.
6. Keep reason fields only if current API/state supports them.
7. Rework bill form layout and item-entry table, keeping customer/shipping sections clear.
8. Replace generic “OK” with the specific bill-save action.
9. Show only actual saved totals and side effects from server-confirmed flow.
10. Preserve serial number preview/generation and server-side total calculation.
11. Keep bill PDF output clean, printable and independent from app styles.
12. Test bill-to-order transaction, stock adjustment, customer debit, settlement, debt and delivery changes.

**Exit gate:** no business calculation or state transition changes are included in the visual commits; all relevant existing routes are regression-tested.

### Phase 8 — Sales, analytics and exports

Route:
- `/dashboard/sales`

Files:
- `SalesInsights.tsx`
- `ProductSalesTab.tsx`
- Related export/chart components in current route.

Tasks:
1. Standardise date-range/filter toolbar.
2. Align KPI cards and charts with shared spacing and colour semantics.
3. Apply chart labels, units, axes, tooltip and legend styles.
4. Use restrained teal as main series; additional colours must have data meaning.
5. Standardise product sales and customer-ledger tabs/tables.
6. Keep report generation and PDF export working.
7. Verify definitions of revenue/settled/delivered/order counts before changing visible labels.
8. Do not add purchase/profit/route optimisation or advanced analytics UI unless the underlying feature is verified as implemented.

**Exit gate:** each displayed metric matches the current underlying query/calculation.

### Phase 9 — Delivery management and live GPS

Routes:
- `/dashboard/delivery-requests`
- `/dashboard/delivery/live-map`
- `/dashboard/delivery/live-map/[partnerId]`
- `/dashboard/profile/delivery-partners`

Files:
- DeliveryRequests page.
- DeliveryOverview and DeliveryPartnerOverview widgets.
- DeliveryPartnersPage.
- Live-map pages and map-animations.css.
- Relevant partner status badges/actions.

Tasks:
1. Standardise partner request list and request detail presentation.
2. Use clear approve/reject confirmation treatment; preserve current backend status values.
3. Keep partner management consistent with the main table/drawer patterns.
4. Retain map as the primary area for the live-map route.
5. Use a side panel for selected partner details where screen space supports it.
6. Make timestamp, last-update and stale/no-location states explicit, based on real data.
7. Keep marker colours tied to actual status semantics.
8. Respect map viewport and mobile interactions; do not cover controls with sticky bars.
9. Preserve tenant-level and subscription feature guards.
10. Regression-test API fetches and location state without sending fake GPS or pretending stale data is live.

**Scope boundary:** the separate delivery-partner mobile application is not in this repository. This phase does not include redesigning that external app.

### Phase 10 — Profile, security, and subscription

Routes:
- `/dashboard/profile`
- `/dashboard/profile/delivery-partners` (shared with Phase 9)
- `/dashboard/subscription`

Files:
- BasicInformationComponent
- BankDetailsComponent
- BillingDetailsComponent
- ManagerComponent
- ProductSettingsComponent
- SerialNumberComponent
- ActiveSessionsComponent
- DeliveryPartnersPage
- Subscription page and shared plan/upgrade components.

Tasks:
1. Standardise profile/settings section navigation and forms.
2. Keep business identity, seller/bank details and product settings grouped logically.
3. Preserve current serial number behaviour and use confirmation only where the current action is consequential.
4. Align manager creation/details and do not invent a permissions matrix not supported by current code.
5. Align delivery partner management while preserving owner approval/session behaviour.
6. Standardise active device/session records and security revoke confirmation.
7. Align plan details, quotas, add-ons and payment history.
8. Payment review must state the actual billing period, amount and one-time/recurring behaviour.
9. Keep checkout verification, webhook, grace/expiry and capability decisions server-authoritative.
10. Never add cancellation, proration or auto-renew messaging unless verified implemented.

### Phase 11 — Super-admin pages

Routes:
- `/admin`
- `/admin/users`
- `/admin/users/[userId]`
- `/admin/subscriptions`
- `/admin/payments`
- `/admin/addons`

Files:
- `src/app/admin/layout.tsx`
- `src/app/components/AdminNavbar.tsx`
- All admin page components.

Tasks:
1. Apply shared canvas, typography, table, form, badge and dialog patterns.
2. Use compact SUPER ADMIN indicator with restrained indigo.
3. Standardise platform KPI and recent records.
4. Standardise user/tenant directory, detail and payment/add-on management.
5. Confirm that every admin action names the target tenant/account.
6. Preserve server-side admin verification and do not treat client-side role text as access control.
7. Verify the known subscriptions endpoint/data issue separately; don't fabricate platform subscription data as part of styling.
8. Preserve amount units: PaymentRecord stores paise while the UI displays formatted INR.
9. Regression-test each admin route against its current API contract.

### Phase 12 — Public site, authentication, and legal alignment

Routes:
- `/`
- `/login`
- `/register`
- `/verify-otp`
- `/verify-account`
- `/forgot-password`
- `/terms`
- `/privacy`
- `/refund`

Tasks:
1. Align public navbar/footer and pricing sections with Frost Teal/slate identity.
2. Use real product imagery/screenshots only.
3. Audit each feature, pricing and trust claim against the current code and canonical plan config.
4. Use a focused auth layout and shared form controls across login/register/verification/recovery.
5. Preserve mandatory terms acceptance and exact legal links.
6. Keep OTP, resend, device, password and verification behaviour unchanged.
7. Standardise legal reading width and typography.
8. Keep SEO metadata, canonical URLs, structured data, sitemap and robots behaviour intact.
9. Align browser/PWA theme colour after all global values are reviewed.
10. Do not rewrite legal terms or payment/refund obligations as a side effect of styling.

### Phase 13 — Global regression, accessibility and responsive QA

Tasks:
1. Walk all 31 page routes (excluding the three layout-only route files) from a clean session where environment access allows.
2. Verify role-specific access as owner/admin, manager and super-admin using authorised test accounts only.
3. Exercise all visible forms and action paths with safe test data.
4. Check all modal/drawer flows: open, focus, keyboard navigation, validation, submit, busy, failure, retry, success, close, focus restoration.
5. Test all main tables at wide desktop and narrow mobile.
6. Test browser zoom and keyboard-only navigation.
7. Test colour contrast and status text.
8. Check PWA/browser theme metadata.
9. Check all PDF generators and print styles.
10. Run lint and production build.
11. Review diff for accidental API, schema, auth, pricing, plan, payment or business-logic changes.
12. Record manual tests not possible due to missing credentials, external apps, geolocation permissions, or unavailable services.
13. Capture consistent before/after screenshots if browser tooling is available.
14. Prepare a change summary and unresolved-decision list before requesting merge approval.

**Exit gate:** no unresolved visual regression in a core route; no unexplained behaviour change; all unverified external flows reported clearly.

---

## 5. Dialog/action migration checklist

The following dialog inventory is the explicit migration checklist. A dialog may be retained and restyled rather than replaced if inspection shows a replacement would risk behaviour.

| Existing component/action | Target pattern | Must verify before changing |
|---|---|---|
| `products/DeleteConfirmationModal.tsx` | ConfirmDialog / danger | Correct product identity and delete API callback |
| `products/BulkUploadModal.tsx` | ImportWizardModal | Actual validation result shape, duplicate rules, partial-import behaviour |
| `products/FileTemplateModal.tsx` | Help/template panel | Actual downloadable fields and file format |
| `customers/CustomerForm.tsx` | Drawer or current form restyled | Form visibility lifecycle, validation, GPS fields, submit callback |
| `customers/CustomerViewModal.tsx` | Detail drawer or current modal restyled | Current tabs/actions and customer-history linking |
| `customers/BulkCustomerUploadModal.tsx` | ImportWizardModal | Mandatory fields and row validation contract |
| `customers/CustomerCSVFormatModal.tsx` | Help/template panel | Actual CSV contract and coordinate requirements |
| `orders/OrderModals.tsx` settle flow | TransactionDialog | Total/received/balance rules and supported payment methods |
| `orders/OrderModals.tsx` debt settle | TransactionDialog | Partial payment and remaining-debt rules |
| `orders/OrderModals.tsx` view order | Detail drawer or current modal | All order fields and free-item rendering |
| `orders/DiscardConfirmationModal.tsx` | ConfirmDialog / danger | Stock reversal and customer-balance effect |
| `orders/RevertDeliveryModal.tsx` | ConfirmDialog / warning | Valid target states, reason handling, sales-log effect |
| `billing/BillingConfirmDialog.tsx` | TransactionDialog | Exact bill/order/stock/balance side effects |
| `stocks/EmptyStockModal.tsx` | Two-step security/danger dialog | OTP generation, expiry/resend, exact destructive action |
| `stocks/restock/BulkRestockModal.tsx` | ImportWizardModal | Current API payload and quantity conflict behaviour |
| `stocks/restock/RestockFormatModal.tsx` | Help/template panel | Actual restock template fields |
| Logout in `DashboardNavbar.tsx` | Neutral ConfirmDialog | Current logout storage/session/redirect behaviour |
| `UpgradePromptModal.tsx` | PaywallModal | Resource-to-plan mapping, real add-on benefit and navigation |
| `PlanLimitWarning.tsx` | Inline warning banner | Threshold logic, usage source, dismiss behaviour |
| Partner approve/reject | ConfirmDialog | API-supported actions and fields |
| `ActiveSessionsComponent.tsx` revoke | Security ConfirmDialog | Device/session identity and revoke endpoint |
| Serial number update/reset | ConfirmDialog only if currently consequential | Current endpoint, serial invariant and reversibility |
| Download report/PDF | Direct action + toast | Existing export behaviour; no unnecessary prompt |

### Dialog acceptance criteria

- Use descriptive action verbs, not “OK/Yes”.
- Show only verified consequences and record identities.
- Do not add a mandatory reason field unless backend/API actually persists it.
- Do not add an OTP step to a workflow that does not currently require one.
- Preserve all existing required OTP/security steps.
- Prevent duplicate requests while submitting.
- Do not lose form data on recoverable errors.
- Do not silently close while saving.
- Use a safe initial focus for destructive confirmation.
- Restore focus to the invoking control when closed.
- Keep all body content readable on mobile.
- Keep business logic outside the shared visual shell.

---

## 6. Functional boundaries and known risks to protect

The project guide records important known issues. A design migration must not hide, worsen, or inadvertently “fix” them with unreviewed assumptions.

### 6.1 Billing and financial data

- Bill totals must continue to be server-calculated.
- Bill generation and order creation must preserve their current transaction.
- Customer debit and order settlement rules must not change during style work.
- Bill serial generation remains controlled by the serial-number service.
- Bill of Supply must not be mislabelled as a full GST tax invoice where GST tax rates/HSN handling are not implemented.
- Currency values and payment gateway paise values must not be mixed.

### 6.2 Products and stock

- Keep product/customer limits sourced from the canonical subscription rules.
- Preserve product unit, pack quantity, selling price and MRP semantics.
- Restock must retain history behaviour.
- Empty stock remains protected by the current OTP flow.
- The project guide flags stock concurrency and negative-quantity risks. A visual-only restock redesign must not claim to solve these or change quantity semantics without a separate functional task.

### 6.3 Customer ledger and orders

- Preserve credit/debit/totalSales meaning.
- Preserve free items separately from paid items.
- Settlement and delivery states remain separate.
- Discard and revert operations retain their real effects.
- If displayed metric definitions are ambiguous, keep existing labels or raise a decision; do not guess.

### 6.4 Delivery and GPS

- Preserve partner approval/authentication and tenant ownership.
- Preserve the subscription capability gate for live location.
- Display “live” only when current data supports it.
- Keep last-update time and no-location/stale states distinct.
- Do not send fake location updates during visual QA.

### 6.5 Subscription and payment

- Use planConfig/subscriptionGuard as current source of truth.
- Keep payment verification and webhook activation server-authoritative.
- State one-time versus recurring terms exactly as implemented.
- Do not add proration, auto-renewal, cancellation, reminders or unimplemented add-on benefits to the design copy.
- Verify usage limits against real subscription data.

### 6.6 Security and access

- Preserve tenant scoping on all records.
- Keep server-side JWT and role verification.
- UI hiding is not authorization.
- Keep manager and delivery-partner session behaviours intact.
- Avoid exposing account identifiers, tokens, OTPs, bank details or private user data in screenshots/logs.

### 6.7 Known functional issues are not in this visual scope

The project guide notes issues such as partner-delivery sales logging, restock concurrency, delivery product price-field mapping, negative stock, order-total trust, invoice-quota timing, sales summary definitions and the admin subscriptions endpoint. These must be recorded and tracked separately. Do not bundle their fixes into design changes without explicit scope, acceptance rules, and regression coverage.

---

## 7. Verification strategy

### 7.1 Commands currently available

From package.json:

- `npm run lint`
- `npm run build`
- `npm run dev`
- `npm start`

The project guide reports no dedicated test script and no established Jest, Vitest, Playwright, Cypress or equivalent test suite in the inspected baseline. Re-check before implementation in case the branch has changed.

### 7.2 Required verification per phase

| Phase | Verification |
|---|---|
| Tokens | Lint/build; inspect representative public, dashboard and admin screens |
| Dialog primitives | Keyboard/focus, open/close, validation, busy/error/success and mobile height |
| Shell | All route active states, shell count, collapsed mode, mobile drawer, owner/manager/admin visibility |
| Dashboard | KPI/query consistency, tabs, loading, empty/error, role visibility |
| Products/stocks | CRUD, import, restock, empty-stock OTP, history and exports |
| Customers | CRUD, bulk import, detail, ledger, report/PDF |
| Orders/billing | Settle, debt, discard, revert, bill/order create, stock and customer balance, PDF |
| Sales | Date filters, chart totals, table totals, export |
| Delivery | Approve/reject, map/partner detail, stale/no-location, capability and tenant checks |
| Profile/subscription | Profile saves, sessions, manager/partner settings, plan usage, payment test-mode flows only |
| Super-admin | Access guard, users, user detail, payments, add-ons, subscriptions data contract |
| Public/auth/legal | Registration, OTP, login, recovery, legal acceptance, responsive, SEO metadata |
| Final | Full route checklist, lint/build, diff review and documented manual-test gaps |

### 7.3 Test data and external services

Before trying an interactive flow, confirm the environment and test account are authorised and safe. No production credentials or live transactions should be used for ordinary verification. If a required service is unavailable, record that test as blocked rather than simulate a successful result.

---

## 8. Decisions that must not be silently assumed

Most visual decisions are already established by the approved Arctic Ledger guide. The following points still require source inspection or an explicit owner decision if the code does not settle them:

| Decision / uncertainty | Default safe handling until verified |
|---|---|
| Whether to create a single shared dashboard layout | Keep existing page wrappers; decide only after full shell map and route tests |
| Whether each create/edit form becomes a drawer | Convert only where it preserves workflow and is usable; otherwise restyle current inline/page form |
| Which dialog library to use | Reuse an existing primitive if present; add no dependency before proving need |
| Which toast package to keep | Inventory imports/providers first; standardise only after all call sites are mapped |
| Whether a reason input is required for reject/discard/revert | Do not add unless current API/business rule supports persistence |
| Whether a user can download PDF immediately after saving a bill | Offer checkbox only if current post-save flow supports it |
| Whether a table should paginate, virtualise or use server filtering | Inspect current dataset/query behaviour and API support before choosing |
| Whether map data is truly live or stale | Use actual timestamps/freshness rules; never infer status |
| Whether super-admin subscription list can be populated | Preserve current endpoint contract; report the documented mismatch separately |
| Whether pricing/testimonials/ratings are genuine | Verify the source; do not display unverified claims |
| Whether legal/payment wording should change | Preserve legal content unless separately reviewed and authorised |
| Whether to add a dark mode | Not included in this plan; the approved default is daylight-first light mode |
| Whether external delivery-partner mobile app is in scope | Not included; it is described as a separate app outside this repository |

If a product owner decision is needed, stop the affected task, write down the exact question and impacted files, and continue with independent tasks that do not depend on it. Do not choose an answer on the user's behalf.

---

## 9. Change management and commit strategy

Work will be delivered in small, reviewable commits on `feature/arctic-ledger-frost-teal`.

Suggested commit sequence (final names may vary to reflect actual files changed):

1. `docs: add Arctic Ledger implementation plan` — planning baseline only.
2. `style: add Arctic Ledger tokens and base primitives`.
3. `style: align public and authentication shell`.
4. `style: standardise tenant and admin navigation`.
5. `feat(ui): add reusable dialog and drawer primitives`.
6. `style: align dashboard and shared widgets`.
7. `style: align products and inventory workflows`.
8. `style: align customer and ledger workflows`.
9. `style: align orders and billing workflows`.
10. `style: align sales and reporting surfaces`.
11. `style: align delivery and live map surfaces`.
12. `style: align profile and subscription surfaces`.
13. `style: align super-admin console`.
14. `test: complete Arctic Ledger UI regression review`.

Do not create a giant one-commit rewrite. Each phase should be independently inspectable and buildable where practical. If a commit changes business logic/API/schema, split it from the visual commit and obtain scope approval first.

### Pull request expectations

When implementation is complete, prepare a pull request from the feature branch to main. The PR description must include:

- Summary of visual/system changes.
- Full route coverage checklist.
- List of shared components introduced or migrated.
- Screenshots across desktop/tablet/mobile.
- Dialog/action flows tested.
- Accessibility checks.
- Lint/build results.
- Unverified/blocked tests and external-service constraints.
- Explicit note of any functional changes (ideally none in this visual scope).

Do not merge or deploy without explicit approval.

---

## 10. Definition of done

The implementation is done only when:

1. All current route pages in `2 have been reviewed and migrated or explicitly marked as no visual change with a reason.
2. Shared shell behaviour is consistent and no page renders duplicate navigation/footer.
3. Arctic Ledger tokens are the sole source of brand and semantic UI colours.
4. Forms, tables, buttons, badges, drawers, dialogs, toasts, loading states, empty states and errors use shared conventions.
5. Financial values and quantities are formatted consistently and align through tabular numerals.
6. All important action dialogs explain the actual consequence and use precise action labels.
7. Existing routes, APIs, roles, data models, tenant boundaries and business invariants remain intact.
8. PDF and print outputs remain correct.
9. Responsive layouts work at desktop, tablet and mobile breakpoints.
10. Accessibility requirements have been checked.
11. Lint and production build have been run and their results reported.
12. Any unavailable integration or manual test is explicitly identified.
13. The feature branch contains a reviewable commit history and is ready for PR review.
14. No merge or production deployment has happened without approval.

---

## 11. Current status

- [x] Re-checked main branch head and existing branch list.
- [x] Re-checked complete recursive repository tree (393 entries).
- [x] Enumerated all current page/layout routes.
- [x] Identified 78 API route files as regression surface, not visual redesign scope.
- [x] Re-checked project guide, architecture, known risks, stack and shared UI conventions.
- [x] Created `feature/arctic-ledger-frost-teal` from the current main commit.
- [ ] Implementation code changes — not started.
- [ ] UI/browser QA — not started.

**Planning rule:** implementation proceeds phase-by-phase on this branch. If code inspection uncovers an unknown behaviour, the affected decision is recorded and verified rather than guessed.
