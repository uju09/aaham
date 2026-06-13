UI Registry

Living document.

Updated after every component is built.

Read this file before building any new component.

The goal of this file is to ensure UI consistency across the entire AAVAM application.

No component should be implemented without first checking this registry.

⸻

Source Of Truth

The primary source of truth for all UI implementation is:

Provided HTML Design Files

The UI Registry exists to document implementation patterns derived from those HTML files.

⸻

Critical Rule

The provided HTML files are the design authority.

The AI must:

* Match the supplied design exactly.
* Reuse existing patterns whenever possible.
* Never redesign components.
* Never invent visual patterns.
* Never introduce a new design language.

⸻

Component Workflow

Before building any component:

1. Check provided HTML design.
2. Check this registry.
3. Check if a similar component already exists.
4. Reuse the existing implementation pattern.

If no similar component exists:

1. Build component from provided HTML.
2. Add component to this registry.
3. Document:
    * Component Name
    * File Path
    * Purpose
    * Variants
    * Reusable Patterns

⸻

Component Naming Convention

Component files:

PascalCase.tsx

Examples:

RetailerTable.tsx
PowerBuyCard.tsx
ShopDetails.tsx
UnionStatsCard.tsx

⸻

Layout Components

Sidebar

Status:

Not Built

Path:

components/layout/Sidebar.tsx

Purpose:

* Main application navigation
* Role-aware navigation

Variants:

* Union Sidebar
* Retailer Sidebar

⸻

Header

Status:

Not Built

Path:

components/layout/Header.tsx

Purpose:

* Global navigation
* User information
* Notification center
* Language switcher

⸻

Mobile Bottom Navigation

Status:

Not Built

Path:

components/layout/MobileNavigation.tsx

Purpose:

Customer App Navigation

Items:

* Home
* Shops
* Orders
* Profile

⸻

Language Switcher

Status:

Not Built

Path:

components/layout/LanguageSwitcher.tsx

Purpose:

* English ↔ Hindi ↔ Telugu

⸻

Union Dashboard Components

KPI Cards

Status:

Not Built

Path:

components/union-dashboard/KPICards.tsx

Purpose:

Display:

* Total Retailers
* Total Shops
* Active Pools
* Orders Today

⸻

Pending Approvals Widget

Status:

Not Built

Path:

components/union-dashboard/PendingApprovals.tsx

Purpose:

Display retailers awaiting approval.

⸻

Power Buy Overview

Status:

Not Built

Path:

components/union-dashboard/PowerBuyOverview.tsx

Purpose:

Display:

* Active Pools
* Participation
* Pool Success Rate

⸻

Retailer Activity Widget

Status:

Not Built

Path:

components/union-dashboard/RetailerActivity.tsx

Purpose:

Display recent retailer activity.

⸻

Analytics Summary

Status:

Not Built

Path:

components/union-dashboard/AnalyticsSummary.tsx

Purpose:

Quick analytics overview.

⸻

Retailer Components

Retailer Table

Status:

Not Built

Path:

components/retailers/RetailerTable.tsx

Purpose:

Retailer listing.

Features:

* Search
* Filtering
* Sorting
* Pagination

⸻

Retailer Form

Status:

Not Built

Path:

components/retailers/RetailerForm.tsx

Purpose:

Create and edit retailer records.

⸻

Retailer Details

Status:

Not Built

Path:

components/retailers/RetailerDetails.tsx

Purpose:

Retailer profile view.

⸻

Shop Components

Shop Table

Status:

Not Built

Path:

components/shops/ShopTable.tsx

Purpose:

Shop listing.

⸻

Shop Form

Status:

Not Built

Path:

components/shops/ShopForm.tsx

Purpose:

Create and edit shops.

⸻

Shop Details

Status:

Not Built

Path:

components/shops/ShopDetails.tsx

Purpose:

Display:

* Shop Information
* Locality Information
* Owner Information
* Approval Status

⸻

Product Components

Product Table

Status:

Not Built

Path:

components/products/ProductTable.tsx

Purpose:

Product listing.

⸻

Product Form

Status:

Not Built

Path:

components/products/ProductForm.tsx

Purpose:

Create and edit products.

⸻

Inventory Widget

Status:

Not Built

Path:

components/products/InventoryWidget.tsx

Purpose:

Inventory overview.

⸻

Retailer Dashboard Components

Retailer Dashboard

Status:

Not Built

Path:

components/retailer-dashboard/RetailerDashboard.tsx

Purpose:

Retailer overview page.

⸻

Orders Summary

Status:

Not Built

