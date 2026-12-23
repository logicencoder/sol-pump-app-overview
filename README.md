# Solana Pump Trading Desk

![Solana Pump Trading Desk, Charts: watchlist of 64 tokens, candle chart of the selected token, coin table and gains since each token was added (lab copy, invented data)](assets/solana-pump-trading-desk-charts.png)

> **About the screenshots:** they come from a lab copy with invented tokens, a stand-in trading engine and mock swaps, because the real wallet and watchlist are private. The interface is the real one.

A token signal is easier to judge when the chart, the watchlist and the proposed trade sit on one screen. The Solana Pump Trading Desk is a self-hosted web app that watches new pump.fun tokens announced in Telegram channels, tracks them on a watchlist with charts, measures how they performed afterwards and prepares swaps through Jupiter or pump.fun. A swap is never sent without a quote, a simulation and a typed confirmation. It is built for one operator who trades small amounts and wants every step visible.

## Tech stack

| Layer | Technologies |
|---|---|
| Application | Python with FastAPI, JSON files for the watchlist, signals and trade log |
| Trading engine | Node.js engine for quotes, simulation and swaps, with Jupiter aggregator and pump.fun routes |
| Data | DexScreener prices and pair trades, Telegram channels read through a feeder and a public-channel poller |
| Interface | JavaScript with Lightweight Charts, an OHLC candle chart and a resizable layout |

## Charts

The Charts tab has three panes. Watchlist lists the tracked tokens, up to 100 of them, and selecting one sets the context for the whole desk. Chart draws the selected token's price as OHLC candles with a coin table beside it. Activity shows pair trades for the token, refreshed about every five seconds, and the swaps made from this app. A right rail switches between All coins, Trades and Signals.

## Tracker

Tracker analyses every coin on the watchlist: key figures, a bar chart and filters over the whole collection. It records how each token behaved after it was added, including the move since it was added, the drop from its observed peak and the recovery from its observed low, together with median performance and the share of severe dumps. It answers whether the kind of signals you follow tend to hold their price.

![Tracker with median, average and win rate over 64 tokens and a bar for each token since it was added (lab copy, invented data)](assets/solana-pump-trading-desk-tracker.png)

## Trade

Trade combines a Pump Catcher strip, a manual swap ticket and a blotter. The ticket works in three steps: get a quote, simulate the transaction, then confirm by typing SWAP. Amounts come from presets from 0.01 SOL up to all of the balance, and the priority fee from low to very high. The route is either the Jupiter aggregator or pump.fun directly. Live swaps are off until the operator enables them, and the safety limits default to 0.1 SOL per swap, 15 percent price impact and a 0.02 SOL reserve left in the wallet.

![Trade with the Pump Catcher strip, a quoted and simulated swap ticket in mock mode and the blotter (lab copy, invented data)](assets/solana-pump-trading-desk-trade.png)

## Pump Catcher

Pump Catcher is the sniper mode. When armed, the feeder listens to the single channel chosen for it, and every new token signal from that channel triggers a buy with the chosen amount, fee and route preset instead of being added to the watchlist; the price is then watched. A dump guard sells automatically when the price falls by a set percentage from its peak, or from the entry price if no peak has been seen. Arming is a separate switch, and a mock swap mode, which is on by default, runs the whole flow without spending anything.

## Telegram signals

The Telegram tab shows the Telegram feeder status and a signal scanner. A parser extracts new pump.fun token addresses from channel messages, and a supported signal can add the token to the watchlist automatically. A developer inject tool, kept apart from real signals, lets the operator test the flow with a fake message.

![Telegram tab with the feeder status and a scanner of 50 received token signals (lab copy, invented data)](assets/solana-pump-trading-desk-telegram-signals.png)

## Ops and Settings

Ops is read-only: runtime health, the engine, the safety limits in force and deployment hints. Settings choose the channels, polling intervals and Telegram preferences and save automatically without editing environment files. The layout of the desk can be resized and is remembered.

---

Private code: [sol-pump-app](https://github.com/logicencoder/sol-pump-app)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
