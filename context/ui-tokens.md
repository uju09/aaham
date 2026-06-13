UI Tokens

Design tokens extracted from the AAVAM UI.

These tokens are the source of truth for all styling decisions.

Never hardcode colors.

Never use Tailwind default color classes.

Always use design tokens.

⸻

Font

--font-sans: "Manrope", sans-serif;

Import:

import { Manrope } from "next/font/google";
const manrope = Manrope({
  subsets: ["latin"],
  variable: "--font-sans",
});

Apply to:

<html className={manrope.variable}>

⸻

globals.css

@import "tailwindcss";
@theme {
  /* Typography */
  --font-sans: "Manrope", sans-serif;
  /* Backgrounds */
  --color-background: #F9FAFB;
  --color-surface: #FFFFFF;
  --color-surface-muted: #F3F4F6;
  --color-surface-subtle: #E6F3E9;
  /* Borders */
  --color-border: #E5E7EB;
  --color-border-light: #F3F4F6;
  --color-border-muted: #D1D5DB;
  /* Text */
  --color-text-primary: #111827;
  --color-text-secondary: #4B5563;
  --color-text-muted: #6B7280;
  --color-text-placeholder: #9CA3AF;
  /* Brand Colors */
  --color-brand-primary: #0C831F;
  --color-brand-primary-light: #E6F3E9;
  --color-brand-secondary: #FFC200;
  --color-brand-success: #16A34A;
  --color-brand-warning: #F59E0B;
  --color-brand-error: #DC2626;
  /* Status */
  --color-success: #16A34A;
  --color-warning: #F59E0B;
  --color-error: #DC2626;
  --color-info: #0C831F;
  /* Radius */
  --radius-sm: 8px;
  --radius-md: 12px;
  --radius-lg: 16px;
  --radius-xl: 20px;
  --radius-2xl: 24px;
  /* Shadows */
  --shadow-card:
    0 1px 3px rgba(0,0,0,0.04),
    0 1px 2px rgba(0,0,0,0.06);
  --shadow-hover:
    0 8px 24px rgba(0,0,0,0.08);
}

⸻

Color Usage

Page Background

background: #F9FAFB;

Use:

bg-background

⸻

Cards

background: #FFFFFF;
border: #E5E7EB;

Use:

bg-surface border-border

⸻

Sidebar

background: #FFFFFF;
border-right: #E5E7EB;

Used in:

* Union Dashboard
* Retailer Dashboard

⸻

Header

background: #FFFFFF;
border-bottom: #F3F4F6;

⸻

Primary Text

#111827

Use:

text-text-primary

⸻

Secondary Text

#4B5563

Use:

text-text-secondary

⸻

Muted Text

#6B7280

Use:

text-text-muted

⸻

Placeholder Text

#9CA3AF

Use:

text-text-placeholder

⸻

Brand Colors

Primary Green

Used For:

* Primary Actions
* Active Navigation
* Success Indicators
* Power Buy Progress
* Union Branding

#0C831F

⸻

Primary Light

Used For:

* Success Backgrounds
* KPI Highlights
* Power Buy Progress Areas

#E6F3E9

⸻

Secondary Yellow

Used For:

* Highlights
* Featured Pools
* Important Metrics

#FFC200

⸻

Success Green

Used For:

* Approved Retailers
* Successful Orders
* Positive Metrics

#16A34A

⸻

Warning Orange

Used For:

* Inventory Alerts
* Expiring Pools
* Pending Approvals

#F59E0B

⸻

Error Red

Used For:

* Suspended Shops
* Failed Actions
* Rejected Retailers

#DC2626

⸻

Typography

Page Title

Examples:

* Union Dashboard
* Power Buy
* Retailers
* Orders

font-size: 24px;
font-weight: 700;
line-height: 32px;
color: #111827;

⸻

Section Title

Examples:

* Active Pools
* Retailer Analytics
* Orders Overview

font-size: 18px;
font-weight: 600;
line-height: 28px;
color: #111827;

⸻

Card Title

font-size: 14px;
font-weight: 500;
line-height: 20px;
color: #6B7280;

⸻

KPI Value

Examples:

* Total Retailers
* Orders Today
* Pool Success Rate

