# IceSaathi Design System
## Arctic Ledger · Frost Teal Edition

**Status:** Approved design direction  
**Scope:** Product-wide visual and interaction system  
**Applies to:** Public site, authentication, tenant workspace, manager experience, delivery workflows, subscriptions, and super-admin  
**Repository:** `softvibeservices/ice-inventory`  
**Default branch:** `main`  
**Purpose:** Establish one coherent, implementation-ready interface language for IceSaathi. This document is a design and migration specification; it does not itself change application behavior.

---

## 1. Executive decision

IceSaathi will use **Arctic Ledger — Frost Teal Edition**.

Arctic Ledger is a daylight-first, light-mode B2B operations interface for ice-cream wholesalers, distributors, and shops in India. It should communicate dependable business software: precise records, clear financial information, efficient operational workflows, and visible control over stock and deliveries.

The identity combines:

- **Deep slate navigation** for a stable application frame.
- **Cool mist workspaces** for comfortable long-session use.
- **Frost teal** as the distinctive IceSaathi action colour.
- **White, structured surfaces** for forms, tables, drawers, and dialogs.
- **Restrained semantic colours** that communicate business status rather than decoration.
- **Dense but readable data layouts** designed for daily billing, stock, customer-ledger, and order work.

The interface must look and behave like one product across every route. Individual modules may have different information architecture, but they must not invent their own colours, radii, button styles, table rules, or dialog conventions.

### 1.1 Product positioning

IceSaathi is not an ice-cream consumer storefront. It is a distribution operations and business-management product. The visual language should prioritise:

1. Correctness of money, stock, and customer balances.
2. Speed of repetitive day-to-day work.
3. Clear status and ownership of orders and deliveries.
4. Trustworthy records and traceable actions.
5. Readability in billing counters, warehouses, offices, and mobile use.

### 1.2 Design principles

| Principle | Required outcome |
|---|---|
| Operational clarity | Users can understand the state of stock, orders, dues, and deliveries without guessing. |
| Data before decoration | Use cards for summaries and tables for records. Avoid decorative gradients and oversized marketing-style panels inside the app. |
| One action colour | Frost teal means “this is the primary action”. Do not use a different bright colour for every module. |
| Meaningful status | Green, amber, red, blue, and neutral are reserved for status semantics. |
| Predictable interaction | The same action type behaves the same way throughout the product. |
| Visible consequences | Financial or destructive actions explain what changes before the user confirms. |
| Responsive by design | Desktop is efficient; tablet and mobile remain usable without shrinking a desktop table until it is unreadable. |
| Honest product UI | Do not present features, compliance claims, metrics, or customer proof that the product does not actually provide. |

---

## 2. Global visual foundation

### 2.1 Brand and surface palette

Use semantic CSS variables as the source of truth. Components should consume tokens rather than choosing arbitrary Tailwind colour utilities.

| Token | Hex | Role |
|---|---|---|
| Canvas | `#F4F6F9` | Main application workspace background |
| Surface | `#FFFFFF` | Cards, tables, dialogs, drawers, form panels |
| Surface subtle | `#F8FAFC` | Table headers, secondary panels, summaries |
| Surface raised | `#FFFFFF` | Popovers and elevated menus, with border and shadow |
| Sidebar | `#0F172A` | Primary navigation rail |
| Sidebar hover | `#1E293B` | Hover and secondary navigation state |
| Sidebar active | `#164E63` | Active navigation surface, used with white text or accessible teal tint |
| Border | `#E2E8F0` | Default 1px component boundary |
| Border strong | `#CBD5E1` | Stronger divider, hover boundary, secondary control |
| Text primary | `#0F172A` | Headings, record values, amounts |
| Text secondary | `#475569` | Labels, descriptions, column headers |
| Text muted | `#94A3B8` | Placeholders, metadata, disabled content |
| Frost teal | `#0E7490` | Primary CTAs, active tabs, links, focus treatment |
| Frost teal hover | `#155E75` | Hover/pressed primary action |
| Frost teal soft | `#ECFEFF` | Selected state, subtle accent panel |
| Frost teal border | `#A5F3FC` | Accent boundary where needed |
| Super-admin accent | `#4338CA` | Super-admin identity and limited admin-only emphasis |

**Primary action rule:** use Frost Teal with white text. Its contrast against white is approximately 5.36:1; preserve the dark teal value rather than lightening it for normal-size button text. Use the softer tint only for backgrounds and selected states, not for low-contrast body text.

**Super-admin rule:** indigo is an identity marker for platform administration only. It must not become a second tenant-dashboard primary colour. Admin pages still use the same slate navigation, surfaces, typography, tables, and dialogs.

### 2.2 Semantic status palette

Status colours must always have a defined meaning. Never assign colours to modules simply to make them visually different.

| Semantic state | Text | Background | Border | IceSaathi examples |
|---|---|---|---|---|
| Success | `#047857` | `#ECFDF5` | `#A7F3D0` | Paid, settled, delivered, approved, active |
| Warning | `#B45309` | `#FFFBEB` | `#FDE68A` | Pending, partial payment, low stock, nearing a plan limit |
| Danger | `#B91C1C` | `#FEF2F2` | `#FECACA` | Out of stock, destructive action, failed payment, rejected |
| Operational / live | `#0369A1` | `#F0F9FF` | `#BAE6FD` | On the way, GPS live, in-progress operation |
| Neutral | `#334155` | `#F1F5F9` | `#E2E8F0` | Draft, inactive, archived, unspecified |

Rules:

- A badge has one semantic state, not a decorative hue.
- Use text plus icon or text plus shape; never communicate status through colour alone.
- Use the same meaning on dashboard cards, order tables, detail panels, activity logs, and notification messages.
- Do not make every action button green, amber, or red. The action colour and the record status are separate concepts.
- Define additional business states only when the backend actually supports them.

### 2.3 Typography

**Primary UI font:** Inter. It is already used by the project and should remain the single application typeface.

Use the following hierarchy:

| Usage | Specification |
|---|---|
| Page title | 22–24px, 600 weight, line-height 1.25 |
| Section title | 16–18px, 600 weight |
| Card title | 14–15px, 600 weight |
| Body / form value | 13–14px, 400–500 weight |
| Table cell | 13px, 400–500 weight |
| Table header | 11–12px, 600 weight, restrained uppercase where helpful |
| Field label | 12–13px, 500–600 weight |
| Helper / metadata | 12px, 400 weight |
| KPI value | 22–26px, 650–700 weight |

Use tabular numerals for every quantity that people compare vertically:

