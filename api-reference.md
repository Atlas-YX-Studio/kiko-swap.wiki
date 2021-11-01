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