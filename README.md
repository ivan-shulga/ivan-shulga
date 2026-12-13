## Hi there 👋

I'm a software engineer with **9 years of commercial experience** in enterprise development. In my spare time I build side projects and experiment with AI tools.

### 💼 Day job: enterprise development

Full-time enterprise development is where I spend most of my working day. That work is under NDA, so you won't find it here.

### 🔒 Side project: funding-rate arbitrage platform · [fomofunds.xyz](https://fomofunds.xyz/)

Started in early 2026. An end-to-end platform for delta-neutral funding-rate arbitrage across 28 perpetual DEXes, from market data ingestion and quantitative research to automated execution. The repositories are private, so the code is closed.

- **Backend.** Market data pipeline that continuously ingests funding rates, prices and order-book depth from every venue in parallel and normalizes them into a unified time-series model. On top of it runs a quantitative research layer that backtests trading strategies on production data, with parameter sweeps and risk metrics: win rate, volatility, breakeven, equity curves.<br>`Java 21` `Spring Boot` `PostgreSQL` `Flyway` `Docker`
- **Web app.** Analytics terminal with live cross-venue spread ranking, historical pair analytics and one-click hand-off of trades to the execution engine.<br>`React` `TypeScript` `Vite` `Tailwind CSS`
- **Execution engine** (since autumn 2026). Automated execution of delta-neutral positions across all supported venues, each one a long and a short on two different exchanges. Order-book-aware order slicing, instant hedging of every maker fill with a taker order, and spread and slippage control. Runs locally, so API keys never leave the machine.<br>`Python` `Swift (macOS app)`

### 🧪 Experiment: X content pipeline

A sandbox for learning AI image generation tools (Retro Diffusion, Nano Banana, Midjourney) and the X API. Scheduled Claude Code agents draft posts and build a consistent pixel-art brand, while I study how the X algorithm works and what actually drives reach.

`Python` `Claude Code` `X API`

### ⚡ Quick facts

- 🌱 I'm currently learning AI image generation and how the X algorithm decides what gets reach
- 💬 Ask me about funding-rate arbitrage, building trading tools, Spring Boot backends and React dashboards
