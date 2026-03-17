# CryptoMind — AI Binance Trading Copilot

## Overview

CryptoMind is an AI-powered Binance trading copilot and portfolio manager built for the OpenClaw AI Campaign (#AIBinance). It enhances the usage of Binance's suite of products through AI-driven insights, portfolio management, and crypto education.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)
- **Frontend**: React + Vite + Tailwind CSS v4
- **UI**: Shadcn UI components
- **Charts**: Recharts (portfolio allocation)
- **AI**: OpenAI via Replit AI Integrations (gpt-5.2, streaming SSE)
- **Routing**: Wouter
- **State**: TanStack React Query

## Features

1. **AI Copilot** — 3 AI modes (Trading Copilot, Crypto Educator, Portfolio Manager) with streaming SSE responses, conversation history, suggested prompts, Markdown rendering
2. **Portfolio Manager** — Track holdings with real-time PnL calculation, allocation pie chart, add/edit/delete assets
3. **Market Dashboard** — Live market prices for top 10 cryptos with 24h change indicators, price alert system
4. **Dashboard** — Portfolio overview + top movers + quick access to AI Copilot

## Structure

```text
artifacts/
├── api-server/          # Express 5 API server
│   └── src/routes/
│       ├── openai/      # AI conversation + streaming endpoints
│       ├── portfolio/   # Portfolio CRUD + PnL calculation
│       └── market/      # Market prices + price alerts
└── cryptomind/          # React + Vite frontend
    └── src/
        ├── pages/       # DashboardPage, PortfolioPage, MarketPage, CopilotPage
        ├── components/  # AppLayout, UI components
        └── hooks/       # use-chat-stream.ts (SSE streaming)
lib/
├── api-spec/            # OpenAPI spec (openapi.yaml) + Orval config
├── api-client-react/    # Generated React Query hooks
├── api-zod/             # Generated Zod schemas
├── db/                  # Drizzle ORM schema + DB connection
│   └── schema/          # conversations, messages, portfolio_assets, price_alerts tables
└── integrations-openai-ai-server/  # OpenAI SDK client wrapper
```

## AI System Prompts

Three distinct AI personas in `artifacts/api-server/src/routes/openai/index.ts`:
- **copilot**: Trading analysis, strategies, risk management, technical indicators
- **educator**: Crypto concepts, DeFi, Binance products explained simply
- **portfolio**: Portfolio optimization, DCA planning, rebalancing, Binance Earn

## API Endpoints

- `GET /api/healthz` — Health check
- `GET/POST /api/openai/conversations` — Conversation management
- `GET/DELETE /api/openai/conversations/:id` — Conversation detail/delete
- `POST /api/openai/conversations/:id/messages` — Send message (SSE streaming)
- `GET/POST /api/portfolio/assets` — Portfolio asset CRUD
- `PUT/DELETE /api/portfolio/assets/:id` — Update/delete asset
- `GET /api/portfolio/summary` — Portfolio summary with PnL and allocation
- `GET /api/market/prices` — Top 10 crypto prices
- `GET/POST /api/market/alerts` — Price alerts management
- `DELETE /api/market/alerts/:id` — Delete alert

## Environment Variables

- `DATABASE_URL` — PostgreSQL connection string (auto-provisioned)
- `AI_INTEGRATIONS_OPENAI_BASE_URL` — OpenAI proxy URL (auto-configured)
- `AI_INTEGRATIONS_OPENAI_API_KEY` — OpenAI API key (auto-configured)
- `PORT` — Server port (auto-assigned)