- INR amounts and totals.
- Stock and restock quantities.
- Invoice and order serials.
- Customer debit and credit balances.
- Usage counts and plan limits.
- Dates, percentages, and table metrics.

Example utility:

```css
.num-tabular {
  font-variant-numeric: tabular-nums;
  font-feature-settings: "tnum" 1;
}
```

Use a monospace face only for code-like values such as OTPs, GSTINs, device IDs, and serial identifiers where character-by-character reading is useful. Do not render all financial numbers in a developer-style monospace font; Inter with tabular numerals is the default.

### 2.4 Radius, border, and elevation

Use a small, consistent radius scale:

| Token | Value | Applies to |
|---|---:|---|
| Control radius | 6px | Inputs, selects, buttons, checkboxes, badges |
| Surface radius | 8px | Cards, tables, menus, toasts |
| Dialog radius | 12px | Modals and confirmation dialogs |
| Large feature radius | 12px max | Large panels only when the content warrants it |

Avoid `rounded-2xl` and `rounded-3xl` in the operational workspace. Rounded corners are not banned; oversized, decorative rounding is.

Elevation should be subtle:

- Cards and tables: 1px border plus a very light 1–2px shadow.
- Menus and popovers: border plus modest shadow.
- Dialogs and drawers: distinct, soft elevation that separates the overlay from the canvas.
- Avoid large soft shadows on every card. Prefer surface contrast and crisp borders.

Recommended values:

```css
--shadow-surface: 0 1px 2px rgba(15, 23, 42, 0.04);
--shadow-overlay: 0 20px 50px -12px rgba(15, 23, 42, 0.25);
```

### 2.5 Spacing scale

Use a 4px base spacing scale. Prefer 4, 8, 12, 16, 20, 24, 32, and 40px. Avoid arbitrary one-off padding values unless the layout genuinely requires them.

Default layout guidance:

- Desktop page content: 24–28px horizontal padding.
- Tablet page content: 20px.
- Mobile page content: 16px.
- Card padding: 16–20px.
- Compact table cell padding: 10–12px vertically, 12–14px horizontally.
- Form section spacing: 20–24px.
- Dialog body spacing: 16–20px.

---

## 3. Application shell and navigation

The logged-in product must be framed as an application, not as a marketing website.

### 3.1 Desktop shell

Use:

- Fixed, collapsible left sidebar: 240px expanded; 72px collapsed.
- Sticky/fixed white utility bar: 56px high.
- Main workspace: canvas background, full available width, content max-width around 1440px where appropriate.
- Consistent page header with title, short description, breadcrumbs or context, and primary actions.
- Main content starts below the topbar and to the right of the sidebar.

The current project already has a dark sidebar, collapsed mode, mobile drawer, topbar, grouped navigation and shell-related CSS in `src/app/components/DashboardNavbar.tsx` and `src/app/globals.css`. Refine and standardise this foundation instead of building a competing navigation implementation.

### 3.2 Navigation groups

Recommended tenant navigation:

| Group | Items |
|---|---|
| Operations | Dashboard, Billing, Orders, Delivery Requests, Live Map |
| Inventory | Products, Stocks, Restock, Stock History |
| Finance | Customers, Customer Ledger, Sales & Reports |
| Workspace | Activity Log, Sticky Notes |
| Account | Profile, Managers, Delivery Partners, Subscription |

Implementation notes:

- Preserve route availability and role rules. Do not surface a link to a feature the current role cannot access.
- Delivery Requests should be discoverable as a navigation item, not only as an icon/bell destination. A pending count may appear as a badge.
- Stocks can retain a collapsible submenu for Overview, Restock, and History.
- Use a small number of navigation groups with clear labels; do not nest many levels.
- Active route treatment: subtle teal/dark-slate surface, accessible text/icon contrast, and one consistent indicator.
- Collapsed sidebar: tooltips, visible focus, and accessible names are mandatory.
- Mobile: use a proper slide-in navigation drawer with backdrop, close-on-navigation, and keyboard support.

### 3.3 Top utility bar

The topbar should contain only global utilities:

- Current page context or breadcrumb.
- Subscription state for owner/admin where relevant.
- Notification entry point and pending count.
- Primary contextual shortcut such as **+ New Bill** only where it is consistently available and does not clutter narrow screens.
- User/profile menu.

Do not repeat the full navigation in the topbar.

### 3.4 Role-specific experiences

**Shop owner/admin**

- Business health, sales, outstanding dues, inventory exceptions, pending orders and delivery activity.
- Owner-only financial and configuration functions remain protected.
- Subscription status and quota information should be visible but not dominate every page.

**Manager**

- Same visual language and familiar navigation.
- Only functions and records permitted by the current server-enforced role rules.
- Do not expose owner-only payment, subscription, or configuration details simply because a visual control is hidden. UI visibility is not authorization.

**Delivery partner**

- The delivery partner experience is supported by server routes and a separate mobile app is described in project documentation. Any future partner-facing web surface should reuse the IceSaathi tokens, status semantics, and typography but optimise for a single-column, touch-first workflow.
- Keep order identity, delivery instructions, status action, customer contact, and location-sharing status immediately clear.

**Super-admin**

- Same visual system and component rules.
- Distinguish the platform context through a compact **SUPER ADMIN** label and restrained indigo accent.
- Use separate navigation groups for platform overview, users/shops, subscriptions, payments, and add-ons.
- Do not use a completely different dark application theme.

### 3.5 Shell architecture caution

The repository guide notes that most dashboard pages currently render their own DashboardNavbar/Footer, while Stocks uses a shared layout for its subroutes. Consolidating the shell into a shared App Router layout is a good architectural goal, but it must be done as a separate, carefully tested migration. Do not accidentally render two sidebars, remove the Stocks tab shell, break page offsets, or alter authentication boundaries.

---

## 4. Page patterns

### 4.1 Page header

Every operational page should begin with a consistent header:

- Breadcrumb or parent context where useful.
- Page title.
- One short, useful description.
- Primary action on the right.
- Secondary actions grouped nearby.
- Optional filters/date context below, not mixed into the title.

Examples:

- **Products** — “Manage the products available for billing and stock tracking.” Primary: Add product.
- **Stocks** — “Review on-hand quantities and stock exceptions.” Primary: Restock.
- **Customers** — “Manage customer details and outstanding balances.” Primary: Add customer.
- **Orders** — “Track order settlement and delivery progress.” Primary: Create order / New bill, according to the actual flow.
- **Sales** — “Review sales and collections for the selected period.” Primary: Export report, if supported.

Descriptions must explain the actual capability. Avoid generic slogans.

### 4.2 KPI and summary cards

