AAVAM

Overview

AAVAM is a Union-First Hyperlocal Commerce Platform designed to empower Kirana stores through collective purchasing, retailer digitization, community commerce, and union governance.

The platform replaces fragmented spreadsheets, phone calls, WhatsApp groups, and manual procurement processes with a centralized digital platform for managing retailers, shops, localities, products, customer orders, Power Buy pools, Smart Node allocation, analytics, and notifications.

The application includes:

* Union Dashboard
* Retailer Dashboard
* Customer Application
* Power Buy Engine
* Smart Node Allocation Engine
* Analytics & Reporting
* In-App Notifications
* Progressive Web App (PWA)

The system supports:

* English
* Hindi
* Telugu

⸻

Objectives

* Digitize union operations
* Digitize retailer operations
* Enable customer ordering
* Improve retailer profitability
* Enable collective procurement
* Reduce procurement costs
* Increase retailer bargaining power
* Provide locality-level visibility
* Improve inventory management
* Create a scalable commerce network

⸻

User Roles

Union Admin

The Union Admin has full control over the union ecosystem.

Permissions

* Create localities
* Edit localities
* Manage retailers
* Approve retailers
* Reject retailers
* Suspend retailers
* View all shops
* View all products
* Create Power Buy pools
* Close Power Buy pools
* View analytics
* View reports
* View audit logs
* Manage union settings

⸻

Retailer

Retailers operate individual kirana stores.

Authentication

* Phone OTP

Permissions

* Manage shop profile
* Manage inventory
* Manage products
* Accept orders
* Reject orders
* Participate in Power Buy
* View notifications
* View analytics
* Update profile

Restrictions

* Cannot approve retailers
* Cannot create localities
* Cannot manage union settings
* Cannot access other retailers’ data

⸻

Customer

Customers use the platform to place orders from nearby shops.

Authentication

* Phone OTP

Permissions

* Browse shops
* Browse products
* Place orders
* View orders
* View notifications
* Manage profile

Restrictions

* Cannot modify shop data
* Cannot access other customer data

⸻

Union System

Business Rule

Every retailer must belong to exactly one union.

Every shop must belong to exactly one locality.

Every locality belongs to exactly one union.

Example

Union Kolhapur

* Locality A
    * Shop A
    * Shop B
* Locality B
    * Shop C
    * Shop D

⸻

Core Workflow

Retailer Registration

1. Retailer registers.
2. Retailer creates shop profile.
3. Retailer is assigned to a locality.
4. Retailer enters approval queue.
5. Union Admin approves retailer.
6. Shop becomes active.

⸻

Customer Ordering

1. Customer browses nearby shops.
2. Customer selects products.
3. Customer adds products to cart.
4. Customer places order.
5. Retailer receives notification.
6. Retailer accepts order.
7. Order is fulfilled.

⸻

Power Buy Workflow

1. Union Admin creates Power Buy pool.
2. Retailers join pool.
3. Quantities are aggregated.
4. Threshold is monitored.
5. Pool reaches target.
6. Procurement negotiation begins.
7. Pool is closed.

⸻

Smart Node Workflow

1. Customer places order.
2. System identifies eligible shops.
3. Inventory availability checked.
4. Distance calculated.
5. Cost calculated.
6. Best retailer selected.
7. Order assigned.

⸻

Database Design

users

Used for Union Admins, Retailers and Customers.

{
  id: string,
  name: string,
  phone: string,
  email?: string,
  role:
    | "UNION_ADMIN"
    | "RETAILER"
    | "CUSTOMER",
  createdAt: timestamp,
  updatedAt: timestamp
}

⸻

unions

{
  id: string,
  name: string,
  city: string,
  description: string,
  createdAt: timestamp,
  updatedAt: timestamp
}

⸻

localities

{
  id: string,
  unionId: string,
  name: string,
  createdAt: timestamp
}

⸻

shops

{
  id: string,
  ownerId: string,
  unionId: string,
  localityId: string,
  shopName: string,
  address: string,
  latitude: number,
  longitude: number,
  status:
    | "PENDING"
    | "APPROVED"
    | "REJECTED"
    | "SUSPENDED",
  createdAt: timestamp
}

Notes

* Every shop belongs to one locality.
* Every shop belongs to one union.
* Only approved shops can receive orders.

⸻

products

{
  id: string,
  shopId: string,
  name: string,
  category: string,
  unit: string,
  price: number,
  stock: number,
  isActive: boolean,
  createdAt: timestamp
}

⸻

orders

{
  id: string,
  customerId: string,
  shopId: string,
  totalAmount: number,
  status:
    | "PLACED"
    | "ACCEPTED"
    | "PREPARING"
    | "OUT_FOR_DELIVERY"
    | "DELIVERED"
    | "CANCELLED",
  createdAt: timestamp
}

⸻

order_items

{
  id: string,
  orderId: string,
  productId: string,
  quantity: number,
  unitPrice: number,
  totalPrice: number
}

⸻

power_buy_pools

