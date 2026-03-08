# NSE API Capability Map

Data source: [`stock-nse-india`](https://www.npmjs.com/package/stock-nse-india) v1.3.0 — NPM package wrapping NSE India's unofficial API.

---

## Currently Used Methods

| Method | Returns | Used In | Purpose |
|--------|---------|---------|---------|
| `getEquityHistoricalData(symbol, { start, end })` | Daily OHLCV array | `nse-client.ts` → `getHistoricalData()` | Baseline computation + breakout analysis |
| `getEquityDetails(symbol)` | `{ priceInfo: { lastPrice, intraDayHighLow, pChange, close } }` | `nse-client.ts` → `getCurrentDayData()` | Live intraday high, price, change |
| `getEquityTradeInfo(symbol)` | `{ marketDeptOrderBook: { tradeInfo: { totalTradedVolume } } }` | `nse-client.ts` → `getCurrentDayData()` | Live intraday volume |
| `getEquityStockIndices("NIFTY 50")` | Index metadata + all 50 constituents | `nse-client.ts` → `getNifty50Index()`, `getNifty50Snapshot()` | Index value + constituent data in one call |
| `getMarketStatus()` | `{ marketState: [{ market, marketStatus }] }` | `nse-client.ts` → `getMarketStatus()` | Determine if Capital Market is open/closed |
| `getDataByEndpoint("/api/search/autocomplete?q=...")` | `{ symbols: [{ symbol, symbol_info }] }` | `nse-client.ts` → `searchStocks()` | Stock symbol search |

---

## Available But Not Currently Used

These methods could power new alert types:

| Method | Returns | Potential Use |
|--------|---------|---------------|
| `getEquityIntradayData(symbol)` | Tick-level intraday price data | Price movement alerts (e.g. "dropped X% today") |
| `getEquityOptionChain(symbol)` | Options chain (calls/puts, OI, strikes) | Options activity alerts |
| `getGainersAndLosersByIndex(index)` | Top gainers/losers for an index | Market sentiment alerts |
| `getMostActiveEquities()` | Most actively traded stocks by volume | Unusual volume alerts |
| `getAllStockSymbols()` | Complete list of NSE-listed symbols | Symbol validation |

---

## Rate Limiting & Session Handling

- The `NseIndia` class manages cookies/sessions internally
- On API failure, `withRetry()` resets the singleton (clears stale cookies) and retries once
- Outside extended hours (before 09:00 or after 16:00 IST), most API calls are skipped
- Batch operations use `Promise.allSettled()` with batch size 5

---

## Data Freshness

| Time Period | Data Available | Strategy |
|-------------|---------------|----------|
| 09:15–15:30 IST (market hours) | Live intraday | `getEquityDetails` + `getEquityTradeInfo` |
| 09:00–16:00 IST (extended) | Live + closing session | API calls allowed, stale-aware |
| 16:00–09:00 IST (after hours) | Previous day close | Serve cached data, skip API calls |
| Weekends | Last Friday close | Serve cached data, skip API calls |