Use summary cards only for the few metrics that help a user decide what to do next.

Recommended owner dashboard priority:

1. Today's sales / billed amount.
2. Outstanding customer balance.
3. Orders awaiting action.
4. Low-stock count.
5. Delivery activity.

Keep metric labels concise and values prominent. Show comparison or trend only when the data and comparison period are real and calculated correctly. Avoid gradients, coloured cards for every KPI, and decorative charts without an operational purpose.

### 4.3 Tables: the core enterprise pattern

Tables are the primary interface for managing products, customers, stock, orders, payments, partners, and activity logs.

Use one shared table style:

- White surface with 1px slate border.
- Subtle slate header background.
- 40–44px standard row height; compact density may go lower only when accessibility remains acceptable.
- Horizontal separators; avoid heavy vertical gridlines.
- Sticky header when a table scrolls independently.
- Subtle hover background.
- Clear selected-row state.
- Right-align currency and quantitative columns.
- Apply `.num-tabular` to all comparable numeric columns.
- Use one predictable final Actions column.
- Keep row actions available on keyboard and touch, not hover-only.
- Search, filters, date range, and bulk actions belong in a consistent table toolbar.
- Empty, loading, error, and no-results states must be designed, not left blank.
- Use pagination or a clearly labelled “load more” pattern for large datasets.

Never use cards as a replacement for a desktop data table purely for visual variety. For mobile, switch to a purposeful compact record layout with the key fields and actions visible.

#### Suggested module columns

| Module | Important data to prioritise |
|---|---|
| Products | Product, category, unit/pack, selling price, MRP, quantity, minimum stock, row actions |
| Stocks | Product, category, on-hand quantity, unit, minimum stock, stock state, restock action |
| Restock | Product, current quantity, added quantity, new quantity, note |
| Customers | Customer/shop, phone, area, debit, credit, total sales, row actions |
| Orders | Serial, customer, date, total, settlement state, delivery state, partner, row actions |
| Sales | Date, order/bill reference, customer, collection/payment mode, amount |
| Activity | Timestamp, actor, action, category, record reference, concise detail |
| Admin payments | Tenant, payment type, amount, status, gateway reference, date |

Do not invent data columns that the model/API does not supply.

### 4.4 Forms

All forms should use one shared field system:

- Label above the control.
- Control height around 36–40px on desktop.
- Clear required marker and visible validation state.
- One-line helper text where needed.
- Error text adjacent to the field.
- Consistent disabled/read-only treatment.
- Teal focus border and accessible focus ring.
- Numeric fields right-aligned only where it improves comparison.
- Labels remain visible; placeholders are not labels.
- Group related fields under small section headings.

For long forms, group by task:

- Basic details.
- Contact/location.
- Pricing and units.
- Stock thresholds.
- Financial or tax identity, only where supported.
- Notes/settings.

Avoid presenting one uninterrupted wall of fields.

### 4.5 Drawers vs full pages

Use a right-side drawer for short create/edit forms and quick record inspection while preserving the parent table context.

Use a dedicated page when:

- The workflow has several substantial steps.
- The user must compare many records.
- There is a complex history or ledger.
- The workflow needs a stable URL or deep linking.
- A full-width table or map is necessary.

Use a modal for focused decisions, not as a container for every feature.

---

## 5. Reusable overlay and dialog architecture

Create a small set of shared primitives and migrate existing dialogs to them. The visual shell must be centralised; each feature retains its business logic, validation, API calls, and state ownership.

Recommended primitives:

1. **ConfirmDialog** — low/medium-risk confirmation and destructive actions.
2. **TransactionDialog** — payment, settlement, bill-save and other financially consequential actions.
3. **SlideOverDrawer** — create/edit forms and record inspection.
4. **ImportWizardModal** — bulk file import and validation preview.
5. **PaywallModal / PaymentReview** — quota limits, feature gates, subscription and add-on purchase decisions.

A shared base dialog should provide overlay, panel, title/description semantics, close handling, focus management, escape behaviour, scroll management, responsive sizing, footer slots, and submitting state. Feature-specific dialogs supply their content and callbacks. Do not move API calls or business logic into a generic visual primitive.

### 5.1 Standard dialog shell

| Property | Specification |
|---|---|
| Surface | White |
| Border | 1px solid slate-200 |
| Radius | 12px |
| Overlay | Slate-900 at about 50% opacity; subtle blur only |
| Small width | 400–440px |
| Medium width | 500–560px |
| Large width | 760–880px |
| Header | Icon, title, short description, close button |
| Body | Focused action content with clear hierarchy |
| Footer | Secondary action and one descriptive primary action |
| Shadow | Shared overlay shadow token |
| Mobile | Almost full width with safe viewport-height and scroll handling |

Common structure:

- Header: consistent padding, title at 16–18px, subtitle at 12–13px.
- Body: 16–20px spacing, no tiny text.
- Footer: top border, subtle surface, consistent button order.
- Primary button: specific verb phrase, not “OK” or “Yes”.
- Cancel button: stable secondary style.
- Close button: accessible name, visible focus and adequate touch target.

While submitting:

- Disable duplicate submission.
- Keep the user informed with a concise loading label.
- Do not allow accidental outside-click dismissal when the action is in flight.
- Preserve entered values when a recoverable request fails.
- On success, close the dialog only when the operation is actually confirmed by the API.

### 5.2 Blueprint A — ConfirmDialog

Use for a focused decision or destructive action.

**Visual treatment**

- Compact 36–40px icon container.
- Soft red icon surface for destructive actions; amber for reversible state changes; neutral for low-risk confirmations.
- No giant red header band.
- A concise impact summary.
- Optional typed phrase, reason, or OTP when the actual business flow requires it.
- Footer with Cancel and a descriptive action.

**Do not** use the danger variant for ordinary edits, logout, or reversible changes.

### 5.3 Blueprint B — TransactionDialog

Use for money, balances, bills, settlement, or any action that affects multiple business records.

Show the relevant transaction snapshot:

- Reference / serial number.
- Customer.
- Total amount.
- Already received amount, where applicable.
- Remaining balance.
- Payment method.
- Any discount or additional line item relevant to the transaction.
- Short explanation of side effects, such as stock deduction and customer balance changes.

Use tabular numerals and right-align all amounts. The final total should be visually prominent. Use an action label such as **Record payment**, **Confirm settlement**, or **Save bill & create order**.

Do not display GST breakdown, tax rate, HSN, or compliance copy unless those fields are actually supported and populated by the current business implementation. The current project documentation describes Bill of Supply generation and notes that GST tax rates/HSN codes are not implemented; never imply that the current bill is a full GST tax invoice.

