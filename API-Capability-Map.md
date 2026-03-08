<div align="center">

# 🔌 API Capability Map

NSE API methods — what's in use and what's available for new alerts.

Data source: [`stock-nse-india`](https://www.npmjs.com/package/stock-nse-india) v1.3.0

</div>

---

## ✅ Currently Used Methods

| Method | Returns | Used In | Purpose |
|:-------|:--------|:--------|:--------|
| `getEquityHistoricalData(symbol, range)` | Daily OHLCV array | `getHistoricalData()` | Baseline computation + breakout analysis |
| `getEquityDetails(symbol)` | `{ priceInfo: { lastPrice, intraDayHighLow, pChange, close } }` | `getCurrentDayData()` | Live intraday high, price, change |
| `getEquityTradeInfo(symbol)` | `{ marketDeptOrderBook: { tradeInfo: { totalTradedVolume } } }` | `getCurrentDayData()` | Live intraday volume |
| `getEquityStockIndices("NIFTY 50")` | Index metadata + 50 constituents | `getNifty50Index()`, `getNifty50Snapshot()` | Index value + constituent data |
| `getMarketStatus()` | `{ marketState: [{ market, marketStatus }] }` | `getMarketStatus()` | Determine if Capital Market is open/closed |
| `getDataByEndpoint("/api/search/...")` | `{ symbols: [{ symbol, symbol_info }] }` | `searchStocks()` | Stock symbol search |

---

## 🔮 Available But Not Yet Used

These methods could power **new alert types**:

| Method | Returns | Potential Use |
|:-------|:--------|:-------------|
| `getEquityIntradayData(symbol)` | Tick-level intraday prices | 📉 Price movement alerts (e.g., "dropped X% today") |
| `getEquityOptionChain(symbol)` | Options chain (calls/puts, OI) | 📊 Options activity alerts |
| `getGainersAndLosersByIndex(index)` | Top gainers/losers | 📈 Market sentiment alerts |
| `getMostActiveEquities()` | Most actively traded stocks | 🔊 Unusual volume alerts |
| `getAllStockSymbols()` | Complete NSE symbol list | ✅ Symbol validation |

---

## ⚙️ Rate Limiting & Session Handling

- 🍪 The `NseIndia` class manages cookies/sessions internally
- 🔄 On API failure, `withRetry()` resets the singleton (clears stale cookies) and retries once
- 🚫 Outside extended hours (before 09:00 or after 16:00 IST), most API calls are skipped
- 📦 Batch operations use `Promise.allSettled()` with batch size 5

---

## ⏱️ Data Freshness

| Time Period | Data Available | Strategy |
|:------------|:--------------|:---------|
| 🟢 **09:15–15:30** (market hours) | Live intraday | `getEquityDetails` + `getEquityTradeInfo` |
| 🟡 **09:00–16:00** (extended) | Live + closing session | API calls allowed, stale-aware |
| 🔴 **16:00–09:00** (after hours) | Previous day close | Serve cached data, skip API calls |
| ⬛ **Weekends** | Last Friday close | Serve cached data, skip API calls |
