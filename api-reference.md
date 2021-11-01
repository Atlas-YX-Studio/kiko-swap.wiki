# meta info

- Request description: Acquire market detail information

- Request type: GET

- Signature required: No

- Request Url:https://kikoswap.com/v1/swap/api/meta

- Return value description:

| name | type | description |
| -- | -- | -- |
| visits | long | visits users |
| tokens | object | all support tokens |
| tokens.shortName | object | token short name |
| tokens.fullName | object | token full name |
| tokens.address | string | token address |
| tokens.exchangePrecision | int | exchange precision in contract |
| tokens.displayPrecision | int | display precision in web |
| pairs | object | all support pairs |
| pairs.tokenA | string | tokenA address |
| pairs.tokenB | string | tokenB address |
| pairs.tokenAmountA | string | tokenA amount in pool |
| pairs.tokenAmountB | string | tokenB amount in pool |

- Example:

```
# Request
GET https://kikoswap.com/v1/swap/api/meta
# Response
{
    "code": 200,
    "msg": "OK",
    "timeStamp": 1635499512282,
    "data": {
        "visits": 1432,
        "tokens": [
            {
                "shortName": "AAA",
                "fullName": "AAACOIN",
                "address": "0x5b876a58b0e1cff855b6489cd8cf3bec::DummyToken::AAA",
                "exchangePrecision": 9,
                "displayPrecision": 9
            }
        ],
        "pairs": [
            {
                "tokenA": "0x5b876a58b0e1cff855b6489cd8cf3bec::DummyToken::ETH",
                "tokenB": "0x5b876a58b0e1cff855b6489cd8cf3bec::DummyToken::EOS",
                "tokenAmountA": "2.717033481",
                "tokenAmountB": "0.000000699"
            }
        ]
    }
}
```

# market info

- Request description: Market detail information

- Request type: GET

- Signature required: No

- Request Url:https://kikoswap.com/v1/swap/api/market

- Return value description:

| name | type | description |
| -- | -- | -- |
| token0 | string | token0 address |
| token1 | string | token1 address |
| reserve0 | number | token0 amount in pool |
| reserve1 | number | token1 amount in pool |
| usdtPrice0 | number | symbol token0_usdt price |
| usdtPrice0 | number | symbol token1_usdt price |
| swapAmount | number | total swap amount quote with usdt |
| lastSwap | number | last swap timestamp |

- Example:

```
# Request
GET https://kikoswap.com/v1/swap/api/market
# Response
{
    "code": 200,
    "msg": "OK",
    "timeStamp": 1635751177609,
    "data": [
        {
            "token0": "0x5b876a58b0e1cff855b6489cd8cf3bec::DummyToken::BTC",
            "token1": "0x5b876a58b0e1cff855b6489cd8cf3bec::DummyToken::USDT",
            "reserve0": 132.196527007,
            "reserve1": 1442195.730591992,
            "usdtPrice0": 10909.48274,
            "usdtPrice1": 1,
            "swapAmount": 2424329499326.2827,
            "lastSwap": 1635748533335
        },
        {
            "token0": "0x5b876a58b0e1cff855b6489cd8cf3bec::DummyToken::STC",
            "token1": "0x5b876a58b0e1cff855b6489cd8cf3bec::DummyToken::USDT",
            "reserve0": 4200.000000000,
            "reserve1": 840.000000000,
            "usdtPrice0": 0.200000000000000000,
            "usdtPrice1": 1,
            "swapAmount": 27485343671271.1367,
            "lastSwap": 1635748533335
        }
    ]
}
```