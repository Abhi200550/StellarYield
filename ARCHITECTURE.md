# StellarYield

## How it works

The main client uses VITE_API_BASE_URL. Keep wallet secrets out of the browser. The client imports a type from server/ at compile time, so build with the complete checkout. Deploying contracts is a separate operation.

Start with [client/src/lib/api.ts](client/src/lib/api.ts).

## Build and verify

Use Node 24. Run these commands from the repository root.

```sh
cd client
npm ci --ignore-scripts
npm run build
```

The web output is in `client/dist/`. Use testnet only. Check the empty PnL state and the rebalance preview without signing a transaction.

The root amplify.yml builds the web client only. It does not create a backend, a database or a proxy. Keep local .env files out of Git.
