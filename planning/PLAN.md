# FinAlly — AI Trading Workstation

## Project Specification

## 1. Vision

FinAlly (Finance Ally) is a visually stunning AI-powered trading workstation that streams live market data, lets users trade a simulated portfolio, and integrates an LLM chat assistant that can analyze positions and execute trades on the user's behalf. It looks and feels like a modern Bloomberg terminal with an AI copilot.

This is the capstone project for an agentic AI coding course. It is built entirely by Coding Agents demonstrating how orchestrated AI agents can produce a production-quality full-stack application. Agents interact through files in `planning/`.

## 2. User Experience

### First Launch

The user runs a single Docker command (or a provided start script). A browser opens to `http://localhost:8000`. No login, no signup. They immediately see:

- A watchlist of 10 default tickers with live-updating prices in a grid
- $10,000 in virtual cash
- A dark, data-rich trading terminal aesthetic
- An AI chat panel ready to assist

### What the User Can Do

- **Watch prices stream** — prices flash green (uptick) or red (downtick) with subtle CSS animations that fade
- **View sparkline mini-charts** — price action beside each ticker in the watchlist, accumulated on the frontend from the SSE stream since page load (sparklines fill in progressively)
- **Click a ticker** to see a larger detailed chart in the main chart area
- **Buy and sell shares** — market orders only, instant fill at current price, no fees, no confirmation dialog
- **Monitor their portfolio** — a heatmap (treemap) showing positions sized by weight and colored by P&L, plus a P&L chart tracking total portfolio value over time
- **View a positions table** — ticker, quantity, average cost, current price, unrealized P&L, % change
- **Chat with the AI assistant** — ask about their portfolio, get analysis, and have the AI execute trades and manage the watchlist through natural language
- **Manage the watchlist** — add/remove tickers manually or via the AI chat

### Visual Design

- **Dark theme**: backgrounds around `#0d1117` or `#1a1a2e`, muted gray borders, no pure black
- **Price flash animations**: brief green/red background highlight on price change, fading over ~500ms via CSS transitions
- **Connection status indicator**: a small colored dot (green = connected, yellow = reconnecting, red = disconnected) visible in the header
- **Professional, data-dense layout**: inspired by Bloomberg/trading terminals — every pixel earns its place
- **Responsive but desktop-first**: optimized for wide screens, functional on tablet

### Color Scheme
- Accent Yellow: `#ecad0a`
- Blue Primary: `#209dd7`
- Purple Secondary: `#753991` (submit buttons)

## 3. Architecture Overview

### Single Container, Single Port

```
┌─────────────────────────────────────────────────┐
│  Docker Container (port 8000)                   │
│                                                 │
│  FastAPI (Python/uv)                            │
│  ├── /api/*          REST endpoints             │
│  ├── /api/stream/*   SSE streaming              │
│  └── /*              Static file serving         │
│                      (Next.js export)            │
│                                                 │
│  SQLite database (volume-mounted)               │
│  Background tasks:                              │
│    • market data polling/sim (~500ms)           │
│    • portfolio snapshot recorder (~30s)         │
└─────────────────────────────────────────────────┘
```

- **Frontend**: Next.js with TypeScript, built as a static export (`output: 'export'`), served by FastAPI as static files
- **Backend**: FastAPI (Python), managed as a `uv` project
- **Database**: SQLite, single file at `db/finally.db`, volume-mounted for persistence
- **Real-time data**: Server-Sent Events (SSE) — simpler than WebSockets, one-way server→client push, works everywhere
- **AI integration**: LiteLLM → OpenRouter (Cerebras for fast inference), with structured outputs for trade execution
- **Market data**: Environment-variable driven — simulator by default, real data via Massive API if key provided

### Why These Choices

