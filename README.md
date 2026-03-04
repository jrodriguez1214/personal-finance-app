# MyFinance — Personal Finance Manager

A clean, simple personal finance app that runs entirely in your browser. Track income, expenses, set budgets, and visualize your spending — no server required.

## Features

- **Balance overview** — See your current balance, total income, and total expenses at a glance
- **Add income & expenses** — Big, easy-to-tap buttons for quick entry
- **Transaction history** — Filter by type (income/expense) and category
- **Edit & delete** — Hover over any transaction to modify or remove it
- **Monthly budgets** — Set spending limits per category with visual progress bars
- **Charts** — Donut chart for spending breakdown, bar chart for 6-month trends
- **Local storage** — All data stays in your browser, nothing sent to a server
- **Responsive** — Works on desktop, tablet, and mobile

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/personal-finance-app.git
   ```
2. Open `index.html` in your browser — that's it.

No build tools, no dependencies, no server.

## Project Structure

```
personal-finance-app/
├── index.html    # App structure and markup
├── styles.css    # Styling — soft color palette, responsive layout
├── app.js        # All application logic, data management, charts
├── .gitignore    # OS/editor file exclusions
└── README.md     # This file
```

## Design

- **Soft color palette** — Muted greens, reds, and indigo accents on a light gray background
- **Clean typography** — System font stack for fast rendering and native feel
- **Separation** — Cards, borders, and whitespace keep sections distinct
- **Big buttons** — Primary actions are large and easy to tap on any device
- **No emojis** — Letter icons and SVG arrows for a professional look

## Tech Stack

- HTML5
- CSS3 (custom properties, grid, flexbox)
- Vanilla JavaScript (ES6+)
- localStorage for persistence
- SVG for charts (no external libraries)

## Categories

**Income:** Salary, Freelance, Investment, Gift, Refund, Other Income

**Expenses:** Food & Dining, Groceries, Transport, Housing, Utilities, Entertainment, Shopping, Health, Education, Subscriptions, Travel, Personal Care, Insurance, Savings, Other Expense

## License

MIT