{
  id: string,
  unionId: string,
  title: string,
  productName: string,
  targetQuantity: number,
  currentQuantity: number,
  thresholdPrice: number,
  deadline: timestamp,
  leadShopId: string | null,
  status:
    | "OPEN"
    | "HALF_FILLED"
    | "NEGOTIATING"
    | "SUCCESSFUL"
    | "DELIVERED"
    | "CANCELLED",
  createdAt: timestamp
}

⸻

pool_participants

{
  id: string,
  poolId: string,
  shopId: string,
  quantity: number,
  joinedAt: timestamp
}

⸻

notifications

{
  id: string,
  userId: string,
  title: string,
  description: string,
  read: boolean,
  type:
    | "ORDER"
    | "POWER_BUY"
    | "SHOP"
    | "SYSTEM",
  createdAt: timestamp
}

⸻

audit_logs

{
  id: string,
  userId: string,
  action: string,
  entityType: string,
  entityId: string,
  oldData: object,
  newData: object,
  createdAt: timestamp
}

⸻

Business Calculations

Power Buy Progress

Progress Percentage =
(Current Quantity / Target Quantity) × 100

⸻

Pool Threshold

Threshold Reached =
Progress Percentage ≥ 50

⸻

Smart Node Selection

Best Shop =
Lowest Cost
+
Inventory Available
+
Within Service Radius

⸻

Power Buy System

Overview

The system enables retailers to combine purchasing power and negotiate better rates through collective procurement.

⸻

Flow

Pool Created
      ↓
Retailers Join
      ↓
Aggregate Quantity
      ↓
Threshold Reached
      ↓
Negotiation
      ↓
Pool Closed

⸻

Smart Node

Overview

Smart Node is the retailer allocation engine.

The engine selects the most appropriate retailer for customer fulfillment.

⸻

MVP Criteria

* Approved Shop
* Inventory Available
* Service Radius Match
* Lowest Total Cost

⸻

Notifications

Overview

The system includes centralized in-app notifications.

Notifications are generated automatically from business events.

⸻

Flow

Business Event
      ↓
Generate Notification
      ↓
Store Notification
      ↓
Display To User

⸻

Notification Events

* Shop Approved
* Shop Rejected
* Order Created
* Order Accepted
* Pool Created
* Pool Joined
* Pool Half Filled
* Pool Closed

⸻

Localization

Supported Languages

* English
* Hindi
* Telugu

⸻

Localization Areas

* Navigation
* Dashboards
* Forms
* Tables
* Notifications
* Customer App
* Retailer Dashboard
* Union Dashboard

⸻

Dashboard Requirements

Union Dashboard

Display:

* Total Retailers
* Approved Retailers
* Pending Retailers
* Total Shops
* Active Shops
* Orders Today
* Orders This Month
* Active Pools
* Pool Success Rate

⸻

Retailer Dashboard

Display:

* Orders Today
* Revenue
* Inventory Alerts
* Active Pools
* Product Statistics
* Notifications

⸻

Customer Dashboard

Display:

* Customer Name
* Recent Orders
* Nearby Shops
* Notifications
* Order History

⸻

Reports

Retailer Reports

* Orders By Retailer
* Revenue By Retailer
* Inventory Reports

⸻

Power Buy Reports

* Pool Participation
* Pool Success Rate
* Retailer Participation

⸻

Union Reports

* Retailer Growth
* Shop Growth
* Orders Analytics
* Locality Analytics

⸻

Search & Filtering

Retailer Filters

* Retailer Name
* Shop Name
* Locality
* Approval Status

⸻

Shop Filters

* Shop Name
* Locality
* Status

⸻

Order Filters

* Retailer
* Customer
* Date Range
* Status

⸻

Pool Filters

* Product
* Status
* Deadline
* Retailer

⸻

Authentication

Union Admin

Login using:

* Email
* Password

⸻

Retailer

Login using:

* Phone OTP

⸻

Customer

Login using:

* Phone OTP

⸻

Technology Stack

Frontend

* Next.js 15
* TypeScript
* Tailwind CSS
* shadcn/ui
* next-intl
* TanStack Query

Backend

* InsForge

Maps

* Leaflet
* OpenStreetMap

Notifications

* In-App Notifications

Deployment

* Railway
* InsForge Deployment

⸻

Non-Functional Requirements

* Mobile First
* Progressive Web App
* Role Based Access Control
* Secure Authentication
* Audit Logging
* Localization
* Fast Dashboard Performance
* SOLID Architecture
* Domain Driven Design
* Scalable Commerce Architecture

⸻

Success Criteria

The platform should allow unions to:

* Digitize retailer management
* Digitize locality management
* Monitor commerce activity
* Organize collective procurement

The platform should allow retailers to:

* Manage products digitally
* Manage inventory digitally
* Participate in Power Buy
* Receive digital orders

The platform should allow customers to:

* Discover nearby shops
* Place orders easily
* Track orders digitally

The platform should:

* Increase retailer profitability
* Improve procurement efficiency
* Reduce operational overhead
* Strengthen union participation
* Create a scalable hyperlocal commerce network

This serves as the AAVAM equivalent of the WPMS `project-overview.md`, aligned with your Union-first vision, Power Buy system, Smart Node engine, PWA architecture, and English/Hindi/Telugu support.