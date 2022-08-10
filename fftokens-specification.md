## Overview

fftokens is an API specification that can be implemented by token connector runtimes in order to be usable by the [fftokens](https://github.com/hyperledger/firefly/blob/main/internal/tokens/fftokens/fftokens.go) plugin in FireFly.

The connector runtime must expose an **HTTP and websocket server**, along with a minimum set of REST APIs and websocket events. Each connector will be strongly coupled to a specific ledger technology and token standard(s), but **no assumptions are made** in the fftokens spec about what these technologies must be, as long as they can satisfy the basic requirements laid out here.

Two implementations of this specification have been created to date (both based on common Ethereum token standards) - [firefly-tokens-erc1155](https://github.com/hyperledger/firefly-tokens-erc1155) and [firefly-tokens-erc20-erc721](https://github.com/hyperledger/firefly-tokens-erc20-erc721).

## REST APIs

This is the minimum set of APIs that must be implemented by a conforming token connector. A connector may choose to expose other APIs for its own purposes. All requests and responses to the APIs below are encoded as JSON.

### `POST /api/v1/createpool`

Create a new token pool.

**Request**
```
{
  "type": "fungible",
  "data": "metadata-here",
  "requestId": "1",
  "signer": "0x0Ef1D0Dd56a8FB1226C0EaC374000B81D6c8304A",
  "name": "FFCoin",
  "symbol": "FFC",
  "config": {}
}
```

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| type | string enum | The type of pool to create. Currently supported types are "fungible" and "nonfungible". It is recommended (but not required) that token connectors support both. Unrecognized/unsupported types should be rejected with HTTP 400. |
| data | string | A data string that should be returned in the connector's response to this creation request. |
| requestId | string | |
| signer | string | |
| name | string | (OPTIONAL) If supported by this token contract, this is a requested name for the token pool. May be ignored at the connector's discretion. |
| symbol | string | (OPTIONAL) If supported by this token contract, this is a requested symbol for the token pool. May be ignored at the connector's discretion. |
| config | object | (OPTIONAL) An arbitrary JSON object where the connector may accept additional parameters if desired. Each connector may define its own valid options to influence how the token pool is created. |

**Response**

HTTP 200: pool creation was successful, and the pool details are returned in the response
```
{
  "type": "fungible",
  "data": "metadata-here",
  "poolLocator": "id=F1",
  "standard": "ERC20",
  "symbol": "FFC",
  "decimals": 18,
  "info": {},
  "blockchain": {}
}
```

HTTP 202: request was successful, but pool will be created asynchronously, with final status reported on the websocket
```
```

### `POST /api/v1/activatepool`

Activate a token pool to begin receiving transfers.

**Request**
```
{
  "poolLocator": "",
  "poolData": "",
  "requestId": "",
  "config": {}
}
```

**Response**

HTTP 200: pool activation was successful, and the pool details are returned in the response
```
See HTTP 200 for /createpool
```

HTTP 202: request was successful, but pool will be created asynchronously, with final status reported on the websocket
```
```

`POST /mint`

Mint new tokens (inputs: poolLocator, to, amount, data)

POST /burn

Burn tokens (inputs: poolLocator, tokenIndex, from, amount, data)

POST /transfer

Transfer tokens (inputs: poolLocator, tokenIndex, from, to, amount, data)

## Websocket events

TODO