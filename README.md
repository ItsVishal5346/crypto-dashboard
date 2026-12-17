# CryptoVision · Cryptocurrency dashboard

CryptoVision lets a reader move from a market overview to the price history of one asset. The dashboard brings together trending coins, categories, a paginated market table, candlestick charts and a currency converter. The package and some interface labels still use the name **CoinPulse**.

## How market data reaches the screen

```mermaid
flowchart TD
  A[Next.js App Router] --> B[Server components]
  B --> C[CoinGecko REST fetcher]
  C --> D[Market tables and historical candles]
  D --> E[Interactive coin view]
  F[Browser WebSocket hook] -.-> E
```

| Area | Responsibility |
| --- | --- |
| [Home](app/page.tsx) | React Suspense boundaries for the overview, trends and categories |
| [Markets](app/coins/page.tsx) | Server-rendered pages of ten coins ordered by market cap |
| [Coin routes](app/coins) | Asset detail pages with historical prices and conversion |
| [REST client](lib/coingecko.actions.ts) | Query encoding, Demo key header, revalidation and pool lookup |
| [WebSocket hook](hooks/useCoinGeckoWebSocket.ts) | Client subscriptions for price, trades and pool candles |
| [Chart](components/CandlestickChart.tsx) | Interactive OHLC display using Lightweight Charts |

The project uses Next.js 16, React 19 and TypeScript. Tailwind CSS and Radix UI support layout and controls. REST responses use a default 60-second revalidation interval. A live stream depends on separate WebSocket access.

## Local setup

Use a current Node.js 22 LTS installation with npm and a CoinGecko Demo API key.

```sh
git clone https://github.com/ItsVishal5346/crypto-dashboard.git
cd crypto-dashboard
npm ci
```

Copy [.env.example](.env.example) to `.env.local` in the repository root. Keep this file private. Restart the development server after changing it.

| Variable | Configuration |
| --- | --- |
| `COINGECKO_BASE_URL` | Use `https://api.coingecko.com/api/v3` for the Demo API |
| `COINGECKO_API_KEY` | Required server-side Demo key, sent as `x-cg-demo-api-key` |
| `NEXT_PUBLIC_MARKET_STREAM_RELAY` | Optional credential-free `wss://` endpoint for a CoinGecko-compatible relay |

**Streaming is optional.** The detail view uses REST prices and historical candles until a relay connects. A disconnected stream hides live trade controls. An external relay must authenticate upstream and forward the subscription protocol. This repository does not host that relay. Keep secrets server-side and rotate any key previously bundled in a public client.

```sh
npm run dev
```

Open the local URL printed by Next.js. Start with the home page, then choose **All Coins** and follow a coin to its detail page.

## Checks and troubleshooting

```sh
npm run lint
npm run build
npm start
```

Run the production server only after a successful build. Check page navigation, historical candles and a conversion with a known input. Compare a displayed candle against the corresponding API timestamp and prices.

- **Missing configuration** — The REST module throws during initialization if either server variable is absent.
- **HTTP errors** — The fetcher reports the status and API message. Check key type and endpoint for authorization errors. Reduce request frequency after a rate limit.
- **Missing trades** — Pool lookup can return an empty fallback. A coin may have REST data without an available trading pool.

## Scope

The market overview and historical views illustrate how server data feeds interactive charts. Search remains a placeholder. A future extension could host the upstream relay and add retry handling for interrupted streams.