### 5.4 Blueprint C — SlideOverDrawer

Use for ProductForm, CustomerForm, and short record-detail workflows.

**Desktop**

- Dock to the right edge.
- Form width around 520–560px.
- Record detail width around 600–680px.
- Full-height panel with left border and shared overlay shadow.
- Sticky header and footer.
- Scrollable body.
- Optional status badge beside the title.

**Body**

- Group fields into labelled sections.
- Use consistent controls.
- Show field errors inline.
- Keep primary Save/Update visible in the sticky footer.
- Show unsaved-change warning when closing with changed values, if the current form can detect dirty state.

**Mobile**

- Full-screen or near-full-screen sheet.
- Sticky header and footer.
- Safe-area padding.
- No narrow desktop drawer squeezed into a phone viewport.

### 5.5 Blueprint D — ImportWizardModal

Use for bulk product upload, customer upload, and bulk restock.

Three steps:

1. **Upload file** — file type, size, sample template, and clear dropzone.
2. **Review & fix** — counts for total, valid, and invalid rows; preview table; error-only filter; cell-level errors.
3. **Import** — final count, progress, result summary, and downloadable failure report if supported.

Requirements:

- Do not import rows with validation errors silently.
- Show exact row and field responsible for each error.
- Let users fix inline only if the current importer supports editing and revalidation.
- Do not lose a selected file or corrected values when navigating between steps.
- Clearly distinguish “rows detected”, “rows ready”, “rows skipped”, and “rows imported”.
- Disable import while processing and avoid duplicate import requests.
- If the current importer cannot provide a failure report, do not display a fake download option.

### 5.6 Blueprint E — PaywallModal / PaymentReview

Separate an entitlement explanation from an actual payment confirmation.

**Limit/feature gate**

- State the blocked capability.
- Show current plan.
- Show used/allowed quota if those values are available.
- Explain why the action is blocked.
- Offer a relevant next step: compare plan or view add-ons.
- Never imply that an unavailable add-on unlocks a capability.

**Payment review**

- Selected plan/add-on and billing duration.
- INR amount payable now.
- Payment type and billing cadence.
- Features/limits being activated.
- Clear statement of whether the payment is one-time or recurring.
- Continue to Razorpay using the existing verified payment flow.
- Success, pending, and failure states must be distinct.

The repository documentation notes one-time payment behaviour and no automatic renewal. The UI must reflect actual payment semantics rather than suggest recurring billing.

---

## 6. Action-by-action dialog and interaction map

This section maps the system to the current codebase. Preserve current business rules and API contracts while changing presentation. The file list is a starting migration map, not permission to change underlying behaviour.

| Action / workflow | Recommended pattern | Primary UI behaviour | Relevant implementation |
|---|---|---|---|
| Add product | SlideOverDrawer | Grouped product fields; Save product | `src/app/dashboard/products/ProductForm.tsx` |
| Edit product | Same drawer | Pre-filled fields; Update product | `ProductForm.tsx` |
| Delete product | ConfirmDialog / danger | Show product identity; Delete product | `products/DeleteConfirmationModal.tsx` |
| Bulk product import | ImportWizardModal | Upload, validate, preview, import | `products/BulkUploadModal.tsx` |
| Product template / field guide | Lightweight help panel or download | Explain columns; download template | `products/FileTemplateModal.tsx` |
| Add/edit customer | SlideOverDrawer | Customer, contact and location groups | `customers/CustomerForm.tsx` |
| Customer quick view | Detail drawer | Overview, balance summary, recent activity | `customers/CustomerViewModal.tsx` |
| Customer history/ledger | Dedicated page | Full transaction history and report | `customers/[customerId]/history/page.tsx` |
| Bulk customer import | ImportWizardModal | Upload and validation grid | `customers/BulkCustomerUploadModal.tsx` |
| Customer import format | Help panel / template download | Field guide and CSV example | `customers/CustomerCSVFormatModal.tsx` |
| View order | Detail drawer or detail page | Header, items, free items, payment and delivery states | `orders/OrderModals.tsx` |
| Settle order | TransactionDialog | Method, amount, resulting balance | `orders/OrderModals.tsx` |
| Settle debt | TransactionDialog | Outstanding balance, amount received, method | `orders/OrderModals.tsx` |
| Discard order | ConfirmDialog / danger | Order identity and stock/balance consequences | `orders/DiscardConfirmationModal.tsx` |
| Revert delivery | ConfirmDialog / warning | Current state, target state, reason and sales-log effect | `orders/RevertDeliveryModal.tsx` |
| Save/update bill | TransactionDialog | Bill summary and downstream effects | `billing/BillingConfirmDialog.tsx` |
| Billing customer and items | Page sections, not nested modal | Clear customer blocks and readable item table | `billing/BillingCustomerSection.tsx`, `BillingItemsTable.tsx` |
| Empty all stock | Two-step ConfirmDialog / danger + OTP | Impact, typed phrase, email OTP verification | `stocks/EmptyStockModal.tsx` |
| Single restock | Inline/table workflow | Current, added and resulting quantity | `stocks/restock/page.tsx` |
| Bulk restock | ImportWizardModal | Preview each quantity adjustment before commit | `stocks/restock/BulkRestockModal.tsx` |
| Restock template | Help panel / download | Explain file structure and units | `stocks/restock/RestockFormatModal.tsx` |
| Approve delivery partner | ConfirmDialog / transaction-like audit summary | Show partner identity and approval consequence | `dashboard/delivery-requests/page.tsx` |
| Reject delivery partner | ConfirmDialog / warning | Require an appropriate reason if supported | `dashboard/delivery-requests/page.tsx` |
| Delivery partner details | Detail drawer/page | Identity, status, assignment context and location where available | `dashboard/DeliveryPartnerOverview.tsx`, `profile/delivery-partners/DeliveryPartnersPage.tsx` |
| Live GPS view | Full-page map + side detail panel | Map remains primary; partner state and trail in panel | `delivery/live-map/page.tsx`, `delivery/live-map/[partnerId]/page.tsx` |
| Sticky note create/edit | Compact drawer | Note content and related operational context | `dashboard/StickyNoteModal.tsx` |
| Upgrade prompt | PaywallModal | Explain limit and show real options | `components/UpgradePromptModal.tsx` |
| Plan usage warning | Inline banner | Dismissible, factual usage threshold | `components/PlanLimitWarning.tsx` |
| Subscription purchase/add-on | Payment review flow | Plan/add-on, cadence, INR and Razorpay status | `dashboard/subscription/page.tsx` |
| Logout | Small ConfirmDialog | Cancel / Log out | `components/DashboardNavbar.tsx` |
| Revoke active session | ConfirmDialog / security | Device identity and session being revoked | `dashboard/profile/ActiveSessionsComponent.tsx` |
| Change bank/profile details | Page form or drawer | Validate and save; avoid unnecessary confirmation | `dashboard/profile/BankDetailsComponent.tsx`, `BasicInformationComponent.tsx` |
| Download report/PDF | Direct action + toast | Download immediately; notify on result | Relevant report/PDF components |
| Super-admin user/plan/payment actions | Same shared dialog archetypes | Clear tenant context and exact consequences | `src/app/admin/**` |

