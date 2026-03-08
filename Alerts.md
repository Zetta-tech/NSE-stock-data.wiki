# Alert System

## Alert Types

| Type | Code | Trigger Condition |
|------|------|------------------|
| **True Breakout** | `breakout` | Day high > 5-day max high **and** volume ≥ 3x 5-day avg |
| **Low Breakout** | `low-breakout` | Day low < 10-day min low **and** volume > 10-day max volume |
| **52-Week High** | `week-high` | Current high ≥ 52-week high |
| **200 DMA Touch** | `ma200-touch` | Price within 3% of 200-day moving average |
| **100 DMA Touch** | `ma100-touch` | Price within 3% of 100-day moving average |
| **50 DMA Touch** | `ma50-touch` | Price within 3% of 50-day moving average |
| **5 DMA Touch** | `ma5-touch` | Price within 3% of 5-day moving average |
| **Scan** | `scan` | Generic watchlist scan result |

---

## Detection Logic

### `analyzeBreakout()` — scanner.ts

**Inputs:**
- `today`: `{ high, volume, close, change }` — from live intraday or latest historical
- `previousDays`: `DayData[]` — the 5 most recent completed trading days

**Outputs:**
- `triggered`: boolean
- `highBreakPercent`: how far above 5-day max high
- `volumeBreakPercent`: how far above 3x threshold
- `todayClose`, `todayChange`: current price info

### Baseline Computation — baselines.ts

`getBaseline(symbol)` computes per-symbol, per-day:

| Baseline | Calculation |
|----------|-------------|
| `maxHigh5d` | Max high across last 5 trading days |
| `maxVolume5d` | Avg volume across last 5 trading days (denominator for 3x check) |
| `minLow10d` | Min low across last 10 trading days (for low-breakout) |
| `maxVolume10d` | Max volume across last 10 trading days (for low-breakout) |

Cached in-memory by IST date. Recomputes on cold start (once per day per symbol).

---

## Data Sources

| Source | When Used | Description |
|--------|-----------|-------------|
| `live` | Market open + intraday fetch succeeds | Real-time high/volume from `getEquityDetails` + `getEquityTradeInfo` |
| `historical` | Market closed, or intraday not requested | Last day from `getEquityHistoricalData` |
| `stale` | Market open but intraday fetch fails | Historical data used as fallback — **triggers are suppressed** |

**Stale suppression:** When `dataSource === "stale"`, `triggered` is forced to `false`. This prevents false alerts when live data is unavailable during trading hours.

---

## Alert Lifecycle

```
Scan triggered (manual or auto)
  → scanStock() / scanMultipleStocks()
    → analyzeBreakout() → ScanResult { triggered: true }
      → addAlert() [store.ts]
        → Dedup check: symbol + alertType + date (YYYY-MM-DD)
        → If new: push to nse:alerts, return true
        → If duplicate: skip, return false
      → addActivity() → log to audit trail
  → Dashboard receives alerts via /api/state polling
    → AlertPanel shows notification badge
    → Browser push notification (if permission granted)
```

---

## Dedup Strategy

`addAlert()` in `store.ts` prevents duplicates:

```
existing = alerts.find(a =>
  a.symbol === alert.symbol &&
  a.alertType === alert.alertType &&
  a.triggeredAt.slice(0, 10) === alert.triggeredAt.slice(0, 10)
)
```

Same symbol + same alert type + same calendar date = duplicate → skipped.

---

## Adding a New Alert Type

See [AGENTS.md](../blob/main/AGENTS.md) for the full implementation checklist.

Summary:

1. Extend `alertType` union in `src/lib/types.ts`
2. Write detection logic in `src/lib/scanner.ts` (or new file in `src/lib/`)
3. Wire into scan pipeline (follow `scanStock()` → `analyzeBreakout()` pattern)
4. Fire via `addAlert()` from `src/lib/store.ts`
5. Log via `addActivity()` from `src/lib/activity.ts`
6. Register display name in `ALERT_TYPE_LABELS` in `src/components/alerts-section.tsx`
7. Run `npm run typecheck` to verify