font-size: 28px;
font-weight: 700;
line-height: 36px;
color: #111827;

⸻

Body Text

font-size: 14px;
font-weight: 500;
line-height: 20px;
color: #111827;

⸻

Labels

font-size: 11px;
font-weight: 600;
line-height: 16px;
text-transform: uppercase;
letter-spacing: 0.05em;
color: #6B7280;

⸻

Helper Text

font-size: 12px;
font-weight: 400;
line-height: 16px;
color: #6B7280;

⸻

Layout

Sidebar

width: 280px;
height: 100vh;

⸻

Header

height: 72px;

⸻

Main Content

padding: 32px;

⸻

Content Container

max-width: 1440px;
margin: auto;

⸻

Section Spacing

40px

⸻

Card Grid Gap

24px

⸻

Cards

background: #FFFFFF;
border: 1px solid #E5E7EB;
border-radius: 20px;
padding: 24px;
box-shadow:
0 1px 3px rgba(0,0,0,0.04),
0 1px 2px rgba(0,0,0,0.06);

⸻

Buttons

Primary Button

Used For:

* Create Retailer
* Approve Shop
* Join Pool
* Save Product
* Place Order

background: #0C831F;
color: white;
padding: 10px 18px;
border-radius: 12px;
font-size: 14px;
font-weight: 600;

⸻

Secondary Button

background: white;
border: 1px solid #E5E7EB;
color: #4B5563;
padding: 10px 18px;
border-radius: 12px;

⸻

Destructive Button

background: #DC2626;
color: white;
padding: 10px 18px;
border-radius: 12px;

⸻

Inputs

background: #F3F4F6;
border: 1px solid #E5E7EB;
border-radius: 12px;
padding: 10px 14px;
font-size: 14px;

Focus:

ring: #0C831F;

⸻

Tables

Header:
11px
600
uppercase
Rows:
14px
500

Row Hover:

#F3F4F6

Border:

#E5E7EB

⸻

Charts

Orders Analytics

stroke: #0C831F;
fill: rgba(12,131,31,0.15);

⸻

Power Buy Analytics

stroke: #FFC200;
fill: rgba(255,194,0,0.15);

⸻

Grid Lines

#E5E7EB

Dashed.

⸻

Notifications

Alert Dot

width: 6px;
height: 6px;
background: #DC2626;
border-radius: 9999px;

⸻

Scrollbar

width: 4px;
thumb: #D1D5DB;
hover: #9CA3AF;

⸻

AAVAM Specific Usage

Approved Retailers

text-success

⸻

Suspended Retailers

text-error

⸻

Active Pools

text-brand-primary

⸻

Pool Threshold Reached

text-brand-secondary

⸻

Orders Today

text-brand-primary

⸻

Inventory Alerts

text-warning

⸻

Revenue Metrics

text-success

⸻

Customer App Tokens

Bottom Navigation

height: 72px;
background: #FFFFFF;
border-top: 1px solid #E5E7EB;

⸻

Product Card

border-radius: 20px;
padding: 16px;
background: #FFFFFF;

⸻

Cart Summary

background: #0C831F;
color: white;
border-radius: 20px;

⸻

Power Buy Tokens

Progress Bar

background: #E6F3E9;
fill: #0C831F;

⸻

Threshold Badge

background: #FFC200;
color: #111827;

⸻

Invariants

* Font is always Manrope.
* Sidebar width is always 280px.
* Header height is always 72px.
* Cards use 20px radius.
* Inputs use 12px radius.
* Primary CTA uses AAVAM Green.
* Focus states use AAVAM Green.
* Power Buy metrics use Primary Green.
* Threshold states use Secondary Yellow.
* Error states use Red.
* Tables, forms and cards must reuse the same visual patterns.
* UI must match the supplied HTML exactly.
* No Tailwind default colors.
* No hardcoded hex values in components.
* All styling must use tokens.
* All future screens must follow this design language.
* Customer App, Retailer Dashboard and Union Dashboard must share the same design system.

This is the AAVAM-specific version of `ui-tokens.md`, adapted from the WPMS token structure and aligned with your Blinkit-inspired green commerce theme, Power Buy workflows, Union Dashboard, Retailer Dashboard, Customer App, and multilingual support.