### 6.1 Specific high-impact dialog requirements

#### Empty all stock

This is a high-risk, OTP-protected workflow. Keep the two-step verification; do not reduce it to a single confirmation click.

Step 1:
- Title: **Clear all stock quantities**
- Explain exactly what is reset and what remains untouched.
- If a reliable product count is available, show the number of products affected.
- Require a specific phrase such as `EMPTY STOCK` rather than generic `CONFIRM`.
- Explain that an email OTP is the next verification step.

Step 2:
- Six-digit OTP input with accessible labelling.
- Clear resend status/cooldown, if the backend supports it.
- Keep the action disabled until the OTP is validly entered.
- CTA: **Verify & clear stock**.
- Prevent duplicate requests while submitting.

The UI must accurately describe reversibility. Do not promise an undo path that does not exist.

#### Discard order

Show:
- Order serial and customer.
- Amount.
- Items and quantities where helpful.
- Stock restoration effect.
- Customer debit/settlement adjustment.
- Discarded-record outcome.
- Reason field if supported by the API/audit model.

CTA: **Discard order**. Do not use a vague “Confirm”.

#### Revert delivery

Show:
- Current delivery state.
- Target state (Pending or On the Way).
- Customer/order identity.
- Reason for revert.
- Downstream reporting consequences, including sales-log removal only when that is what the backend actually does.

CTA: **Revert to Pending** or **Revert to On the Way**. A generic “Revert” is less clear.

#### Settle order / settle debt

Show a receipt-like summary:
- Order serial.
- Customer.
- Total.
- Amount already received.
- Amount remaining.
- Payment method.
- Amount being recorded.
- Remaining amount after this payment.

For partial settlement, make it explicit that the remaining amount stays outstanding. Do not let a payment form hide the resulting balance.

CTA: **Record payment** or **Confirm settlement**.

#### Save bill

Replace the tiny explanatory confirmation and generic `OK` action with a legible review:

- Bill serial/date.
- Billing customer.
- Item count.
- Subtotal.
- Discount.
- Final amount.
- Payment/credit treatment where applicable.
- Clear explanation that saving creates the Bill and Order, reduces stock, and updates customer debit, matching the actual transaction flow.
- Optional “Download PDF after saving” only if the existing flow reliably supports it.

CTA: **Save bill & create order**.

Do not show GST tax breakdown or HSN information when it is not present in the actual model/logic. Current project documentation identifies a Bill of Supply and a gap in GST tax-rate/HSN support.

#### Partner approval/rejection

Approval should not look like an irreversible delete. Use a calm confirmation with the partner identity and the resulting status. Rejection should use a warning treatment and a reason field only if the business logic/API accepts one. Do not invent a rejection reason field in the UI without implementing its persistence.

#### Logout

Use a small, neutral confirmation. No dark custom modal with an unrelated cyan heading. CTA: **Log out**.

#### Downloads

PDF/CSV downloads should normally happen directly. Do not interrupt the user with “Are you sure?” unless the action has an unusual destructive or external consequence.

---

## 7. Module-by-module visual direction

### 7.1 Dashboard — `src/app/dashboard/page.tsx`

Purpose: show what needs attention now.

- First row: a small set of business KPIs.
- Main operational area: delivery/order status and urgent exceptions.
- Supporting areas: low-stock, popular products, customer overview, delivery partners.
- Activity Log and Sticky Notes should be accessible but not visually compete with sales, dues, and pending work.
- Use one neutral tab system; do not give each dashboard tab its own saturated button colour.
- Use badges for real counts, such as low-stock count.
- Empty states should guide the user to the next useful action.

### 7.2 Products — `src/app/dashboard/products`

- Table-first catalogue.
- Search, category/unit filters, sorting, bulk upload, and Add product actions in a consistent toolbar.
- Prices and quantities aligned with tabular numerals.
- Product create/edit in a drawer.
- Bulk import in the three-step wizard.
- Delete in compact danger confirmation.
- Keep duplicate detection and current form validation behaviour.

### 7.3 Stocks and restock — `src/app/dashboard/stocks`

- Prioritise on-hand quantity and minimum-stock threshold.
- Low-stock and empty-stock states use semantic badges, not decorative product colours.
- Restock action is prominent but not destructive.
- Show current quantity, incoming quantity, and resulting quantity before bulk restock.
- Keep history accessible through the existing stocks navigation pattern.
- Empty-all-stock remains OTP protected and visually distinct as a high-risk workflow.

### 7.4 Customers and ledger — `src/app/dashboard/customers`

- Customer table prioritises identity and financial balance.
- Debit/credit/total-sales must be visually distinguishable and consistently formatted.
- Use a detail drawer for a short overview, but keep full customer history and ledger on its dedicated page.
- Phone numbers and contact arrays should be legible and easy to copy.
- GPS/address details should not crowd the primary list; surface them in detail view.
- Customer import must clearly explain the currently required fields, including coordinate requirements where applicable.

### 7.5 Orders — `src/app/dashboard/orders`

- Keep settlement state and delivery state separate. They describe different business dimensions.
- Use consistent status badges.
- Tabs for Unsettled, Debt, Settled, and Discarded should be compact, readable filters—not multi-colour CTA buttons.
- Order detail should make paid and free items distinct without making the whole screen green.
- Settlement and discard actions need clear impact summaries.
- Delivery revert must state the new target state.

### 7.6 Billing — `src/app/dashboard/billing`

- Treat the bill builder as a core work surface, not a marketing form.
- Clear billing and shipping customer sections.
- Dense, readable line-item table with aligned quantity, rate, discount and total.
- Show free items and discount semantics accurately.
- Keep totals fixed and easy to inspect on desktop.
- Review before saving in TransactionDialog.
- Generate the actual supported Bill of Supply PDF.
- Maintain the existing server-side total calculation and serial-number invariants.

### 7.7 Sales and reports — `src/app/dashboard/sales`