| Decision | Rationale |
|---|---|
| SSE over WebSockets | One-way push is all we need; simpler, no bidirectional complexity, universal browser support |
| Static Next.js export | Single origin, no CORS issues, one port, one container, simple deployment |
| SQLite over Postgres | No auth = no multi-user = no need for a database server; self-contained, zero config |
| Single Docker container | Students run one command; no docker-compose for production, no service orchestration |
| uv for Python | Fast, modern Python project management; reproducible lockfile; what students should learn |
| Market orders only | Eliminates order book, limit order logic, partial fills — dramatically simpler portfolio math |

---

## 4. Directory Structure

```
finally/
├── frontend/                 # Next.js TypeScript project (static export)
├── backend/                  # FastAPI uv project (Python)
│   └── db/                   # Schema definitions, seed data, migration logic
├── planning/                 # Project-wide documentation for agents
│   ├── PLAN.md               # This document
│   └── ...                   # Additional agent reference docs
├── scripts/
│   ├── start_mac.sh          # Launch Docker container (macOS/Linux)
│   ├── stop_mac.sh           # Stop Docker container (macOS/Linux)
│   ├── start_windows.ps1     # Launch Docker container (Windows PowerShell)
│   └── stop_windows.ps1      # Stop Docker container (Windows PowerShell)
├── test/                     # Playwright E2E tests + docker-compose.test.yml
├── db/                       # Volume mount target (SQLite file lives here at runtime)
│   └── .gitkeep              # Directory exists in repo; finally.db is gitignored
├── Dockerfile                # Multi-stage build (Node → Python)
├── docker-compose.yml        # Optional convenience wrapper
├── .env                      # Environment variables (gitignored, .env.example committed)
└── .gitignore
```

### Key Boundaries

- **`frontend/`** is a self-contained Next.js project. It knows nothing about Python. It talks to the backend via `/api/*` endpoints and `/api/stream/*` SSE endpoints. Internal structure is up to the Frontend Engineer agent.
- **`backend/`** is a self-contained uv project with its own `pyproject.toml`. It owns all server logic including database initialization, schema, seed data, API routes, SSE streaming, market data, and LLM integration. Internal structure is up to the Backend/Market Data agents.
- **`backend/db/`** contains schema SQL definitions and seed logic. The backend lazily initializes the database on first request — creating tables and seeding default data if the SQLite file doesn't exist or is empty.
- **`db/`** at the top level is the runtime volume mount point. The SQLite file (`db/finally.db`) is created here by the backend and persists across container restarts via Docker volume.
- **`planning/`** contains project-wide documentation, including this plan. All agents reference files here as the shared contract.
- **`test/`** contains Playwright E2E tests and supporting infrastructure (e.g., `docker-compose.test.yml`). Unit tests live within `frontend/` and `backend/` respectively, following each framework's conventions.
- **`scripts/`** contains start/stop scripts that wrap Docker commands.

---

## 5. Environment Variables

```bash
# Optional: OpenRouter API key for LLM chat functionality
# If not set, chat is disabled and a "Chat unavailable" message is shown in the UI
OPENROUTER_API_KEY=

# Optional: Massive (Polygon.io) API key for real market data
# If not set, the built-in market simulator is used (recommended for most users)
MASSIVE_API_KEY=

# Optional: Set to "true" for deterministic mock LLM responses (testing)
LLM_MOCK=false
```

### Behavior

- If `MASSIVE_API_KEY` is set and non-empty → backend uses Massive REST API for market data
- If `MASSIVE_API_KEY` is absent or empty → backend uses the built-in market simulator
- If `OPENROUTER_API_KEY` is absent or empty and `LLM_MOCK` is not `true` → chat endpoint returns HTTP 503 with `{"error": "chat_unavailable"}`; frontend shows a disabled chat panel with the message "AI chat requires an OpenRouter API key"
- If `LLM_MOCK=true` → backend returns deterministic mock LLM responses regardless of `OPENROUTER_API_KEY`
- The backend reads `.env` from the project root (mounted into the container or read via docker `--env-file`)
- The app is fully functional (market data, portfolio, trading) without any API keys — only the chat panel requires one

---

## 6. Market Data

### Two Implementations, One Interface

