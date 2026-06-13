Git Nomenclature

Source of truth for all branch names, commit messages, pull requests and release tags used in AAVAM.

All contributors and AI agents must follow this convention.

⸻

Goals

The purpose of this convention is to:

* Maintain clean git history
* Make progress easy to track
* Make AI-generated commits predictable
* Improve code review quality
* Support feature-based development
* Support build-plan phase tracking

⸻

Branch Strategy

AAVAM follows a simplified Git Flow.

⸻

Main Branch

main

Purpose:

Production-ready code.

Rules:

* Always deployable
* No direct commits
* Pull Requests only

⸻

Development Branch

develop

Purpose:

Integration branch.

Rules:

* Feature branches merge here first
* QA happens here

⸻

Feature Branches

Format:

feature/<module>/<feature-name>

Examples:

feature/auth/login
feature/retailers/retailer-list
feature/shops/shop-registration
feature/products/product-management
feature/orders/order-management
feature/power-buy/create-pool
feature/power-buy/join-pool
feature/smart-node/allocation-engine
feature/customer/cart
feature/customer/checkout

⸻

Bug Fix Branches

Format:

fix/<module>/<issue>

Examples:

fix/orders/order-status-bug
fix/products/stock-update
fix/auth/session-timeout
fix/power-buy/progress-calculation

⸻

Refactor Branches

Format:

refactor/<module>/<description>

Examples:

refactor/orders/service-layer
refactor/power-buy/repository-pattern
refactor/retailers/domain-structure

⸻

Documentation Branches

Format:

docs/<document>

Examples:

docs/architecture
docs/build-plan
docs/business-rules
docs/api-spec

⸻

Hotfix Branches

Format:

hotfix/<issue>

Examples:

hotfix/auth-production-failure
hotfix/order-assignment-bug

⸻

Branch Rules

Good:

feature/power-buy/create-pool
feature/orders/order-management
fix/products/inventory-calculation

Bad:

new-feature
ujwal-branch
testing
random-fix
feature1

⸻

Commit Convention

AAVAM follows Conventional Commits.

Format:

type(scope): message

⸻

Commit Types

Feature

feat

Example:

feat(auth): implement retailer login
feat(power-buy): create pool management
feat(customer): add shopping cart

⸻

Bug Fix

fix

Example:

fix(products): correct inventory calculation
fix(orders): resolve duplicate order creation

⸻

Refactor

refactor

Example:

refactor(power-buy): separate threshold calculator
refactor(shops): move validation to service layer

⸻

Documentation

docs

Example:

docs(architecture): update power buy workflow
docs(api): add order endpoints

⸻

Style

style

Example:

style(ui): improve spacing consistency

No logic changes.

⸻

Test

test

Example:

test(orders): add checkout tests
test(power-buy): add threshold tests

⸻

Chore

chore

Example:

chore(deps): update dependencies
chore(config): update eslint configuration

⸻

Scope Naming

Use these scopes only.

auth
union
retailers
shops
products
inventory
orders
customer
power-buy
smart-node
notifications
analytics
i18n
pwa
ui
api
database
security
deployment
docs

⸻

Commit Examples

Good:

feat(auth): implement phone otp login
feat(retailers): add approval workflow
feat(shops): create registration form
feat(products): implement inventory tracking
feat(orders): add checkout flow
feat(power-buy): implement pool participation
feat(smart-node): add allocation algorithm
fix(power-buy): correct threshold calculation
refactor(orders): extract order validator
docs(build-plan): update milestone tracking

Bad:

updated stuff
changes
fix
final
done
working version
new update

⸻

Pull Request Naming

Format:

[TYPE] Short Description

Examples:

[FEATURE] Retailer Approval Workflow
[FEATURE] Power Buy Pool Creation
[FIX] Inventory Update Bug
[REFACTOR] Order Service Cleanup
[DOCS] Architecture Update

⸻

Pull Request Template

## Summary
Describe changes.
## Related Phase
Example:
Phase 4 — Retailer Management
## Testing
- [ ] Tested locally
- [ ] Mobile verified
- [ ] Desktop verified
## Screenshots
Attach if UI changes exist.
## Checklist
- [ ] Follows architecture.md
- [ ] Follows code-standards.md
- [ ] Follows ui-rules.md
- [ ] Localization considered
- [ ] No hardcoded strings

⸻

Release Tags

Format:

vMAJOR.MINOR.PATCH

Examples:

v0.1.0
v0.2.0
v0.5.0
v1.0.0

⸻

Milestone Tags

Map releases to build-plan milestones.

v0.1.0
Foundation Complete
v0.2.0
Union Operations Ready
v0.3.0
Commerce Ready
v0.4.0
Power Buy Ready
v1.0.0
Production Ready

⸻

AI Agent Rules

AI agents must:

* Create one commit per logical change.
* Never combine unrelated features.
* Never bypass naming conventions.
* Never commit generated files without purpose.
* Never commit secrets.
* Never commit .env files.
* Never force push to main.
* Never create random branch names.

⸻

Invariants

These rules must never be violated.

* main is always deployable.
* develop is the integration branch.
* Feature work uses feature/* branches.
* Fixes use fix/* branches.
* Refactors use refactor/* branches.
* Documentation uses docs/* branches.
* Commits follow Conventional Commits.
* Scopes use approved names only.
* Releases use semantic versioning.
* AI agents must follow this document.
* Git history must remain readable.
* Branch names must describe purpose clearly.

:::
I would also add this line to `AGENTS.md`:
```md
Before creating a branch or commit, read docs/git-nomenclature.md and follow the naming conventions exactly.

This prevents AI agents from producing commits like "updated code" or branches like "new-feature-final-final2".