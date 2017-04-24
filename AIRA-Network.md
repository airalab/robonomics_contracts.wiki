### WARNING!!! This network is deprecated and no more supported!

## Connection

We use [geth](https://github.com/ethereum/go-ethereum) Ethereum node implementation for the **AIRA** network maintance.

For connection you should have **geth** binary [from Official WIKI](https://github.com/ethereum/go-ethereum/wiki/Building-Ethereum), *genesis-block.json* file and start shell script.

### Genesis

The genesis block file describe the root block of blockchain and this content you look below:

```
{
    "nonce": "0x0000000000000042", 
    "difficulty": "0x40000", 
    "mixhash": "0x0000000000000000000000000000000000000000000000000000000000000000", 
    "coinbase": "0x0000000000000000000000000000000000000000", 
    "timestamp": "0x00", 
    "parentHash": "0x0000000000000000000000000000000000000000000000000000000000000000", 
    "extraData": "0x416972614e657430", 
    "gasLimit": "0x2DC6C0"
}
```

### Start script

The main params of *AIRA* network:

* networkid: **2000**
* port: **32000**
* bootnodes:

The start script for *geth* binary looks like:

```bash
#!/bin/bash
geth --datadir "/home/aira/.aira" --genesis genesis_block.json --trusted-miners trusted_miners.json --networkid "2000" --rpc --port "32000"
```

## Trusted miners

The private networks based on [AIRA go-ethereum](https://github.com/airalab/go-ethereum) also support mining from only approved addresses, e.g. see below:

```json
[ "0x0872e0328bac1143037605c0108444ef5d4214a5"                                                      
, "0x781551aff9d71488c3c33f9aca44f4ad32383352"  
, "0xbd0c91621135dbf23e0d5ec5e9dff3419a188b22"                                                    
]
``` 
This addresses are official AIRA trusted miners.
The aim of this feature is approve blocks for only listed addresses in *json* file for key **--trusted-miners**.