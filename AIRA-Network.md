

## Connection

We use [geth](https://github.com/ethereum/go-ethereum) Ethereum node implementation for the **AIRA** network maintance.

For connection you should have **geth** binary [from Official WIKI](https://github.com/ethereum/go-ethereum/wiki/Building-Ethereum), *genesis-block.json* file and start shell script.

### Genesis

The genesis block file describe the root block of blockchain and this content you look below:

```
```

### Start script

The main params of *AIRA* network:

* networkid: **22**
* port: **32222**
* bootnodes:

The start script for *geth* binary looks like:

```bash
#!/bin/bash
geth --networkid 22 --port 32222 --bootnodes ""
```

## Trusted miners

The private networks based on [AIRA go-ethereum](https://github.com/airalab/go-ethereum) also support mining from only approved addresses, e.g. see below:

```json
[ "0xb0271c8f5bc5fd2b3d554c9d3d7b0fc3a61cdb4b"                                                      
, "0xb0271c8f5bc5fd2b3d554c9d3d7b0fc3a61cdb41"                                                      
]
``` 

The aim of this feature is approve blocks for only listed addresses in *json* file for key **--trusted-miners**.