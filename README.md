# PolicyReconcile

> AI-native personal finance frontend for fast bookkeeping, debt tracking, repayment management, budgeting, and audit-friendly analysis.

<table>
  <tr>
    <td><img src="docs/images/screenshot-1.png" alt="PolicyReconcile screenshot 1" /></td>
    <td><img src="docs/images/screenshot-2.png" alt="PolicyReconcile screenshot 2" /></td>
  </tr>
  <tr>
    <td><img src="docs/images/screenshot-3.png" alt="PolicyReconcile screenshot 3" /></td>
    <td><img src="docs/images/screenshot-4.png" alt="PolicyReconcile screenshot 4" /></td>
  </tr>
</table>

PolicyReconcile is a personal finance frontend application designed around **“fast recording, clear visibility, traceability, and optimization.”**

It emphasizes a local-first approach, auditable data structures, and efficiency for real daily-use scenarios:

- Fast transaction entry
- Intelligent recognition and categorization
- Budget execution tracking
- Debt / repayment closed-loop management
- Visual analytics for monthly reviews and anomaly detection

---

## Live Demo

Test Demo:

-

---

## Core Features

- **Transactions**: Unified modeling for income, expenses, budgets, and repayments; filtering, sorting, batch operations, and refund/reversal linking
- **Assistant**: Natural-language finance Q&A, bill/screenshot recognition, AI-assisted categorization and analysis; supports custom OpenAI-compatible APIs; supports **AI Credit Manager** with recognition results that can be carried into repayment management for prefilling
- **Repayment Management**: Debt list + repayment ledger, minimum payment / installment calculation, repayment registration with linked state updates
- **Smart Budget**: Budget plans, category-level budget tracking, overspending alerts, and execution feedback
- **Dashboard**: Net worth / monthly balance overview, trends, category breakdowns, and anomaly alerts
- **WebDAV**: Supports backup upload/download and optional bill attachment upload

---

## Implemented Features

| Module               | Feature                       | Description                                                                                           |
| -------------------- | ----------------------------- | ----------------------------------------------------------------------------------------------------- |
| Transactions         | Transaction entry             | Quickly add income, expense, transfer, and other transaction records                                  |
| Transactions         | List filtering/sorting        | Filter and sort by time, category, status, and other fields                                           |
| Transactions         | Batch operations              | Batch update categories, statuses, and other actions provided by the UI                               |
| Transactions         | Refund/reversal linking       | Supports linking refunds or reversals to the original transaction for reconciliation and traceability |
| Repayment Management | Debt management               | Maintain debt records such as loans, installments, and credit bills                                   |
| Repayment Management | Repayment ledger              | Record repayments and update balances, periods, and related status automatically                      |
| Repayment Management | Repayment calculation         | Assisted calculations such as minimum payment and installment amount, based on page capabilities      |
| Smart Budget         | Budget plans and tracking     | Category-level budget tracking and execution feedback                                                 |
| Smart Budget         | Overspending alerts           | Overspending prompts and feedback loop, based on UI presentation                                      |
| Dashboard            | Overview and trends           | Net worth / monthly balance, trends, category structures, and more                                    |
| Assistant            | Natural-language Q&A          | Supports finance-related questions and analysis                                                       |
| Assistant            | Bill/screenshot recognition   | Supports uploading bills or screenshots for structured extraction                                     |
| Assistant            | AI-assisted categorization    | Assists with transaction categorization and suggestions                                               |
| Assistant            | Credit Manager mode           | Displays credit results in card format and can carry them into repayment management for prefilling    |
| AI Settings          | OpenAI-compatible integration | Supports custom Base URL / API Key / Model                                                            |
| WebDAV               | Backup to WebDAV              | Supports backup upload/download and displays process status and completion notifications              |
| WebDAV               | Bill attachment upload        | Optionally uploads receipts, screenshots, and other attachments to WebDAV                             |

> Note: This is an overview of implemented capabilities based on the current repository UI/code. Details are subject to the actual pages and version updates.

---

## Quick Start

### Docker Compose

The repository includes `docker-compose.yml`, which can be started directly by default:

```bash
docker compose up -d
```
