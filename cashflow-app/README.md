# Mudabbir — Cash Flow Planner (Windows)

A Windows desktop app that tells you **when and how to spend** your income, so no bill ever catches you off guard.

## Features
- **Income sources**: one-time, weekly, every 2 weeks, monthly, every 2 months, quarterly, semi-annual, yearly, or a custom interval (every N days/weeks/months), with an optional end date. An "I received money" button records unexpected income in one step.
- **Expenses** with the same frequency options, classified as:
  - 🔒 **Essential (fixed)** — cannot change or be postponed.
  - ⏳ **Deferrable** — with a maximum delay in days.
  - ✂️ **Reducible** — with a target reduction percentage.
- **Dashboard**: average monthly income and expenses, surplus and savings rate, lowest projected balance, a day-by-day balance chart, and what's due in the next 30 days.
- **Spending plan**:
  - A timeline of every transaction with the balance after it. If the balance would fall below your **safety limit**, deferrable expenses are automatically moved to the next income (within their maximum delay).
  - "Allocate each income": for each income, what to pay from it, how much to set aside for large bills (yearly / quarterly / one-time), and what's free to spend or save.
- **Tips & savings**: shortfall alerts, essentials and non-essentials as a share of income, emergency-fund guidance, upcoming large bills, and an interactive savings table for reducible expenses.
- Backup (JSON export/import) and plan export to Excel (CSV). Data stays on the computer.

## Running it
- **Quickest**: unzip `Mudabbir Cashflow-1.0.0-win.zip` and run `Mudabbir Cashflow.exe`.
- **Installer (Setup.exe)**: run the "Build Mudabbir Cashflow (Windows)" workflow in GitHub Actions and download its artifact, or on a Windows machine:
  ```
  cd cashflow-app
  npm install
  npm run dist
  ```
  `Mudabbir-Setup-1.0.0.exe` and `Mudabbir-Portable-1.0.0.exe` end up in `dist`.
- **Development**: `npm install` then `npm start`. `app/index.html` also opens directly in any browser.
