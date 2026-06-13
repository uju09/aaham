# AAVAM Build Plan

## Core Principle

Full page UI built with mock data first — verified visually before any logic is written.

Then functionality is built and wired to the UI step by step.

Every feature must be visible and testable before moving to the next phase.

No invisible backend phases.
No backend-first development.
No feature may proceed to logic implementation before its UI is completed and approved.

---

# Critical Requirement — UI Fidelity

The provided HTML files are the single source of truth for the application's UI.

## Rules

- Implement the HTML design exactly.
- Do not redesign screens.
- Do not alter layouts.
- Do not change spacing.
- Do not change typography.
- Do not change colors.
- Do not replace components.
- Do not introduce additional UI patterns.
- Do not add pages not present in the provided design.

## Allowed Changes

- Convert HTML into React components
- Add responsiveness
- Add accessibility improvements
- Connect UI to data
- Add loading states
- Add error states

---

# Phase 1 — Foundation

## 01 Project Setup
### Logic
- Next.js 15
- TypeScript Strict
- Tailwind CSS
- shadcn/ui
- ESLint
- Prettier
- Railway Setup
- PWA Setup

## 02 InsForge Setup
### Logic
- Auth
- Database
- Storage
- Functions
- Realtime
- Environment Variables

## 03 Authentication UI
### UI
- Union Admin Login
- Retailer Login
- Customer Login
- Language Selector

## 04 Authentication Logic
### Logic
- Union Admin Auth
- Retailer Auth
- Customer Auth
- Session Management
- Route Protection

## 05 Database Schema
### Collections
- users
- unions
- localities
- shops
- products
- orders
- order_items
- power_buy_pools
- pool_participants
- notifications
- audit_logs

---

# Phase 2 — Union Dashboard

## 06 Union Dashboard UI
- KPI Cards
- Retailer Summary
- Pool Summary
- Orders Summary
- Recent Activity

## 07 Union Dashboard Logic
- Retailer Metrics
- Pool Metrics
- Order Metrics
- Dashboard Analytics

---

# Phase 3 — Locality Management

## 08 Locality UI
- List
- Add
- Edit
- Search

## 09 Locality Logic
- Create
- Update
- Delete
- Search

---

# Phase 4 — Retailer Management

## 10 Retailer UI
- Retailer List
- Retailer Details
- Approval Queue

## 11 Retailer Logic
- Approve
- Reject
- Suspend
- Search

---

# Phase 5 — Shop Management

## 12 Shop UI
- Shop List
- Shop Details
- Add Shop
- Edit Shop

## 13 Shop Logic
- Create
- Update
- Suspend
- Search

---

# Phase 6 — Product & Inventory

## 14 Product UI
- Product List
- Product Form
- Inventory View

## 15 Product Logic
- Create Product
- Update Product
- Delete Product
- Inventory Updates

---

# Phase 7 — Retailer Dashboard

## 16 Retailer Dashboard UI
- Orders
- Inventory
- Power Buy
- Statistics

## 17 Retailer Dashboard Logic
- Metrics
- Inventory Alerts
- Order Statistics

---

# Phase 8 — Customer Ordering

## 18 Customer App UI
- Home
- Shops
- Products
- Cart
- Orders
- Profile

## 19 Customer Ordering Logic
- Browse
- Cart
- Checkout
- Order Creation

---

# Phase 9 — Order Management

## 20 Order UI
- Order List
- Order Details
- Status Tracking

## 21 Order Logic
- Create
- Accept
- Reject
- Update Status

---

# Phase 10 — Power Buy

## 22 Power Buy UI
- Pool Listing
- Pool Details
- Join Pool
- Create Pool

## 23 Power Buy Logic
- Pool Creation
- Participation
- Threshold Detection
- Pool Closure

---

# Phase 11 — Smart Node Lite

## 24 Smart Node UI
- Allocation View
- Fulfillment View

## 25 Smart Node Logic
- Nearby Shop Selection
- Cheapest Shop Selection
- Fulfillment Assignment

---

# Phase 12 — Notifications

## 26 Notification UI
- Notification Center
- Notification Drawer

## 27 Notification Logic
- Shop Approved
- Order Created
- Order Accepted
- Pool Created
- Pool Closed

---

# Phase 13 — Analytics

## 28 Analytics UI
- Retailer Analytics
- Orders Analytics
- Pool Analytics

## 29 Analytics Logic
- Reports
- KPIs
- Aggregations

---

# Phase 14 — Localization

## 30 Internationalization Setup
Languages:
- English
- Hindi
- Telugu

## 31 Localization Implementation
- Navigation
- Forms
- Tables
- Dashboards

---

# Phase 15 — Security & Auditing

## 32 RBAC
Roles:
- UNION_ADMIN
- RETAILER
- CUSTOMER

## 33 Audit Logging
Events:
- Retailer Approval
- Pool Creation
- Order Creation
- Shop Updates

---

# Phase 16 — PWA

## 34 PWA UI
- Install Prompt
- Offline Page
- Splash Screen

## 35 PWA Logic
- Manifest
- Service Worker
- Offline Assets

---

# Phase 17 — QA & Deployment

## 36 End To End Testing
- Union Admin Flow
- Retailer Flow
- Customer Flow
- Power Buy Flow

## 37 Production Deployment
Frontend:
- Railway

Backend:
- InsForge

Verification:
- Auth
- Database
- Power Buy
- Notifications
- Localization
- PWA

---

# Milestones

## Milestone 1 — Foundation Complete
- Project Setup
- InsForge Setup
- Authentication
- Database

## Milestone 2 — Union Operations Ready
- Union Dashboard
- Retailers
- Shops
- Products

## Milestone 3 — Commerce Ready
- Customer App
- Orders
- Retailer Dashboard

## Milestone 4 — Power Buy Ready
- Power Buy
- Smart Node Lite
- Notifications

## Milestone 5 — Production Ready
- Analytics
- Localization
- Security
- PWA
- Deployment

---

# Feature Count

| Phase | Features |
|---------|---------:|
| Foundation | 5 |
| Union Dashboard | 2 |
| Locality Management | 2 |
| Retailer Management | 2 |
| Shop Management | 2 |
| Product & Inventory | 2 |
| Retailer Dashboard | 2 |
| Customer Ordering | 2 |
| Order Management | 2 |
| Power Buy | 2 |
| Smart Node Lite | 2 |
| Notifications | 2 |
| Analytics | 2 |
| Localization | 2 |
| Security & Auditing | 2 |
| PWA | 2 |
| QA & Deployment | 2 |
| Total | 37 Features |