Both the simulator and the Massive client implement the same abstract interface. The backend selects which to use based on the environment variable. All downstream code (SSE streaming, price cache, frontend) is agnostic to the source.

### Simulator (Default)

- Generates prices using geometric Brownian motion (GBM) with configurable drift and volatility per ticker
- Updates at ~500ms intervals
- Correlated moves across tickers (e.g., tech stocks move together)
- Occasional random "events" — sudden 2-5% moves on a ticker for drama
- Starts from realistic seed prices (e.g., AAPL ~$190, GOOGL ~$175, etc.)
- Runs as an in-process background task — no external dependencies

### Massive API (Optional)

- REST API polling (not WebSocket) — simpler, works on all tiers
- Uses the batched snapshot endpoint: `GET /v2/snapshot/locale/us/markets/stocks/tickers?tickers=AAPL,MSFT,...` — all watched tickers in a single request, up to 250 per call
- Free tier (5 calls/min): poll every 15 seconds (one batched request covers the full watchlist)
- Paid tiers: poll every 2-15 seconds depending on tier
- Parses REST response into the same format as the simulator

### Shared Price Cache

- A single background task (simulator or Massive poller) writes to an in-memory price cache
- The cache holds the latest price, previous price, change direction, and timestamp for each ticker
- SSE streams read from this cache and push updates to connected clients
- This architecture supports future multi-user scenarios without changes to the data layer

### Watchlist Synchronization

The market data source (simulator or Massive client) maintains its own set of tracked tickers via `add_ticker(ticker)` / `remove_ticker(ticker)` methods. The backend owns synchronization:

- **At startup**: after the database is initialized, the backend calls `add_ticker` for every ticker in the `watchlist` table before starting the market data background task
- **On `POST /api/watchlist`**: after inserting into the database, call `market_data_source.add_ticker(ticker)`
- **On `DELETE /api/watchlist/{ticker}`**: after deleting from the database, call `market_data_source.remove_ticker(ticker)`

This means the SSE stream always reflects the live watchlist without polling SQLite every tick.

### SSE Streaming

- Endpoint: `GET /api/stream/prices`
- Long-lived SSE connection; client uses native `EventSource` API
- Server pushes price updates for the current watchlist tickers at a regular cadence (~500ms). The set of streamed tickers mirrors the market data source's tracked set, which is kept in sync with the `watchlist` table via explicit add/remove calls (see above).
- Each SSE event contains ticker, price, previous price, change direction, and timestamp
- Client handles reconnection automatically (EventSource has built-in retry)

---

## 7. Database

### SQLite with Lazy Initialization

The backend checks for the SQLite database on startup (or first request). If the file doesn't exist or tables are missing, it creates the schema and seeds default data. This means:

- No separate migration step
- No manual database setup
- Fresh Docker volumes start with a clean, seeded database automatically

### Schema

All tables include a `user_id` column defaulting to `"default"`. This is hardcoded for now (single-user) but enables future multi-user support without schema migration.

**users_profile** — User state (cash balance)
- `id` TEXT PRIMARY KEY (default: `"default"`)
- `cash_balance` REAL (default: `10000.0`)
- `created_at` TEXT (ISO timestamp)

**watchlist** — Tickers the user is watching
- `id` TEXT PRIMARY KEY (UUID)
- `user_id` TEXT (default: `"default"`)
- `ticker` TEXT
- `added_at` TEXT (ISO timestamp)
- UNIQUE constraint on `(user_id, ticker)`

**positions** — Current holdings (one row per ticker per user)
- `id` TEXT PRIMARY KEY (UUID)
- `user_id` TEXT (default: `"default"`)
- `ticker` TEXT
- `quantity` REAL (fractional shares supported)
- `avg_cost` REAL
- `updated_at` TEXT (ISO timestamp)
- UNIQUE constraint on `(user_id, ticker)`

**trades** — Trade history (append-only log)
- `id` TEXT PRIMARY KEY (UUID)
- `user_id` TEXT (default: `"default"`)
- `ticker` TEXT
- `side` TEXT (`"buy"` or `"sell"`)
- `quantity` REAL (fractional shares supported)
- `price` REAL
- `executed_at` TEXT (ISO timestamp)