Path:

components/retailer-dashboard/OrdersSummary.tsx

Purpose:

Order statistics.

⸻

Inventory Alerts

Status:

Not Built

Path:

components/retailer-dashboard/InventoryAlerts.tsx

Purpose:

Low stock monitoring.

⸻

Power Buy Status

Status:

Not Built

Path:

components/retailer-dashboard/PowerBuyStatus.tsx

Purpose:

Display retailer pool participation.

⸻

Order Components

Order Table

Status:

Not Built

Path:

components/orders/OrderTable.tsx

Purpose:

Order listing.

⸻

Order Details

Status:

Not Built

Path:

components/orders/OrderDetails.tsx

Purpose:

Complete order information.

⸻

Order Filters

Status:

Not Built

Path:

components/orders/OrderFilters.tsx

Purpose:

Filtering and searching orders.

⸻

Power Buy Components

Pool Table

Status:

Not Built

Path:

components/power-buy/PoolTable.tsx

Purpose:

Pool listing.

⸻

Pool Form

Status:

Not Built

Path:

components/power-buy/PoolForm.tsx

Purpose:

Create Power Buy pools.

⸻

Pool Details

Status:

Not Built

Path:

components/power-buy/PoolDetails.tsx

Purpose:

Display:

* Pool Information
* Participants
* Progress
* Deadlines

⸻

Pool Progress Tracker

Status:

Not Built

Path:

components/power-buy/PoolProgressTracker.tsx

Purpose:

Visualize pool completion percentage.

⸻

Smart Node Components

Smart Node Allocation View

Status:

Not Built

Path:

components/smart-node/AllocationView.tsx

Purpose:

Display allocation decisions.

⸻

Fulfillment Summary

Status:

Not Built

Path:

components/smart-node/FulfillmentSummary.tsx

Purpose:

Display fulfillment metrics.

⸻

Customer App Components

Customer Home

Status:

Not Built

Path:

components/customer-app/Home.tsx

Purpose:

Customer landing page.

⸻

Shop Listing

Status:

Not Built

Path:

components/customer-app/ShopListing.tsx

Purpose:

Nearby shops.

⸻

Product Listing

Status:

Not Built

Path:

components/customer-app/ProductListing.tsx

Purpose:

Browse products.

⸻

Cart

Status:

Not Built

Path:

components/customer-app/Cart.tsx

Purpose:

Shopping cart.

⸻

Order History

Status:

Not Built

Path:

components/customer-app/OrderHistory.tsx

Purpose:

Customer order history.

⸻

Notification Components

Notification Drawer

Status:

Not Built

Path:

components/notifications/NotificationDrawer.tsx

Purpose:

Quick notification access.

⸻

Notification Center

Status:

Not Built

Path:

components/notifications/NotificationCenter.tsx

Purpose:

Full notification history.

⸻

Shared Patterns

Data Tables

Used By:

* Retailers
* Shops
* Products
* Orders
* Pools

Requirements:

* Search
* Filters
* Sorting
* Pagination
* Empty State
* Loading State

⸻

Forms

Used By:

* Retailer Forms
* Shop Forms
* Product Forms
* Pool Forms
* Login Forms

Requirements:

* React Hook Form
* Zod Validation
* Consistent Error Handling
* Consistent Spacing
* Consistent Labels

⸻

Dialogs

Used By:

* Approval Confirmation
* Deletion Confirmation
* Pool Closure Confirmation

Requirements:

* shadcn Dialog
* Consistent Footer Actions

⸻

Cards

Used By:

* Dashboard KPIs
* Power Buy Cards
* Product Cards
* Shop Cards

Requirements:

* Rounded Corners
* Soft Shadows
* Consistent Padding
* Theme Tokens Only

⸻

UI Status Summary

Total Components: 34
Built: 0
Pending: 34
Progress: 0%

⸻

Rules

These rules must never be violated.

* Provided HTML files are the UI source of truth.
* UI must match provided HTML exactly.
* AI must never invent UI.
* Missing UI requires design clarification.
* Existing component patterns must be reused.
* New patterns must be documented here.
* Every completed component updates this file.
* All components must support localization.
* English, Hindi and Telugu rendering must be verified.
* UI consistency is more important than implementation convenience.
* All components must be mobile-first.
* All components must support PWA usage.
* All colors must come from ui-tokens.md.
* Union Dashboard is the primary design surface.

Based on the WPMS `ui-registry.md` structure, adapted for AAVAM's Union Dashboard, Retailer Dashboard, Customer App, Power Buy, Smart Node, and multilingual support.