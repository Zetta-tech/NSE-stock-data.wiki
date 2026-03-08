<div align="center">

# 🔔 Alert System

All 8 alert types, detection logic, baselines, lifecycle, and dedup.

</div>

---

## 📋 Alert Types

<table>
<tr>
<th>Alert</th>
<th>Code</th>
<th>Trigger Condition</th>
</tr>
<tr>
<td>🟢 <strong>True Breakout</strong></td>
<td><code>breakout</code></td>
<td>Day high > 5-day max high <strong>AND</strong> volume ≥ 3x 5-day avg</td>
</tr>
<tr>
<td>🔴 <strong>Low Breakout</strong></td>
<td><code>low-breakout</code></td>
<td>Day low < 10-day min low <strong>AND</strong> volume > 10-day max volume</td>
</tr>
<tr>
<td>⭐ <strong>52-Week High</strong></td>
<td><code>week-high</code></td>
<td>Current high ≥ 52-week high</td>
</tr>
<tr>
<td>🟣 <strong>200 DMA Touch</strong></td>
<td><code>ma200-touch</code></td>
<td>Price within 3% of 200-day moving average</td>
</tr>
<tr>
<td>🔵 <strong>100 DMA Touch</strong></td>
<td><code>ma100-touch</code></td>
<td>Price within 3% of 100-day moving average</td>
</tr>
<tr>
<td>🟡 <strong>50 DMA Touch</strong></td>
<td><code>ma50-touch</code></td>
<td>Price within 3% of 50-day moving average</td>
</tr>
<tr>
<td>⚪ <strong>5 DMA Touch</strong></td>
<td><code>ma5-touch</code></td>
<td>Price within 3% of 5-day moving average</td>
</tr>
<tr>
<td>🔍 <strong>Scan</strong></td>
<td><code>scan</code></td>
<td>Generic watchlist scan result</td>
</tr>
</table>

---

## 🧠 Detection Logic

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

### 📊 Baseline Computation — baselines.ts

`getBaseline(symbol)` computes per-symbol, per-day:

| Baseline | Calculation | Used By |
|:---------|:------------|:--------|
| `maxHigh5d` | Max high across last 5 trading days | 🟢 Breakout |
| `maxVolume5d` | Avg volume across last 5 trading days | 🟢 Breakout (3x check) |
| `minLow10d` | Min low across last 10 trading days | 🔴 Low Breakout |
| `maxVolume10d` | Max volume across last 10 trading days | 🔴 Low Breakout |

> [!NOTE]
> Baselines are cached in-memory by IST date. They recompute on cold start (once per day per symbol).

---

## 📡 Data Sources

| Source | When Used | Description |
|:-------|:----------|:------------|
| 🟢 `live` | Market open + intraday fetch succeeds | Real-time from `getEquityDetails` + `getEquityTradeInfo` |
| 📁 `historical` | Market closed, or intraday not requested | Last day from `getEquityHistoricalData` |
| ⚠️ `stale` | Market open but intraday fetch fails | Historical fallback — **triggers suppressed** |

> [!WARNING]
> **Stale suppression:** When `dataSource === "stale"`, `triggered` is forced to `false`. This prevents false alerts when live data is unavailable during trading hours.

---

## 🔄 Alert Lifecycle

```
  📡 Scan triggered (manual or auto)
   │
   └── scanStock() / scanMultipleStocks()
        │
        └── analyzeBreakout() → ScanResult { triggered: true }
             │
             ├── 💾 addAlert()  [store.ts]
             │    ├── 🔍 Dedup check: symbol + alertType + date
             │    ├── ✅ New → push to nse:alerts
             │    └── ⏭️ Duplicate → skip
             │
             └── 📝 addActivity() → log to audit trail
                  │
                  └── 🖥️ Dashboard receives via /api/state polling
                       ├── 🔔 AlertPanel shows notification badge
                       └── 📲 Browser push notification
```

---

## 🔒 Dedup Strategy

`addAlert()` in `store.ts` prevents duplicates using a three-part key:

```
symbol  +  alertType  +  date (YYYY-MM-DD)
  │           │              │
  │           │              └── Same calendar day
  │           └── Same alert type (breakout, ma200-touch, etc.)
  └── Same stock symbol
```

**Same combo on the same day = duplicate → skipped.**

---

## ➕ Adding a New Alert Type

> See [AGENTS.md](../blob/main/AGENTS.md) for the full step-by-step checklist.

| Step | Action | File |
|:-----|:-------|:-----|
| 1 | Extend `alertType` union | `src/lib/types.ts` |
| 2 | Write detection logic | `src/lib/scanner.ts` (or new file) |
| 3 | Wire into scan pipeline | Follow `scanStock()` → `analyzeBreakout()` |
| 4 | Fire alert | `addAlert()` in `src/lib/store.ts` |
| 5 | Log activity | `addActivity()` in `src/lib/activity.ts` |
| 6 | Register display name | `ALERT_TYPE_LABELS` in `alerts-section.tsx` |
| 7 | Verify | `npm run typecheck` |
