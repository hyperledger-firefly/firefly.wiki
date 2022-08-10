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
  "type": "",
  "data": "",
  "config": {}
}
```

* **type:** The type of pool to create. Currently supported types are "fungible" and "nonfungible". It is recommended (but not required) that token connectors support both. Unrecognized/unsupported types should be rejected with HTTP 400.
* **data:** An arbitrary data string that should be returned in the sync or async response to this creation request.

**Response**
```
```

### `POST /activatepool`

Activate a token pool to begin receiving transfers.

**Request**
```
{
  "poolLocator": "",
  "poolData": ""
}
```

**Response**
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