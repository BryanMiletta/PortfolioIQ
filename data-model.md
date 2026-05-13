# Data Model

## Data Model Goals

The data model should support a web-first portfolio analysis app that can later expand to mobile.

It should make it easy to track:

- Users
- Portfolios
- Assets
- Holdings
- Transactions
- Prices
- Allocation targets
- Analysis snapshots
- AI-generated insights
- Review history

The model should be compatible with Supabase/Postgres and TypeScript type generation.

## Core Entity Relationship

High-level relationship:

```text
user
  └── portfolio
        ├── holding
        │     └── asset
        ├── transaction
        ├── allocation_target
        └── analysis_snapshot
                └── insight
```

A user can have many portfolios. A portfolio can contain many holdings. A holding links one asset to one portfolio. Transactions update holdings over time. Analysis snapshots preserve portfolio state and AI-generated review output at a point in time.

## Entities

## users

Supabase Auth should own the primary user identity. Application tables should reference the authenticated user id.

Recommended fields:

| Field | Type | Notes |
|---|---:|---|
| id | uuid | Supabase auth user id |
| email | text | Optional cached display value |
| display_name | text | Optional |
| created_at | timestamptz | Default now |
| updated_at | timestamptz | Default now |

## portfolios

A portfolio is a collection of holdings grouped for analysis.

| Field | Type | Notes |
|---|---:|---|
| id | uuid | Primary key |
| user_id | uuid | Owner |
| name | text | Example: Retirement, Brokerage, Crypto |
| description | text | Optional |
| base_currency | text | Default `USD` |
| portfolio_type | text | Optional: taxable, retirement, crypto, custom |
| is_archived | boolean | Default false |
| created_at | timestamptz | Default now |
| updated_at | timestamptz | Default now |

## assets

An asset is an individual investable or tracked item.

| Field | Type | Notes |
|---|---:|---|
| id | uuid | Primary key |
| symbol | text | Ticker or unique symbol when available |
| name | text | Human-readable asset name |
| asset_type | text | stock, etf, mutual_fund, bond, cash, crypto, real_estate, alternative, other |
| currency | text | Default `USD` |
| exchange | text | Optional |
| sector | text | Optional |
| industry | text | Optional |
| metadata | jsonb | Flexible external data |
| created_at | timestamptz | Default now |
| updated_at | timestamptz | Default now |

Notes:

- Assets may be global/shared later, but MVP can keep user-created assets simple.
- Cash can be represented as an asset to keep holdings consistent.

## holdings

A holding connects a portfolio to an asset.

| Field | Type | Notes |
|---|---:|---|
| id | uuid | Primary key |
| user_id | uuid | Owner |
| portfolio_id | uuid | Parent portfolio |
| asset_id | uuid | Asset being held |
| quantity | numeric | Current quantity if using position-based MVP |
| average_cost | numeric | Optional, can be calculated later from transactions |
| cost_basis | numeric | Optional |
| current_price | numeric | Optional cached price |
| current_value | numeric | Optional cached value |
| target_allocation_pct | numeric | Optional holding-specific target |
| notes | text | User thesis or notes |
| is_active | boolean | Default true |
| created_at | timestamptz | Default now |
| updated_at | timestamptz | Default now |

Notes:

- MVP can start with manual holdings.
- Later versions should calculate holdings from transactions.
- Avoid relying only on cached `current_value`; it should be recalculable from quantity and price.

## transactions

Transactions are the durable source of truth for position changes.

| Field | Type | Notes |
|---|---:|---|
| id | uuid | Primary key |
| user_id | uuid | Owner |
| portfolio_id | uuid | Parent portfolio |
| asset_id | uuid | Related asset |
| holding_id | uuid | Optional link to holding |
| transaction_type | text | buy, sell, dividend, interest, deposit, withdrawal, transfer, fee, split, adjustment |
| transaction_date | date | Effective date |
| quantity | numeric | Optional depending on type |
| price | numeric | Price per unit |
| amount | numeric | Total amount |
| fees | numeric | Optional |
| currency | text | Default `USD` |
| notes | text | Optional |
| source | text | manual, csv, brokerage, system |
| created_at | timestamptz | Default now |
| updated_at | timestamptz | Default now |

## asset_prices

Historical price table for assets.

| Field | Type | Notes |
|---|---:|---|
| id | uuid | Primary key |
| asset_id | uuid | Asset |
| price_date | date | Date of price |
| close_price | numeric | Closing price |
| currency | text | Default `USD` |
| source | text | manual, provider, import |
| created_at | timestamptz | Default now |

Recommended constraint:

```text
unique(asset_id, price_date, source)
```

## allocation_targets

Portfolio-level allocation targets.

