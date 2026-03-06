# Trading Monitor v2.9

A real-time cryptocurrency trading signal monitor for Binance Spot market using the MA Reclaim Strategy.

## What's New in v2.9

- **Trend Filter**: Signal only triggers if at least 10 of the past 20 candles were completely above the 50MA
- **Improved Signal Quality**: Filters out false signals in downtrending or choppy markets
- **Candles Above MA Count**: Displays how many recent candles were above MA

## Features

- **MA Reclaim Strategy**: Detects when price LOW dips below 50 EMA and CLOSE reclaims above
- **Multi-Timeframe Support**: 1m, 5m, 15m, 30m, 1h, 4h, 1d, 1w
- **Configurable Settings**: Scan mode, coin count, MA type/period, R:R ratio
- **Telegram Alerts**: User-specific local storage for credentials
- **ATR-based Stop Loss**: Dynamic risk management
- **Top Gainers Scanner**: Scan top gainers or all coins on Binance
- **Trend Confirmation**: Requires bullish momentum before signaling

## Strategy Rules

A valid signal requires:
1. Current candle LOW dips below 50 MA
2. Current candle CLOSE reclaims above 50 MA
3. **At least 10 of the past 20 candles were completely above 50 MA** (trend filter)

This trend filter ensures we only take signals when the asset is in a bullish trend, reducing false signals.

## Deploy to Vercel (Free Tier)

1. Push this folder to a GitHub repository
2. Go to [vercel.com](https://vercel.com) and import the repository
3. Vercel will auto-detect Next.js and configure the build
4. Click **Deploy**

## Deploy to Railway (Recommended - Free with Europe Region)

1. Go to [railway.app](https://railway.app)
2. Sign up with GitHub
3. Click **New Project** → **Deploy from GitHub repo**
4. Select your repository
5. Go to **Settings** → **Region** → Select **Europe**
6. Click **Deploy**

## Deploy to Render (Free with Europe Region)

1. Go to [render.com](https://render.com)
2. Sign up with GitHub
3. Click **New** → **Web Service**
4. Connect your repository
5. Set Region to **Frankfurt**
6. Build Command: `npm install && npm run build`
7. Start Command: `npm start`
8. Click **Create Web Service**

## Local Development

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Open http://localhost:3000
```

## Environment Variables

No environment variables required. All configuration is stored in browser localStorage.

## Technical Specs

| Parameter | Value |
|-----------|-------|
| Exchange | Binance Spot |
| Default MA | 50 EMA |
| ATR Period | 14 candles |
| ATR Multiplier | 0.5 |
| Default R:R | 2:1 |
| Min Candles Above MA | 10 of 20 |
| Refresh Interval | 5-minute candle sync |

## Tech Stack

- Next.js 16 (App Router)
- React 19
- Tailwind CSS
- shadcn/ui components
- Binance REST API

## License

MIT
