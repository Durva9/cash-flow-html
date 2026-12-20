# 💰 CashFlow — Track Expenses & Split with Friends

CashFlow is a simple, responsive personal expense tracker that helps you manage your spending, record money received, and keep track of shared expenses with friends.

The application provides a clear financial overview, making it easier to understand your expenses, monitor outstanding balances, and see who owes whom.

## ✨ Features

### 📊 Dashboard
- View total expenses at a glance.
- See how much you owe others.
- See how much others owe you.
- View individual friend balances.
- Navigate quickly between application sections.

### 💸 Expense Tracking
- Add expenses with descriptions and amounts.
- Organize expenses into categories:
  - Food
  - Transport
  - Shopping
  - Entertainment
  - Bills
  - Health
  - Education
  - Other
- Select payment mode: Cash or Online.
- Record the date of each expense.
- View total spending and expense count.
- See spending summaries by category and payment mode.
- Delete expense entries when needed.

### 👥 Friend Management
- Add friends with their names and optional email addresses.
- View your friends in one place.
- Open individual friend accounts to manage shared balances.

### 🤝 Friend Settlements (Hisab)
- Record shared expenses and money transactions with friends.
- Track amounts under:
  - You Owe
  - Owed to You
- Add descriptions, categories, amounts, and dates.
- View individual balances for each friend.
- Delete entries when they are no longer needed.

### 💵 Money Received
- Record money received from other people.
- Add the amount, sender, date, and payment mode.
- View the total money received.
- Maintain a history of received payments.
- Delete recorded entries.

### 💾 Local Data Storage
- Automatically saves application data using the browser's LocalStorage API.
- Retains expenses, friends, shared balances, and received payments after refreshing the page.
- No account registration or backend server is required.

### 📱 Responsive Interface
- Clean, minimal dashboard design.
- Mobile-friendly layout.
- Bottom navigation for easy access.
- Reusable cards, forms, and interface components.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Styling and responsive layouts |
| JavaScript (Vanilla JS) | Application logic and interactions |
| LocalStorage API | Persistent browser-side data storage |
| Google Fonts | Space Grotesk and DM Sans typography |
| SVG | Interface icons and visual elements |

## 📂 Project Structure

```text
cash-flow-html/
│
├── index.html          # Landing page
├── dashboard.html      # Financial overview
├── expenses.html       # Expense management
├── friends.html        # Friend management
├── hisab.html          # Individual friend balances
├── profile.html        # Profile and money received
│
├── shared.css          # Shared styling and design system
├── shared.js           # Shared state, helpers and navigation
│
└── README.md
```

## 🚀 Getting Started

### Prerequisites

You only need:
- A modern web browser (Chrome, Firefox, Edge, or Safari).
- Git (optional, for cloning the repository).

No Node.js installation, database, or additional dependencies are required.

### 1. Clone the Repository

```bash
git clone https://github.com/Durva9/cash-flow-html.git
```

### 2. Navigate to the Project Folder

```bash
cd cash-flow-html
```

### 3. Run the Application

Open `index.html` in your browser.

Alternatively, use the VS Code Live Server extension to launch the application locally.

You can also start a simple Python server:

```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

## 📖 How to Use

1. Open the application through `index.html`.
2. Navigate to the Dashboard.
3. Visit **My Expenses** to add and categorize your expenses.
4. Visit **My Friends** to add friends.
5. Select a friend to open their individual Hisab page.
6. Add transactions and choose whether you owe money or are owed money.
7. Visit the Dashboard to review your overall expenses and friend balances.
8. Open **Profile** to record money received.
9. Refresh the browser to verify that your data remains saved.

## 🗄️ Data Storage

CashFlow uses browser LocalStorage to save application data.

The application stores its state under the following key:

```javascript
cashflow_state
```

The stored state contains:

```javascript
{
  expenses: [],
  friends: [],
  hisab: {},
  received: []
}
```

All application data is stored locally in the browser. It is not automatically synchronized between different browsers or devices.

Clearing browser site data may permanently remove the saved application data.

## 🎯 Learning Objectives

This project demonstrates practical implementation of:

- DOM manipulation.
- JavaScript event handling.
- CRUD operations.
- Arrays and objects.
- LocalStorage integration.
- Dynamic UI rendering.
- Form validation.
- Expense calculation and categorization.
- Financial balance calculations.
- Reusable CSS components.
- Responsive web design.

## 🔮 Future Enhancements

Potential improvements include:

- Edit existing expense and settlement entries.
- Add expense charts and monthly spending reports.
- Search and filter transactions.
- Export financial reports to CSV or PDF.
- Add recurring expenses.
- Introduce user authentication.
- Integrate a backend and database.
- Add cloud synchronization across devices.
- Implement expense splitting among multiple friends.
- Add payment reminders and settlement history.


---

⭐ If you find this project useful, consider giving the repository a star!
