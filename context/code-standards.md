# AAVAM Code Standards

Implementation rules and conventions for the entire AAVAM project.

The AI agent must follow these standards in every session without exception.

These rules prevent architectural drift, UI drift, business rule drift, and inconsistent implementation patterns.

---

# Engineering Mindset

- Think before implementing.
- Read all project context before coding.
- Follow project-overview.md.
- Follow architecture.md.
- Follow build-plan.md.
- Follow business-rules.md.
- Follow permissions.md.
- Follow power-buy-rules.md.
- Scope is sacred.
- Build only what the current feature requires.
- Never implement future phases early.
- Every feature must be testable immediately after implementation.
- Prefer readability over clever abstractions.
- Complete one feature fully before starting another.
- Every failure must be handled gracefully.
- Never leave partially implemented features.

---

# UI Fidelity Rules

The provided HTML files are the source of truth.

## Forbidden

- Changing layouts
- Changing spacing
- Changing colors
- Changing typography
- Changing visual hierarchy
- Introducing new UI patterns
- Replacing components
- Rearranging sections
- Creating screens not present in design

## Allowed

- Convert HTML into React components
- Add responsiveness
- Add accessibility improvements
- Connect components to data
- Add loading states
- Add error states

## Missing UI Rule

STOP and request design clarification.

Never invent UI.

---

# TypeScript

- Strict mode enabled
- Never use any
- Use unknown when necessary
- Explicitly type all parameters
- Explicitly type all return values
- Prefer type
- Use interface only for extendable props
- Use const by default
- All async functions require error handling

---

# Next.js Conventions

- App Router only
- React Server Components by default
- Use "use client" only when required
- Server Actions for mutations
- Route handlers only for external integrations
- Data fetching in Server Components
- No Pages Router

---

# SOLID Principles

## Single Responsibility Principle

Every file must have exactly one responsibility.

Examples:

- OrderValidator.ts
- OrderCalculator.ts
- OrderRepository.ts
- OrderService.ts

Never create God Services.

---

## Open Closed Principle

Code must be open for extension and closed for modification.

Prefer strategies over role-based condition chains.

---

## Liskov Substitution Principle

Depend on abstractions.

Implementations must be replaceable without changing consumers.

---

## Interface Segregation Principle

Use small focused interfaces.

Avoid large interfaces containing unrelated methods.

---

## Dependency Inversion Principle

Services depend on abstractions.

Never directly depend on InsForge from UI components.

---

# Domain Driven Design

Domains:

- Union
- Retailer
- Shop
- Product
- Order
- Power Buy
- Smart Node
- Notification

Each domain owns:

- Entities
- Services
- Validators
- Repositories
- Business Rules

---

# Architecture Dependency Flow

UI Components
↓
Server Actions
↓
Services
↓
Repositories
↓
InsForge

No layer skipping allowed.

---

# Component Rules

- One component per file
- Named exports only
- No default exports
- No business logic in components
- No database access in components
- No permission logic in components

Components are for rendering only.

---

# Server Actions

Every Server Action:

- Uses try/catch
- Returns consistent response shape
- Validates input
- Logs failures
- Revalidates affected routes

Response:

{
  success: boolean;
  data?: T;
  error?: string;
}

---

# InsForge Usage

InsForge is the only backend platform.

Responsibilities:

- Authentication
- Database
- Functions
- Storage
- Realtime

Rules:

- All database operations go through repositories
- Never bypass InsForge
- Never create a custom backend

---

# Authentication Rules

UNION_ADMIN:
- Email + Password

RETAILER:
- Phone OTP

CUSTOMER:
- Phone OTP

---

# Power Buy Rules

Power Buy logic lives only inside:

services/power-buy/

Threshold:

(Current Quantity / Target Quantity) × 100

Trigger:

Threshold >= 50%

Status:

HALF_FILLED

---

# Smart Node Rules

Smart Node logic lives only inside:

services/smart-node/

MVP:

- Find approved shops
- Check availability
- Select lowest total cost

---

# Notifications

In-app notifications only.

Types:

- SHOP_APPROVED
- SHOP_REJECTED
- ORDER_CREATED
- ORDER_ACCEPTED
- POOL_CREATED
- POOL_JOINED
- POOL_HALF_FILLED
- POOL_CLOSED
- SYSTEM

---

# Localization

Uses:

next-intl

Languages:

- English
- Hindi
- Telugu

Rules:

- No hardcoded strings
- English fallback
- All UI text translatable

---

# Permissions

Permission logic lives in:

lib/permissions.ts

Never hardcode role checks.

---

# Audit Logging

Mandatory for:

- Retailer Approval
- Retailer Rejection
- Shop Suspension
- Product Update
- Order Creation
- Pool Creation
- Pool Closure

---

# Environment Variables

Required:

- NEXT_PUBLIC_INSFORGE_URL
- NEXT_PUBLIC_INSFORGE_ANON_KEY
- INSFORGE_SERVICE_KEY
- NEXT_PUBLIC_DEFAULT_LANGUAGE
- POSTHOG_KEY

---

# PWA Rules

AAVAM is a Progressive Web App.

Requirements:

- Installable
- Offline Assets
- Mobile First
- App Manifest
- Service Worker

---

# Error Handling

Never use empty catch blocks.

User-facing errors must be readable.

---

# Approved Dependencies

Core:
- next
- react
- react-dom
- typescript

UI:
- tailwindcss
- shadcn/ui
- lucide-react
- sonner

Forms:
- react-hook-form
- zod

State:
- @tanstack/react-query

Localization:
- next-intl

Maps:
- leaflet
- react-leaflet

Charts:
- recharts

---

# Invariants

- Components never access InsForge directly.
- Components never contain business logic.
- Components never contain permission logic.
- All database operations use repositories.
- All business logic lives in services/domain.
- All mutations use Server Actions.
- All permissions use permissions.ts.
- All Power Buy logic is centralized.
- All Smart Node logic is centralized.
- Notifications are in-app only.
- Every retailer belongs to a union.
- Every shop belongs to a locality.
- Customers only access their own data.
- Retailers only access their own shops.
- All visible text is localized.
- Supported languages are English, Hindi and Telugu.
- Frontend deploys to Railway.
- Backend deploys to InsForge.
- No custom backend server exists.
- UI must match provided HTML exactly.
- AI must never invent UI.
- AAVAM must remain a PWA.
- All code follows SOLID principles.