| Field | Type | Notes |
|---|---:|---|
| id | uuid | Primary key |
| user_id | uuid | Owner |
| portfolio_id | uuid | Parent portfolio |
| target_type | text | asset, asset_type, sector, custom_category |
| target_key | text | Example: ETF, Technology, AAPL |
| target_pct | numeric | Target percentage |
| min_pct | numeric | Optional lower bound |
| max_pct | numeric | Optional upper bound |
| created_at | timestamptz | Default now |
| updated_at | timestamptz | Default now |

## analysis_snapshots

Saved portfolio review state.

| Field | Type | Notes |
|---|---:|---|
| id | uuid | Primary key |
| user_id | uuid | Owner |
| portfolio_id | uuid | Parent portfolio |
| snapshot_date | date | Review date |
| total_value | numeric | Portfolio value at snapshot |
| cash_value | numeric | Optional |
| holdings_count | integer | Count at snapshot |
| top_holdings | jsonb | Saved summary |
| allocation_summary | jsonb | Asset type, sector, account, or custom breakdown |
| performance_summary | jsonb | Return/change data |
| risk_summary | jsonb | Concentration, volatility, missing data, etc. |
| ai_summary | text | Generated review summary |
| status | text | draft, complete, error |
| created_at | timestamptz | Default now |
| updated_at | timestamptz | Default now |

Notes:

- Use snapshots to keep monthly reviews fast.
- Snapshot data can duplicate calculated values intentionally because it preserves historical state.

## insights

AI or rules-generated observations tied to a snapshot.

| Field | Type | Notes |
|---|---:|---|
| id | uuid | Primary key |
| user_id | uuid | Owner |
| portfolio_id | uuid | Parent portfolio |
| analysis_snapshot_id | uuid | Related snapshot |
| insight_type | text | concentration, allocation, performance, missing_data, change, note |
| severity | text | info, watch, warning, critical |
| title | text | Short label |
| body | text | Explanation |
| supporting_data | jsonb | Metrics used to generate insight |
| created_at | timestamptz | Default now |

## watchlist_items

Optional MVP/later feature.

| Field | Type | Notes |
|---|---:|---|
| id | uuid | Primary key |
| user_id | uuid | Owner |
| asset_id | uuid | Asset being watched |
| notes | text | Optional |
| target_price | numeric | Optional |
| created_at | timestamptz | Default now |
| updated_at | timestamptz | Default now |

## imports

Tracks CSV or external data imports.

| Field | Type | Notes |
|---|---:|---|
| id | uuid | Primary key |
| user_id | uuid | Owner |
| portfolio_id | uuid | Optional target portfolio |
| import_type | text | csv, brokerage, manual_bulk |
| source_name | text | Optional |
| status | text | pending, processing, complete, failed |
| row_count | integer | Optional |
| error_message | text | Optional |
| created_at | timestamptz | Default now |
| updated_at | timestamptz | Default now |

## Calculation Rules

## Portfolio Value

```text
portfolio_value = sum(holding.quantity * latest_asset_price)
```

Include cash as either:

1. A cash asset and holding, preferred for consistency, or
2. A separate cash balance field, simpler but less flexible.

Preferred direction: represent cash as an asset type.

## Allocation Percentage

```text
allocation_pct = holding.current_value / portfolio.total_value
```

Allocation can be calculated by:

- Asset
- Asset type
- Sector
- Industry
- Custom category
- Portfolio

## Change Since Last Snapshot

```text
change = current_snapshot.metric - previous_snapshot.metric
change_pct = change / previous_snapshot.metric
```

Use this for:

- Total value
- Holding value
- Allocation percentage
- Top holdings
- Cash percentage
- Concentration risk

## Concentration Logic

Initial rules can be simple and configurable:

- Flag any single holding above a defined threshold.
- Flag top 5 holdings if they exceed a defined share of portfolio value.
- Flag missing sector or asset type classifications.
- Flag large month-over-month allocation changes.

Thresholds should live in configuration or shared logic, not inside UI components.

## TypeScript Types

Generate or maintain shared types for:

- `Portfolio`
- `Asset`
- `Holding`
- `Transaction`
- `AssetPrice`
- `AllocationTarget`
- `AnalysisSnapshot`
- `Insight`

These should be reusable by web and future mobile apps.

## Supabase Rules

Use Row Level Security.

Minimum rule:

- A user can only read/write rows where `user_id = auth.uid()`.

For shared/global assets, either:

- Allow read access to global assets, or
- Keep assets user-scoped in MVP and revisit later.

## Performance Notes

- Save analysis snapshots instead of recalculating every review from scratch.
- Cache latest price and current value where useful, but keep calculations reproducible.
- Avoid rendering heavy market widgets by default.
- Prefer focused tables and plain text summaries for recurring analysis views.

## Open Data Model Decisions

- Whether `accounts` should be separate from `portfolios` in MVP.
- Whether assets are global or user-owned initially.
- Whether transaction-based accounting is required in v1 or added after manual holdings.
- Which external market data provider to use.
- Whether AI outputs are stored as `insights`, `analysis_snapshots`, or both.