- Date range and filters at the top.
- KPI summaries above charts.
- Charts must have labelled axes, meaningful units and accessible legends.
- Use restrained teal as the primary series; semantic colours only for meaningful comparison categories.
- Customer ledger and product-sales tabs must use the shared table pattern.
- Do not display fabricated trends, unsupported profitability metrics or “advanced reports” features that do not actually work.

### 7.8 Delivery and live map — `src/app/dashboard/delivery`

- Keep the map as the main visual surface.
- Use the same application frame around it.
- Partner markers should have consistent meanings for available delivery states.
- Show selected partner details in a side panel rather than a large floating marketing-style card.
- Keep live status, last location update and location trail timestamps legible.
- The map can use a darker basemap if that materially improves route/marker legibility, but surrounding controls and panels stay within Arctic Ledger tokens.
- Avoid decorative animation. Movement should communicate actual live location changes.

### 7.9 Profile and business configuration — `src/app/dashboard/profile`

- Use a consistent settings layout with a left subsection navigation or compact tab strip.
- Group Seller Details, Bank Details, Product Settings, Serial Number, Managers, Delivery Partners and Active Sessions into clear categories.
- Save actions are predictable and local to the relevant section.
- Do not use a confirmation dialog for every ordinary field save.
- Security-sensitive actions such as revoking sessions or destructive serial reset require a clear confirmation.

### 7.10 Subscription — `src/app/dashboard/subscription`

- Show current plan and status clearly.
- Show quotas with exact used/available values.
- Keep pricing cards restrained, comparable and transparent.
- Distinguish one-time, six-month and yearly payment options accurately.
- Add-on quantity, benefit, price, and expiry must be clear.
- Don't advertise automatic renewal, proration, or capabilities that the implementation does not support.
- Payment pending/failure/success states must be explicit.

### 7.11 Super-admin — `src/app/admin`

- Same design system and data-density standards.
- Indigo is reserved for platform-level context, not every action.
- Tables for users, plans, payment records and add-ons follow the shared system.
- Confirm actions with exact tenant/account context.
- Keep server-side access checks as the security boundary. UI role display is never authorization.

### 7.12 Public landing, legal and auth routes

Public marketing can be more expressive than the authenticated workspace, but should share the same brand values, font, colours, button language and product logo.

- Landing page: slate, frost teal, white, cool-mist surfaces; screenshots should show the real product.
- Pricing: consistent plan comparison and clear payment cadence.
- Legal pages: readable typography, plain white/cool-mist reading surface, coherent heading hierarchy.
- Login/register/OTP/forgot password: simple, calm enterprise authentication; consistent field and button styles.
- A split-screen auth layout is optional, not mandatory. Prefer clarity and performance over a large decorative hero. On mobile, always collapse to a focused form.
- Remove or replace unverified ratings, review counts, or testimonials. A polished interface must not create false social proof.

---

## 8. Feedback, loading, empty, and error states

A production-grade system is defined by its non-happy paths as much as its default screens.

### 8.1 Toast notifications

Use one toast library and one visual configuration across the application. The current repository includes multiple toast packages; standardise on the existing `react-hot-toast` usage unless there is a concrete reason to migrate.

Toast rules:

- Success: concise confirmation of what completed.
- Error: explain what failed and what the user can do next, without exposing raw stack traces.
- Warning: use only when an immediate attention state is needed.
- Loading: use for an operation with a real pending state; dismiss/update it when the operation finishes.
- Do not use a toast as the only place to communicate a consequential financial result. Keep the updated record visible.

### 8.2 Loading states

- Skeletons should resemble the final layout and use restrained motion.
- Disable duplicate submissions.
- Avoid spinner-only full-page experiences when partial content can remain visible.
- Show progress for long imports and payment verification.
- Respect reduced-motion preferences.

### 8.3 Empty states

An empty state should answer:

1. What is empty?
2. Why might it be empty?
3. What can the user do next?

Use a small neutral icon, one concise sentence, and one relevant action. Avoid large illustrations that push useful content below the fold.

### 8.4 Error states

- Field-level errors belong next to fields.
- Table-level load failures belong in the table surface with Retry.
- Permission/plan blocks explain the actual reason.
- Network failures should preserve recoverable form input.
- Do not replace a failed API response with fake sample values.

---

## 9. Accessibility, keyboard, and touch requirements

Target WCAG 2.2 AA for the product UI.

- Normal text contrast at least 4.5:1; large text at least 3:1.
- Visible focus ring for all keyboard-operable controls.
- Status must not rely on colour alone.
- Every input has a programmatic label.
- Every icon-only button has an accessible name.
- Dialog has a title and description associated with the dialog element.
- On open, move focus into the dialog according to the action's risk and content.
- Keep focus inside the modal while it is open.
- On close, return focus to the invoking control.
- Escape closes non-submitting, non-critical dialogs. Destructive confirmation and active-submission flows must not close accidentally.
- Touch targets should generally be at least 40px, with 44px preferred for primary mobile actions.
- Tables must have meaningful header associations and avoid hover-only actions.
- Support reduced motion.
- Ensure dialogs fit in a phone viewport and the footer remains reachable.

For destructive dialogs, initial focus should go to a safe control such as Cancel or the least destructive option, not the destructive CTA.

---

## 10. Responsive behaviour

### Desktop (≥ 1024px)

- Fixed collapsible sidebar and sticky topbar.
- Multi-column KPI and summary layout.
- Data-dense tables with sticky headers.
- Right-side drawers for forms and details.
- Large import wizard within the viewport.

### Tablet (640–1023px)

- Sidebar becomes a mobile/tablet drawer.
- Page padding reduces to around 20px.
- KPI grids use two columns where appropriate.
- Table toolbars wrap cleanly.
- Drawers may use up to 90vw width.

### Mobile (< 640px)

- Full-width, touch-friendly navigation drawer.
- One-column page layout.
- KPI cards arranged in a compact grid or list.
- Critical actions remain visible; secondary actions move to a labelled menu.
- Wide tables use a designed compact row/card representation or controlled horizontal scroll with clear affordance.
- Dialogs become near-fullscreen sheets when content is long.
- Sticky footers account for safe-area insets.
- Do not shrink text or controls to preserve desktop density.

---

## 11. Implementation architecture

### 11.1 Source of truth

Use `src/app/globals.css` for global tokens and foundational CSS. Do not add a second parallel theme file with conflicting values.

Suggested CSS variables:

