# CryptoCoin

Compare cryptocurrency prices, 24-hour changes, and market caps. Select a coin to see its trading volume, supply, and all-time high and low. You can install the app in supported browsers.

![CryptoCoin market list](public/assets/preview.png)

## Run locally

Use Node.js 26 and npm. Set `VITE_API_URL` in `.env.local` to a market data endpoint that returns a JSON array. Include a query string so the app can append pagination options.

```dotenv
VITE_API_URL=https://api.coingecko.com/api/v3/coins/markets?vs_currency=usd
```

```sh
npm ci
npm run dev
```

Open the address Vite prints.

[Dependabot guide](.github/DEPENDENCY_UPDATES.md)
