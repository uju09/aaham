Library Docs

Project-specific usage patterns for every third-party library used in AAVAM.

This document defines how libraries are used in this project.

Read the relevant section before implementing any feature that touches these libraries.

⸻

Before Using Any Library

Before implementing a feature that uses a third-party library:

1. Check AGENTS.md.
2. Check architecture.md.
3. Check code-standards.md.
4. Check official documentation.
5. Check this file for project-specific rules.

Order of authority:

AGENTS.md
    ↓
Architecture.md
    ↓
Code Standards
    ↓
Official Documentation
    ↓
This File
    ↓
General Training Knowledge

Never rely solely on training knowledge.

Library APIs change frequently.

⸻

Next.js 15

Official Docs:

https://nextjs.org/docs

⸻

Purpose

Primary application framework.

⸻

Usage

This project uses:

* App Router
* Server Components
* Server Actions
* Route Handlers
* Dynamic Rendering
* Middleware
* Progressive Web App

⸻

Rules

* No Pages Router
* No inline Server Actions
* No API business logic
* Data fetching in Server Components
* Mutations in Server Actions
* Route Handlers only for external integrations

⸻

Allowed

app/
actions/
middleware.ts

⸻

Forbidden

pages/
getServerSideProps()
getStaticProps()

⸻

InsForge

Official Docs:

https://insforge.dev

⸻

Purpose

InsForge is the project’s backend platform.

Responsibilities:

* Authentication
* Database
* Storage
* Functions
* Realtime
* Access Control

⸻

Rules

* All database operations use InsForge
* No custom backend server
* No Prisma
* No Drizzle
* No Supabase
* No MongoDB clients
* No PostgreSQL clients

⸻

Authentication

Union Admin

Email + Password

⸻

Retailer

Phone OTP

⸻

Customer

Phone OTP

⸻

Database Access

All database operations go through:

lib/insforge.ts

Never access InsForge directly from UI components.

⸻

Data Ownership

Customer

Can only access:

Own Orders
Own Profile
Own Notifications

⸻

Retailer

Can only access:

Own Shop
Own Products
Own Orders
Own Pool Participation

⸻

Union Admin

Full access within union scope.

⸻

Tailwind CSS

Official Docs:

https://tailwindcss.com/docs

⸻

Purpose

Primary styling solution.

⸻

Rules

* Utility classes only
* No inline styles
* No CSS modules
* No styled-components
* No emotion

⸻

Good

className="flex items-center gap-2"

⸻

Bad

style={{ display: "flex" }}

⸻

shadcn/ui

Official Docs:

https://ui.shadcn.com

⸻

Purpose

Primary component library.

⸻

Rules

Use shadcn first.

Before installing a package ask:

1. Does shadcn already provide this?
2. Does Radix already provide this?

If yes:

Do not install another package.

⸻

Preferred Components

* Button
* Card
* Dialog
* Sheet
* Table
* DropdownMenu
* Tabs
* Form
* Select
* AlertDialog
* Tooltip
* Drawer
* Command

⸻

React Hook Form

Official Docs:

https://react-hook-form.com

⸻

Purpose

Form state management.

⸻

Usage

All forms must use:

react-hook-form

Combined with:

zod

⸻

Required Forms

* Login
* Retailer Registration
* Shop Registration
* Product Creation
* Product Edit
* Power Buy Creation
* Profile Update

⸻

Zod

Official Docs:

https://zod.dev

⸻

Purpose

Validation layer.

⸻

Rules

Every form must have:

* Zod Schema
* Shared Validation
* Typed Inference

⸻

Example

const retailerSchema = z.object({
  name: z.string(),
  phone: z.string(),
});

⸻

TanStack Query

Official Docs:

https://tanstack.com/query

⸻

Purpose

Server state management.

⸻

Usage

Use for:

* Retailer Lists
* Shop Lists
* Product Lists
* Order Lists
* Dashboard Statistics
* Power Buy Pools

⸻

Rules

Do not duplicate server state with React state.

Bad:

const [products, setProducts] = useState([]);

Good:

useQuery(...)

⸻

next-intl

Official Docs:

https://next-intl.dev

⸻

Purpose

Localization.

⸻

Supported Languages

English
Hindi
Telugu

⸻

Translation Files

messages/en.json
messages/hi.json
messages/te.json

⸻

Rules

No hardcoded UI text.

Bad:

<Button>Add Product</Button>

Good:

<Button>{t("product.add")}</Button>

⸻

Leaflet

Official Docs:

https://leafletjs.com

