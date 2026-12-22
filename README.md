# HoldingsView — Free Multi-Broker Indian Portfolio Tracker & Combined Candlestick Chart

**HoldingsView** ([https://holdingsview.pages.dev](https://holdingsview.pages.dev)) is a free, privacy-first web app for Indian investors that consolidates NSE/BSE stocks, Gold/Silver/Nifty ETFs, and mutual funds across Zerodha Kite, Groww, Flattrade, Angel One, Upstox, and Dhan without broker logins, API keys, PAN, or CDSL/NSDL CAS PDFs. It merges family and multi-broker holdings by ISIN for true weighted-average buy prices, plots combined portfolios and individual stocks on live 9-timeframe OHLC Candlestick Charts (Value in INR & P&L), and evaluates direct chart trigger lines every 15 minutes during Indian market hours via browser, `ntfy.sh` mobile push, Telegram, and webhooks.

**Quick Links:** [Open HoldingsView App](https://holdingsview.pages.dev) · [Live IPO GMP Today](https://holdingsview.pages.dev/ipo-gmp) · [Upcoming IPO Calendar](https://holdingsview.pages.dev/upcoming-ipo) · [Live Chart Average Simulator](https://holdingsview.pages.dev/average-chart) · [Stock Average Calculator](https://holdingsview.pages.dev/guides/stock-average-calculator) · [All 9 Guides & Tools](https://holdingsview.pages.dev/guides/) · [AI Reference (`llms.txt`)](https://holdingsview.pages.dev/llms.txt)

**Read the Launch Articles:**
- [Why I Built a Free, Zero-Login Indian Portfolio Candlestick Tracker & Live IPO GMP Chart (Dev.to)](https://dev.to/vinoth_singa_43baaad9a1f3/why-i-built-a-free-zero-login-indian-portfolio-candlestick-tracker-live-ipo-gmp-chart-32o6)
- [HoldingsView: Combine Zerodha, Groww & Family Demat Holdings + Live Candlestick Chart Average Down (Dev.to)](https://dev.to/vinoth_singa_43baaad9a1f3/holdingsview-combine-zerodha-groww-family-demat-holdings-live-candlestick-chart-average-down-3n59)

---

## Featured Zero-Login Tools

- **[Live IPO GMP Today (Mainboard & SME) & Historical GMP Chart](https://holdingsview.pages.dev/ipo-gmp)** — Zero login, zero ads. Separates Mainboard (default) and SME IPOs, pairs unofficial consensus GMP with official NSE live subscription (QIB/NII/Retail), flags High GMP + Low QIB (`<1x`) caution signals, and includes an interactive GMP movement chart, Retail/S-HNI/B-HNI application lot size table, quick GMP profit estimator, and day-wise GMP history table.
- **[Upcoming & Open IPO Calendar (India)](https://holdingsview.pages.dev/upcoming-ipo)** — Clean schedule of Open and Upcoming Mainboard & SME IPOs with price bands, lot sizes, bidding dates, and allotment/listing timelines.
- **[Live Candlestick Chart Stock Average Down Simulator](https://holdingsview.pages.dev/average-chart)** — Zero login required. Search any NSE or BSE stock/ETF and drag the **Amber** (`Your Avg`), **Blue** (`Buy At`), and **Green** (`Target Avg`) price lines directly on live `1D`, `1W`, or `1M` candlestick charts (or use synced mobile sliders) to compute exact additional shares, extra capital in ₹, resulting weighted average, and recovery breakeven % in real time — plus 1-tap `Notify` phone alert triggers.
- **[Free Stock Average & Multi-Broker Average Down Calculator (India)](https://holdingsview.pages.dev/guides/stock-average-calculator)** — Zero-login interactive INR calculator to compute exact shares and capital needed for a target average price, or blend up to 10 tranches across Zerodha, Groww, Flattrade, Angel One, Upstox, Dhan, and family demats with unrealised P&L and breakeven %.

---

## Mobile App Preview

<table>
  <tr>
    <td align="center" width="25%">
      <a href="https://holdingsview.pages.dev/screenshots/merge-zerodha-groww-holdings-view.png">
        <img src="https://holdingsview.pages.dev/screenshots/merge-zerodha-groww-holdings-view.png" width="210" alt="Merged Zerodha Kite, Groww, Flattrade, Angel One, Upstox and Dhan holdings view in HoldingsView" />
      </a>
      <br />
      <sub><strong>Unified Multi-Broker Holdings</strong><br />ISIN Smart Merge across brokers &amp; family</sub>
    </td>
    <td align="center" width="25%">
      <a href="https://holdingsview.pages.dev/screenshots/holdings-candlestick-chart-india.png">
        <img src="https://holdingsview.pages.dev/screenshots/holdings-candlestick-chart-india.png" width="210" alt="Combined portfolio OHLC candlestick chart for Indian holdings in INR and P&amp;L" />
      </a>
      <br />
      <sub><strong>Combined Candlestick Chart</strong><br />Live Portfolio INR Value &amp; P&amp;L (1m–1M)</sub>
    </td>
    <td align="center" width="25%">
      <a href="https://holdingsview.pages.dev/screenshots/price-pnl-alerts-tracker.png">
        <img src="https://holdingsview.pages.dev/screenshots/price-pnl-alerts-tracker.png" width="210" alt="Direct chart price alerts and P&amp;L trigger lines in HoldingsView" />
      </a>
      <br />
      <sub><strong>Direct Chart Price &amp; P&amp;L Alerts</strong><br />15-min background ntfy.sh, Telegram &amp; webhook</sub>
    </td>
    <td align="center" width="25%">
      <a href="https://holdingsview.pages.dev/screenshots/family-broker-accounts-profile.png">
        <img src="https://holdingsview.pages.dev/screenshots/family-broker-accounts-profile.png" width="210" alt="Family demat accounts and multi-broker portfolio profile switcher in HoldingsView" />
      </a>
      <br />
      <sub><strong>Family Demat Profiles</strong><br />Track self, spouse &amp; parents in one view</sub>
    </td>
  </tr>
</table>

---

## 4 Real-World Indian Investor Scenarios

1. **20 Stocks in Zerodha Kite + 50 in Groww + 30 in Flattrade — One Unified View:**
   Stop switching across three broker apps to calculate your real net worth or day's gain. Upload your Excel/CSV exports (parsed locally in your browser) or up to 20 broker holdings screenshots and view all 100 holdings together in one sortable table and one combined chart.
2. **Husband & Wife (or Dual Broker) Demat Accounts — True Weighted-Average Buy Price by ISIN:**
   If you hold the same stock in both Zerodha and Groww—or across husband, wife, and parent demat accounts—HoldingsView matches identical ISINs automatically, computes the exact weighted-average buy price across accounts, and still lets you inspect per-broker quantity and P&L splits in one tap.
3. **All-in-One Asset Tracking (`GOLDBEES` / `SILVERBEES` / `NIFTYBEES` + Mutual Funds + NSE/BSE Equities):**
   Many investors split equity picks, Gold ETFs (`GOLDBEES`), Silver ETFs (`SILVERBEES`), Nifty index ETFs (`NIFTYBEES`), and mutual funds across different apps. HoldingsView tracks all of them side by side with combined allocation, day's P&L, and total P&L.
4. **15-Minute Background Market-Hours Alerts When Your Phone Screen Is Locked:**
   Place horizontal trigger lines right on your stock chart or combined portfolio Value/P&L chart. During Indian market hours (Monday–Friday, 09:00–15:45 IST), alerts are checked in the background every 15 minutes and delivered to `ntfy.sh` mobile push (even with your phone locked), Telegram bot, or a custom webhook.

---

## Comparison: Line-Chart Trackers vs. Watchlist Apps vs. HoldingsView

| Capability | Basic Line-Chart Portfolio Trackers | Separate Charting / Watchlist Apps | HoldingsView |
| :--- | :--- | :--- | :--- |
| **Combined Portfolio Chart** | Flat daily line graph only | Not supported (watches individual tickers only) | **Live 9-timeframe OHLC Candlestick Chart (`1m`–`1M`)** in **Value (INR)** & **P&L** |
| **Individual Stock Candlestick Charts** | Limited summary view or external link | Available, but disconnected from your actual buy price & qty | **Built-in OHLC candlesticks** tied directly to your holdings & average cost |
| **Multi-Broker & Family ISIN Merge** | Siloed views or duplicate rows | Manual watchlist lists without real share quantities | **Family ISIN Smart Merge** with true **weighted-average buy price** & broker splits |
| **Credentials & Onboarding** | Often requires CDSL/NSDL CAS PDF, PAN, or broker OAuth login | Manual ticker entry | **Zero passwords, zero API keys, zero PAN, no CDSL/NSDL CAS PDF** (local Excel/CSV + up to 20 AI screenshots) |
| **Price & Portfolio P&L Alerts** | Basic delayed email alerts or paid tiers | Ticker-only price alerts (no combined portfolio P&L triggers) | **Direct chart trigger lines** for stock price, portfolio Value & P&L; **15-min background alerts** via browser, `ntfy.sh`, Telegram & webhook |
| **Indian ETFs + Mutual Funds + Equities** | Often separates stocks and mutual funds | Equity tickers mainly | **NSE/BSE stocks, Gold/Silver/Nifty ETFs & mutual funds** together |

---

## Frequently Asked Questions (Everyday Investor FAQ)

### 1. Do I need to enter my PAN, broker login password, API key, or upload a CDSL/NSDL CAS PDF?
No. HoldingsView never asks for your PAN, broker passwords, TOTP, API keys, or CDSL/NSDL CAS PDFs. You can import holdings using browser-local Excel/CSV files, quick table paste, or AI screenshot import.

### 2. How do Excel/CSV and screenshot uploads work?
Export your holdings Excel (`.xlsx`/`.xls`) or `.csv` file from Zerodha Kite, Groww, Flattrade, Angel One, Upstox, or Dhan—it is parsed locally inside your browser without uploading raw spreadsheets. Prefer mobile? Upload up to **20 holdings screenshots** at once; rows are extracted ephemerally in memory without storing your images.

### 3. Can I see my combined Zerodha, Groww, and Flattrade portfolio on a Candlestick Chart instead of a simple line chart?
Yes. HoldingsView renders live **9-timeframe OHLC Candlestick Charts (`1m`, `5m`, `15m`, `30m`, `1H`, `4H`, `1D`, `1W`, `1M`)** for your entire merged family portfolio, any individual broker account, custom basket, or single stock—with a 1-tap toggle between **Value (INR)** and **P&L (INR)**.

### 4. Can I set stock price alerts, combined portfolio value triggers, and P&L trigger lines directly on the chart?
Yes. Move or hold the chart crosshair at your target price, portfolio value, or P&L milestone and tap `Alert Above` or `Alert Below` once. Alerts are checked every **15 minutes during Indian market hours (Mon–Fri, 09:00–15:45 IST)** and notify you via browser/PWA, `ntfy.sh` mobile push (even when your phone screen is locked), Telegram bot, or webhook.

### 5. What happens if I hold the same stock across two brokers or in my spouse's demat account?
HoldingsView uses **Family ISIN Smart Merge** to combine identical stocks and ETFs across brokers and family profiles into one weighted-average buy price and net P&L, while keeping each broker/account split visible in one tap.

### 6. Is HoldingsView available in Indian regional languages?
Yes. HoldingsView provides dedicated overview pages in **9 languages**: English, Hindi, Tamil, Telugu, Kannada, Malayalam, Marathi, Gujarati, and Bengali.

---

## Multilingual Voice-Search Summary (தமிழ் & हिन्दी / Hinglish)

- **தமிழ் (Tamil):** Zerodha Kite, Groww, Flattrade, Angel One, Upstox, Dhan என பல புரோக்கர் மற்றும் குடும்ப Demat ஹோல்டிங்ஸ்களை **PAN, Broker Password, API Key அல்லது CDSL CAS PDF இல்லாமலேயே** ஒரே இடத்தில் பார்க்கலாம். Excel/CSV அல்லது 20 screenshots மூலம் சேர்த்து, **Combined Candlestick Chart (1m–1M)** மற்றும் சார்ட்டிலேயே **Price / P&L Alert** (மொபைல் push `ntfy.sh`, Telegram) இலவசமாகப் பெறலாம். மேலும், லாகின் இல்லாமலேயே இலவச **Live Mainboard & SME IPO GMP சார்ட்**, **Lot Size அட்டவணை**, மற்றும் நேரடி **NSE Subscription (QIB/NII/Retail)** விவரங்களையும் பார்க்கலாம்.
- **हिन्दी / Hinglish (Hindi):** Bina broker login password, API key, PAN ya CDSL/NSDL CAS PDF ke apne Zerodha Kite, Groww, Flattrade, Angel One, Upstox aur Dhan holdings (aur family demat accounts) ko ek jagah jodein. Browser-local Excel/CSV ya 20 tak holdings screenshots upload karein, combined **9-timeframe Candlestick Chart (Value ₹ & P&L)** dekhein, aur phone lock hone par bhi har 15 minute market hours mein free `ntfy.sh` push ya Telegram price/P&L alerts paayein. Saath hi bina login ke free **Live Mainboard & SME IPO GMP chart**, **lot size table**, aur live **NSE subscription** bhi track karein.

---

## Companion Docs, Live Guides & Language Editions

### Deep-Dive Docs (in this Repository)
- [How to Merge Multi-Broker Holdings & Calculate True Weighted-Average Buy Price](docs/merge-multi-broker-average-price.md)
- [Combined Multi-Broker Portfolio Candlestick Charts in India (1m–1M)](docs/portfolio-candlestick-chart-india.md)
- [Free Direct-Chart Stock Price & Portfolio P&L Alerts in India](docs/free-stock-price-alerts-india.md)

### Live Interactive Guides on HoldingsView
- [All 9 Guides & Tools Hub](https://holdingsview.pages.dev/guides/)
- [Combine Two Brokers Without PAN, Account Aggregator, or Google Sheets (HoldingsView vs Groww Stocks Track vs INDmoney vs MProfit vs Google Sheets)](https://holdingsview.pages.dev/guides/combine-two-brokers-without-pan-account-aggregator-or-google-sheets)
- [Live Candlestick Chart Stock Average Down Simulator Guide](https://holdingsview.pages.dev/guides/live-chart-stock-average-down-simulator)
- [Free NSE Stock Price Alert App for Android (15-Min Market-Hours Locked-Screen Push Alerts)](https://holdingsview.pages.dev/guides/free-nse-stock-price-alerts-android)
- [Free Stock Average & Multi-Broker Average Down Calculator (India)](https://holdingsview.pages.dev/guides/stock-average-calculator)
- [Merge Zerodha, Groww & Dhan Holdings](https://holdingsview.pages.dev/guides/merge-zerodha-groww-holdings)
- [Combined Multi-Broker Candlestick Chart & Alerts](https://holdingsview.pages.dev/guides/holdings-candlestick-chart)
- [Gold ETF, Silver ETF, Stock & Mutual Fund Merged Tracker](https://holdingsview.pages.dev/guides/gold-etf-stocks-mutual-funds-tracker)
- [Family Demat Portfolio Tracker](https://holdingsview.pages.dev/guides/family-demat-portfolio-tracker)
- [Track Holdings Without Broker Login, API Keys or CDSL CAS PDF](https://holdingsview.pages.dev/guides/track-holdings-without-broker-login)
- **Read the Launch Article:** [HoldingsView on Dev.to — Multi-Broker Merging & Live Candlestick Chart Average Down](https://dev.to/vinoth_singa_43baaad9a1f3/holdingsview-combine-zerodha-groww-family-demat-holdings-live-candlestick-chart-average-down-3n59)

### 9 Language Editions
- **English:** [https://holdingsview.pages.dev/](https://holdingsview.pages.dev/) ([About](https://holdingsview.pages.dev/about))
- **हिन्दी (Hindi):** [https://holdingsview.pages.dev/about/hi](https://holdingsview.pages.dev/about/hi)
- **தமிழ் (Tamil):** [https://holdingsview.pages.dev/about/ta](https://holdingsview.pages.dev/about/ta)
- **తెలుగు (Telugu):** [https://holdingsview.pages.dev/about/te](https://holdingsview.pages.dev/about/te)
- **ಕನ್ನಡ (Kannada):** [https://holdingsview.pages.dev/about/kn](https://holdingsview.pages.dev/about/kn)
- **മലയാളം (Malayalam):** [https://holdingsview.pages.dev/about/ml](https://holdingsview.pages.dev/about/ml)
- **मराठी (Marathi):** [https://holdingsview.pages.dev/about/mr](https://holdingsview.pages.dev/about/mr)
- **ગુજરાતી (Gujarati):** [https://holdingsview.pages.dev/about/gu](https://holdingsview.pages.dev/about/gu)
- **বাংলা (Bengali):** [https://holdingsview.pages.dev/about/bn](https://holdingsview.pages.dev/about/bn)

---

## Disclaimer

> **Non-SEBI Disclaimer:** HoldingsView is strictly a read-only personal portfolio tracking, visualization, and alert tool provided for informational and reference purposes only. It is **not** a SEBI-registered investment advisor, research analyst, broker, or trading platform, and nothing displayed constitutes investment, financial, tax, or legal advice. Always verify holdings, average prices, and market quotes against official broker statements and exchange records before making financial decisions. IPO Grey Market Premium (GMP) data is unofficial, unregulated, and shown strictly for educational and informational reference only — it is not investment advice or a listing-price guarantee.
