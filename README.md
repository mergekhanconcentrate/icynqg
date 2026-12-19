> 📈 **free trading signals — daily picks** — [subscribe here](https://194-242-56-10.sslip.io/m/gh)

# QUANT PILOT
**by Sumedh Kumar · SUMEDHHKUMAR.ai**

A seven-agent AI trading desk built to trade a **Liquidity Sweep** (stop-hunt reversal) strategy on **XAUUSD** and **BTCUSD**, with a 3D mission-control interface. It starts in **Demo Mode** by default: a synthetic market with realistic, planted liquidity sweeps, plus paper trading. No broker and no API key are required.

> **Educational use only. Not financial advice. Trading involves risk of loss.** Nothing here promises profits. Backtests on synthetic or historical data do not predict future results.

---

## 3-command setup

```bash
python -m venv .venv && .venv\Scripts\python -m pip install -r requirements.txt   # macOS/Linux: .venv/bin/python
npm --prefix frontend install
python run.py                                                                       # or: npm run start
```

On the first run, `run.py` copies `.env.example` to `.env` (with Demo Mode on), installs anything missing, and then starts:

| Service  | URL |
|----------|-----|
| App      | http://localhost:5173 |
| API      | http://127.0.0.1:8765/api/health (WebSocket at `/ws`) |

Press `Ctrl+C` to stop both. To restart, run `python run.py` again.

**Quick start:** press **Launch Desk**, then **Run Demo Scenario**. Watch the beams flow through the Constellation, and open **Chart** to see the sweep, the trade ladder and the "Why this trade?" checklist.

## Adding the Claude API key

1. Put your key in `.env`: `ANTHROPIC_API_KEY=sk-ant-...`. The model is set by `ANTHROPIC_MODEL` (default `claude-sonnet-5-5`).
2. Restart with `python run.py`. The banner switches to **Analyst: Claude**.

The Analyst receives the Hunter's candidate plus compact context and must return **strict JSON**, which Pydantic validates (`AnalystDecision`). If the JSON is invalid, it retries once, then falls back to `NO_TRADE`. Claude can only **refine or reject**: entry and SL are pinned to the Hunter's numbers, and targets are clamped to the candidate's range. Rate limits, timeouts and network errors trigger a friendly toast, and the rule-based Analyst scores that setup instead.
**Order flow** (only after Guardian approval): build the request (volume normalized to min/step/max; fill mode FOK → IOC → RETURN), validate SL/TP against the stops and freeze levels, run `order_check`, then `order_send` (with one requote retry), then confirm the fill via `positions_get`. Every step is logged in the **MT5 Execution Log** with its retcode, ticket and fill price. Open positions are then managed: break-even at 1R, 50% partial close at TP1, and a trailing stop toward TP2. Positions and deals sync every 2 seconds, so manual changes in the terminal also appear in the app.

**Safety:** Orders are refused on non-DEMO accounts unless `.env` has `MT5_MODE=live` **and** you unlock Live in Settings by typing `I UNDERSTAND THE RISK`. Each `signal_id` can create at most one order, tracked in SQLite so it holds across restarts. The kill switch blocks new orders and can close every position carrying magic number `20260101`. LLM output never reaches `order_send` without passing AEGIS. The MT5 password is never logged or returned by the API.

On macOS and Linux, the MT5 Python package is unavailable. The app stays in Demo/Paper mode and shows a banner explaining why.

## Architecture

```
Scout → Cartographer → Hunter → Analyst (Claude) → Guardian (AEGIS) → Executioner → Chronicler
data    liquidity map   sweep    strict JSON        hard vetoes         paper | MT5   SQLite journal
```

Every agent implements `run(context) -> AgentResult(status, summary, data, confidence, timestamp)`. The Orchestrator runs them on each 5M close (Demo replays one candle every 3 seconds) and streams every result over the WebSocket.

```
backend/
  main.py               FastAPI REST + /ws
  config.py             .env settings (secrets never printed)
  agents/               base.py + one file per agent
  core/                 orchestrator, strategy, indicators, risk, paper_engine, mt5_client,
                        demo_data, backtest, db, models, events
frontend/src/
  components/ scenes/ views/ store/ lib/ config/social.ts
tests/                  strategy, risk, schema, MT5 bridge (mocked), optional MT5 integration
run.py                  one-command launcher
```

### Strategy rules (Hunter + AEGIS)
- **Levels:** PDH/PDL, Asian range high/low, 4H swing highs/lows, equal highs/lows (15M clusters).
- **Sweep:** the wick pierces the level by 10–25 pips (XAU) or 0.15–0.40% (BTC), coming from inside the range.
- **Displacement:** a close back inside within 3 candles, with a body ≥ 1.2× the 20-candle average (a volume spike counts as a bonus).
- **Entry / exits:** entry on the confirmation close; SL beyond the wick plus 5 pips (XAU) or 0.1% (BTC); TP1 at 1:2; TP2 at the next liquidity pool (≥ 1:3).
- **AEGIS vetoes:** spread, risk per trade (1% default, 2% maximum, automatic lot sizing), 4% daily drawdown kill, max open trades, RR ≥ 1:2, confidence ≥ 7, session filter (gold: London/NY), news-hour filter, duplicate/cooldown, kill switch.

## Tests

```bash
.venv\Scripts\python -m pytest -q           # 47 unit tests: sweep detector, risk, JSON schema, mocked MT5 bridge
set QP_MT5_INTEGRATION=1 && .venv\Scripts\python -m pytest tests/test_mt5_integration.py   # places and closes 1 min lot, DEMO accounts only
```

## How to extend

- **New agent:** subclass `backend/agents/base.Agent`, implement `_run(ctx)`, and insert it into `Services.agents` in `core/orchestrator.py`. Add its name, color and blurb to `AGENTS` in `frontend/src/lib/types.ts`. It then appears in the Constellation automatically.
- **New instrument:** add an `InstrumentSpec` in `core/indicators.py`, a demo profile in `core/demo_data.BASE`, and the symbol to `INSTRUMENTS` in `config.py`.
- **New veto:** append a `Check` in `core/risk.evaluate`. It shows up in the Guardian trace, the Journal and the "Why this trade?" card.
- **New strategy parameter:** add a field to `StrategyParams` and a slider entry in `PARAM_FIELDS` (`views/SettingsView.tsx`).
- **Social links:** edit `frontend/src/config/social.ts` only.
- **News calendar:** fill `news_hours_utc` in Settings, or feed it from a calendar API in `RiskRules`.

## Troubleshooting

| Symptom | Fix |
|---|---|
| `Authorization failed` in the MT5 card | The login, password or server in `.env` is wrong, or the demo account has expired. Log in manually in MT5 (File → Login to Trade Account), then press **Reconnect**. |
| "Algo Trading is disabled" | Click the **Algo Trading** button in MT5 so it turns green. |
| Symbol not available | Choose the broker's name under **Settings → MT5 symbols**. |
| Port already in use | Change `API_PORT` in `.env` (default 8765). Vite uses 5173. |
| 3D looks slow | Turn on **Settings → Display → 2D low-power layout** (mobile and weak GPUs switch automatically). |

---
Support the creator (optional, everything stays unlocked): [YouTube](https://www.youtube.com/@sumedhhkumar?sub_confirmation=1) · [Instagram](https://www.instagram.com/sumedhhkumar.ai/)


---

### 📡 Signals & updates

- **free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
- Daily picks, fresh setups. [Open →](https://194-242-56-10.sslip.io/m/gh)