⸻

Purpose

Maps and locality visualization.

⸻

Usage

Used for:

* Shop Locations
* Locality Management
* Retailer Locations

⸻

Rules

Use OpenStreetMap.

No Google Maps dependency in MVP.

⸻

Lucide React

Official Docs:

https://lucide.dev

⸻

Purpose

Icons.

⸻

Rules

Use Lucide icons only.

Do not install:

* Heroicons
* FontAwesome
* Material Icons

⸻

date-fns

Official Docs:

https://date-fns.org

⸻

Purpose

Date handling.

⸻

Usage

Use for:

* Order Dates
* Pool Deadlines
* Dashboard Metrics
* Analytics

⸻

Forbidden

new Date().toLocaleString()

Use date-fns helpers.

⸻

Sonner

Official Docs:

https://sonner.emilkowal.ski

⸻

Purpose

Toast notifications.

⸻

Usage

Success:

toast.success("Product created successfully");

Error:

toast.error("Failed to create product");

⸻

Recharts

Official Docs:

https://recharts.org

⸻

Purpose

Dashboard charts.

⸻

Usage

Union Dashboard:

* Retailer Growth
* Orders Trend
* Power Buy Participation
* Pool Success Rate

Retailer Dashboard:

* Orders
* Revenue
* Inventory Trends

⸻

Rules

* Keep charts simple
* No 3D charts
* No excessive animations

⸻

PWA

Official Docs:

https://nextjs.org/docs/app/building-your-application/configuring/progressive-web-apps

⸻

Purpose

Installable mobile-first application.

⸻

Usage

Features:

* Install Prompt
* Offline Assets
* Service Worker
* App Manifest

⸻

Rules

* Must remain installable
* Must work on Android
* Must support home screen installation
* No feature may break PWA support

⸻

Smart Node

Purpose:

Shop allocation engine.

⸻

Usage

Used for:

* Nearby Shop Discovery
* Fulfillment Optimization
* Lowest Cost Selection

⸻

Rules

Smart Node logic must live only in:

services/smart-node/

Never implement Smart Node logic inside UI components.

⸻

Power Buy

Purpose:

Collective procurement engine.

⸻

Usage

Used for:

* Pool Creation
* Pool Participation
* Threshold Detection
* Pool Completion

⸻

Rules

Power Buy logic must live only in:

services/power-buy/

Threshold calculations must never be duplicated.

⸻

Notifications

Purpose:

In-App Notifications.

⸻

Usage

Events:

* Shop Approved
* Shop Rejected
* Order Created
* Order Accepted
* Pool Created
* Pool Joined
* Pool Half Filled
* Pool Closed

⸻

Rules

* Notifications are in-app only
* Failures must be logged
* Notifications must not block business operations

⸻

Environment Variables

All variables live in:

.env.local

⸻

Required

NEXT_PUBLIC_INSFORGE_URL
NEXT_PUBLIC_INSFORGE_ANON_KEY
INSFORGE_SERVICE_KEY
NEXT_PUBLIC_DEFAULT_LANGUAGE
POSTHOG_KEY

⸻

Approved Dependencies

Only approved dependencies may be installed.

⸻

Core

next
react
react-dom
typescript

⸻

UI

tailwindcss
shadcn/ui
lucide-react
sonner

⸻

Forms

react-hook-form
zod

⸻

Backend

@insforge/sdk

⸻

State

@tanstack/react-query

⸻

Localization

next-intl

⸻

Maps

leaflet
react-leaflet

⸻

Charts

recharts

⸻

Dates

date-fns

⸻

Dependency Rule

Before adding a dependency:

1. Can Next.js do it?
2. Can React do it?
3. Can InsForge do it?
4. Can shadcn/ui do it?
5. Can an existing dependency do it?

If yes:

Do not install another package.

⸻

Invariants

These rules must never be violated.

* All backend operations use InsForge.
* No custom backend server.
* No direct database access from components.
* Smart Node logic is centralized.
* Power Buy logic is centralized.
* Notifications are in-app only.
* Every retailer belongs to a union.
* Every shop belongs to a locality.
* Customers can only access their own data.
* Retailers can only access their own shops.
* English, Hindi and Telugu translations come from translation files.
* UI must match provided HTML exactly.
* AI must never invent UI.
* Missing UI requires design clarification.
* No unapproved dependencies.
* Project scope is controlled by build-plan.md.
* Architecture is controlled by architecture.md.
* Code quality is controlled by code-standards.md.
* AAVAM must remain a PWA.