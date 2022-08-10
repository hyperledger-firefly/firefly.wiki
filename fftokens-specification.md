fftokens is an API specification that can be implemented by token connector runtimes in order to be usable by the [fftokens](https://github.com/hyperledger/firefly/blob/main/internal/tokens/fftokens/fftokens.go) plugin in FireFly.

The connector runtime must expose an **HTTP and websocket server**, along with a minimum set of REST APIs and websocket events. Each connector will be strongly coupled to a specific ledger technology and token standard(s), but **no assumptions are made** in the fftokens spec about what these technologies must be, as long as they can satisfy the basic requirements laid out here.

Two implementations of this specification have been created to date (both based on common Ethereum token standards) - [firefly-tokens-erc1155](https://github.com/hyperledger/firefly-tokens-erc1155) and [firefly-tokens-erc20-erc721](https://github.com/hyperledger/firefly-tokens-erc20-erc721).

## REST APIs

TODO

## Websocket events

TODO