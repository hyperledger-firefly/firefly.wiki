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
  "signer": "0x0Ef1D0Dd56a8FB1226C0EaC374000B81D6c8304A",
  "name": "FFCoin",
  "symbol": "FFC",
  "data": "metadata-here",
  "requestId": "1",
  "config": {}
}
```

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| type | string enum | The type of pool to create. Currently supported types are "fungible" and "nonfungible". It is recommended (but not required) that token connectors support both. Unrecognized/unsupported types should be rejected with HTTP 400. |
| signer | string | The signing identity to be used for the blockchain transaction, in a format understood by this connector. |
| name | string | (OPTIONAL) If supported by this token contract, this is a requested name for the token pool. May be ignored at the connector's discretion. |
| symbol | string | (OPTIONAL) If supported by this token contract, this is a requested symbol for the token pool. May be ignored at the connector's discretion. |
| requestId | string | (OPTIONAL) A unique identifier for this request. Will be included in the "receipt" websocket event to match receipts to requests. |
| data | string | (OPTIONAL) A data string that should be returned in the connector's response to this creation request. |
| config | object | (OPTIONAL) An arbitrary JSON object where the connector may accept additional parameters if desired. Each connector may define its own valid options to influence how the token pool is created. |

**Response**

HTTP 200: pool creation was successful, and the pool details are returned in the response.

_See Response Types: Token Pool_

HTTP 202: request was accepted, but pool will be created asynchronously, with receipt and pool details reported later on the websocket.

_See Response Types: Async Request_

### `POST /api/v1/activatepool`

Activate a token pool to begin receiving events.

**Request**
```
{
  "poolLocator": "id=F1",
  "poolData": "extra-pool-info",
  "requestId": "1",
  "config": {}
}
```

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| poolLocator | string | The locator of the pool, as supplied by the output of the pool creation. |
| poolData | string | (OPTIONAL) A data string that should be permanently attached to this pool and returned in all events. |
| requestId | string | (OPTIONAL) A unique identifier for this request. Will be included in the "receipt" websocket event to match receipts to requests. |
| config | object | (OPTIONAL) An arbitrary JSON object where the connector may accept additional parameters if desired. This should be the same `config` object that was passed when the pool was created. |

**Response**

HTTP 200: pool activation was successful, and the pool details are returned in the response.

_See Response Types: Token Pool_

HTTP 202: request was accepted, but pool will be activated asynchronously, with final receipt and pool details reported later on the websocket.

_See Response Types: Async Request_

HTTP 204: activation was successful - no separate receipt will be delivered, but pool details will be reported later on the websocket.

_No body_

### `POST /api/v1/mint`

Mint new tokens (inputs: poolLocator, to, amount, data)

### `POST /api/v1/burn`

Burn tokens (inputs: poolLocator, tokenIndex, from, amount, data)

### `POST /api/v1/transfer`

Transfer tokens (inputs: poolLocator, tokenIndex, from, to, amount, data)

### `POST /api/v1/approval`

## Websocket events

TODO

## Response Types

### Async Request

Many operations may happen asynchronously in the background, and will return only a request ID. This may be a request ID that was passed in, or if none was passed, will be randomly assigned. This ID can be used to correlate with a receipt event later received on the websocket.

```
{
  "id": "b84ab27d-0d50-42a6-9c26-2fda5eb901ba"
}
```

### Token Pool

```
{
  "type": "fungible",
  "data": "metadata-here",
  "poolLocator": "id=F1",
  "standard": "ERC20",
  "symbol": "FFC",
  "decimals": 18,
  "info": {},
  "signer": "0x0Ef1D0Dd56a8FB1226C0EaC374000B81D6c8304A",
  "blockchain": {}
}
```

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| type | string enum | The type of pool that was created. |
| data | string | A copy of the data that was passed in on the creation request. |
| poolLocator | string | A string to identify this pool, generated by the connector. Must be unique for each pool created by this connector. Will be passed back on all operations within this pool, and may be packed with relevant data about the pool for later usage (such as the address and type of the pool). |
| standard | string | (OPTIONAL) The name of a well-defined token standard to which this pool conforms. |
| symbol | string | (OPTIONAL) The symbol for this token pool, if applicable. |
| decimals | number | (OPTIONAL) The number of decimals used for balances in this token pool, if applicable. |
| info | object | (OPTIONAL) Additional information about the pool. Each connector may define the format for this object. |
| signer | string | (OPTIONAL) If this operation triggered a blockchain transaction, the signing identity used for the transaction. |
| blockchain | object | (OPTIONAL) If this operation triggered a blockchain transaction, contains details on the blockchain event in FireFly's standard blockchain event format. |