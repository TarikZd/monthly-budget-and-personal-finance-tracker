# 📋 Free Templates: Active Tasks — Monthly Budget & Personal Finance Tracker

This document tracks all development tasks for this template, strictly adhering to the `AGENTS.md` protocol.

- `[ ]` uncompleted | `[/]` in progress | `[x]` completed

---

## 🏃 Current Sprint

### Local Filesystem Initialization
- [x] **T0: [DESIGN] Create Local Directory Structure and Apply Logo** — *(completed 2026-06-18 by Antigravity)*
  - **Changed:** Created subdirectories and copied `moorish_dev_logo.png` into `assets/`.
  - **Gotchas/Next Steps:** Proceed to T0.01.

### 🛠️ Refactoring & Build
- [ ] **[REFACTOR] | T0.01 | ⚡CRITICAL — Build Monthly Budget Notion Template**
  - **Impact:** `/Monthly Budget and Personal Finance Tracker/notion_screenshots/`, `/docs/`
  - **Details:**
    1. **[ARCHITECTURE]** Create `[DB] Backend`. Move `Transactions` and `Budget Categories` databases inside. Create Linked Views on dashboard. Use Rollup on Categories to sum expenses.
    2. **[FORMULA]** Add `Remaining Budget` property on Categories: `prop("Budget Limit") - prop("Total Spent")`. Add `Status` badge: `ifs(prop("Remaining Budget") < 0, "🔴 Over Budget", prop("Remaining Budget") < prop("Budget Limit") * 0.2, "⚠️ Low", "✅ On Track")`.
    3. **[NAVIGATION]** Synced Block at top for Navigation Menu.
    4. **[FOOTER]** Synced Block at bottom (Traffic Footer) with Moorish Dev brand mention.
    5. **[SEO]** Toggle titled `[Admin] SEO Metadata` with SEO Title, Meta Description, 10 Keywords.
    6. **[BUTTON]** Add Buttons: "💸 Log Expense" and "💰 Log Income".
    7. **[CALLOUT]** Gray Callout "How to Use": (1. Duplicate, 2. Set Monthly Budget per Category, 3. Log Transactions Daily).
  - **Affiliate Check:** N/A

### 📄 Documentation
- [ ] **[CONTENT] | D6.01 | 🔴 HIGH — Populate `docs/Database_Schema.md`**
- [ ] **[CONTENT] | D6.02 | ⚠️ MEDIUM — Populate `marketing/Launch_Copy.md`**
- [ ] **[CONTENT] | D6.03 | ⚠️ MEDIUM — Populate `setup_guide/Setup_Guide.md`**

### 🚀 Launch
- [ ] **[MARKETING] | L6.01 | 🟢 LOW — Publish to Notion Template Gallery**

---

## Summary

| Phase | Tasks | Done | Remaining |
|-------|-------|------|-----------|
| Init & Structure | 1 | 1 | 0 |
| Build & Refactor | 1 | 0 | 1 |
| Documentation | 3 | 0 | 3 |
| Launch | 1 | 0 | 1 |
| **TOTAL** | **6** | **1** | **5** |

> **Priority Order**: T0.01 → D6.01 → D6.02 → D6.03 → L6.01
