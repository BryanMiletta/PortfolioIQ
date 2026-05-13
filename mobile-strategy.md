# Mobile Strategy

## Strategy Summary

Build the product as a web application first, while making architectural choices that allow a future mobile app to reuse the same business logic, data model, API contracts, and TypeScript types.

Recommended path:

1. Build web MVP with **Next.js + React + TypeScript**.
2. Use **Tailwind + shadcn/ui** for fast, clean web UI development.
3. Use **Supabase** for database, auth, and backend services.
4. Host web app on **Vercel**.
5. Use a monorepo so future mobile can live beside the web app.
6. Add mobile later using **Expo + React Native**.
7. Keep shared business logic in reusable packages from day one.

## Recommended Monorepo Structure

```text
repo-root/
  apps/
    web/
      # Next.js app
    mobile/
      # Expo app, added later
  packages/
    shared/
      # Business logic, calculations, types, constants
    db/
      # Supabase schema, generated types, db helpers
    ui/
      # Optional shared design primitives later
  docs/
    product-logic.md
    data-model.md
    mobile-strategy.md
  AGENTS.md
  package.json
  turbo.json
```

## Why Web First

Web-first is the best starting point because:

- It is faster to build and iterate.
- Vercel deployment is straightforward.
- Next.js works well with Supabase.
- Admin/review workflows are easier to design on desktop first.
- Portfolio analysis often benefits from larger screens, tables, and detailed summaries.
- Codex can work effectively from a well-documented GitHub repo.

## Why React/Next.js Helps Future Mobile

React web and React Native are not identical, but choosing React + TypeScript now improves portability because the app can reuse:

- TypeScript types
- Portfolio calculation logic
- Data validation logic
- Supabase schema and generated types
- API contracts
- AI prompt-building utilities
- Date/currency/percentage formatting helpers
- Test cases
- Product documentation

Do not assume UI components can be copied directly from web to mobile. The reusable layer is primarily business logic, data access patterns, types, and product behavior.

## Architecture Rules

### Keep Business Logic Out of UI Components

Bad pattern:

```text
apps/web/components/PortfolioPage.tsx contains allocation math, concentration rules, and AI prompt logic.
```

Preferred pattern:

```text
packages/shared/portfolio/calculateAllocation.ts
packages/shared/portfolio/detectConcentration.ts
packages/shared/analysis/buildMonthlyReview.ts
apps/web/components/PortfolioPage.tsx only renders the result.
```

### Keep Platform-Specific Code Thin

The web app should handle:

- Routing
- Layout
- Web-specific UI
- Forms
- Server rendering where useful

The future mobile app should handle:

- Mobile navigation
- Native UI
- Touch interactions
- Push notifications
- Offline cache where needed

Shared packages should handle:

- Portfolio calculations
- Data types
- Validation schemas
- Formatting helpers
- Analysis rules
- Prompt construction
- Testable product logic

## Suggested Tech Stack

## Web MVP

- Next.js
- React
- TypeScript
- Tailwind CSS
- shadcn/ui
- Supabase
- Vercel

## Future Mobile

- Expo
- React Native
- TypeScript
- Supabase client or shared API layer
- Native navigation
- Push notifications later

## Shared Tooling

- pnpm or npm workspaces
- Turborepo if useful
- Zod for validation schemas
- Vitest for shared package tests
- ESLint and Prettier
- Supabase generated types

## Mobile-Ready Product Decisions

To avoid a painful rewrite later:

1. Use TypeScript everywhere.
2. Put portfolio logic in `packages/shared`.
3. Put database types and helpers in `packages/db`.
4. Avoid direct database calls from UI components.
5. Keep AI prompt logic in shared/server code, not components.
6. Use clear API boundaries.
7. Design screens around reusable product concepts: portfolio, asset, holding, transaction, snapshot, insight.
8. Make all calculations testable without rendering the UI.

## Mobile App Scope Later

The future mobile app should focus on quick review and monitoring, not replacing all desktop workflows immediately.

Good mobile features:

- Portfolio summary
- Current value
- Allocation overview
- Top movers
- Watchlist
- Monthly review summary
- Saved insights
- Push alerts
- Quick notes
- Simple manual updates

Features better suited to web first:

- Bulk imports
- Large tables
- Detailed transaction cleanup
- Complex analysis setup
- Advanced reporting
- Admin/configuration workflows

## Responsive Web Bridge

Before building native mobile, the web app should be responsive enough for basic mobile browser usage.

This gives the product:

- Faster validation on mobile use cases
- A bridge before investing in Expo
- Better usability from ChatGPT/Codex on the go
- A way to learn which mobile workflows matter most

## Codex Workflow

Codex should operate from the repo, not from chat memory.

The repo should include:

- `AGENTS.md`
- `docs/product-logic.md`
- `docs/data-model.md`
- `docs/mobile-strategy.md`

Codex should be instructed to:

1. Read `AGENTS.md` first.
2. Read all docs in `/docs` before coding.
3. Use Plan mode before making major changes.
4. Confirm intended file changes before implementation when the change is broad.
5. Keep business logic in shared packages.
6. Add tests for calculations and product rules.
7. Avoid large rewrites unless explicitly requested.

## Recommended First Build Order

1. Create repo and monorepo structure.
2. Add `AGENTS.md` and docs.
3. Create Next.js web app.
4. Add Supabase setup.
5. Implement auth.
6. Implement portfolio CRUD.
7. Implement asset and holding models.
8. Implement shared calculation functions.
9. Build portfolio dashboard.
10. Add manual holdings entry.
11. Add monthly analysis snapshot.
12. Add AI-generated review summary.
13. Add CSV import.
14. Add responsive mobile web improvements.
15. Add Expo mobile app later.

## Do Not Do Yet

Avoid these until the web product is stable:

- Native mobile app first
- Brokerage integrations before the data model is stable
- Complex trading/rebalancing workflows
- Heavy charting before core analysis works
- Platform-specific business logic
- AI features that cannot cite or reference underlying portfolio data

## Success Criteria Before Starting Native Mobile

Start the Expo mobile app after the web version has:

- Stable portfolio, asset, holding, transaction, and snapshot models
- Working Supabase auth and RLS
- Shared TypeScript calculation package
- Monthly review workflow
- Responsive mobile web experience
- Clear evidence of which mobile workflows are valuable
- Tests around portfolio calculations and analysis rules

