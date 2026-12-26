# Budget Manager

A personal finance and budgeting app I built to bring everyday money tracking into one clean, practical interface. I wanted more than a basic expense tracker: I wanted one place to record income and spending, understand where my money goes, manage multiple wallets and cards, plan upcoming expenses, and keep recurring subscriptions under control.

The project is a self-contained web app. The complete application lives in **`index.html`** and runs directly in a modern browser without a backend, database, build step, or framework.

> **Interface language:** Turkish  
> **Currency and number formatting:** Turkish lira (TRY), formatted with the browser's `Intl` API  
> **Storage:** Browser `localStorage`

---

## Contents

- [Project Overview](#project-overview)
- [Why I Built It](#why-i-built-it)
- [Features](#features)
  - [Dashboard](#1-dashboard)
  - [Transactions](#2-transactions)
  - [Wallets and Cards](#3-wallets-and-cards)
  - [Weekly Spending Planner](#4-weekly-spending-planner)
  - [Monthly Category Budgets](#5-monthly-category-budgets)
  - [Subscriptions and Recurring Payments](#6-subscriptions-and-recurring-payments)
  - [Shared Payments and Cashback](#7-shared-payments-and-cashback)
  - [Calendar](#8-calendar)
  - [Personalization and Data Management](#9-personalization-and-data-management)
- [Design and User Experience](#design-and-user-experience)
- [How the App Works](#how-the-app-works)
- [Data Model](#data-model)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Deploying with GitHub Pages](#deploying-with-github-pages)
- [Privacy and Security](#privacy-and-security)
- [Current Limitations](#current-limitations)
- [Possible Future Improvements](#possible-future-improvements)

---

## Project Overview

Budget Manager is a browser-based personal finance tool designed to help me keep track of my financial activity without relying on a complicated external service.

I combined several related workflows into one application:

- Recording income, expenses, transfers, and credit-card payments.
- Tracking balances across cash, bank accounts, and different card types.
- Reviewing monthly financial activity and spending patterns.
- Setting monthly category limits and weekly spending plans.
- Keeping track of subscriptions, recurring bills, promotional prices, shared costs, and cashback.
- Exporting financial records and creating a complete local backup.

The app is intentionally lightweight. There is no account registration, server-side processing, external database, or installation process. I can open `index.html` in a browser and start using it.

## Why I Built It

I wanted a finance app that reflects the way people actually manage money. Spending does not always happen from one account, subscriptions do not always have one fixed price, and some expenses are shared with other people.

A simple list of transactions is not enough to understand those situations. That is why I brought transaction tracking, wallet management, budgeting, and recurring-payment logic together.

My main goals were:

1. **Clarity:** Make income, expenses, balances, and upcoming payments easy to understand.
2. **Flexibility:** Support multiple wallets and different kinds of cards.
3. **Planning:** Let me plan expenses before they happen, not just record them afterwards.
4. **Practical subscription tracking:** Account for discounts, free periods, shared costs, and cashback.
5. **Personal control:** Keep data in the browser and provide export and restore options.
6. **A considered interface:** Make the app feel at home on both mobile and desktop screens.

---

## Features

### 1. Dashboard

The dashboard gives me a quick overview of my financial activity for the selected month.

It brings together:

- Total income.
- Total expenses, adjusted for recorded shared-payment reimbursements.
- Net monthly activity.
- Expenses paid by another person, shown separately.
- Spending breakdown by category.
- Category budget progress.
- Daily income and expense trends.
- A cumulative view of income and spending across the month.
- A comparison of income and expenses across recent months.
- The highest daily income and expense values.
- Upcoming subscription renewals.

I can move between months and, where applicable, filter activity by wallet.

### 2. Transactions

The transaction module is where I record and review everyday financial activity.

**Supported transaction types**

| Type | Purpose |
|---|---|
| Income | Money received |
| Expense | Money spent |
| Transfer | Moving money between wallets |
| Credit-card payment | Paying a credit-card balance |
| Shared-payment reimbursement | Recording another person's contribution to a shared expense |
| Paid by someone else | Recording a recurring expense that another person covers |

For a regular income or expense, I can enter:

- Amount.
- Date.
- Category.
- Wallet.
- Optional note.

I can also edit or delete saved transactions.

**Default expense categories**

- Groceries
- Food
- Transport
- Bills
- Rent
- Subscriptions
- Health
- Entertainment
- Shopping
- Other

**Default income categories**

- Salary
- Additional income
- Cashback
- Other

Transfers are handled separately from income and expenses so that moving money between my own wallets does not incorrectly appear as new income or spending.

Amounts are parsed into integer kuruş values for calculations and formatted as TRY for display.

### 3. Wallets and Cards

I can create multiple wallets and cards and give each one its own name, color, and details.

**Supported wallet and card types**

| Type | How it is used |
|---|---|
| Cash | Tracks cash balance |
| Bank account / debit card | Tracks money held in a bank account |
| Credit card | Tracks card spending as debt |
| Transit card | Tracks a transport-card balance |
| Meal / stored-value card | Tracks a prepaid or stored-value balance |
| Identity card | Stores card information; excluded from financial totals |
| Other card | Stores membership or similar card information; excluded from financial totals |

Wallet management includes:

- Creating, editing, and deleting wallets.
- Setting an opening balance.
- Assigning a color and card appearance.
- Recording cardholder and card details.
- Showing masked card numbers and revealing them when needed.
- Storing and formatting an IBAN.
- Checking an IBAN using its checksum structure.
- Copying a saved IBAN.
- Viewing wallet-specific monthly income and expenses.
- Reviewing balances across financial wallets.

**Credit-card tracking**

Credit cards have a separate debt-oriented balance behavior:

- Purchases recorded against a credit card increase the amount owed.
- The app displays the outstanding debt.
- If a card limit is entered, it can show debt, limit, and remaining available credit.
- Statement and payment-day details can be stored.
- I can record a full or partial payment from another wallet.
- Credit-card payments are represented as transfers between the paying wallet and the credit-card wallet, rather than as a second ordinary expense.

Identity cards and other non-financial cards are excluded from the wallet balance total.

### 4. Weekly Spending Planner

The weekly planner helps me decide how I intend to spend money before I spend it.

I can:

- Move between weeks.
- Set a spending cap for a week.
- Add planned expenses.
- Give each planned expense a title, amount, category, and wallet.
- Edit or delete a plan.
- Mark a planned expense as completed.
- Carry unfinished plans into the following week.

When I mark a planned expense as completed, the app creates a linked expense transaction. If I undo that completion, the linked transaction is removed as well.

The planner distinguishes between planned expenses and recorded spending, helping me see how much of the weekly allowance has already been used and how much remains.

The weekly cap can be set for an individual week. The app also keeps the last used cap as the default for subsequent planning.

### 5. Monthly Category Budgets

The budget section lets me define a monthly spending limit for each expense category.

For every category, I can:

- Enter a monthly limit.
- Compare recorded spending with that limit.
- See the remaining amount.
- Identify when spending is approaching or exceeding the limit.

Progress bars and warning states make it easier to spot categories that need attention.

### 6. Subscriptions and Recurring Payments

I wanted subscription tracking to handle more than a name and a monthly price. Recurring payments can have different billing cycles, promotional periods, and payment arrangements.

**Supported billing cycles**

- Weekly.
- Monthly.
- Yearly.

For each subscription or recurring expense, I can store:

- Name.
- Amount.
- Billing cycle.
- Category.
- Wallet.
- Next payment date.
- Optional logo or image.
- Optional person or organization paying for it.

The app can calculate an approximate monthly cost and an estimated annual cost at the regular price.

**Promotional pricing and free periods**

I can define a promotion with:

- A number of promotional billing periods.
- A promotional amount.

This supports scenarios such as:

- A few free billing periods followed by the normal price.
- A discounted first payment followed by the regular amount.
- A temporary offer that expires after a defined number of renewals.

A subscription with a zero amount is also supported.

**Recurring transaction handling**

When the app runs its due-date check, it processes active subscriptions whose next payment date has arrived. It creates the corresponding transaction and advances the next payment date according to the selected billing cycle.

Upcoming renewals within the next 14 days are highlighted.

I can pause, resume, edit, or delete a subscription.

### 7. Shared Payments and Cashback

This is one of the more specific parts of the app. I wanted to represent shared subscription costs without treating every incoming contribution as ordinary income.

**Shared subscription costs**

I can specify another person's name and the amount they are expected to pay.

The app can then:

- Keep the full subscription cost visible.
- Calculate my own share.
- Track pending contributions.
- Mark a contribution as received.
- Reduce the effective subscription expense through a linked reimbursement record.

The reimbursement is treated as a reduction of the related expense, rather than ordinary income.

**Subscriptions paid by someone else**

I can also record subscriptions that are fully paid by another person. These remain visible in the subscription list but are not deducted from my wallet balances as my own expense.

**Cashback**

For a subscription, I can enter an expected cashback amount and choose whether it is:

- One-time.
- Repeated for each eligible payment period.

When the cashback arrives, I can mark it as received. The app then creates an income transaction in the selected wallet. The cashback can be reversed from the subscription control if it was marked by mistake.

### 8. Calendar

The calendar gives me another way to explore financial activity.

It includes:

- A monthly calendar view.
- Daily income and expense indicators.
- Month-to-month navigation.
- Day selection.
- A view of transactions associated with the selected date.

This makes it easier to connect spending activity with specific days instead of reviewing only a chronological list.

### 9. Personalization and Data Management

**Appearance**

I can choose between:

- Automatic theme, based on the operating system preference.
- Light theme.
- Dark theme.

**Privacy display**

The app includes a privacy mode that visually blurs monetary values in the interface. This is useful when I do not want amounts to be immediately visible on screen.

This is a display feature, not encryption or access control.

**Navigation**

The navigation area displays five pages at a time. I can choose which pages appear and change their order. I can also restore the default order.

**CSV export**

I can export either all transactions or transactions from the selected month.

The CSV contains fields such as:

- Date.
- Transaction type.
- Category.
- Amount.
- Wallet or payer.
- Destination wallet.
- Note.

The exported file uses a semicolon-separated structure and Turkish decimal formatting, making it convenient to open in spreadsheet applications such as Excel or Numbers.

**Full JSON backup and restore**

The JSON backup contains the complete app state, including transactions, wallets, cards, subscriptions, budgets, plans, and related settings.

I can select a previously exported JSON file and restore it. Restoring replaces the current app data, so I should keep a separate backup before doing so.

---

## Design and User Experience

I designed the interface around a compact, card-based layout with a restrained visual language.

### Visual direction

- System-first typography using the native system font stack, including Apple-oriented font fallbacks.
- Soft surfaces and subtle borders.
- Rounded cards, controls, and modal sheets.
- A blue accent color for primary actions.
- Distinct colors for income, expenses, and warnings.
- Light and dark color schemes.
- Semi-transparent navigation with background blur.
- Custom wallet and card visuals with gradients and patterns.

### Responsive layout

The app adapts its navigation and content layout to the available screen width.

**On smaller screens**

- Navigation is fixed near the bottom.
- The main content uses compact spacing.
- Dialogs behave like bottom sheets.
- Touch targets are enlarged for touch input.
- Safe-area insets are respected on supported mobile devices.

**On wider screens**

- Navigation moves to a vertical sidebar.
- The content area expands.
- The dashboard can use a wider, multi-column layout.

### Interaction details

I also included small interaction details to make the app feel more responsive:

- Focus states for keyboard navigation.
- Touch-friendly controls.
- Animated wallet/card interactions.
- Toast messages for short feedback.
- Escape-key handling for dismissing open overlays.
- Reduced-motion awareness for supported animations.

---

## How the App Works

Budget Manager is a client-side application. Its interface and business logic run in the browser.

At a high level:

1. The app reads its saved state from `localStorage`.
2. If no saved state exists, it initializes an empty data structure and creates a default cash wallet.
3. The selected page is rendered using JavaScript.
4. User actions update the in-memory state.
5. Changes are saved back to `localStorage`.
6. The interface is rendered again to reflect the updated state.

The app uses a small set of shared state collections rather than a separate database for each module.

### Money calculations

Amounts are stored as integer kuruş values rather than floating-point lira values. For example, a displayed amount of ₺125.50 is represented internally as `12550`.

This approach reduces common floating-point precision issues in currency calculations.

### Recurring payments

Subscription processing runs when the application initializes. The app checks active subscriptions against the current date, creates due transactions, and advances their next payment dates.

It is not a background service: the browser does not keep processing subscriptions while the app is closed.

---

## Data Model

The main application state is stored under the `bm1` key in `localStorage`.

| State key | Purpose |
|---|---|
| `tx` | Income, expense, transfer, reimbursement, and related transaction records |
| `wal` | Wallets and card records |
| `subs` | Subscription and recurring-payment definitions |
| `bud` | Monthly category budget limits |
| `plans` | Planned weekly expenses |
| `cap` | Weekly spending caps |
| `capDef` | Last used/default weekly cap |
| `tabs` | Selected navigation pages and their order |
| `theme` | Appearance preference |
| `priv` | Privacy-display preference |

The app also keeps related information inside individual records. For example, subscription records can include promotional pricing, shared-payment details, cashback settings, and the next billing date.

Because the data is stored locally, each browser profile has its own independent app data.

---

## Technology Stack

I kept the project dependency-free and built it with browser-native technologies.

| Technology | Role |
|---|---|
| HTML5 | Application structure and semantic elements |
| CSS3 | Layout, responsive behavior, themes, card designs, and animations |
| Vanilla JavaScript (ES6+) | Application state, rendering, calculations, and interactions |
| `localStorage` | Persistent client-side storage |
| SVG | Icons, charts, and interface graphics |
| `Intl.NumberFormat` | Turkish lira currency formatting |
| `Date` API | Date calculations and recurring-payment scheduling |
| File API / `FileReader` | Reading backup and image files |
| Blob / download support | Creating CSV and JSON exports |
| Canvas | Resizing subscription images before storing them |

There is no React, Vue, Angular, build tool, package manager, or external runtime dependency.

---

## Project Structure

The repository is intentionally simple:

```text
repository/
├── index.html
└── README.md
```

The complete application—including its styles, interface markup, and JavaScript logic—is contained in `index.html`.

This makes the project easy to host as a static website and easy to run locally.

---

## Getting Started

### Run locally

1. Clone or download this repository.
2. Open `index.html` in a modern web browser.
3. Start adding wallets, transactions, budgets, and subscriptions.

No dependency installation or compilation is required.

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
cd YOUR-REPOSITORY
```

Then open `index.html`.

> Replace `YOUR-USERNAME` and `YOUR-REPOSITORY` with your GitHub username and repository name.

---

## Deploying with GitHub Pages

Because the app is a static, self-contained HTML project, it can be published with GitHub Pages.

1. Push `index.html` and `README.md` to the root of your GitHub repository.
2. Open the repository's **Settings** page.
3. Select **Pages** from the sidebar.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and the `/ (root)` folder.
6. Save the settings.
7. Wait for GitHub Pages to publish the site, then open the URL shown in the Pages section.

The repository should look like this:

```text
your-repository/
├── index.html
└── README.md
```

---

## Privacy and Security

I designed the app to keep its data in the browser rather than sending it to an application server. However, local storage should not be confused with encrypted storage.

Please keep the following points in mind:

- App data is stored in the browser's `localStorage`.
- Data is not automatically synchronized between devices or browsers.
- Clearing browser data can remove locally stored records.
- Card numbers are stored locally without encryption.
- The app does not ask for or store CVV/CVC values.
- A full JSON backup can contain wallet and card details, including saved card numbers.
- Anyone with access to the same browser profile may be able to access the stored data.
- Privacy mode only blurs amounts in the interface; it does not encrypt the underlying data or protect the app with a password.

I recommend avoiding real sensitive card details and keeping exported backups in a secure location.

Budget Manager is a personal tracking tool. It is not a banking application, payment processor, or financial advisory service.

---

## Current Limitations

I prefer to document the current boundaries of the project clearly:

- **No cloud synchronization:** Data stays in the browser profile where it was created.
- **No user accounts:** There is no sign-in, multi-user access, or remote profile.
- **No backend:** All calculations and recurring-payment processing happen in the browser.
- **No background scheduler:** Due subscriptions are processed when the app runs its initialization logic, not while the app is closed.
- **No bank integration:** Balances are calculated from the transactions entered in the app; bank statements are not fetched automatically.
- **No live exchange rates:** The current implementation is centered on TRY and does not retrieve foreign-exchange rates.
- **No encrypted card storage:** Saved card details are not encrypted.
- **No cross-device backup service:** Moving data to another browser or device requires exporting and restoring a JSON backup.

---

## Possible Future Improvements

There are several directions in which I may expand the project:

- Optional encrypted local data storage.
- A more advanced search and filtering experience.
- Additional reporting and financial insights.
- Multi-currency support.
- Importing transactions from bank statements.
- More flexible recurring-payment rules.
- Improved accessibility and keyboard workflows.
- Optional cloud backup and synchronization.
- More customization options for categories, colors, and dashboard widgets.

These are potential improvements, not features currently included in the app.

---

## Final Note

I built Budget Manager as a practical, lightweight way to understand and organize personal finances. My aim was to combine everyday transaction tracking with the details that are often missing from simple expense trackers: multiple wallets, credit-card debt, weekly plans, category limits, recurring subscriptions, shared payments, and cashback.

The project is deliberately self-contained: **open `index.html`, use it in the browser, and keep control of your own data.**
