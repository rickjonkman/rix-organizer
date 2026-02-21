# Organizer App — Personal Finance MVP (Transactions + Subscriptions + Contracts)

## Scope
- [ ] **Transaction capture** as the main daily workflow
- [ ] **Subscription management** — all subscriptions in one place
- [ ] **Contract management** — store and link contracts to subscriptions

---

## 0) Product decisions (do this first)
- [ ] Single currency (your local currency) for v0
- [ ] Manual entry only for v0 (no bank import yet)
- [ ] Web-only for v0
- [ ] Local filesystem for document storage (contracts, receipts)
- [ ] Must-have outputs: CSV export, "upcoming payments" list, monthly spending totals

---

## 1) Core data model
### Transactions
- [ ] Types: income / expense / transfer
- [ ] Required fields: amount, date, account, payee/merchant
- [ ] Optional fields: category, tags, note, attachment (receipt), status (pending/cleared)
- [ ] Edits allowed but track updated_at

### Accounts
- [ ] Types: cash, bank account, debit card, credit card
- [ ] Balance is always calculated from transactions (not stored manually)

### Categories
- [ ] Predefined personal categories:
  - [ ] Housing, Utilities, Groceries, Transport, Health, Entertainment,
        Dining out, Clothing, Education, Gifts, Savings, Subscriptions, Other
- [ ] Allow custom categories

### Subscriptions
- [ ] Fields:
  - [ ] Provider name (e.g. Netflix, Spotify, Gym)
  - [ ] Amount + billing cycle (monthly / yearly / custom)
  - [ ] Next billing date
  - [ ] Payment account
  - [ ] Status: active / paused / canceled
  - [ ] Auto-renew flag
  - [ ] Cancellation notice period (e.g. "30 days before renewal")
- [ ] Link subscription ↔ transaction(s)
- [ ] Generate "upcoming charges" from active subscriptions

### Contracts
- [ ] Fields:
  - [ ] Linked subscription (optional — contracts can exist standalone)
  - [ ] Provider name
  - [ ] Start date, end date, renewal terms
  - [ ] Cancellation terms (notice period, minimum commitment)
  - [ ] Attached document(s): PDF / image
  - [ ] Key notes (free text for important clauses)
- [ ] Computed field: "action needed by" date (end date − notice period)

---

## 2) User flows
### Quick Add Transaction
- [ ] Single screen, minimal required fields
- [ ] Remember last category per payee ("Spotify" → Subscriptions)
- [ ] Done in under 10 seconds for a typical expense

### Transaction list
- [ ] Filter by: date range, account, category, payee
- [ ] Search by payee or note text
- [ ] Sort by date (default newest first)
- [ ] Detail view: edit fields, attach receipt, link to subscription

### Subscription overview
- [ ] Add a subscription in under 60 seconds
- [ ] List view showing:
  - [ ] Provider, amount, cycle
  - [ ] Next billing date
  - [ ] Monthly equivalent cost (yearly ÷ 12)
  - [ ] Status badge (active / canceled / expiring soon)
- [ ] "Upcoming charges" view: next 30 / 60 / 90 days
- [ ] Highlight subscriptions where cancellation deadline is approaching

### Contract management
- [ ] Upload contract PDF/image and link to subscription
- [ ] Contract detail: renewal date, notice period, "act by" date
- [ ] Download / view stored document
- [ ] List all contracts, sorted by nearest action-needed date

---

## 3) Pages / screens
- [ ] **Dashboard**: monthly spending snapshot + upcoming subscription charges
- [ ] **Transactions**: list + quick add + detail
- [ ] **Accounts**: list + add / edit
- [ ] **Subscriptions**: list + add / edit + detail
- [ ] **Contracts**: list + upload + detail
- [ ] **Settings**: currency, categories, data export

---

## 4) Reporting (keep it simple)
- [ ] Monthly spending by category (bar or table)
- [ ] Subscription totals:
  - [ ] Total monthly cost
  - [ ] Projected yearly cost
- [ ] "What's due next" timeline (upcoming subscription charges)
- [ ] CSV export of transactions (filtered or all)

---

## 5) Quality & safety
- [ ] Decimal-safe money handling (no floating point math)
- [ ] Validation: amount > 0, required fields enforced, valid dates
- [ ] Backup / export: download all data as JSON or CSV + contract files as ZIP
- [ ] Timestamps: created_at / updated_at on every record

---

## 6) Out of scope for now (planned for later)
- [ ] Bank CSV import
- [ ] Auto-categorization rules
- [ ] Budgets / spending limits per category
- [ ] Recurring income tracking (salary, side income)
- [ ] OCR for receipts and contracts
- [ ] Mobile app / PWA
- [ ] Multi-currency support
- [ ] Calendar integration for reminders
- [ ] Email parsing for subscription detection