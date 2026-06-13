UI Rules

Concise rules for building AAVAM.

The provided HTML design files are the source of truth for all visual decisions.

These rules define the most important constraints required to maintain visual consistency throughout the application.

⸻

Source Of Truth

The provided HTML files are the design authority.

Before building any page:

1. Review the supplied HTML.
2. Match the design exactly.
3. Reuse existing patterns.
4. Never redesign.

⸻

Critical Rule

The AI must never invent UI.

If a required screen is missing from the provided HTML:

STOP.

Request the missing design.

Do not create new layouts.

Do not make assumptions.

⸻

Font

Use the exact font specified by the provided HTML design.

Primary Font:

Manrope

Apply globally through Next.js fonts.

Do not use multiple primary fonts.

⸻

Layout

Layout structure must follow the provided HTML design exactly.

General expectations:

* Consistent spacing
* Consistent alignment
* Consistent section hierarchy
* Responsive behavior without altering design
* Mobile-first implementation

⸻

Navigation

The navigation structure is determined by the provided HTML design.

⸻

Union Dashboard

Expected Modules:

Dashboard
Retailers
Shops
Localities
Power Buy
Analytics
Settings

⸻

Retailer Dashboard

Expected Modules:

Dashboard
Products
Inventory
Orders
Power Buy
Profile
Settings

⸻

Customer App

Expected Modules:

Home
Shops
Orders
Profile
Cart

Bottom navigation should be used on mobile.

Do not introduce additional navigation items.

⸻

Cards

All dashboard widgets and content sections should follow the same card pattern defined by the provided design.

Requirements:

* Consistent border radius
* Consistent spacing
* Consistent shadows
* Consistent header structure

Never create multiple card styles unless present in the design.

⸻

Typography

Typography must match the supplied HTML.

Hierarchy:

Page Title

Used for:

* Dashboard Titles
* Module Titles
* Analytics Pages

⸻

Section Title

Used for:

* Card Headers
* Table Headers
* Form Sections

⸻

Body Text

Used for:

* Tables
* Forms
* Product Information
* Retailer Information

⸻

Secondary Text

Used for:

* Metadata
* Timestamps
* Pool Deadlines
* Helper Text

⸻

Colors

Colors must come from ui-tokens.md.

Approved Colors:

Primary Green      #0C831F
Primary Light      #E6F3E9
Secondary Yellow   #FFC200
Danger             #DC2626
Background         #F9FAFB
Foreground         #111827

Rules:

* Do not invent colors.
* Do not replace colors.
* Do not introduce gradients.
* Do not introduce dark mode in MVP.

⸻

Buttons

Button styles must match the supplied design.

⸻

Primary Button

Used for:

* Save
* Create
* Approve
* Join Pool
* Place Order

⸻

Secondary Button

Used for:

* Cancel
* Back
* View Details

⸻

Destructive Button

Used for:

* Delete
* Reject
* Suspend

⸻

Forms

All forms must use consistent structure.

Required forms:

* Login
* Retailer Registration
* Shop Registration
* Product Form
* Power Buy Form
* Profile Form

Requirements:

* Label
* Input
* Validation Message
* Helper Text (if required)

Consistent spacing across all forms.

⸻

Tables

Tables are used extensively throughout the application.

Used by:

* Retailers
* Shops
* Products
* Orders
* Power Buy Pools

Requirements:

* Search
* Filters
* Pagination
* Loading State
* Empty State

All table implementations must share the same visual structure.

⸻

Retailer Table

Columns:

Retailer Name
Shop Name
Locality
Status
Phone
Actions

⸻

Shop Table

Columns:

Shop Name
Owner
Locality
Status
Created Date
Actions

⸻

Product Table

Columns:

Product Name
Category
Price
Stock
Status
Actions

⸻

Order Table

Columns:

Order Number
Customer
Retailer
Amount
Status
Date
Actions

⸻

Power Buy Table

Columns:

Pool Name
Product
Target Quantity
Current Quantity
Deadline
Status
Actions

⸻

Dashboard Widgets

Union Dashboard

Display:

Total Retailers
Approved Retailers
Total Shops
Orders Today
Orders This Month
Active Pools
Pool Success Rate

All widgets follow a common design pattern.

⸻

Retailer Dashboard

Display:

Orders Today
Revenue
Inventory Alerts
Active Pools
Products Count

