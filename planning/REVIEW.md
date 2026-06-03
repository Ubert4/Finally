# Review of PLAN.md

## Summary

The plan is directionally strong: it defines a clear capstone experience, keeps the runtime simple with one container and one port, and makes sensible scope cuts around market orders, SQLite, SSE, and a simulator-first market data path. The biggest risks are not conceptual; they are contract gaps that will cause different implementation agents to make incompatible choices.

## High-Impact Issues

1. **Backend import path and package layout are inconsistent.**
   The Docker section uses `uvicorn backend.main:app`, but the existing backend package is under `backend/app/`. If the container working directory is `backend/`, the likely import path is `app.main:app`; if the working directory is repo root, the backend needs to be packaged differently. This should be made explicit before more backend agents build routes and app startup code.

2. **The plan references a `cerebras-inference` skill that is not part of the repo contract.**
   Section 9 says to use the `cerebras-inference` skill, but the plan does not include its instructions or fallback behavior. Agents without that skill will implement LiteLLM/OpenRouter differently. Move the required model/provider/request shape into the plan itself, or add a planning document with the exact LiteLLM call pattern and structured-output expectations.

3. **First-launch UX conflicts with the required `OPENROUTER_API_KEY`.**
   The vision says users run one Docker command and immediately use the app, but the environment section makes `OPENROUTER_API_KEY` required. The plan should define what happens when the key is absent: disable chat with a clear UI state, run `LLM_MOCK=true`, or fail startup. For a course demo, simulator plus mock LLM by default may be the most reliable first-run behavior.

4. **Watchlist-to-market-data synchronization is underspecified.**
   The SSE section says streamed tickers mirror the `watchlist` table each tick, while the existing market data subsystem exposes explicit `add_ticker` / `remove_ticker` operations. Polling SQLite every 500ms would be wasteful; relying only on API mutations can drift if seed data, direct DB edits, or startup initialization are not synced. Define a single owner for watchlist synchronization at startup and after CRUD operations.

5. **Trade execution needs defined behavior when price data is missing.**
   Market orders fill at the current cached price, but the plan does not say what happens for a ticker that is not in the watchlist, was just added, or has no cached price yet. This affects manual trades, LLM trades, tests, and validation messages. A simple rule would be: normalize ticker, ensure it is tracked by the market data source, wait for/cache a first price or reject with a specific 409/422 error.

6. **The Massive API polling assumptions need verification.**
   The plan says free tier is 5 calls/min and suggests polling the union of watched tickers every 15 seconds. That only works if the selected endpoint supports batched ticker requests. If the implementation performs one REST request per ticker, the default 10-symbol watchlist would exceed the free tier immediately. The plan should name the exact Massive/Polygon endpoint and whether batching is supported.

## Medium-Impact Issues

1. **SQLite `REAL` for cash, shares, and prices may create avoidable accounting drift.**
   This is acceptable for a fake-money simulator, but the plan should specify rounding rules for cash, average cost, P&L, and fractional quantities so frontend and backend calculations match.

2. **Portfolio history will be empty or stale at first launch unless seeded.**
   Snapshots are recorded every 30 seconds and after trades, but the P&L chart is visible immediately. Define an initial snapshot on database initialization or app startup so the chart has a baseline.

3. **Static Next.js export imposes frontend constraints that should be called out.**
   `output: 'export'` means no Next server routes, no runtime server rendering, and care around image optimization. This is fine for the architecture, but agents should be told the frontend must be a purely static client that talks to FastAPI.

4. **AI auto-execution needs an audit trail schema for partial failures.**
   The plan says failed actions are recorded in `actions`, but the schema only names the field as generic JSON. Define the shape of successful and failed action records so the frontend can render confirmations and errors consistently.

5. **SSE resilience test design is probably too vague.**
   `page.route('/api/stream/prices', route => route.abort())` may only affect newly opened requests depending on timing. The test plan should define a reliable mechanism, such as toggling the backend stream endpoint into a forced-disconnect mode in test, then verifying `EventSource` reconnects.

6. **Start scripts and repo structure are ahead of the current repository.**
   The plan lists `frontend/`, `scripts/`, `test/`, `db/`, `Dockerfile`, `docker-compose.yml`, and `.env.example`, but the current repo only has backend market-data work and planning docs. That is fine if this is future scope, but agents should treat these as deliverables, not existing assets.

7. **The document appears to contain mojibake in this environment.**
   Characters such as em dashes, arrows, bullets, and box-drawing lines render as corrupted multi-character sequences in terminal output. If the file itself is encoded correctly this may only be a shell display issue, but if the bytes are corrupted it will make the plan harder for agents and students to read. Prefer plain ASCII in planning docs unless Unicode rendering is verified.

## Suggested Clarifications

- Define the backend app entrypoint, container working directory, and Python import path.
- Add a short API error contract covering validation failures, missing prices, insufficient cash, insufficient shares, duplicate watchlist entries, and LLM action failures.
- Specify ticker normalization rules: uppercase, allowed characters, max length, and whether symbols outside the seed list are accepted in simulator mode.
- Define the frontend's canonical state model: REST hydration first, SSE price updates second, and which endpoints must be refetched after trades/watchlist changes.
- Add an explicit startup sequence for database initialization, market data source startup, seed watchlist loading, initial portfolio snapshot, and graceful shutdown.
- Decide whether `.env` is required for local development or whether `.env.example` plus mock/simulator defaults are enough to launch the app.

## What Looks Solid

- SSE is a good fit for one-way price streaming and keeps the app simpler than WebSockets.
- Simulator-first market data is the right default for deterministic demos and development.
- A single-container deployment is appropriate for the course setting.
- Market orders only are a sensible scope cut and keep the portfolio model tractable.
- The existing `backend/app/market/` subsystem already matches much of the market-data direction, so the next planning pass should focus on integrating it with the database, API startup lifecycle, and portfolio/trade flows.
