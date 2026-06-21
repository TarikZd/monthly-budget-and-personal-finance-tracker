# 🗄️ Database Schema: Monthly Budget & Personal Finance Tracker

---

## Database 1: Transactions

| Property Name | Type | Purpose |
| --- | --- | --- |
| **Description** | `Title` | What the transaction was for (e.g., "Spotify", "Tesco Shop"). |
| **Amount (£)** | `Number` | Transaction amount (always positive). |
| **Type** | `Select` | `💸 Expense` or `💰 Income`. |
| **Category** | `Relation` | Links to the Budget Categories database. |
| **Date** | `Date` | Date of the transaction. |
| **Payment Method** | `Select` | `Cash`, `Card`, `Bank Transfer`, `PayPal`. |
| **Month** | `Formula` | Extracts the month/year from Date for filtering. |
| **Notes** | `Text` | Optional receipt or context notes. |

## Formula 2.0 Logic — Month Label
```javascript
formatDate(prop("Date"), "MMMM YYYY")
```

---

## Database 2: Budget Categories

| Property Name | Type | Purpose |
| --- | --- | --- |
| **Category Name** | `Title` | e.g., "Groceries", "Rent", "Entertainment". |
| **Budget Limit (£)** | `Number` | Monthly spending limit for this category. |
| **Type** | `Select` | `Fixed`, `Variable`, `Savings`. |
| **Transactions** | `Relation` | Links to Transactions database. |
| **Total Spent (£)** | `Rollup` | Sum of all linked Expense transactions. |
| **Remaining Budget** | `Formula` | Budget Limit minus Total Spent. |
| **Status** | `Formula` | Visual budget health badge. |
| **Icon** | `Select` | Emoji icon for visual clarity (🏠 🍔 🎬 ✈️ 💊). |

## Formula 2.0 Logic — Remaining Budget
```javascript
if(
  empty(prop("Budget Limit (£)")) or prop("Budget Limit (£)") == 0,
  "⚠️ No Limit Set",
  prop("Budget Limit (£)") - prop("Total Spent (£)")
)
```

## Formula 2.0 Logic — Status Badge
```javascript
ifs(
  prop("Total Spent (£)") > prop("Budget Limit (£)"), "🔴 Over Budget",
  prop("Total Spent (£)") > prop("Budget Limit (£)") * 0.8, "⚠️ Near Limit",
  "✅ On Track"
)
```

## Architectural Notes
- **Vault Method:** Both databases reside in `[DB] Backend`. Dashboard uses Linked Views.
- **Recommended Views:** Summary Dashboard (grouped by Category with Status badge), Transactions Log (Table, sorted by Date descending), Monthly Breakdown (filtered by Month formula).
