# OKX Exchange API Complete Guide: How to Use It for Automated Crypto Trading

If you've ever stared at a chart at 2am trying to catch a breakout, wondering how the hell other traders seem to catch every move perfectly — there's a good chance they're not actually awake. They're running bots. And those bots are talking to an exchange API.

The **OKX exchange API** is what makes that possible. It's the programmatic backbone that lets developers, quant traders, and algo enthusiasts interact with one of the world's largest crypto exchanges without touching a mouse. Place orders, pull market data, manage positions, run strategies — all from code.

This guide covers everything you need to know about the OKX API: what it does, how to get started, what the fees look like, and why using invitation code **CASH20** when you sign up is actually worth your time (20% fee rebate — more on that below).

---

## What Is the OKX Exchange API, and Who Actually Uses It?

The OKX API is a set of endpoints that lets you communicate with OKX's trading infrastructure programmatically. Instead of logging into the UI and clicking "buy," your code sends an HTTP request or maintains a WebSocket connection and the exchange responds in milliseconds.

The REST API lets you interact with OKX through standard HTTP requests — it's well-suited for account management, placing orders, and accessing historical data. WebSockets, on the other hand, provide real-time data feeds through persistent connections, which is the better choice for live market data and order updates.

Who uses this? A few types:

- **Algorithmic traders** building systematic strategies that execute based on quantitative signals
- **Bot developers** running grid bots, DCA bots, or arbitrage bots across multiple pairs
- **Institutional desks** accessing deep liquidity and block trading at scale
- **Developers** building crypto apps, portfolio trackers, or custom dashboards on top of OKX data

OKX is a perfect match for algorithmic traders. It offers everything they need: API access, low fees, trading bots, high-speed and frequency trading capabilities, and even an API sandbox environment for testing. Its API call rates and limits are competitive with other top exchanges, varying by endpoint and account type.