**portfolio_snapshots** — Portfolio value over time (for P&L chart). Recorded every 30 seconds by a background task, and immediately after each trade execution.
- `id` TEXT PRIMARY KEY (UUID)
- `user_id` TEXT (default: `"default"`)
- `total_value` REAL
- `recorded_at` TEXT (ISO timestamp)

**chat_messages** — Conversation history with LLM
- `id` TEXT PRIMARY KEY (UUID)
- `user_id` TEXT (default: `"default"`)
- `role` TEXT (`"user"` or `"assistant"`)
- `content` TEXT
- `actions` TEXT (JSON — trades executed, watchlist changes made; null for user messages)
- `created_at` TEXT (ISO timestamp)

### Rounding Rules

To keep frontend and backend calculations consistent:
- **Cash balance and prices**: round to 2 decimal places (cents)
- **Quantities (shares)**: store up to 4 decimal places; display with up to 4 decimal places
- **P&L and portfolio value**: round to 2 decimal places for display
- **Average cost**: recalculate as `(old_qty * old_avg_cost + trade_qty * trade_price) / new_qty`, rounded to 4 decimal places

### Default Seed Data

- One user profile: `id="default"`, `cash_balance=10000.0`
- Ten watchlist entries: AAPL, GOOGL, MSFT, AMZN, TSLA, NVDA, META, JPM, V, NFLX
- One initial `portfolio_snapshots` record at `total_value=10000.0` inserted during database initialization, so the P&L chart has a baseline point from the moment the app first starts

---

## 8. API Endpoints

### Market Data
| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/stream/prices` | SSE stream of live price updates |

### Portfolio
| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/portfolio` | Current positions, cash balance, total value, unrealized P&L |
| POST | `/api/portfolio/trade` | Execute a trade: `{ticker, quantity, side}` |
| GET | `/api/portfolio/history` | Portfolio value snapshots over time (for P&L chart) |

### Watchlist
| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/watchlist` | Current watchlist tickers with latest cached prices (may be up to one tick interval stale; use SSE for real-time updates) |
| POST | `/api/watchlist` | Add a ticker: `{ticker}` |
| DELETE | `/api/watchlist/{ticker}` | Remove a ticker |

### Chat
| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/chat/history` | Recent chat messages (for hydrating the chat panel on page load) |
| POST | `/api/chat` | Send a message, receive complete JSON response (message + executed actions) |

### System
| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/health` | Health check (for Docker/deployment) |

### Ticker Normalization

All ticker inputs are normalized before any database write or market data lookup:
- Uppercase, strip whitespace
- Allowed characters: A-Z only, 1-5 characters
- Invalid tickers → HTTP 422 `{"error": "invalid_ticker", "detail": "..."}`
- In simulator mode, any valid normalized ticker is accepted (the simulator will generate prices for it)
- In Massive API mode, tickers not recognized by the API will return no price data; the frontend shows `--` for unknown prices

### API Error Contract

All error responses use this shape: `{"error": "<error_code>", "detail": "<human-readable message>"}`.

| Scenario | Status | error_code |
|---|---|---|
| Invalid ticker format | 422 | `invalid_ticker` |
| Ticker not in watchlist for trade | 409 | `ticker_not_watched` |
| No cached price yet for ticker | 409 | `price_unavailable` |
| Insufficient cash for buy | 409 | `insufficient_cash` |
| Insufficient shares for sell | 409 | `insufficient_shares` |
| Duplicate watchlist entry | 409 | `already_in_watchlist` |
| Ticker not in watchlist (DELETE) | 404 | `not_in_watchlist` |
| Chat unavailable (no API key) | 503 | `chat_unavailable` |
| LLM call failed | 502 | `llm_error` |

Trades through the chat endpoint follow the same validation. If an LLM-requested trade fails, it is recorded in `actions` (see Section 9) but does not abort the response.

---

## 9. LLM Integration

Use LiteLLM via OpenRouter with Cerebras as the inference provider. The exact call pattern:

```python
from litellm import completion

