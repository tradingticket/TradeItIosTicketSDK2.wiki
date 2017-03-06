## Search Events

| Parameter | Value |
| ------------- | ---------- |
| `apiKey` | TradeIt API key |
| `symbol` | Stock Symbol |
| `symbolClass` | `EQUITY_OR_ETF`, `OPTION`, `MUTUAL_FUNDS`, `FIXED_INCOME`, `FX`, `FUTURE`, `UNKNOWN` |

##### Example
```
curl -X POST "https://ams.tradingticket.com/api/v1/users/publisher-user-id/events/search?apiKey=tradeit-test-api-key&symbol=TSLA&symbolClass=EQUITY_OR_ETF"
```

## Quote Events

| Parameter | Value |
| ------------- | ---------- |
| `apiKey` | TradeIt API key |
| `symbol` | Stock Symbol |
| `symbolClass` | `EQUITY_OR_ETF`, `OPTION`, `MUTUAL_FUNDS`, `FIXED_INCOME`, `FX`, `FUTURE`, `UNKNOWN` |

##### Example
```
curl -X POST "https://ams.tradingticket.com/api/v1/users/publisher-user-id/events/quote?apiKey=tradeit-test-api-key&symbol=TSLA&symbolClass=EQUITY_OR_ETF"
```

## Watch List Events

| Parameter | Value |
| ------------- | ---------- |
| `apiKey` | TradeIt API key |
| `symbol` | Stock Symbol |
| `symbolClass` | `EQUITY_OR_ETF`, `OPTION`, `MUTUAL_FUNDS`, `FIXED_INCOME`, `FX`, `FUTURE`, `UNKNOWN` |
| `action` | `ADD`, `REMOVE` |

##### Example
```
curl -X POST "https://ams.tradingticket.com/api/v1/users/publisher-user-id/events/watchList?apiKey=tradeit-test-api-key&symbol=TSLA&symbolClass=EQUITY_OR_ETF&action=ADD"
```

## Paper Trade Events

| Parameter | Value |
| ------------- | ---------- |
| `apiKey` | TradeIt API key |
| `symbol` | Stock Symbol |
| `symbolClass` | `EQUITY_OR_ETF`, `OPTION`, `MUTUAL_FUNDS`, `FIXED_INCOME`, `FX`, `FUTURE`, `UNKNOWN` |
| `action` | `BUY`, `SELL`, `SELL_SHORT`, `BUY_TO_COVER` |
| `quantity` | Quantity traded |

##### Example
```
curl -X POST "https://ams.tradingticket.com/api/v1/users/publisher-user-id/events/paperTrade?apiKey=tradeit-test-api-key&symbol=TSLA&symbolClass=EQUITY_OR_ETF&action=SELL"
```