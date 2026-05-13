# Product Logic

## Product Working Name

Current name direction: **PortfolioAI** or **PortfolioIQ**.

Preferred positioning: an intelligent portfolio analysis app that helps users understand what they own, how their investments are performing, and what risks, concentration, or allocation gaps may exist.

Potential GitHub repo description:

> AI-assisted portfolio analysis app for tracking assets, holdings, performance, allocation, risk, and recurring investment reviews. Built web-first with a shared TypeScript core so the product can expand to mobile later.

## Product Goal

Build a web-based portfolio analysis application first, with a clear path to a future mobile app.

The app should help a user answer questions such as:

- What assets do I own?
- What portfolios or accounts are those assets part of?
- How has my portfolio changed over time?
- What is my current allocation by asset, sector, account, strategy, or risk category?
- Where am I over-concentrated?
- What changed since my last review?
- What should I look at next during a monthly portfolio review?

The product should emphasize analysis, clarity, and repeatable review workflows. It should not make autonomous trading decisions.

## Core Terminology

### Portfolio

A **portfolio** is a collection of assets grouped for analysis.

Examples:

- Retirement portfolio
- Brokerage portfolio
- Crypto portfolio
- Total net-worth investment portfolio
- A model portfolio or strategy

A portfolio can contain many holdings. A user may have multiple portfolios.

### Asset

An **asset** is an individual investable item or tracked item.

Examples:

- Stock
- ETF
- Mutual fund
- Bond
- Cash
- Crypto
- Real estate or alternative asset, if supported later

An asset is not the same thing as a portfolio. A portfolio is the container; assets are the things inside it.

### Holding

A **holding** is the relationship between a portfolio and an asset.

Example: A user may own Apple stock as a holding inside a taxable brokerage portfolio.

The same asset can appear in multiple portfolios or accounts.

### Transaction

A **transaction** is an event that changes a holding.

Examples:

- Buy
- Sell
- Dividend
- Interest
- Deposit
- Withdrawal
- Transfer
- Fee
- Split

Transactions are the durable source of truth for how positions changed over time.

### Snapshot

A **snapshot** is a saved view of portfolio value and analysis at a point in time.

Snapshots are useful for recurring monthly analysis, performance comparisons, and faster app performance.

## Product Principles

1. **Analysis-first, not trading-first**
   - The app should explain portfolio state, risks, allocation, and changes.
   - It should not execute trades or imply guaranteed outcomes.

2. **Web-first MVP**
   - Build the initial product as a web application.
   - Optimize for fast iteration and easier Codex-driven development.

3. **Mobile-ready architecture**
   - Keep business logic outside React UI components.
   - Put reusable logic in shared TypeScript packages.
   - Design APIs and data models so Expo/React Native can reuse them later.

4. **Clear separation of portfolio, asset, holding, transaction, and analysis**
   - Avoid mixing raw investment data with generated analysis.
   - Make it possible to recalculate analysis from underlying holdings, prices, and transactions.

5. **Recurring review workflow**
   - Support monthly portfolio reviews.
   - Preserve past analyses so the user can compare current state versus previous state.

6. **Performance matters**
   - Avoid slow, overloaded analysis views.
   - Default to plain text and focused tables where possible.
   - Avoid unnecessary stock widgets, heavy charts, or rendering expensive ticker data unless the user explicitly requests it.

7. **Human-in-the-loop insights**
   - AI can summarize, classify, explain, and highlight issues.
   - The user remains responsible for decisions.

## MVP Scope

### Must Have

- User authentication
- Portfolio creation and management
- Asset list
- Holdings by portfolio
- Manual transaction entry or manual position entry
- Current allocation summary
- Portfolio value summary
- Basic performance tracking
- Monthly review generation
- Saved analysis snapshots
- Notes or thesis per asset/holding
- AI-generated portfolio summary using existing portfolio data

### Should Have

- Import from CSV
- Watchlist
- Allocation targets
- Concentration warnings
- Change detection since last snapshot
- Sector/category breakdowns
- Cash tracking
- Benchmark comparison
- Exportable report

### Later

- Brokerage integrations
- Mobile app
- Push notifications
- Price alerts
- Tax-aware analysis
- More advanced risk scoring
- Scenario analysis
- Rebalancing suggestions
- Multi-user household view

## AI Product Logic

AI should be used for:

- Summarizing a portfolio
- Explaining allocation
- Identifying concentration risk
- Highlighting changes since the last review
- Turning raw metrics into readable observations
- Drafting a monthly review
- Explaining terminology in plain language
- Helping the user understand tradeoffs

AI should not:

- Execute trades
- Promise returns
- Present speculative output as fact
- Hide the underlying data behind the conclusion
- Replace user judgment

Every AI insight should be traceable to portfolio data, market data, user notes, or a saved analysis snapshot.

## Monthly Review Logic

A monthly review should answer:

1. What changed since the last review?
2. What assets drove the biggest changes?
3. Is the portfolio still aligned with targets?
4. Are there new concentration risks?
5. Are any assets missing price data or classification data?
6. What should the user review manually?

A monthly review should create a saved `analysis_snapshot` so the app can compare future months without recalculating every historical state from scratch.

## Codex Product Instructions

Codex should read this file before coding product features.

When implementing product logic:

- Do not place business rules directly inside UI components.
- Prefer reusable functions in `packages/shared`.
- Keep database access behind API/server functions.
- Use TypeScript types for portfolio, asset, holding, transaction, snapshot, and analysis objects.
- Write tests for calculations and classification logic.
- Preserve room for future mobile reuse.

## Open Product Decisions

These are not fully decided yet:

- Final app name: PortfolioAI, PortfolioIQ, or another name.
- Whether MVP starts with manual holdings only or includes CSV import immediately.
- Whether live market pricing is included in MVP or mocked/manual initially.
- Whether the first version supports accounts separately from portfolios.
- Whether the app should support only securities first or broader assets like real estate and alternatives.
