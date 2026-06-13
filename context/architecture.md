AAVAM Architecture

Version: 1.0

⸻

Overview

AAVAM is a Union-First Hyperlocal Commerce Platform designed to empower Kirana Stores through collective purchasing, union governance, retailer digitization, and hyperlocal customer commerce.

The platform enables:

* Union Management
* Retailer Onboarding
* Shop Verification
* Locality Management
* Product Management
* Customer Ordering
* Power Buy Collective Procurement
* Union Analytics
* In-App Notifications

The system supports:

* English
* Hindi
* Telugu

The application is designed as a Progressive Web App (PWA) and follows SOLID principles, Domain Driven Design (DDD), and an AI-first development workflow.

⸻

Core Objectives

Union Digitization

Replace fragmented spreadsheets, WhatsApp groups, and manual processes with a centralized platform.

⸻

Retailer Empowerment

Provide retailers with:

* Product Management
* Inventory Management
* Order Management
* Power Buy Participation

⸻

Customer Commerce

Allow customers to:

* Discover nearby shops
* Browse products
* Place orders
* Track orders

⸻

Power Buy

Enable collective procurement where multiple retailers combine demand to negotiate better pricing.

⸻

Analytics

Provide unions with:

* Retailer Activity
* Order Analytics
* Pool Performance
* Locality Insights

⸻

Technology Stack

Layer	Tool	Purpose
Framework	Next.js 15 (App Router)	Frontend Framework
Backend Platform	InsForge	Database, Auth, Functions, Storage, Realtime
Language	TypeScript Strict	Entire Codebase
Styling	Tailwind CSS + shadcn/ui	Design System
Forms	React Hook Form + Zod	Validation
State Management	TanStack Query	Server State
Maps	Leaflet + OpenStreetMap	Location Services
Localization	next-intl	Internationalization
Analytics	PostHog (Optional)	Product Analytics
PWA	next-pwa	Installable Application
Frontend Deployment	Railway	Frontend Hosting
Backend Deployment	InsForge Deployment	Backend Infrastructure

⸻

Supported Languages

Supported Languages:

* English (en)
* Hindi (hi)
* Telugu (te)

Localization Files:

messages/
├── en.json
├── hi.json
└── te.json

Rules:

* No hardcoded UI text.
* Every visible string must be translated.
* English is the fallback language.
* Language preference stored per user.

⸻

Progressive Web App

AAVAM must function as a Progressive Web App.

Requirements

Installable

Users must be able to:

* Add To Home Screen
* Launch Like Native App
* Use Fullscreen Mode

Offline Support

Cached:

* Static Assets
* Icons
* Translation Files

Not Cached:

* Orders
* Power Buy Pools
* User Data
* Inventory Data

Mobile First

Primary Design Target:

360px+

⸻

Design System

The UI design follows the provided Blinkit-inspired design language.

Typography

Primary Font:

Manrope

Fallback:

sans-serif

⸻

Primary Colors

Primary Green:

#0C831F

Primary Light:

#E6F3E9

Secondary Yellow:

#FFC200

Danger:

#DC2626

Background:

#F9FAFB

Foreground:

#111827

⸻

Design Principles

* Mobile First
* Touch Friendly
* Rounded Components
* Soft Shadows
* High Readability
* High Whitespace

⸻

Folder Structure

src/

├── app/
│
├── actions/
│
├── domain/
│   ├── union/
│   ├── shop/
│   ├── retailer/
│   ├── customer/
│   ├── order/
│   ├── power-buy/
│   └── notification/
│
├── services/
│
├── repositories/
│
├── components/
│
├── hooks/
│
├── lib/
│
├── messages/
│
├── types/
│
└── public/

⸻

System Boundaries

Folder	Owns
app/	Routes and page composition
actions/	Server Actions only
domain/	Core business entities
services/	Business logic
repositories/	Data access
components/	UI rendering
hooks/	Shared React hooks
lib/	Utilities
messages/	Localization

⸻

Architecture Style

The system follows:

* SOLID Principles
* Domain Driven Design
* Repository Pattern
* Service Layer Pattern
* Server Action Pattern

Architecture Flow:

UI
↓
Server Actions
↓
Services
↓
Repositories
↓
InsForge

No layer skipping is allowed.

⸻

Backend Architecture

InsForge is responsible for:

* Authentication
* Database
* Storage
* Functions
* Realtime
* Access Control

The Next.js application acts as:

* Presentation Layer
* Application Layer

No custom backend server exists.

All persistence must go through InsForge.

⸻

Authentication Architecture

Union Admin

Email + Password

↓

InsForge Auth

↓

Role = UNION_ADMIN

↓

Union Dashboard

⸻

Retailer

Phone OTP

↓

InsForge Auth

↓

Role = RETAILER

↓

Retailer Dashboard

⸻

Customer

Phone OTP

↓

InsForge Auth

↓

Role = CUSTOMER

↓

Customer Application

⸻

Role Based Access Control

UNION_ADMIN

Allowed:

* Approve Shops
* Suspend Shops
* Manage Retailers
* Manage Localities
* Create Power Buy Pools
* Close Power Buy Pools
* View Analytics
* View Orders

RETAILER

Allowed:

* Manage Products
* Manage Inventory
* Accept Orders
* Reject Orders
* Join Power Buy Pools
* Update Profile

CUSTOMER

Allowed:

* Browse Shops
* Browse Products
* Place Orders
* View Orders
* Manage Profile

⸻

Core Domains

Union Domain

Responsibilities:

* Union Governance
* Shop Verification
* Locality Management
* Retailer Management

⸻

Shop Domain

Responsibilities:

* Shop Management
* Product Management
* Inventory Management

⸻

Order Domain

Responsibilities:

* Cart
* Checkout
* Order Lifecycle

⸻

Power Buy Domain

Responsibilities:

* Pool Creation
* Participation
* Threshold Monitoring
* Pool Completion

⸻

Notification Domain

Responsibilities:

* In-App Notifications
* Event Publishing
* Notification Delivery

⸻

Notifications

AAVAM MVP uses:

In-App Notifications Only

Supported Events:

* Shop Approved
* Shop Rejected
* Order Received
* Order Accepted
* Pool Created
* Pool Joined
* Pool Reached 50%
* Pool Closed

No WhatsApp Integration.

No SMS Integration.

No Email Integration.

⸻

Invariants

The following rules must never be violated:

* Components never access InsForge directly.
* Components never contain business logic.
* Components never contain permission logic.
* All mutations go through Server Actions.
* All database access goes through repositories.
* Every retailer belongs to a union.
* Every shop belongs to a locality.
* Every visible string is localized.
* Power Buy calculations are centralized.
* Notifications are generated centrally.
* All code follows SOLID principles.
* Frontend deploys to Railway.
* Backend deploys to InsForge.
* No custom backend server exists.
* AAVAM is a PWA.
* Supported languages are English, Hindi and Telugu.
* Union Dashboard is the primary product surface.