```css
:root {
  /* Surfaces */
  --bg-canvas: #F4F6F9;
  --bg-surface: #FFFFFF;
  --bg-subtle: #F8FAFC;
  --bg-sidebar: #0F172A;
  --bg-sidebar-hover: #1E293B;
  --bg-sidebar-active: #164E63;

  /* Borders */
  --border-default: #E2E8F0;
  --border-strong: #CBD5E1;

  /* Text */
  --text-primary: #0F172A;
  --text-secondary: #475569;
  --text-muted: #94A3B8;

  /* Brand */
  --brand-primary: #0E7490;
  --brand-primary-hover: #155E75;
  --brand-primary-soft: #ECFEFF;
  --brand-primary-border: #A5F3FC;

  /* Super admin */
  --admin-accent: #4338CA;

  /* Semantic status */
  --status-success: #047857;
  --status-success-bg: #ECFDF5;
  --status-success-border: #A7F3D0;
  --status-warning: #B45309;
  --status-warning-bg: #FFFBEB;
  --status-warning-border: #FDE68A;
  --status-danger: #B91C1C;
  --status-danger-bg: #FEF2F2;
  --status-danger-border: #FECACA;
  --status-info: #0369A1;
  --status-info-bg: #F0F9FF;
  --status-info-border: #BAE6FD;

  /* Radius */
  --radius-control: 6px;
  --radius-surface: 8px;
  --radius-dialog: 12px;

  /* Elevation */
  --shadow-surface: 0 1px 2px rgba(15, 23, 42, 0.04);
  --shadow-overlay: 0 20px 50px -12px rgba(15, 23, 42, 0.25);
}
```

Map those variables into the existing CSS class foundations. The current project already defines page wrapper/header, cards, buttons, stat cards, badges, tables, form utilities and sidebar rules. Refine them; do not create duplicate versions with slightly different naming.

### 11.2 Shared component boundaries

Suggested reusable UI components (names may follow existing repository conventions):

| Component | Responsibility |
|---|---|
| Button | Primary, secondary, danger, ghost, loading, disabled |
| Input / Textarea | Label, value, hint, error, disabled, focus |
| Select | Same field geometry and validation |
| Badge | Semantic status variants |
| Card | Standard surface and compact variant |
| PageHeader | Title, description, breadcrumbs, actions |
| DataTable | Header, sorting, selection, row actions, empty/loading states |
| DialogBase | Overlay, focus management, title, description, footer |
| ConfirmDialog | Confirmation and destructive actions |
| TransactionDialog | Financial review and commit |
| SlideOverDrawer | Form or record panel |
| ImportWizardModal | File upload and validation workflow |
| PaywallModal | Plan/feature entitlement message |
| ToastProvider | One global toast style |
| EmptyState | No-data and no-results experiences |
| LoadingState | Skeleton and progress patterns |

Keep components presentational where possible. Business rules, API requests, and data mutations remain in the feature/page layer or existing service/hooks.

### 11.3 Token usage policy

- Do not introduce new one-off hex colours in feature components.
- Do not use arbitrary bright colour utilities for primary actions.
- Do not mix multiple toast libraries in one workflow.
- Do not create a one-off modal shell when a shared archetype applies.
- Do not change domain/API logic as part of a visual-only migration.
- If an existing component has a legitimate domain-specific visual need, add a semantic token or documented variant rather than hardcoding a colour.

### 11.4 Technology constraints

The project is a Next.js/React/TypeScript application using Tailwind CSS, Lucide icons, and existing CSS utilities. Prefer the current stack and avoid a framework replacement.

A dialog primitive from an accessible component library may be adopted if needed, but it should be a deliberate dependency change with keyboard and focus testing. Do not add a large component library simply to change the visual theme.

---

## 12. Migration plan

The theme should be implemented in dependency order, not page-by-page improvisation.

### Phase 0 — Baseline and guardrails

- Confirm the current main branch and clean working tree.
- Record key screenshots at desktop, tablet, and mobile widths.
- Identify existing modal variants, duplicate global shells, toast providers, and table systems.
- Make sure the migration is visual-only unless a separate approved bug fix is required.
- Record current route/role/access behaviour before moving components.

### Phase 1 — Tokens and foundations

Files:
- `src/app/globals.css`
- `src/app/layout.tsx`

Work:
- Add semantic tokens.
- Align body/canvas and sidebar/topbar surfaces.
- Align typography and numeric utility.
- Standardise base controls, focus, badges, buttons, surfaces, and tables.
- Align the browser/PWA theme colours with Arctic Ledger.
- Keep print/PDF styling separately controlled so the app canvas does not leak into invoice output.

Acceptance:
- No conflicting mint/brown/blue theme metadata.
- Tokens have clear, documented roles.
- Existing pages still render with no missing CSS classes or broken layout.

### Phase 2 — Application shell

Files:
- `src/app/components/DashboardNavbar.tsx`
- `src/app/components/AdminNavbar.tsx`
- Dashboard/admin shell wrappers as appropriate.

Work:
- Standardise sidebar and topbar.
- Add/organise navigation groups.
- Include Delivery Requests in discoverable navigation with the existing pending count if supported.
- Preserve manager visibility restrictions.
- Preserve collapsed-state, mobile drawer, profile, subscription and logout behaviour.
- Align admin visual identity with shared shell.

Acceptance:
- No duplicate nav or footer.
- Correct active states on all routes.
- No route is hidden from a role that is currently authorised to use it.
- Mobile drawer opens/closes and navigation remains keyboard accessible.

### Phase 3 — Shared overlay primitives

Create/reuse shared components for:
- ConfirmDialog.
- TransactionDialog.
- SlideOverDrawer.
- ImportWizardModal.
- PaywallModal / PaymentReview.

Migrate high-use examples first:
- Delete product.
- Empty all stock.
- Discard order.
- Revert delivery.
- Settle order and settle debt.
- Billing confirmation.
- Product/customer create-edit.
- Bulk import flows.

Acceptance:
- One visual shell per archetype.
- Existing callbacks and API contracts preserved.
- No duplicate submission.
- Correct loading, failure and success handling.
- Focus and Escape behaviour tested.

### Phase 4 — Operational data surfaces

Prioritise:
1. Products.
2. Stocks and restock.
3. Customers and ledger.
4. Orders.
5. Billing.
6. Sales.

Work:
- Migrate to shared table, filter, badge, form, and page-header patterns.
- Apply tabular numerals.
- Improve empty/loading/error states.
- Keep business calculations and data mutation behaviour unchanged.

Acceptance:
- Tables are consistent across all six modules.
- Financial columns align.
- Numeric data is readable at supported widths.
- Bulk actions remain accessible.

### Phase 5 — Delivery, settings and revenue surfaces