👉 [Get started with OKX + 20% fee rebate](https://okx.com/join/CASH20)

---

## OKX API V5: The Current Standard

OKX currently runs on **API V5**, which was a significant overhaul from earlier versions. The key upgrade was unification.

Unlike API v3, the endpoints in API v5 — such as placing orders and retrieving positions — are unified across products. For example, when placing an order, you only need to invoke a single URL and specify the product type in the request body. The same request and response data models are used across all instrument types, which means you no longer need to model each product API separately.

This is a big deal in practice. If you're building a strategy that trades both spot and futures, you don't need completely separate codebases for each — the same logic applies.

### Two Main Connection Types

**REST API** — The classic request-response model. You send a request, you get a response. Great for:
- Placing and canceling orders
- Checking account balances
- Pulling historical candlestick data
- Managing API keys and subaccounts

**WebSocket API** — A persistent two-way connection. You subscribe to channels and data streams in, continuously. Ideal for:
- Live order book updates
- Real-time trade data
- Account state changes (fills, position updates)
- Order status updates as they happen

Public channels don't require authentication and provide market data to anyone. Private channels require API keys and give you real-time updates on your account and orders.

---

## What Can the OKX API Actually Do?

The scope is broad. Here's a breakdown of the major capability areas:

### Trading API
- **Order book trading**: Spot, margin, perpetual swaps, expiry futures, options
- **Block trading**: Large OTC-style trades via the RFQ (Request-for-Quote) system
- **Spread trading**: Nitro Spreads for futures calendar spreads
- **Grid trading**: Programmatically run grid bot strategies
- **Copy trading**: Follow and replicate lead traders via API

### Data API
- **Market data**: Tickers, order books, recent trades, candlesticks
- **Public data**: Instrument listings, funding rates, delivery history, mark prices
- **Trading statistics**: Open interest, long/short ratios, taker buy/sell volume

### Account & Services
- **Account management**: Balances, positions, margin modes
- **Sub-account management**: Create and manage up to 1,000 sub-accounts
- **Earn products**: Access Simple Earn and On-chain Earn programmatically
- **Withdrawal and funding**: Move assets across wallets

Just about everything you can do on OKX manually can be done via the API — checking prices, trading spot, futures, and options, setting up advanced orders like stop-loss or trailing stop, managing accounts, and running grid bots.

---

## How to Set Up Your OKX API Key

Getting your API key is straightforward, but there are a few things worth paying attention to.

### Step 1: Create or log in to your OKX account

If you don't have an account yet, sign up using the link below with invitation code **CASH20** to get a **20% fee rebate on all trades** — including API trades. This rebate compounds meaningfully if you're doing any significant volume.

👉 [Sign up for OKX with code CASH20 (20% rebate)](https://okx.com/join/CASH20)

### Step 2: Enable Two-Factor Authentication

Before generating API keys, enable 2FA. Use an authenticator app (Google Authenticator, Authy) rather than SMS — OKX recommends this, and so does everyone who's ever had a SIM-swap incident.

### Step 3: Generate Your API Key

In your account settings, navigate to **API Management** and click **Create V5 API Key**. You'll configure three things:

- **API Key**: Your public identifier
- **Secret Key**: Used to sign requests — keep this absolutely private
- **Passphrase**: A user-defined password added as an extra authentication layer

All private endpoints require three authentication parameters — the API key, the secret key, and the passphrase — which together verify your identity for every request.

### Step 4: Set Permissions Carefully

OKX lets you granularly control what an API key can do: read-only, trading, withdrawal, etc. Only enable what your application actually needs. A market data bot doesn't need withdrawal permissions.

### Step 5: Test in the Sandbox

OKX offers an API sandbox environment for testing, which lets you run your code against simulated market conditions without risking real funds. Use it. Seriously. Even if you're an experienced dev, there are edge cases in any exchange API.

---

## OKX API Fee Structure and VIP Tiers

Here's something most guides gloss over: fees matter more for API traders than for manual traders. If you're running a high-frequency strategy or doing significant monthly volume, the difference between Regular and VIP tier pricing is real money.

### Base Trading Fees (Regular Tier)

OKX applies maker and taker fees of 0.08% and 0.10% on spot trades, and 0.02% and 0.05% on futures at the base level.

These are already competitive compared to the industry. But it gets better.

### VIP Tier System

OKX has a tiered fee system favoring larger traders, with regular spot fees starting at 0.08% maker / 0.10% taker for retail. VIP 1 kicks in at a relatively attainable ≥ $5 million monthly volume or $100k asset balance, with fees dropping to around 0.045% maker / 0.050% taker at that level. Higher tiers can reduce spot maker fees to 0.02% or lower.

| Fee Tier | Spot Maker | Spot Taker | Futures Maker | Futures Taker | How to Qualify |
|----------|------------|------------|---------------|---------------|----------------|
| Regular | 0.08% | 0.10% | 0.02% | 0.05% | Default for all users |
| VIP 1 | ~0.045% | ~0.050% | Lower | Lower | ≥$5M 30d volume or $100K assets |
| VIP 2–4 | Decreasing | Decreasing | Decreasing | Decreasing | Increasing volume/asset thresholds |
| VIP 5–9 | Approaching 0% | Near 0% | Near 0% | Minimal | Institutional-level activity |

*Note: OKX updated its global fee framework in November 2025, expanding to 9 VIP tiers and streamlining spot market pairs into three groups. Always check the official fee schedule for the latest numbers.*

The November 2025 update lowered qualification requirements for VIP entry, meaning active traders can reach preferential rates more easily than before.

### The CASH20 Rebate Advantage

On top of the standard tier discounts, signing up with invitation code **CASH20** gives you a **20% fee rebate** across trades. This stacks on top of your tier-based fee rate — so if you're already at VIP 2 and getting reduced fees, you're paying even less.

For algo traders doing steady monthly volume, this is a meaningful cost reduction over time.

👉 [Join OKX and claim your 20% rebate](https://okx.com/join/CASH20)

---

## Available SDKs and Libraries

You don't have to write raw HTTP requests. OKX and the community have built out solid SDK support across multiple languages.

**Official Python SDK:**
The official python-okx library from OKX implements all REST API endpoints and includes private and public WebSocket implementation, testnet support, WebSocket handling with reconnection and multiplexed connections.

python
from okx import Account

account = Account.AccountAPI(
    api_key="your-api-key",
    api_secret_key="your-api-secret",
    passphrase="your-passphrase",
    flag="1",  # 1 = demo, 0 = live
    debug=False
)


**Python community SDK (okx-sdk):**
The okx-sdk package on PyPI provides a well-organized, easy-to-use OKX Exchange REST and WebSocket API SDK for Python, with implementation of all REST API endpoints.

**Node.js:**
The `okx-api` package provides TypeScript support and maps every endpoint to individual class methods, making it easy to find the right call without digging through documentation.

**R:**
For quants who prefer R, the `okxAPI` package on CRAN wraps both REST and WebSocket APIs.

**CCXT (multi-exchange):**
The CCXT library is particularly useful as it provides a unified interface for multiple exchanges, making it easier to build multi-exchange applications. If you're building something that needs to run across Binance, OKX, and Bybit simultaneously, CCXT abstracts the differences.

---

## Rate Limits: What to Watch Out For

Rate limits are the wall every API developer eventually runs into. OKX's limits vary by endpoint and account type, but here are the key things to know:

At the sub-account level, OKX allows a maximum of 1,000 order requests per 2 seconds. Only new order requests and amendment order requests count toward this limit. Each order within a batch request counts individually. Error code 50061 is returned when the sub-account rate limit is exceeded.

A few practical notes:

- **Public endpoints** (market data) are rate-limited by IP address
- **Private endpoints** (trading, account) are rate-limited by User ID
- Rate limits are **shared between REST and WebSocket** for trading-related actions
- Sub-accounts have their own User IDs and their own rate limits — useful for strategies that need more throughput

If you require a higher request rate than the standard limit allows, you can set up different sub-accounts to batch request rate limits. This is the recommended approach for throttling or spacing out requests to maximize throughput and avoid disconnections.

For VIP 5 and above, higher sub-account rate limits are available as an incentive for more efficient trading, based on the trade fill ratio calculated from the past 7 days of transaction data.

---

## OKX Agent Trade Kit: The AI-Native Trading Layer

One genuinely interesting development from OKX is the **Agent Trade Kit** — a way to connect AI assistants directly to your OKX account and execute trades using natural language.

OKX Agent Trade Kit connects AI assistants directly to your OKX account. Instead of switching between your AI and the exchange, you describe what you want and the AI executes it. It runs as a local process on your machine, and API keys never leave your device. It's fully open source under the MIT license.

This opens up a class of use cases that weren't really accessible before — conversational trading assistants, AI agents that monitor conditions and execute based on natural language instructions, or integrations with broader AI workflows.

Whether that's useful or terrifying probably depends on your risk tolerance.

---

## Who Should Use the OKX Exchange API?

Not everyone needs programmatic access to an exchange. Let's be honest about the use cases:

**You probably want the API if:**
- You're running a trading bot or systematic strategy
- You need to manage positions 24/7 without manual intervention
- You're building a crypto app or dashboard
- You're pulling market data for research or backtesting
- You're an institution managing multiple accounts at scale

**You probably don't need it if:**
- You're doing occasional manual trades
- You're a buy-and-hold investor
- The idea of debugging API authentication at midnight sounds like a nightmare

For the second group, OKX's standard platform — with its trading bots, copy trading, and Earn products — covers most of what you'd actually need.

---

## Practical Tips for Getting Started

A few things that'll save you time:

1. **Start with the sandbox.** It's there for a reason. Even if your logic looks right, exchange APIs have quirks.

2. **Use WebSockets for execution, REST for setup.** WebSocket orders are lower latency and more reliable in practice for time-sensitive strategies.

3. **Don't hardcode credentials.** Use environment variables or a secrets manager. API keys in GitHub repos is a tale as old as crypto.

4. **Monitor your rate limit usage actively.** Build in backoff logic early — retrofitting it after hitting limits is painful.

5. **Use sub-accounts for separate strategies.** Keeps P&L tracking clean and rate limits independent.

6. **Grab the CASH20 rebate.** If you're going to trade via API, lowering your per-trade cost is one of the easiest wins available.

👉 [Create your OKX account with 20% fee rebate](https://okx.com/join/CASH20)

---

## Final Thoughts

The OKX exchange API is genuinely one of the more capable offerings in the crypto space right now. It's comprehensive, well-documented, has solid SDK support across multiple languages, and the V5 unification makes building cross-product strategies cleaner than most competitors allow.

The fee structure is competitive at baseline and improves meaningfully as volume scales. For new accounts, using code **CASH20** to lock in a 20% rebate from the start is a no-brainer — it's free money off every trade your bot executes.

Whether you're building your first strategy or migrating a production system, OKX's API infrastructure can handle it. The documentation is at `okx.com/docs-v5/en` — go poke around. The best way to understand an exchange's API is to start sending requests.

👉 [Sign up for OKX and start trading with 20% fee rebate (code: CASH20)](https://okx.com/join/CASH20)


---

# OKX Exchange API Complete Guide: How to Use It for Automated Crypto Trading

If you've ever stared at a chart at 2am trying to catch a breakout, wondering how the hell other traders seem to nail every move perfectly — there's a good chance they're not actually awake. They're running bots. And those bots are talking to an exchange API.

The **OKX exchange API** is what makes that possible. It's the programmatic backbone that lets developers, quant traders, and algo enthusiasts interact with one of the world's largest crypto exchanges without touching a mouse.

---

Here's the full article in Markdown, ready to publish:

---

# OKX Exchange API Complete Guide: How to Use It for Automated Crypto Trading

If you've ever stared at a chart at 2am trying to catch a breakout, wondering how the hell other traders seem to nail every move perfectly — there's a decent chance they're not actually awake. They're running bots. And those bots are talking to an exchange API.

The **OKX exchange API** is what makes that possible. It's the programmatic backbone that lets developers, quant traders, and algo enthusiasts interact with one of the world's largest crypto exchanges without touching a mouse. Place orders, pull market data, manage positions, run strategies — all from code.

This guide covers everything you need to know: what the OKX API does, how to get started, what the fees look like across tiers, and why using invitation code **CASH20** when you sign up is worth your attention (20% fee rebate — more on that shortly).

---

## What Is the OKX Exchange API, and Who Actually Uses It?

The OKX API is a set of endpoints that lets you communicate with OKX's trading infrastructure programmatically. Instead of logging into the UI and clicking "buy," your code sends an HTTP request or maintains a WebSocket connection, and the exchange responds in milliseconds.

The REST API lets you interact with OKX through HTTP requests — it's ideal for account management, placing orders, and accessing historical data. WebSockets provide real-time data feeds through persistent connections, which makes them better for live market data and order updates.

A few types of people tend to reach for the OKX exchange API:

- **Algorithmic traders** building systematic strategies that execute based on quantitative signals
- **Bot developers** running grid bots, DCA bots, or arbitrage bots across multiple pairs
- **Institutional desks** accessing deep liquidity and block trading at scale
- **Developers** building crypto apps, portfolio trackers, or dashboards on top of OKX data

OKX is a strong match for algorithmic traders — it offers everything they need: API access, low fees, trading bots, high-speed and frequency trading capabilities, and an API sandbox environment for testing.

👉 [Get started with OKX + 20% fee rebate (code: CASH20)](https://okx.com/join/CASH20)

---

## OKX API V5: What Changed and Why It Matters

OKX currently runs on **API V5**, which was a significant overhaul from earlier versions. The headline improvement is unification.

Unlike API v3, the endpoints in API v5 — such as placing orders and retrieving positions — are unified across products. The same request and response data models are used across all instrument types, which means you no longer need to model each product API separately. In API v5, camelCase is used in field names with abbreviations to save bandwidth and memory consumption.

If you're building a strategy that trades both spot and perpetual swaps, you don't need completely separate codebases — the same logic applies across product types. That's a meaningful quality-of-life improvement in practice.

### REST vs. WebSocket: Picking the Right Tool

**REST API** — Request-response. You send a request, you get a response. Best for placing/canceling orders, checking balances, pulling historical data, and managing API keys.

**WebSocket API** — Persistent two-way connection. Data streams in continuously after you subscribe. Best for live order book updates, real-time trade data, and account state changes.

Public channels don't require authentication and provide market data to anyone. Private channels require API keys and give you real-time updates on your account and orders.

A practical rule of thumb: use REST for setup and configuration, use WebSocket for execution and live monitoring.

---

## What the OKX API Can Actually Do

The scope here is broad. Here's how OKX organizes it:

**Trading API** covers order book trading across all product types (spot, margin, perpetuals, expiry futures, options), block trading via the RFQ system, spread trading through Nitro Spreads, grid trading, and copy trading.

**Data API** covers market data (tickers, order books, candlesticks, recent trades), public data (instrument listings, funding rates, mark prices, open interest), and trading statistics (long/short ratios, taker buy/sell volume).

**Account & Services** covers balance and position management, sub-account creation and management, Earn product access, and asset movement between wallets.

Just about everything you can do manually on OKX can be done via API — checking prices, trading spot, futures, and options, setting up advanced orders like stop-loss or trailing stop, managing your account, and running grid bots.

---

## How to Set Up Your OKX API Key (Step by Step)

### Step 1: Create Your OKX Account

If you don't have an account, register using invitation code **CASH20** to lock in a **20% rebate on trading fees** from day one — including all API-generated trades. The link below applies the code automatically.

👉 [Sign up for OKX with 20% fee rebate](https://okx.com/join/CASH20)

### Step 2: Enable Two-Factor Authentication

Before generating keys, enable 2FA. Use an authenticator app (Google Authenticator or Authy) rather than SMS. OKX recommends this, and for good reason — SMS-based 2FA has a track record of being exploited.

### Step 3: Generate Your API Key

Go to account settings → API Management → **Create V5 API Key**. You'll configure three credentials:

- **API Key**: Your public identifier
- **Secret Key**: Used to sign requests — never share this
- **Passphrase**: A user-set password that adds an extra authentication layer

All private endpoints require these three authentication parameters to verify your identity for each request.

### Step 4: Set Permissions Granularly

OKX lets you scope what each key can do: read-only market data, trading, withdrawal access, etc. Only enable what your application actually needs. A data scraping bot doesn't need withdrawal permissions. Principle of least privilege applies here like everywhere else in security.

### Step 5: Test in the Sandbox First

OKX provides an API sandbox environment that lets you run code against simulated market conditions without risking real funds. Use it before you go live — edge cases in exchange APIs are real, and the sandbox will surface them cheaply.

---

## OKX Trading Fees and VIP Tiers: What API Traders Need to Know

Fees matter more for algo traders than for manual traders. If you're running strategies with any meaningful monthly volume, the difference between fee tiers is real money.

### Base Fee Rates (Regular Tier)

OKX applies maker and taker fees of 0.08% and 0.10% on spot trades, and 0.02% and 0.05% on futures at the regular tier. These are already competitive against most major exchanges.

### VIP Tier System

OKX's VIP 1 kicks in at a relatively attainable threshold of ≥$5 million monthly volume or $100K asset balance, with fees dropping to around 0.045% maker / 0.050% taker. At advanced levels, spot maker fees can approach 0.02% or lower.

| Tier | Spot Maker | Spot Taker | Futures Maker | Futures Taker | Qualification |
|------|-----------|-----------|--------------|--------------|--------------|
| Regular | 0.08% | 0.10% | 0.02% | 0.05% | Default |
| VIP 1 | ~0.045% | ~0.050% | Lower | Lower | ≥$5M 30d vol or $100K assets |
| VIP 2–4 | Progressively lower | Progressively lower | Progressively lower | Progressively lower | Scaling thresholds |
| VIP 5–9 | Near 0% | Minimal | Near 0% | Minimal | Institutional-level |

OKX updated its global fee framework in November 2025, expanding from 8 to 9 VIP tiers and lowering qualification requirements for entry, making the VIP ecosystem more accessible than before.

### CASH20: The 20% Rebate on Top of Your Tier Rate

Signing up with invitation code **CASH20** gives you a 20% rebate on fees. This applies on top of your standard tier rate — meaning even as your trading volume grows and your tier improves, the rebate continues to compound your savings.

For a bot doing $500K/month in volume at regular tier taker fees (0.10%), that's $500/month in fees. A 20% rebate is $100/month back, essentially free, just from using the right referral code at signup.

👉 [Join OKX with code CASH20 and save 20% on fees](https://okx.com/join/CASH20)

---

## SDKs and Libraries: You Don't Have to Write Raw HTTP

Good news: you don't need to build authentication from scratch. OKX and the developer community have produced solid SDKs across several languages.

**Official Python SDK (`python-okx`):** Implements all REST API endpoints with private and public WebSocket support, testnet support, and WebSocket handling with reconnection and multiplexed connections.

python
from okx import Account

account = Account.AccountAPI(
    api_key="your-key",
    api_secret_key="your-secret",
    passphrase="your-passphrase",
    flag="1",  # 1 = demo trading, 0 = live
    debug=False
)


**Community Python SDK (`okx-sdk` on PyPI):** A well-organized, easy-to-use OKX Exchange REST and WebSocket API SDK with implementation of all REST API endpoints.

**Node.js (`okx-api`):** Full TypeScript support with every endpoint mapped to individual class methods — easy to navigate without keeping the docs open.

**CCXT (multi-exchange):** CCXT provides a unified interface for multiple exchanges, making it easier to build applications that need to run across Binance, OKX, and other platforms simultaneously.

**R (`okxAPI` on CRAN):** An unofficial but functional wrapper covering both REST and WebSocket for R users who prefer it for quantitative work.

---

## Rate Limits: The Wall You'll Eventually Hit

Every exchange API has rate limits. Here's what matters for OKX:

At the sub-account level, OKX allows a maximum of 1,000 order requests per 2 seconds. Only new order requests and amendment order requests count toward this limit. For batch order requests with multiple orders, each order counts individually. Error code 50061 is returned when the sub-account rate limit is exceeded.

Key things to understand: public endpoints are rate-limited by IP address, private endpoints by User ID. And rate limits are shared between REST and WebSocket for trading-related actions — you can't bypass REST limits by switching to WebSocket.

If you need a higher request rate, you can set up different sub-accounts to batch request rate limits. This is the recommended approach for throttling and spacing out requests to maximize each account's rate limit and avoid disconnections.

Sub-accounts are underused by most traders. Each one has its own User ID and its own rate limit pool, which means separate strategies can run full throttle without interfering with each other.

---

## Agent Trade Kit: OKX's AI-Native Trading Layer

A newer development worth knowing about is OKX's **Agent Trade Kit**, which connects AI assistants directly to your trading account.

OKX Agent Trade Kit lets your AI agent trade spot, futures, options, and more using natural language. It runs as a local process on your machine with your API keys never leaving your device, and it's fully open source under the MIT license.

The practical use cases range from conversational position monitoring ("what's my current BTC exposure?") to AI agents that watch for conditions and execute trades based on instructions you define. Whether you find this exciting or concerning probably correlates with how much you trust LLMs with your portfolio.

---

## Practical Tips Before You Go Live

A few things that'll save you debugging time:

**Use the sandbox until your logic is solid.** The sandbox exists to catch edge cases cheaply. Skipping it is how bugs turn into losses.

**Build backoff and retry logic early.** Rate limit errors are inevitable. Having graceful handling from the start beats retrofitting it when you're already under pressure.

**Scope your API key permissions tightly.** If a key gets compromised, you want to limit what it can do. Read-only keys for monitoring, trading keys for execution, withdrawal keys stored separately and touched rarely.

**Use sub-accounts for separate strategies.** Clean P&L separation, independent rate limits, and easier debugging when something goes wrong.

**Don't hardcode credentials.** Environment variables or a secrets manager. API keys in version control is a classic mistake.

**Claim the CASH20 rebate at signup.** It's 20% off every trade your bot runs. There's no reason not to.

👉 [Create your OKX account with 20% rebate applied](https://okx.com/join/CASH20)

---

## Is OKX API Right for You?

To be direct: not everyone needs programmatic exchange access. OKX is a complicated platform best suited for experienced traders. It offers advanced financial services built on blockchain technology, which can be overwhelming for new investors.

**The API makes sense if:** you're running automated strategies, building trading tools, need 24/7 execution without manual intervention, or are pulling data for research and backtesting.

**The standard platform is probably enough if:** you're doing occasional manual trades, you're a buy-and-hold investor, or you'd rather use OKX's built-in trading bots (which don't require API setup) for automation.

For the API path, the documentation is comprehensive, the SDKs are solid, and the exchange provides comprehensive API documentation with code samples in Python, JavaScript, and C++.

---

## Wrapping Up

The OKX exchange API is one of the more capable offerings in the current crypto landscape. V5's unified endpoint structure, broad product coverage, WebSocket support, sandbox environment, and multi-language SDK ecosystem make it a solid foundation for anything from a simple market data feed to a full institutional-grade algorithmic trading operation.

The fee structure is competitive at baseline and improves meaningfully as your volume scales. Using invitation code **CASH20** at registration locks in a 20% fee rebate — a straightforward way to reduce per-trade costs for the life of your account.

The docs are at `okx.com/docs-v5/en`. The best way to understand any API is to start sending requests and see what comes back.

👉 [Sign up for OKX and get your 20% fee rebate with code CASH20](https://okx.com/join/CASH20)