response = completion(
    model="openrouter/openai/gpt-oss-120b",
    messages=messages,
    api_key=os.environ["OPENROUTER_API_KEY"],
    api_base="https://openrouter.ai/api/v1",
    extra_headers={"X-Inference-Provider": "Cerebras"},
    response_format={"type": "json_object"},
)
content = response.choices[0].message.content
result = json.loads(content)
```

The `OPENROUTER_API_KEY` is read from the environment (loaded from `.env` at startup via `python-dotenv`).

### How It Works

When the user sends a chat message, the backend:

1. Loads the user's current portfolio context (cash, positions with P&L, watchlist with live prices, total portfolio value)
2. Loads recent conversation history from the `chat_messages` table
3. Constructs a prompt with a system message, portfolio context, conversation history, and the user's new message
4. Calls the LLM via LiteLLM → OpenRouter, requesting structured output, using the cerebras-inference skill
5. Parses the complete structured JSON response
6. Auto-executes any trades or watchlist changes specified in the response
7. Stores the message and executed actions in `chat_messages`
8. Returns the complete JSON response to the frontend (no token-by-token streaming — Cerebras inference is fast enough that a loading indicator is sufficient)

### Structured Output Schema

The LLM is instructed to respond with JSON matching this schema:

```json
{
  "message": "Your conversational response to the user",
  "trades": [
    {"ticker": "AAPL", "side": "buy", "quantity": 10}
  ],
  "watchlist_changes": [
    {"ticker": "PYPL", "action": "add"}
  ]
}
```

- `message` (required): The conversational text shown to the user
- `trades` (optional): Array of trades to auto-execute. Each trade goes through the same validation as manual trades (sufficient cash for buys, sufficient shares for sells)
- `watchlist_changes` (optional): Array of watchlist modifications

### Auto-Execution

Trades specified by the LLM execute automatically — no confirmation dialog. This is a deliberate design choice:
- It's a simulated environment with fake money, so the stakes are zero
- It creates an impressive, fluid demo experience
- It demonstrates agentic AI capabilities — the core theme of the course

If a trade fails validation (e.g., insufficient cash), the backend records the error and includes it in the `actions` field of the response returned to the frontend. The LLM is **not** re-invoked; instead the frontend displays the error inline below the assistant message so the user is aware. The LLM's original `message` text is shown unchanged.

### Actions JSON Schema

The `actions` field stored in `chat_messages` and returned in the chat API response is a JSON array. Each element is one of:

```json
// Successful trade
{"type": "trade", "status": "ok", "ticker": "AAPL", "side": "buy", "quantity": 10, "price": 192.34}

// Failed trade
{"type": "trade", "status": "error", "ticker": "AAPL", "side": "buy", "quantity": 10,
 "error": "insufficient_cash", "detail": "Need $1923.40, have $500.00"}

// Successful watchlist change
{"type": "watchlist", "status": "ok", "ticker": "PYPL", "action": "add"}

// Failed watchlist change
{"type": "watchlist", "status": "error", "ticker": "PYPL", "action": "add",
 "error": "already_in_watchlist", "detail": "PYPL is already in your watchlist"}
