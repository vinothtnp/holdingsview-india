# Merge Zerodha Kite, Groww, Flattrade, Angel One, Upstox & Dhan Holdings with True Weighted-Average Buy Price

Indian retail investors often split long-term stocks, ETFs (`GOLDBEES`, `SILVERBEES`, `NIFTYBEES`), and mutual funds across multiple brokers—for example, holding legacy shares in **Zerodha Kite**, SIPs and ETFs in **Groww**, zero-brokerage positions in **Flattrade**, or separate family demat accounts with **Angel One**, **Upstox**, or **Dhan**.

**HoldingsView** ([https://holdingsview.pages.dev](https://holdingsview.pages.dev)) merges all of those accounts into one consolidated portfolio without asking for broker login credentials, API keys, PAN, or CDSL/NSDL CAS PDFs.

---

## How Family ISIN Smart Merge Works

When the same equity, ETF, or mutual fund exists across two or more brokers or family demat accounts, simple list concatenation either shows duplicate rows or misstates your true cost basis.

HoldingsView matches positions automatically using **ISIN** and **normalized NSE/BSE stock symbols**, then calculates the consolidated position:

```text
Weighted Average Buy Price = Sum(Quantity_i × Buy Price_i) / Sum(Quantity_i)
```

### Worked Example Across Three Brokers
Suppose your family holds **ITC** across three accounts:
- **Zerodha Kite (Self):** `30` shares bought at `₹380` (`₹11,400`)
- **Flattrade (Self):** `50` shares bought at `₹420` (`₹21,000`)
- **Groww (Spouse):** `20` shares bought at `₹400` (`₹8,000`)

HoldingsView automatically consolidates these into:
- **Total Quantity:** `100` shares
- **True Weighted-Average Buy Price:** `₹404.00` (`₹40,400 / 100`)
- **Per-Broker & Family Splits:** Still visible in 1 tap whenever you want to check which account holds which portion.

---

## Credential-Free Ways to Import Holdings

| Import Method | Credentials Required | How Your Data Is Handled |
| :--- | :--- | :--- |
| **Excel / CSV Upload** (`.xlsx`, `.xls`, `.csv`) | None | Parsed locally inside your browser; raw spreadsheets are not uploaded |
| **AI Holdings Screenshots** (up to 20 images) | None | Extracted ephemerally in memory; screenshots are not stored |
| **Quick Table Paste / Search** | None | Paste broker tables or add NSE/BSE stocks, ETFs & mutual funds directly |

No broker OAuth login, no API secret, no PAN, and no password-protected CDSL/NSDL CAS PDF is needed.

---

## Filter Between Family Total & Individual Brokers

Once imported, you can switch scopes instantly:
- **All Family:** Combined view across self, spouse, parents, or HUF demat accounts.
- **Single Broker / Account:** Inspect only Zerodha Kite, only Groww, or only a spouse account.
- **Custom Baskets:** Group thematic picks (e.g., Dividend Stocks, Gold/Silver ETFs, Core Nifty) separately from speculative bets.

---

## Related Guides & Links

- **Launch HoldingsView:** [https://holdingsview.pages.dev](https://holdingsview.pages.dev)
- **Live Merge Guide:** [View All Broker Holdings in One Place — Merge Zerodha, Groww & Dhan](https://holdingsview.pages.dev/guides/merge-zerodha-groww-holdings)
- **Family Demat Guide:** [Free Family Demat Portfolio Tracker (India)](https://holdingsview.pages.dev/guides/family-demat-portfolio-tracker)
- **Credential-Free Import Guide:** [Track Holdings Without Broker Login, API Keys or CDSL CAS PDF](https://holdingsview.pages.dev/guides/track-holdings-without-broker-login)
- **Next Companion Doc:** [Combined Portfolio Candlestick Charts in India (`1m`–`1M`)](portfolio-candlestick-chart-india.md)

---

> **Non-SEBI Disclaimer:** HoldingsView is a read-only personal portfolio tracking tool for informational reference only and is not SEBI-registered investment advice. Verify holdings and prices against official broker statements.
