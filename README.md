# Market Terminal Simulator

**A Bloomberg-style market terminal for studying finance: type a ticker and a function code, get charts, ratios,
regressions and bond maths, all on a generated market that ticks live in your browser.**

**▶ Live demo: [csepimarci.github.io/market-terminal-sim](https://csepimarci.github.io/market-terminal-sim/)**

![Candlestick chart of a simulated stock with moving averages, volume and a study note](docs/chart.jpg)

Real terminals cost tens of thousands of dollars a year, and their screens are hard to learn without one. This
simulator copies the workflow (a command line, short function codes, dense screens) on **fully generated data**, so
you can practise reading a market screen, and each screen explains the finance behind it.

**No install, no build, no dependencies.** It is a single HTML file with plain JavaScript and canvas charts.

## Functions

Type `<TICKER> <FUNCTION>` and press Enter, e.g. `KRMT GP`. A ticker alone opens its profile; a function alone uses
the current stock. ↑ / ↓ recall earlier commands.

| Code | Screen | What you learn |
|---|---|---|
| `HOME` | Market overview: indices, movers, headlines | How a trader scans the market |
| `GP` | Candlestick chart, 50/200-day moving averages, volume, hover values | Reading price action, golden/death crosses |
| `DES` | Company profile: market cap, P/E, dividend yield, beta, volatility | Valuation and risk ratios |
| `FA` | Five years of income statement, margins, EPS, ROE | Financial statement analysis, CAGR |
| `HP` | Daily price history with simple and log returns | Returns and annualising volatility (√252) |
| `BETA` | OLS regression of the stock on the market, with confidence interval | CAPM, R², **estimation error vs. the true β** |
| `WEI` | World equity indices with year-to-date and 3-month sparklines | Index exposure to a global factor |
| `MOST` | All stocks, sortable by move, volume, 1-year return, P/E | Liquidity and relative valuation |
| `TOP` | Generated news headlines, linked to charts | Why headlines "explain" moves after the fact |
| `GC` | Government yield curve today vs. a year ago, 2s10s spread | Curve shapes, inversion as a recession signal |
| `YAS` | Bond calculator: clean/dirty price, duration, convexity, DV01, yield shocks | Bond pricing and interest-rate risk |
| `FXC` | Currency cross-rate matrix | Cross rates and triangular arbitrage |
| `CORR` | Correlation matrix and the diversification effect | Portfolio variance |
| `QUIZ` | Five questions built from the live numbers, with worked answers | Practice |
| `SEED 42` | Generates a whole new market | |

<p>
  <img src="docs/beta.jpg" width="49%" alt="Beta regression screen">
  <img src="docs/bond.jpg" width="49%" alt="Bond calculator screen">
</p>

## How the data is generated

Everything comes from a seeded random generator, so the same seed always gives the same market.

- **Stocks follow a one-factor model:** daily return = α + β × market return + idiosyncratic noise, with occasional
  jumps. This is the CAPM world, so the `BETA` screen can be checked against the true β the generator used. With 252
  days of data, the estimate typically lands within its 95% confidence interval of the true value, but rarely on it.
- **The market** has a calm regime and a stress period (a market-wide sell-off about 13–15 months before today),
  so high-β stocks visibly fall harder.
- **Fundamentals** are generated per company from revenue, growth, margin and payout assumptions. Retained earnings
  roll into equity, so P/E, ROE and dividend yield stay internally consistent with the price.
- **The yield curve** uses the Nelson–Siegel model (level, slope, curvature): upward sloping today, inverted a year
  ago. Bonds are priced off it with semi-annual coupons and accrued interest.
- **Prices tick every 2 seconds** while the page is open (pause with the LIVE button).
- **Headlines** are written from the largest generated price moves, which is the point of the `TOP` study note:
  the move came first, the story second.

All 12 companies, tickers, indices and the "XS" exchange are fictional.

## Run it

- **Online:** open the [live demo](https://csepimarci.github.io/market-terminal-sim/).
- **Locally:** download `index.html` and open it in a browser.

**Tech:** HTML, CSS, JavaScript (no libraries), Canvas 2D.

---

*All data is randomly generated for study purposes. Not real market data, not investment advice, and not affiliated
with Bloomberg or any other data vendor.*

*Author: Márton Csepregi, International Business Economics, ELTE GTK, Budapest.*