```

The frontend renders `status: "ok"` records as green confirmation chips and `status: "error"` records as red error chips, both displayed inline beneath the assistant's message bubble.

### System Prompt Guidance

The LLM should be prompted as "FinAlly, an AI trading assistant" with instructions to:
- Analyze portfolio composition, risk concentration, and P&L
- Suggest trades with reasoning
- Execute trades when the user asks or agrees
- Manage the watchlist proactively
- Be concise and data-driven in responses
- Always respond with valid structured JSON

### LLM Mock Mode

When `LLM_MOCK=true`, the backend returns deterministic mock responses instead of calling OpenRouter. This enables:
- Fast, free, reproducible E2E tests
- Development without an API key
- CI/CD pipelines

The mock always returns the same fixture response:

```json
{
  "message": "I've analyzed your portfolio. You're holding 5 shares of AAPL. Consider diversifying into GOOGL for balance.",
  "trades": [],
  "watchlist_changes": []
}
```

E2E tests should assert against this exact `message` string to confirm mock mode is active.

---

## 10. Frontend Design

### Layout

The frontend is a single-page application with a dense, terminal-inspired layout. The specific component architecture and layout system is up to the Frontend Engineer, but the UI should include these elements:

- **Watchlist panel** — grid/table of watched tickers with: ticker symbol, current price (flashing green/red on change), daily change %, and a sparkline mini-chart (accumulated from SSE since page load)
- **Main chart area** — larger chart for the currently selected ticker, with at minimum price over time. Clicking a ticker in the watchlist selects it here.
- **Portfolio heatmap** — treemap visualization where each rectangle is a position, sized by portfolio weight, colored by P&L (green = profit, red = loss)
- **P&L chart** — line chart showing total portfolio value over time, using data from `portfolio_snapshots`
- **Positions table** — tabular view of all positions: ticker, quantity, avg cost, current price, unrealized P&L, % change
- **Trade bar** — simple input area: ticker field, quantity field, buy button, sell button. Market orders, instant fill.
- **AI chat panel** — collapsible sidebar docked to the right edge. Message input at the bottom, scrolling conversation history above it, loading indicator while waiting for LLM response. Trade executions and watchlist changes shown inline as confirmations.
- **Header** — portfolio total value (updating live), connection status indicator, cash balance

### Static Export Constraints

The frontend uses `output: 'export'` in `next.config.js`. This means:
- No Next.js API routes (`pages/api/` or `app/api/`) — all backend calls go to FastAPI
- No server-side rendering at request time — the export is purely static HTML/JS/CSS
- `next/image` requires `unoptimized: true` in the config (no image optimization server)
- All routing must use hash-based or client-side navigation — no dynamic server routes

### Frontend State Model

1. **On page load**: fetch `/api/portfolio`, `/api/watchlist`, `/api/portfolio/history`, `/api/chat/history` via REST to hydrate initial state
2. **Open SSE**: connect `EventSource` to `/api/stream/prices`; on each event update the price for that ticker in local state
3. **After a trade**: refetch `/api/portfolio` and `/api/portfolio/history`
4. **After watchlist add/remove**: refetch `/api/watchlist`
5. **After chat response**: append the message and render the `actions` array inline

### Technical Notes

- Use `EventSource` for SSE connection to `/api/stream/prices`
- Canvas-based charting library preferred for performance — **Lightweight Charts** (canvas-based, by TradingView) is the recommended choice. Recharts is SVG-based and not suitable for high-frequency price streaming.
- Price flash effect: on receiving a new price, briefly apply a CSS class with background color transition, then remove it
- All API calls go to the same origin (`/api/*`) — no CORS configuration needed
- Tailwind CSS for styling with a custom dark theme

---

## 11. Docker & Deployment

### Multi-Stage Dockerfile

```
Stage 1: Node 20 slim
  - WORKDIR /build/frontend
  - Copy frontend/
  - npm install && npm run build (produces static export in frontend/out/)

Stage 2: Python 3.12 slim
  - WORKDIR /app                         <-- container working directory is repo root
  - Install uv
  - Copy backend/ -> /app/backend/
  - uv sync --project backend (install Python dependencies from lockfile)
  - Copy frontend/out/ -> /app/backend/static/
  - Expose port 8000
  - CMD: uvicorn backend.app.main:app --host 0.0.0.0 --port 8000
```

The Python import path is `backend.app.main:app` because WORKDIR is `/app` (repo root) and the FastAPI application lives at `backend/app/main.py`. FastAPI serves static files from `backend/static/` (the Next.js export output).

FastAPI serves the static frontend files and all API routes on port 8000.

### Docker Volume

The SQLite database persists via a named Docker volume:

```bash
docker run -v finally-data:/app/db -p 8000:8000 --env-file .env finally
```

The `db/` directory in the project root maps to `/app/db` in the container. The backend writes `finally.db` to this path.

### Start/Stop Scripts

**`scripts/start_mac.sh`** (macOS/Linux):
- Builds the Docker image if not already built (or if `--build` flag passed)
- Runs the container with the volume mount, port mapping, and `.env` file
- Prints the URL to access the app
- Optionally opens the browser

**`scripts/stop_mac.sh`** (macOS/Linux):
- Stops and removes the running container
- Does NOT remove the volume (data persists)

**`scripts/start_windows.ps1`** / **`scripts/stop_windows.ps1`**: PowerShell equivalents for Windows.

All scripts should be idempotent — safe to run multiple times.

The `.env.example` file (committed to the repo) must mirror exactly the variables listed in Section 5, with placeholder values and inline comments. Users copy it to `.env` and fill in their keys before first run. The Dockerfile does **not** copy `.env` — it is always supplied at runtime via `--env-file .env`.

### Optional Cloud Deployment

The container is designed to deploy to AWS App Runner, Render, or any container platform. A Terraform configuration for App Runner may be provided in a `deploy/` directory as a stretch goal, but is not part of the core build.

---

## 12. Testing Strategy

### Unit Tests (within `frontend/` and `backend/`)

**Backend (pytest)**:
- Market data: simulator generates valid prices, GBM math is correct, Massive API response parsing works, both implementations conform to the abstract interface
- Portfolio: trade execution logic, P&L calculations, edge cases (selling more than owned, buying with insufficient cash, selling at a loss)
- LLM: structured output parsing handles all valid schemas, graceful handling of malformed responses, trade validation within chat flow
- API routes: correct status codes, response shapes, error handling

**Frontend (React Testing Library or similar)**:
- Component rendering with mock data
- Watchlist CRUD operations
- Portfolio display calculations
- Chat message rendering and loading state
- Note: price flash animations are CSS transitions tied to real timing — do not unit test them with React Testing Library. Cover via visual smoke test or Playwright instead.

### E2E Tests (in `test/`)

**Infrastructure**: A separate `docker-compose.test.yml` in `test/` that spins up the app container plus a Playwright container. This keeps browser dependencies out of the production image.

**Environment**: Tests run with `LLM_MOCK=true` by default for speed and determinism.

**Key Scenarios**:
- Fresh start: default watchlist appears, $10k balance shown, prices are streaming
- Add and remove a ticker from the watchlist
- Buy shares: cash decreases, position appears, portfolio updates
- Sell shares: cash increases, position updates or disappears
- Portfolio visualization: heatmap renders with correct colors, P&L chart has data points
- AI chat (mocked): send a message, receive a response, trade execution appears inline
- SSE resilience: expose a test-only endpoint `POST /api/test/stream/disconnect` (active only when `LLM_MOCK=true`) that closes all active SSE connections server-side. The test calls this endpoint, then waits for `EventSource` to automatically reconnect and for prices to resume. This is more reliable than `page.route()` which only intercepts new requests.

---

## 13. Startup Sequence

The backend uses FastAPI's lifespan context manager for ordered startup and shutdown. The sequence on boot:

1. **Load environment** — read `.env` via `python-dotenv`; validate required values (warn, do not crash, if `OPENROUTER_API_KEY` is absent)
2. **Initialize database** — open SQLite at `/app/db/finally.db`; create tables if missing; seed default user profile, watchlist, and initial portfolio snapshot if tables are empty
3. **Initialize market data source** — select simulator or Massive client based on `MASSIVE_API_KEY`; call `add_ticker` for each ticker from the seeded watchlist
4. **Start market data background task** — begin the ~500ms price update loop
5. **Start portfolio snapshot background task** — begin the 30-second snapshot recorder
6. **FastAPI ready** — begin serving requests on port 8000

On shutdown (SIGTERM):
1. Stop the market data background task
2. Stop the portfolio snapshot background task
3. Close the SQLite connection
