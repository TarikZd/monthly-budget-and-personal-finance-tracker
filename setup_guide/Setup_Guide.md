# 📖 Start Here: Monthly Budget & Personal Finance Tracker

Welcome to the **Monthly Budget & Personal Finance Tracker** by **Moorish Dev**. Set your first budget in under 60 seconds.

---

## ⚡ Quick Start (60 Seconds)

1. **Duplicate this template** → Click `Duplicate` in the top-right corner.
2. **Set your categories** → Open the `Budget Categories` view, add your spending categories (e.g., "Groceries", "Rent"), and set a `Budget Limit (£)` for each.
3. **Log a transaction** → Click "💸 Log Expense", fill in the amount, select a category, and set the date.
4. **Check your health** → The `Status` column on Categories auto-shows ✅ On Track, ⚠️ Near Limit, or 🔴 Over Budget.

---

## 🏗️ Architecture Overview

| Location | What's Here |
| --- | --- |
| **Main Dashboard** | Budget summary + Linked Views of Categories & Transactions |
| **`[DB] Backend`** | Raw `Transactions` and `Budget Categories` databases |

---

## ✍️ Manual Setup Steps (Required)

### Step 1: Verify the Status Formula
1. Open `[DB] Backend` → `Budget Categories`.
2. Click `Status` → **Edit Property** → Verify type is `Formula`. Paste if needed:
```javascript
ifs(
  prop("Total Spent (£)") > prop("Budget Limit (£)"), "🔴 Over Budget",
  prop("Total Spent (£)") > prop("Budget Limit (£)") * 0.8, "⚠️ Near Limit",
  "✅ On Track"
)
```

### Step 2: Configure the Total Spent Rollup
1. Click `Total Spent (£)` → **Edit Property** → Type = `Rollup`.
2. Set: Relation = `Transactions`, Property = `Amount (£)`, Calculate = `Sum`.
3. *(Optional)* Add a filter to only sum transactions where `Type = 💸 Expense`.

### Step 3: Create Button Blocks
1. Type `/button` → Create `💸 Log Expense` and `💰 Log Income`.

---

## 🎨 Customization Tips
- **Currency**: Change `£` to your currency symbol in all property names.
- **Monthly Archive**: At the end of each month, duplicate the dashboard and rename it "June 2026 Budget" for a historical record.
- **Savings Goal**: Add a `Savings` category with a target rollup to track your savings rate.

---

*Built by Moorish Dev | Last Updated: June 2026*
