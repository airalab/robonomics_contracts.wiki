## Deploying smart contracts (for developers)

#### Prepare

1. [Network connection](https://github.com/airalab/core/wiki/AIRA-Network)
2. Clone [airalab/core](https://github.com/airalab/core) by **GIT** or download [zip](https://github.com/airalab/core/archive/master.zip)
3. Install [Node.js](https://nodejs.org) for automatical contract deploying
4. Enter to repo and run `npm install`

### AIRA Deploy tool

This tool is used for automatical *Solidity* files search, compilation/linking and deploy into network contracts and libraries.

**AIRA Deploy** arguments:

    AIRA Deploy :: version 0.4.0

    Usage: aira_deploy.sh -I [DIRS] -C [NAME] -A [ARGUMENTS] [-O] [--rpc URI] [--library] [--creator] [--abi] [--bytecode]

    Options:
      -I          Append source file dirs                      [default: ""]
      -C          Contract name                                [required]
      -A          Contract constructor arguments [JSON]        [default: "[]"]
      -O          Enable compiler optimization               
      --rpc       Web3 RPC provider                            [default: "http://localhost:8545"]
      --library   Store deployed library address after deploy
      --creator   Generate contract creator library and exit 
      --bytecode  Print compiled and linked bytecode         
      --abi       Print contract ABI and exit

Usage example:

    $ ./aira_deploy.js -O -C Market

When success it print deployed contract address, e.g.

    $ ./aira_deploy.js -O -C Market 
    Deployed: 0x0f0189b1ffa77be3db852e2cfb4c3a3bcfaba461

**Notice:** the `-A` key is used for contract constructor arguments in *JSON*. 

### DAO Core basic 

The full information about core methods available at [Core API refs](https://github.com/airalab/core/wiki/Core-API).

The **DAO Core** is an etry point to your organisation.

**Deploy**

    $ ./aira_deploy.sh -C Core -A '["MyDAO", "My first DAO"]' 
    Deployed: 0x759131e037466200a26edfeaa1c49bd271605f1d

#### Library ode

Many *AIRA* contracts use [libraries](https://github.com/airalab/core/tree/master/sol/lib).
Before deploying contracts you need register libs first:

    ./aira_deploy.js -O -C AddressList --library
    ./aira_deploy.js -O -C AddressMap --library
    ./aira_deploy.js -O -C Voting --library

Libraries addreses will be stored into `.libs.json` file and will linked automatical in the future. 

#### Token

The first create DAO currency based on *Token concept*.

The [Token](https://github.com/airalab/core/wiki/Market-API#token) is 
a contract that store balance of virtual currency for any address. 
Also *Token* provide functionality for money transfers and approving
mechanism.

**Deploy**

    $ ./aira_deploy.sh -O -C Token -A "[\"Shares\", \"S\", 0, 100]"
    Deployed: 0x389e5993bf07d81593afe320df9c8ed555e0c8a5

**Using**

The first you need take *Token* ABI by command

    $ ./aira_deploy.sh -C Token --abi
    var Token = [{"constant":true,"inputs":[],"name":"name...

The next select a token by address and store in the var in *geth* console

    > var Token = [{"constant":true,"inputs":[],"name":"name...
    > var token = eth.contract(Token).at("0x389e5993bf07d81593afe320df9c8ed555e0c8a5")

Token `owner` can call `emission` and `burn` methods for increase or decrease
total token values, e.g:

    > token.owner()
    "0x6fcf49a00de2eec7a5d1c1fc0b82e9f69b0aea1a"
    > eth.accounts[0]
    "0x6fcf49a00de2eec7a5d1c1fc0b82e9f69b0aea1a"
    > token.totalSupply()
    100

Now you can [add](https://github.com/airalab/core/wiki/Core-API#setnodestring-_name-address-_node-string-_interface-returns-address) *Token* node into DAO infrastructure:

    > core.setModule("token", token.address, "github://airalab/core/token.sol", false, {from: eth.accounts[0], gas: 1000000})

#### Market

The next is creating [Market](https://github.com/airalab/core/wiki/Market-API#market) for
DAO internal trading. *Market* is a special infrastructure node for store [Lot](https://github.com/airalab/core/wiki/Market-API#lot) list
and fast search for requered sale/buy tokens.

The *Lot* is a contract for automatical token exchange, the both members of deal
(saler and buyer) approve lot for transfer and lot make a transfer automatical. 

**Deploy**

    $ ./aira_deploy.sh -O -C Market 
    Deployed: 0x0f0189b1ffa77be3db852e2cfb4c3a3bcfaba461

**Using**

Now you can [add](https://github.com/airalab/core/wiki/Core-API#setnodestring-_name-address-_node-string-_interface-returns-address) *Market* node into DAO infrastructure:

    > core.setModule("market", market.address, "github://airalab/core/market.sol", false, {from: eth.accounts[0], gas: 1000000})

