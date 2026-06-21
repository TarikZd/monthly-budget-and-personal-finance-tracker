# Template Audit & Friction Points — Monthly Budget & Personal Finance Tracker

## 1. Logo Hosting Issue (Notion API)
- **Problem:** The Notion API does not support local file uploads for page icons.
- **Resolution:** Distribute `moorish_dev_logo.png` to `assets/`. User sets it as page icon manually.

## 2. Rollup for Total Spent Per Category
- **Problem:** Calculating `Total Spent` per Budget Category requires a two-database setup: `Transactions` linked to `Categories`. The Rollup must sum `Amount` from all `Transactions` where `Type = Expense` for each category.
- **Resolution:** Add a `Type` select property (`Income`, `Expense`) to Transactions. The Rollup on Categories should use a filter to count only `Expense` type entries. This filter may need manual configuration in the Notion UI.

## 3. Remaining Budget Formula — Division Guard
- **Problem:** If `Budget Limit` is 0 or empty, `Remaining Budget` will error.
- **Resolution:** Guard: `if(empty(prop("Budget Limit")) or prop("Budget Limit") == 0, "⚠️ No Budget Set", format(prop("Budget Limit") - prop("Total Spent")))`.

## 4. Monthly Reset Flow
- **Problem:** A "Monthly Reset" button that archives the previous month's transactions requires filtering by date, which is a complex automation not fully supported by the public Notion API.
- **Resolution:** Provide a manual monthly reset instruction in `setup_guide/Setup_Guide.md` (duplicate a "Month Archive" sub-page).

## 5. Button Block API Limitation
- **Problem:** Notion's native Button blocks cannot be created via the public Notion API.
- **Resolution:** User must manually create `💸 Log Expense` and `💰 Log Income` button blocks.