Migrate:
- Delivery requests and partner management.
- Live map and location detail.
- Activity log and sticky notes.
- Profile, manager, bank details, active sessions.
- Subscription, add-ons, payments and upgrade prompts.
- Admin users, subscriptions, payments and add-ons.

Acceptance:
- One status system and one shared shell.
- Admin uses indigo only as a platform marker.
- Subscription and payment copy matches actual business logic.

### Phase 6 — Public site and auth alignment

- Align logo, typography, primary colour, buttons, fields and surface styles.
- Keep public marketing expressive but not visually disconnected from the app.
- Align legal pages and public pricing.
- Ensure mobile auth layouts are form-first.
- Remove unverifiable review/testimonial claims and inaccurate feature statements.

### Phase 7 — Verification and release

- Run lint and production build.
- Test route access for owner/admin, manager and super-admin.
- Test all dialog open/close/submit/failure paths.
- Test stock/order/billing business invariants after visual changes.
- Test desktop, tablet, and mobile.
- Check the invoice PDF and downloadable reports separately.
- Capture before/after screenshots and review visual consistency.

---

## 13. Business logic and product-truth guardrails

This is a visual system, not permission to alter the business contract. Preserve the following rules documented in the current repository guide.

### Inventory and products

- Order/bill creation changes stock through the existing server-side business flow.
- Restock should maintain stock movement history.
- Empty-all-stock remains protected by email OTP.
- Do not invent a batch/expiry/freezer tracking capability if it is not implemented.

### Customer balances

- Credit, debit and totalSales have distinct meanings.
- Settlement affects order history and related balances.
- Never calculate or mutate customer balance solely in the client for presentation convenience.

### Orders and billing

- Delivery state and settlement state are separate.
- Free items/schemes remain distinct from paid items.
- Bill generation and corresponding order creation follow the existing transaction.
- Server-side totals remain authoritative.
- Serial numbers continue to use the existing serial-number service.
- Do not invent HSN/tax-rate support or describe a Bill of Supply as a full GST tax invoice.

### Delivery

- Partner approval and authentication remain enforced by server routes.
- Live location visibility stays tenant- and feature-gated.
- Do not show “live” when the location is stale or unavailable.
- Delivery-state transitions and related logs remain authoritative.

### Subscription and payments

- Plan limits and feature entitlements remain sourced from the canonical plan configuration and subscription guard.
- Payment activation remains verified by the server/webhook flow.
- Do not suggest recurring renewal, proration, cancellation, or automatic reminders unless implemented.
- Never imply an add-on unlocks functionality when it only changes a flag or has no working effect.

### Security and access control

- Hiding a button is not authorization.
- Keep server-side JWT/role validation and tenant scoping.
- Do not expose another tenant's customer, product, order, location, payment, or activity data through client-side visual changes.
- Keep sensitive account, device and OTP values private.

---

## 14. Content and microcopy standards

Use concise, specific operational language.

Prefer:
- “Save product”
- “Update customer”
- “Record payment”
- “Save bill & create order”
- “Restock 12 units”
- “Revert to On the Way”
- “Discard order”
- “Clear all stock quantities”
- “Verify email OTP”
- “View customer ledger”

Avoid:
- “OK”
- “Yes”
- “Proceed” without context
- “Something went wrong” without next steps
- Overly enthusiastic marketing language inside operational workflows
- Unsupported compliance or feature claims

For destructive actions, state:
1. What will change.
2. Which record or records are affected.
3. Whether the action can be undone.
4. Whether an audit reason or verification step is required.

For financial actions, state:
1. Amount being recorded.
2. Amount already received.
3. Remaining amount.
4. Which customer/order/bill is affected.
5. What the system will update after confirmation.

---

## 15. Quality checklist

A release is not complete until these are checked.

### Brand consistency

- [ ] Frost Teal is the only tenant primary action colour.
- [ ] Sidebar uses deep slate throughout the logged-in tenant workspace.
- [ ] Public/auth/admin pages use the same core tokens.
- [ ] Indigo is limited to super-admin identity.
- [ ] Semantic colours retain one meaning across all modules.
- [ ] No random gradients or feature-specific rainbow themes remain.
- [ ] Border radii and shadows use the shared scale.

### Data and financial readability

- [ ] Currency, stock, quantities and counts use tabular numerals.
- [ ] Amounts and quantities align vertically in tables.
- [ ] Financial summaries use the same number formatting.
- [ ] Table density is readable at desktop widths.
- [ ] Mobile table treatment is intentional and usable.
- [ ] Tax and compliance fields are shown only when supported.

### Forms and dialogs

- [ ] Inputs, labels, focus, helper text and error states are consistent.
- [ ] Every dialog uses one of the approved archetypes.
- [ ] Every primary CTA describes the action.
- [ ] Destructive actions explain the impact.
- [ ] Transaction dialogs show the resulting balance/total.
- [ ] OTP-protected actions preserve verification.
- [ ] Import flows show validation results before committing.
- [ ] Dialogs cannot be accidentally double-submitted.
- [ ] Focus is moved into and returned from dialogs correctly.

### Application shell

- [ ] Sidebar active state works on every route.
- [ ] Collapsed navigation has tooltips and accessible names.
- [ ] Mobile drawer opens, closes, and closes after navigation.
- [ ] Topbar does not duplicate full navigation.
- [ ] Role-specific links follow existing permissions.
- [ ] No page renders a duplicate shell.

### Quality and regression

- [ ] Lint passes.
- [ ] Production build passes.
- [ ] Core owner, manager and super-admin routes are checked.
- [ ] Product create/edit/delete still works.
- [ ] Restock, bulk restock and stock history still work.
- [ ] Customer create/edit/import and ledger still work.
- [ ] Order settlement, debt, discard and delivery reversion still work.
- [ ] Bill creation still calculates and persists correctly.
- [ ] PDF output remains readable and printable.
- [ ] Subscription and Razorpay flows still use server-verified outcomes.
- [ ] Live map and stale-location states are accurate.
- [ ] Desktop, tablet and mobile screenshots are reviewed.

---

## 16. Definition of done

Arctic Ledger is complete when a user can move between Products, Stocks, Customers, Orders, Billing, Sales, Delivery, Profile, Subscription, and Super-admin without encountering a different visual language.

A user should always recognise:

- Where they are.
- Which business record they are handling.
- What the current status means.
- Which action is primary.
- What a confirmation will change.
- Whether a financial or stock operation succeeded.

The objective is not to make every screen look identical. The objective is to make every screen feel like it belongs to the same dependable operations product.

**Final design decision: Arctic Ledger · Frost Teal Edition.**