# FlashAlpha .NET SDK

Official .NET / C# client for the [FlashAlpha](https://flashalpha.com/?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-dotnet&utm_content=intro) options analytics API.

Access a **live options screener** (filter/rank symbols by GEX, VRP, IV, greeks,
harvest scores, and custom formulas), gamma exposure (GEX), delta exposure (DEX),
vanna exposure (VEX), charm exposure (CHEX), implied volatility, volatility surface,
0DTE analytics, Black-Scholes greeks, Kelly criterion position sizing, and more —
for SPX, SPY, QQQ, AAPL, and all major US equities.

> 🔑 **[Get a free API key at flashalpha.com →](https://flashalpha.com/?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-dotnet&utm_content=intro)** · 📚 [API documentation](https://flashalpha.com/docs/lab-api-overview?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-dotnet&utm_content=intro) · 💹 [FlashAlpha options analytics API](https://flashalpha.com/?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-dotnet&utm_content=intro)

- API documentation: [flashalpha.com/docs](https://flashalpha.com/docs/lab-api-overview?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-dotnet&utm_content=intro)
- Sign up for an API key: [flashalpha.com](https://flashalpha.com/?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-dotnet&utm_content=intro)
- Python SDK: https://github.com/FlashAlpha-lab/flashalpha-python

## Installation

```
dotnet add package FlashAlpha
```

Target framework: .NET 8.0+. No external dependencies — uses `System.Net.Http` and `System.Text.Json`.

## Quick start

```csharp
using System.Globalization;
using FlashAlpha;

var client = new FlashAlphaClient("YOUR_API_KEY"); // Get a free key at flashalpha.com

// A Free key covers stocks such as AAPL, with one later expiry per GEX call.
// Pick the first AAPL expiry after today (a same-day expiry needs Growth).
var today = DateTime.UtcNow.ToString("yyyy-MM-dd", CultureInfo.InvariantCulture);
var chain = await client.OptionsTypedAsync("AAPL");
var expiry = chain!.Expirations!
    .Select(e => e.Expiration)
    .Where(d => d is not null && string.CompareOrdinal(d, today) > 0)
    .Min()
    ?? throw new InvalidOperationException("No AAPL expiry after today");

// Gamma exposure by strike for that expiry
var gex = await client.GexTypedAsync("AAPL", expiration: expiry);
Console.WriteLine($"Net GEX: {gex!.NetGex:N0}");
// Use GammaFlip as a level only when GammaFlipStatus is "available".
// Any other status means the level is unverified or missing.
Console.WriteLine($"Gamma flip: {gex.GammaFlip} ({gex.GammaFlipStatus})");
```

> Sample response, trimmed. Values are illustrative, not market data. Your key returns live numbers in the same shape.

```json
{
  "symbol": "AAPL",
  "underlying_price": 250.0,
  "as_of": "2026-12-11T15:30:00Z",
  "gamma_flip": 246.5,
  "gamma_flip_status": "available",
  "net_gex": 412500000,
  "net_gex_label": "positive",
  "strikes": [
    {
      "strike": 245.0,
      "call_gex": 38200000,
      "put_gex": -51700000,
      "net_gex": -13500000,
      "call_oi": 8400,
      "put_oi": 11300,
      "call_volume": 1920,
      "put_volume": 2610,
      "call_oi_change": 350,
      "put_oi_change": -120
    },
    {
      "strike": 250.0,
      "call_gex": 96400000,
      "put_gex": -42100000,
      "net_gex": 54300000,
      "call_oi": 21500,
      "put_oi": 9200,
      "call_volume": 5480,
      "put_volume": 2050,
      "call_oi_change": 1210,
      "put_oi_change": 40
    },
    {
      "strike": 255.0,
      "call_gex": 71800000,
      "put_gex": -9600000,
      "net_gex": 62200000,
      "call_oi": 16900,
      "put_oi": 2300,
      "call_volume": 3870,
      "put_volume": 640,
      "call_oi_change": 880,
      "put_oi_change": -15
    }
  ],
  "endpoint_version": "2026.12.04",
  "data_as_of": {
    "equity_feed": "2026-12-11T15:30:00Z",
    "equity_options_feed": "2026-12-11T15:30:00Z"
  }
}
```

`GexTypedAsync` maps these fields onto `GexResponse` (`NetGex`, `GammaFlip`, `Strikes` and so on). `GexAsync` returns the same JSON as a raw `JsonElement`.

More calls:

```csharp
// Black-Scholes greeks
var greeks = await client.GreeksAsync(spot: 500, strike: 505, dte: 30, sigma: 0.20, type: "call");
Console.WriteLine(greeks);

// Health check (no API key required)
var health = await client.HealthAsync();

// Live options screener, harvestable VRP setups (Growth+)
var screenResult = await client.ScreenerAsync(new ScreenerRequest
{
    Filters = new ScreenerGroup
    {
        Op = "and",
        Conditions = new List<object>
        {
            new ScreenerLeaf { Field = "regime", Operator = "eq", Value = "positive_gamma" },
            new ScreenerLeaf { Field = "harvest_score", Operator = "gte", Value = 65 },
        },
    },
    Sort = new List<ScreenerSort> { new() { Field = "harvest_score", Direction = "desc" } },
    Select = new List<string> { "symbol", "price", "harvest_score", "dealer_flow_risk" },
});
```

## sell-window: should you sell options today?

Option sellers get wiped out on a few bad days. sell-window tells you which days to stay out, and on the days it says sell, it hands you the trades: which expiry, which strikes and how to exit. Every session, for SPY, QQQ and IWM. More than 5 million backtests led to this one endpoint.

```csharp
using FlashAlpha;

var client = new FlashAlphaClient("YOUR_API_KEY");
var answer = await client.SellWindowTypedAsync("SPY");

foreach (var window in answer!.Windows!)
{
    Console.WriteLine($"{window.Expiry} {window.Action}"); // sell, skip or unavailable
    foreach (var trade in window.Candidates ?? new())
        Console.WriteLine($"  {trade.Structure} {trade.MidCredit} {trade.Exit}");
}
```

Each of the four windows (the same-day expiry, then the expiries closest to one week, two weeks and one month out) says `sell`, `skip` or `unavailable`. On a sell it lists the trades, with strikes, quotes and the exit rule. On a skip there is nothing to do.

| Backtest, 2018 to 2026 | Following sell-window | Selling the same trades every day |
|---|---|---|
| Max drawdown at the same trade size | $255k | $959k |
| Worst month at the same trade size | -$171k | -$307k |
| Sharpe ratio | 0.76 | 0.61 |
| Total P&L at the same max drawdown | $3.55M | $2.32M |
| Worst day at the same max drawdown | -$258k | -$385k |

Cut the risk or earn more. Keep your trade size and the deepest drawdown falls 73%. Or size up about 3.8 times, until the deepest drawdown matches, and you earn 53% more. These are two separate choices, not one result.

**Plans:** Live answers need Basic or higher through November 2026, and Growth or higher from December 1, 2026. Backtesting past sessions needs Growth or higher: Growth covers the last 12 months, Alpha the full archive. Backtest with [flashalpha-historical-dotnet](https://github.com/FlashAlpha-lab/flashalpha-historical-dotnet).

**Read more:** [API docs](https://flashalpha.com/docs/lab-api-strategies-sell-window?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-dotnet&utm_content=sell-window) | [trading guide](https://flashalpha.com/articles/complete-guide-trading-sell-window-spy-qqq-iwm?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-dotnet&utm_content=sell-window) | [every backtested trade](https://flashalpha.com/articles/sell-window-backtest-every-trade-2018-2026?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-dotnet&utm_content=sell-window) | [sell-window in depth](https://github.com/FlashAlpha-lab/flashalpha-dotnet/blob/main/docs/sell-window.md) | [plans](https://flashalpha.com/pricing?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-dotnet&utm_content=sell-window) | [live forward test on Discord](https://discord.gg/UtH22J8df2)

*Backtest on SPY, QQQ and IWM, January 2018 to October 2026, at halfway fills and $1 per contract. At one contract set per signal, following it made $945,541 on 20,883 trades; selling every day made $2,321,150 on 56,975. At 3.76 times the contracts, both fell $958,924 at their deepest, and the worst month was -$642,135 against -$307,241. Past results do not guarantee future returns, and short options can lose more than the premium collected. The skip call applies to new trades, so it cannot protect open positions from a sudden shock. This is data, not investment advice.*

## Data provenance: `data_as_of`

Every successful JSON-object response carries `data_as_of`, reporting when each upstream
feed last delivered to the node that answered, plus `endpoint_version` identifying the
deployment that produced it. That is every method on this client except the handful that
return a bare JSON array - see the note at the end of this section.

```csharp
// GEX across all expiries needs Growth. ETFs such as SPY need Basic or higher.
var gex = await client.GexTypedAsync("SPY");

Console.WriteLine(gex?.DataAsOf?.EquityOptionsFeed);  // "2026-08-25T18:48:58.204Z"
Console.WriteLine(gex?.DataAsOf?.OiFeed);             // "2026-08-24T20:00:00.000Z"  prior session's close
Console.WriteLine(gex?.DataAsOf?.Node);               // "api-1"
Console.WriteLine(gex?.EndpointVersion);              // "2026.08.25"
```

Every response model inherits `FlashAlphaResponse`, which carries `EndpointVersion` and
`DataAsOf`, so the envelope is a typed member on all of them rather than a field the
deserializer silently drops. Both are nullable, so responses predating the envelope
still bind.

| Field | Feed | Expected cadence |
|---|---|---|
| `node` | Which node answered | Nodes hydrate independently |
| `equity_feed` | Equity and ETF spot quotes | seconds, during market hours |
| `equity_options_feed` | Equity and ETF option quotes | seconds, during market hours |
| `index_feed` | Index spot (SPX, RUT, VIX and the other index roots) | seconds, during market hours |
| `index_options_feed` | Index option quotes | seconds, during market hours |
| `futures_feed` | Futures prices | seconds, during the futures session |
| `futures_options_feed` | Futures option quotes | seconds, during the futures session |
| `flow_feed` | Classified options and stock trade tape | seconds, during market hours |
| `oi_feed` | Settled open interest | daily, dated to the prior 16:00 ET close |
| `macro_feed` | VIX, VVIX, SKEW, MOVE, SPX, Fear & Greed | minutes; reports its OLDEST component |

### How to read it

- **Check the feeds your call depends on.** A GEX call on an equity is answered from
  `equity_feed`, `equity_options_feed` and `oi_feed`. `futures_feed` being `null` in that
  response says nothing about the answer.
- **Compare against the cadence, not the clock.** `oi_feed` at the previous session's
  close is correct: settled open interest is published once per session, so on a Monday
  the newest figure that exists is Friday's. An options feed an hour behind during the
  regular session is not correct.
- **`null` means "not seen on this node", not "broken".** A node that has never been
  asked for a futures symbol has never opened that feed.
- **Spot and options are separate on purpose.** They arrive over different pipes and can
  fail independently.
- **It evidences feed activity, not per-contract freshness.** An illiquid strike may not
  have quoted for hours while its feed is healthy.
- **`data_as_of` is not `as_of`.** `as_of` is response-generation time or the newest
  contract in the payload, depending on the endpoint. `data_as_of` describes the feeds
  behind it.

### Bare-array endpoints

A few endpoints return a bare JSON array, which has nowhere to put an envelope in the
body. The API sends the same information in the `X-Data-As-Of` and `X-Endpoint-Version`
response headers instead - but this client returns the parsed body only and does not
surface response headers, so the envelope is **not reachable through those methods**.
Call the HTTP endpoint directly if you need provenance for one of them.

Full reference: [flashalpha.com/docs/lab-api-overview#response-envelope](https://flashalpha.com/docs/lab-api-overview?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-dotnet&utm_content=data-as-of#response-envelope) and the
methodology whitepaper at [flashalpha.com/methodology#freshness-reporting](https://flashalpha.com/methodology?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-dotnet&utm_content=data-as-of#freshness-reporting).
## Constructor

```csharp
var client = new FlashAlphaClient(
    apiKey: "YOUR_API_KEY",   // required
    baseUrl: null,            // optional: override API base URL
    timeout: 30               // optional: request timeout in seconds
);
```

The client implements `IDisposable`. Use `using` or call `Dispose()` when finished.

## All methods

All methods return `Task<JsonElement>` and accept an optional `CancellationToken`.

### Market Data

| Method | Description | Plan |
|--------|-------------|------|
| `StockQuoteAsync(ticker)` | Live stock quote (bid/ask/mid/last) | Free |
| `OptionQuoteAsync(ticker, expiry?, strike?, type?)` | Option quotes with greeks | Growth+ |
| `SurfaceAsync(symbol)` | Volatility surface grid | Free |
| `SurfaceSviAsync(symbol)` | Calibrated SVI surface parameters per expiry slice | Alpha+ |
| `StockSummaryAsync(symbol)` | Comprehensive stock summary (price, vol, exposure, macro) | Free |

### Historical Data

| Method | Description | Plan |
|--------|-------------|------|
| `HistoricalStockQuoteAsync(ticker, date, time?)` | Historical stock quotes (minute resolution) | Growth+ |
| `HistoricalOptionQuoteAsync(ticker, date, time?, expiry?, strike?, type?)` | Historical option quotes (minute resolution) | Growth+ |

### Exposure Analytics

| Method | Description | Plan |
|--------|-------------|------|
| `GexAsync(symbol, expiration?, minOi?)` | Gamma exposure by strike | Free |
| `DexAsync(symbol, expiration?)` | Delta exposure by strike | Basic |
| `VexAsync(symbol, expiration?)` | Vanna exposure by strike | Basic |
| `ChexAsync(symbol, expiration?)` | Charm exposure by strike | Basic |
| `ExposureLevelsAsync(symbol)` | Key support/resistance levels from options exposure | Free |
| `ExposureSummaryAsync(symbol)` | Full GEX/DEX/VEX/CHEX summary + hedging pressure | Growth+ |
| `NarrativeAsync(symbol)` | AI-generated verbal narrative of exposure | Growth+ |
| `ZeroDteAsync(symbol, strikeRange?, expiry?)` | 0DTE regime, expected move, pin risk, hedging, decay | Growth+ |
| `MaxPainAsync(symbol, expiration?)` | Max pain analysis with dealer alignment, pain curve, pin probability | Basic+ |
| `ExposureSheetAsync(symbol, expiration?, minOi?)` | Per-strike GEX/DEX/VEX/CHEX dealer exposure sheet with totals, levels, peaks | Growth+ |
| `ExposureTermStructureAsync(symbol)` | Net GEX/DEX/VEX/CHEX broken out by expiry bucket (term structure of exposure) | Growth+ |
| `ExpiryImpactAsync(symbol, expiry?, limit?)` / `ExpiryImpactTypedAsync(symbol, expiry?, limit?)` | Gamma concentration with one expiry excluded (SPY, QQQ) | Growth+ |
| `StrikeDependencyAsync(symbol, strike)` / `StrikeDependencyTypedAsync(symbol, strike)` | One exact strike's gamma attributed to its expiries (SPY, QQQ) | Growth+ |
| `ExposureBasketAsync(symbols, weights?)` | Weighted cross-symbol exposure aggregate (up to 50 symbols) | Growth+ |
| `ExposureOiDiffAsync(symbol, topN?)` | Largest open-interest changes since the prior snapshot | Growth+ |

### Expiry impact and strike dependency (SPY, QQQ)

Two Growth+ views of how much of the current gamma concentration rests on one expiry.

- **Expiry impact** compares the current SPY or QQQ gamma distribution with the same
  captured inputs after excluding one expiry. Spot, Greeks and open interest are held
  fixed, so it measures how much of today's concentration depends on one maturity. It is
  not a forecast of post-expiry prices, dealer hedging or the next session's chain.
- **Strike dependency** attributes the gamma at one exact observed strike to its
  expiries, and names the dominant expiry. It reports concentration at that strike, not
  a support/resistance probability.

```csharp
using FlashAlpha;

using var client = new FlashAlphaClient("YOUR_API_KEY");

ExpiryImpactResponse? impact = await client.ExpiryImpactTypedAsync("SPY", limit: 5);
Console.WriteLine(impact!.Impact!.RemovedGrossSharePct); // % of gross GEX in the excluded expiry
Console.WriteLine(impact.Impact.NetSignChanged);         // did the net sign flip without it?

StrikeDependencyResponse? level = await client.StrikeDependencyTypedAsync("SPY", 670);
Console.WriteLine(level!.DominantExpiry);                // yyyy-MM-dd
Console.WriteLine(level.DominantExpirySharePct);
```

`data_status` is `partial` in normal operation (the open-interest vintage is unknown),
`stale` when an input predates the market-session freshness cutoff, and `unavailable`
when no contract qualifies. `reasons` carries machine codes.

### Flow (live, simulation-aware) — Growth+ (raw tape, unusual-flow signals, OI simulator state & the full live bundle are Alpha)

Each method has a strongly-typed `*TypedAsync` variant (e.g. `FlowLevelsTypedAsync`).

| Method | Description |
|--------|-------------|
| `FlowLevelsAsync(symbol, expiry?)` | Live gamma flip / call & put walls / max pain |
| `FlowPinRiskAsync(symbol, expiry?)` | 0DTE pin-risk score + component breakdown |
| `FlowSummaryAsync(symbol, expiry?)` | At-a-glance flow direction + headline GEX shift |
| `FlowOiAsync(symbol, expiry?)` | Open-interest simulator state (official vs intraday) |
| `FlowGexAsync(symbol, expiry?)` | Live (flow-adjusted) GEX + per-strike profile |
| `FlowDexAsync(symbol, expiry?)` | Live (flow-adjusted) DEX + per-strike profile |
| `FlowDealerRiskAsync(symbol, expiry?)` | Settled-vs-live dealer GEX/DEX + flow adjustment |
| `FlowLiveAsync(symbol, expiry?)` | Everything-at-once live flow bundle |
| `FlowSignalsAsync(symbol, minScore?, intent?, structure?, windowMinutes?, limit?, expiry?)` | Scored, classified unusual-flow feed (block/sweep, intent, 0-100 score) |
| `FlowSignalsSummaryAsync(symbol, windowMinutes?, expiry?)` | Net bullish/bearish + opening/closing premium roll-up + top 10 signals |
| `FlowOptionRecentAsync(symbol, limit?, expiry?)` | Recent option trades, newest-first |
| `FlowOptionSummaryAsync(symbol, expiry?)` | Per-underlying option-flow aggregates |
| `FlowOptionBlocksAsync(symbol, minSize?, expiry?)` | Large option prints (`size >= minSize`) |
| `FlowOptionHistoryAsync(symbol, minutes?, expiry?)` | Per-minute option-flow buckets |
| `FlowOptionCumulativeAsync(symbol, minutes?, expiry?)` | Cumulative option net-flow series |
| `FlowStockRecentAsync(symbol, limit?)` | Recent stock trades, newest-first |
| `FlowStockSummaryAsync(symbol)` | Per-symbol stock-flow aggregates |
| `FlowStockBlocksAsync(symbol, minSize?)` | Large stock prints (`size >= minSize`) |
| `FlowStockHistoryAsync(symbol, minutes?)` | Per-minute stock-flow buckets w/ OHLC |
| `FlowStockCumulativeAsync(symbol, minutes?)` | Cumulative stock net-flow series |
| `FlowOptionsLeaderboardAsync(n?, windowMinutes?)` | Cross-symbol option-flow leaderboard |
| `FlowOptionsOutliersAsync(limit?, minTrades?, windowMinutes?)` | Cross-symbol option-flow outliers |
| `FlowStocksLeaderboardAsync(n?, windowMinutes?)` | Cross-symbol stock-flow leaderboard |
| `FlowStocksOutliersAsync(limit?, minTrades?, windowMinutes?)` | Cross-symbol stock-flow outliers |
| `FlowStockBarsAsync(symbol, resolution, minutes?)` | Multi-resolution OHLCV + flow bars from the live trade tape |
| `FlowDealerPremiumAsync(symbol, windowMinutes?, expiry?)` | Net dealer premium roll-up over the full tape (VWAP-weighted) |

### Pricing and Sizing

| Method | Description | Plan |
|--------|-------------|------|
| `GreeksAsync(spot, strike, dte, sigma, type?, r?, q?)` | Full BSM greeks (first, second, third order) | Free |
| `IvAsync(spot, strike, dte, price, type?, r?, q?)` | Implied volatility from market price | Free |
| `KellyAsync(spot, strike, dte, sigma, premium, mu, type?, r?, q?)` | Kelly criterion optimal position size | Growth+ |

### Volatility Analytics

| Method | Description | Plan |
|--------|-------------|------|
| `VolatilityAsync(symbol)` | Comprehensive volatility analysis | Growth+ |
| `AdvVolatilityAsync(symbol)` | SVI parameters, variance surface, arbitrage detection, variance swap | Alpha+ |
| `LiquidityAsync(symbol)` | Per-expiry execution / liquidity score (ATM spread %, OI-weighted spread %, depth) | Growth+ |
| `SkewTermAsync(symbol)` | Skew + term-structure of IV (25-delta risk reversals, ATM term curve) | Growth+ |
| `SpotVolCorrelationAsync(symbol)` | Spot–vol correlation / leverage-effect regime | Growth+ |
| `RealizedVolatilityAsync(symbol)` | Range-based realized vol estimators (close-to-close, Parkinson, Garman-Klass, Rogers-Satchell, Yang-Zhang) over 10/20/30-day windows | Alpha+ |
| `VolatilityForecastAsync(symbol, dist?)` | Conditional vol forecasts (EWMA λ=0.94, HAR-RV, GARCH(1,1) MLE with multi-horizon term structure) | Alpha+ |
| `DispersionAsync(index, symbols, weights?, horizonDays?)` | Implied vs realized correlation (dispersion / vol-arb) for an index vs a basket | Alpha+ |
| `ExpectedMoveAsync(symbol, expiry?)` | Options-implied expected move (straddle-derived) per expiry | Basic+ |
| `VrpHistoryAsync(symbol, days?)` | Historical variance-risk-premium (VRP) time series | Alpha+ |

### Macro / Universe

| Method | Description | Plan |
|--------|-------------|------|
| `VixStateAsync()` | VIX term-structure regime (contango/backwardation, VIX/VIX3M, percentiles) | Growth+ |
| `UniverseAsync(sort?, limit?)` | Curated tier-1 / tier-2 symbol universe | Public |

### Strategy Signals

All ten endpoints return the shared `StrategyDecisionResponse` envelope (decision,
conviction, scored structure proposal, context). Each has a `*TypedAsync` variant.

| Method | Description | Plan |
|--------|-------------|------|
| `StrategyFlowAnomalyAsync(symbol, expiry?)` | Directional options-flow anomaly score + matching short vertical | Growth+ |
| `StrategyExpiryPositioningAsync(symbol, expiry?, minOpenInterest?, wingWidth?)` | OPEX pin-risk score + iron-fly proposal | Basic+ |
| `StrategyZeroDteAsync(symbol, expiry?, minOpenInterest?, wingWidth?)` | 0DTE intraday structure proposal (iron fly / condor) | Growth+ (+0DTE) |
| `StrategyDealerRegimeAsync(symbol, expiry?)` | Dealer-regime read (positive vs negative gamma) | Growth+ |
| `StrategyVolCarryAsync(symbol, expiry?, …)` | Vol-carry harvesting candidate (short premium under positive carry) | Alpha+ |
| `StrategyYieldEnhancementAsync(symbol, expiry?, …)` | Covered-call / cash-secured-put overlay proposal | Growth+ |
| `StrategySurfaceAnomalyAsync(symbol, expiry?)` | Surface-anomaly / vol-arbitrage signal | Alpha+ |
| `StrategySkewAsync(symbol, expiry?)` | Skew-trade signal (risk-reversal / put-skew richness) | Growth+ |
| `StrategyTermStructureAsync(symbol)` | Term-structure signal (calendar / diagonal opportunity) | Growth+ |
| `StrategyTailPricingAsync(symbol, expiry?)` | Tail-pricing signal (wing richness / cheap convexity) | Growth+ |
| `SellWindowAsync(symbol)` / `SellWindowTypedAsync(symbol)` | sell-window: should you sell options today? Sell or skip per expiry, with the trades to place (SPY, QQQ, IWM) | Basic+ through Nov 2026, then Growth+ |

### Earnings

| Method | Description | Plan |
|--------|-------------|------|
| `EarningsCalendarAsync(days?, symbols?, importance?)` | Upcoming earnings calendar over a forward window | Growth+ |
| `EarningsExpectedMoveAsync(symbol)` | Earnings-implied (straddle-derived) move for the next event | Growth+ |
| `EarningsHistoryAsync(symbol, limit?)` | Historical earnings reactions (implied vs realized move, surprises) | Growth+ |
| `EarningsIvCrushAsync(symbol)` | Estimated post-earnings IV crush (front-month deflation) | Growth+ |
| `EarningsVrpAsync(symbol)` | Earnings variance risk premium with surprise reactions | Alpha+ |
| `EarningsDealerPositioningAsync(symbol)` | Dealer positioning into the event (GEX buckets, top strikes, levels) | Alpha+ |
| `EarningsStrategiesAsync(symbol)` | Earnings-aware strategy scores (straddle/strangle/iron-condor) | Alpha+ |
| `EarningsScreenerAsync(sort?, limit?, days?, minImportance?)` | Cross-sectional earnings screener (VRP richest / cheapest move / highest crush / importance) | Alpha+ |

### Structures (multi-leg, pure-math POST)

| Method | Description | Plan |
|--------|-------------|------|
| `StructurePnlAsync(request)` | At-expiry P&L curve, breakevens, max profit/loss for a multi-leg structure | Basic+ |
| `StructureGreeksAsync(request)` | Aggregated, quantity-scaled, direction-signed position Greeks | Basic+ |

### Zero-DTE Flow (intraday)

| Method | Description | Plan |
|--------|-------------|------|
| `FlowZeroDteSnapshotAsync(symbol)` | Live 0DTE flow snapshot (0DTE analytics + intraday flow direction) | Growth+ |
| `FlowZeroDteSeriesAsync(symbol, bar?, minutes?)` | Intraday 0DTE flow time series (one bar per interval) | Growth+ |
| `FlowZeroDteHedgeFlowAsync(symbol, side?, bar?, minutes?)` | Estimated dealer hedge-flow time series for today's 0DTE chain | Growth+ |
| `FlowZeroDteHeatmapAsync(symbol, metric?, mode?, bar?, minutes?)` | Per-strike value matrix for a strike × time 0DTE heatmap | Alpha+ |
| `FlowZeroDteStrikeFlowAsync(symbol, bar?, minutes?)` | Per-strike signed aggressor flow over today's 0DTE session | Alpha+ |

### Reference Data

| Method | Description | Plan |
|--------|-------------|------|
| `TickersAsync()` | All available stock tickers | Free |
| `OptionsAsync(ticker)` | Option chain metadata (expirations and strikes) | Free |
| `SymbolsAsync()` | Currently active symbols with live data | Free |
| `ScreenerFieldsAsync()` | Catalogue of screener fields available for filters/sort/select/formulas | Free |

### Account and System

| Method | Description | Plan |
|--------|-------------|------|
| `AccountAsync()` | Account info and quota usage | Any |
| `HealthAsync()` | API health check (no auth required) | Public |

## Futures (CME)

FlashAlpha serves the full options-analytics stack for **CME futures** across six complexes - equity index (`ES=F`, `NQ=F`, `RTY=F`, `YM=F`, `MES=F`, `MNQ=F`), metals (`GC=F` gold, `SI=F` silver), energy (`CL=F` crude oil, `NG=F` natural gas), the Treasury curve (`ZT=F`, `ZF=F`, `ZN=F`, `TN=F`, `ZB=F`, `UB=F`), grains (`ZC=F` corn, `ZS=F` soybeans, `ZW=F` wheat) and crypto (`BTC=F` bitcoin). Options-on-futures are priced with **Black-76** (forward-priced) and each root carries its own CME contract multiplier, so notionals and dollar gamma are in real dollars. Note the quote conventions: Treasuries are quoted in points of par and grains in cents, so their multipliers are the contract size divided by 100. Everything that works for an equity works for futures: gamma exposure (GEX), DEX, VEX, CHEX, key levels, max pain, the IV surface, exposure summary, narrative, and live flow.

```csharp
// Gamma exposure for the E-mini S&P 500 future
var gex = await client.GexAsync("ES=F");
Console.WriteLine(gex);
```

Use the `=F` suffix - bare `ES`/`NQ` are equities, not futures. In raw REST paths URL-encode the `=` as `%3D` (e.g. `GET /v1/exposure/gex/GC%3DF`); SDK methods take the plain string `"GC=F"`. Futures symbols require the Growth plan or higher. Historical replay for futures is coming; live analytics are available now.

## Error handling

```csharp
using FlashAlpha;

try
{
    var result = await client.GexAsync("SPY"); // GEX across all expiries needs Growth
}
catch (AuthenticationException ex)
{
    // HTTP 401: invalid or missing API key
    Console.WriteLine($"Auth error: {ex.Message}");
}
catch (TierRestrictedException ex)
{
    // HTTP 403: endpoint requires a higher plan
    Console.WriteLine($"Upgrade required. Current: {ex.CurrentPlan}, Required: {ex.RequiredPlan}");
}
catch (NotFoundException ex)
{
    // HTTP 404: symbol or resource not found
    Console.WriteLine($"Not found: {ex.Message}");
}
catch (RateLimitException ex)
{
    // HTTP 429: rate limit exceeded
    Console.WriteLine($"Rate limited. Retry after {ex.RetryAfter}s");
}
catch (ServerException ex)
{
    // HTTP 5xx: server-side error
    Console.WriteLine($"Server error {ex.StatusCode}: {ex.Message}");
}
catch (FlashAlphaException ex)
{
    // Any other API error
    Console.WriteLine($"API error {ex.StatusCode}: {ex.Message}");
}
```

All exceptions derive from `FlashAlphaException`, which exposes:
- `StatusCode` (int): the HTTP status code
- `Response` (JsonElement?): the raw JSON body, if the server returned one

## Dependency injection

`FlashAlphaClient` accepts a pre-configured `HttpClient`. That makes it compatible with
`IHttpClientFactory` and lets tests supply a mock HTTP handler:

```csharp
// ASP.NET Core registration
builder.Services.AddHttpClient<FlashAlphaClient>(client =>
{
    client.BaseAddress = new Uri("https://lab.flashalpha.com");
    client.DefaultRequestHeaders.Add("X-Api-Key", builder.Configuration["FlashAlpha:ApiKey"]);
});
```

## Running the tests

Unit tests run without a key:

```
dotnet test
```

Integration tests require a live API key:

```
set FLASHALPHA_API_KEY=your_key_here
dotnet test
```

## License

MIT. See [LICENSE](LICENSE).

## Other SDKs

| Language | Package | Repository |
|----------|---------|------------|
| Python | `pip install flashalpha` | [flashalpha-python](https://github.com/FlashAlpha-lab/flashalpha-python) |
| JavaScript | `npm i flashalpha` | [flashalpha-js](https://github.com/FlashAlpha-lab/flashalpha-js) |
| Java | Maven Central | [flashalpha-java](https://github.com/FlashAlpha-lab/flashalpha-java) |
| Go | `go get github.com/FlashAlpha-lab/flashalpha-go` | [flashalpha-go](https://github.com/FlashAlpha-lab/flashalpha-go) |
| MCP | Claude / LLM tool server | [flashalpha-mcp](https://github.com/FlashAlpha-lab/flashalpha-mcp) |

## Links

- [FlashAlpha](https://flashalpha.com/?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-dotnet&utm_content=links) — API keys, docs, pricing
- [API Documentation](https://flashalpha.com/docs/lab-api-overview?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-dotnet&utm_content=links)
- [NuGet Package](https://www.nuget.org/packages/FlashAlpha)
- [Examples](https://github.com/FlashAlpha-lab/flashalpha-examples) — runnable tutorials
- [GEX Explained](https://github.com/FlashAlpha-lab/gex-explained) — gamma exposure theory and code
- [TradingView GEX by FlashAlpha](https://github.com/FlashAlpha-lab/tradingview-gex-flashalpha) - call wall, put wall, gamma flip and max pain on a live candlestick chart
- [0DTE Options Analytics](https://github.com/FlashAlpha-lab/0dte-options-analytics) — 0DTE pin risk, expected move, dealer hedging
- [Volatility Surface Python](https://github.com/FlashAlpha-lab/volatility-surface-python) — SVI calibration, variance swap, skew analysis
- [Awesome Options Analytics](https://github.com/FlashAlpha-lab/awesome-options-analytics) — curated resource list

## What the paid tiers unlock

A Free key covers single-expiry GEX on stocks such as AAPL. It also covers key levels,
the BSM Greeks/IV calculator and stock quotes. Paid tiers add:

- **DEX, VEX (vanna) and CHEX (charm) exposure, plus max pain** — from the **Basic tier**
  ($79/mo), with ETF and index symbols.
- **Full-chain GEX, 0DTE, flow analytics and the last 12 months of historical replay** — from the **Growth tier** ($299/mo).
- **The full point-in-time archive since 2017, SVI vol surfaces, VRP analytics, higher-order Greeks**,
  unlimited — the **Alpha tier** ($1,499/mo). FlashAlpha is one of the only
  public APIs publishing aggregate vanna and charm exposure across the full universe, with
  no look-ahead and no training-serving skew.

Built for quants, prop desks, and vol funds. See the full picture and get a key:
**[flashalpha.com/for-quant-teams](https://flashalpha.com/for-quant-teams?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-dotnet)**
