# Agent Instructions

## Alpaca Paper API

- Use the Alpaca paper trading base URL: `https://paper-api.alpaca.markets/v2`.
- Read credentials from environment variables:
  - `ALPACA_API`
  - `ALPACA_API_SECRET`
- Do not print, commit, or log credential values.
- Validate access with a low-impact account request before running trading workflows:

```sh
curl -sS \
  -H "APCA-API-KEY-ID: ${ALPACA_API}" \
  -H "APCA-API-SECRET-KEY: ${ALPACA_API_SECRET}" \
  -H "Accept: application/json" \
  "https://paper-api.alpaca.markets/v2/account"
```

Expected success is an HTTP `200` response from Alpaca. Treat authentication failures or non-`200` responses as blockers before using other Alpaca endpoints.