⸻

Customer Home

Display:

Nearby Shops
Popular Products
Recent Orders
Power Buy Offers

⸻

Search And Filters

Every list page must include:

* Search
* Filters
* Clear Filters

⸻

Retailers

Filters:

* Locality
* Approval Status

⸻

Shops

Filters:

* Locality
* Status

⸻

Orders

Filters:

* Status
* Date Range

⸻

Power Buy Pools

Filters:

* Product
* Status
* Deadline

⸻

Empty States

Every data-driven screen must have an empty state.

Examples:

⸻

Retailers

No retailers found.

⸻

Shops

No shops found.

⸻

Orders

No orders available.

⸻

Power Buy

No active pools.

Requirements:

* Short message
* Optional illustration
* Action button if appropriate

⸻

Loading States

Every async page must have:

* Skeleton Loader
    OR
* Loading Placeholder

Never display blank screens while loading.

⸻

Error States

Never display raw backend errors.

Bad:

Database constraint violation

Good:

Unable to save retailer. Please try again.

⸻

Power Buy UI

Pool Detail Page must display:

Pool Name
Target Quantity
Current Quantity
Progress %
Deadline
Participants
Lead Shop
Status

Requirements:

* Mobile Friendly
* Progress Visualization
* Real-time Updates

⸻

Smart Node UI

Allocation Screen must display:

Selected Shop
Distance
Inventory Availability
Estimated Cost
Reason For Selection

Requirements:

* Transparent decision display
* Readable allocation logic
* Consistent card pattern

⸻

Notifications UI

Display:

Title
Description
Timestamp
Read Status

Notification Center and Drawer must share the same design pattern.

⸻

Localization

All screens must support localization.

Supported Languages:

English
Hindi
Telugu

Requirements:

* No hardcoded text
* All strings use translation files
* Hindi rendering verified
* Telugu rendering verified

⸻

Icons

Use:

Lucide React

Only.

Do not introduce additional icon libraries.

⸻

Responsive Design

Required Breakpoints:

⸻

Mobile

Primary Target

Required for:

* Customer App
* Retailer Dashboard

⸻

Tablet

Supported

⸻

Desktop

Required for:

* Union Dashboard

⸻

Accessibility

Requirements:

* Semantic HTML
* Keyboard Navigation
* Accessible Forms
* Accessible Dialogs
* Accessible Tables

Accessibility improvements must not alter the supplied design.

⸻

Tailwind Usage

Rules:

* Use ui-tokens.md design tokens
* Use shared utility patterns
* Reuse existing component styles
* Avoid arbitrary values

⸻

Component Reuse

Before creating a component:

1. Check UI Registry
2. Check existing components
3. Reuse existing patterns

Never create duplicate component implementations.

⸻

PWA Rules

AAVAM is a Progressive Web App.

Requirements:

* Installable
* Mobile-first
* Offline assets
* Touch-friendly interactions

No feature may break PWA installation.

⸻

Do Nots

* Never redesign supplied UI.
* Never invent screens.
* Never invent layouts.
* Never invent colors.
* Never invent spacing.
* Never use random Tailwind values.
* Never use inline styles.
* Never use multiple competing component patterns.
* Never create duplicate table implementations.
* Never create duplicate form implementations.
* Never show raw backend errors.
* Never ignore localization requirements.

⸻

Invariants

These rules must never be violated.

* Provided HTML files are the UI source of truth.
* UI must match supplied HTML exactly.
* AI must never invent UI.
* Missing UI requires clarification.
* Existing component patterns must be reused.
* Every page supports localization.
* Hindi rendering must work correctly.
* Telugu rendering must work correctly.
* Customer App must be mobile-first.
* Retailer Dashboard must be mobile-first.
* Union Dashboard must support desktop workflows.
* Forms must follow shared patterns.
* Tables must follow shared patterns.
* Dashboard widgets must follow shared patterns.
* Accessibility improvements must preserve design fidelity.
* Visual consistency is more important than implementation convenience.
* All colors come from ui-tokens.md.
* All components must support PWA usage.
* Union Dashboard is the primary product surface.

Based on the WPMS UI rules structure, adapted for AAVAM's Union Dashboard, Retailer Dashboard, Customer App, Power Buy, Smart Node, PWA-first design, and English/Hindi/Telugu localization.