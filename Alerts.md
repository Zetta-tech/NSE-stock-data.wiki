# Alert System

All 8 alert types, detection logic, baselines, lifecycle, and dedup.

---

## Alert Types

| Alert | Code | Trigger Condition |
|:------|:-----|:------------------|
| **True Breakout** | `breakout` | Day high > 5-day max high **AND** volume ≥ 3x 5-day avg |
| **Low Breakout** | `low-breakout` | Day low < 10-day min low **AND** volume > 10-day max volume |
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

| Parameter | Source | Description |
|:----------|:-------|:------------|
| `today` | Live intraday / latest historical | `{ high, volume, close, change }` |
| `previousDays` | 5 most recent completed days | `DayData[]` for baseline |

**Outputs:**

| Field | Type | Description |
|:------|:-----|:------------|
| `triggered` | `boolean` | Whether breakout conditions are met |
| `highBreakPercent` | `number` | How far above 5-day max high |
| `volumeBreakPercent` | `number` | How far above 3x volume threshold |
| `todayClose` | `number` | Current price |
| `todayChange` | `number` | Current price change % |

---

### Baseline Computation — baselines.ts

`getBaseline(symbol)` computes per-symbol, per-day:

| Baseline | Calculation | Used By |
|:---------|:------------|:--------|
| `maxHigh5d` | Max high across last 5 trading days | True Breakout |
| `maxVolume5d` | Avg volume across last 5 trading days | True Breakout (3x check) |
| `minLow10d` | Min low across last 10 trading days | Low Breakout |
| `maxVolume10d` | Max volume across last 10 trading days | Low Breakout |

> [!NOTE]
> Baselines are cached in-memory by IST date. They recompute on cold start (once per day per symbol).

---

## Data Sources

| Source | When Used | Description |
|:-------|:----------|:------------|
| `live` | Market open + intraday fetch succeeds | Real-time from `getEquityDetails` + `getEquityTradeInfo` |
| `historical` | Market closed, or intraday not requested | Last day from `getEquityHistoricalData` |
| `stale` | Market open but intraday fetch fails | Historical fallback — **triggers suppressed** |

> [!WARNING]
> **Stale suppression:** When `dataSource === "stale"`, `triggered` is forced to `false`. This prevents false alerts when live data is unavailable during trading hours.

---

## Alert Lifecycle

```
  Scan triggered (manual or auto)
   │
   └── scanStock() / scanMultipleStocks()
        │
        └── analyzeBreakout() → ScanResult { triggered: true }
             │
             ├── addAlert()  [store.ts]
             │    ├── Dedup check: symbol + alertType + date
             │    ├── New → push to nse:alerts
             │    └── Duplicate → skip
             │
             └── addActivity() → log to audit trail
                  │
                  └── Dashboard receives via /api/state polling
                       ├── AlertPanel shows notification badge
                       └── Browser push notification
```

---

## Dedup Strategy

`addAlert()` in `store.ts` prevents duplicates using a three-part key:

```
symbol  +  alertType  +  date (YYYY-MM-DD)
  │           │              │
  │           │              └── Same calendar day
  │           └── Same alert type (breakout, ma200-touch, etc.)
  └── Same stock symbol
```

Same combination on the same day = duplicate → skipped.

---

## Adding a New Alert Type

See [AGENTS.md](../blob/main/AGENTS.md) for the full step-by-step checklist.

| Step | Action | File |
|:-----|:-------|:-----|
| 1 | Extend `alertType` union | `src/lib/types.ts` |
| 2 | Write detection logic | `src/lib/scanner.ts` (or new file) |
| 3 | Wire into scan pipeline | Follow `scanStock()` → `analyzeBreakout()` |
| 4 | Fire alert | `addAlert()` in `src/lib/store.ts` |
| 5 | Log activity | `addActivity()` in `src/lib/activity.ts` |
| 6 | Register display name | `ALERT_TYPE_LABELS` in `alerts-section.tsx` |
| 7 | Verify | `npm run typecheck` |
