## My first DAO

*All Solidity contracts can be compiled with [online compiler](http://chriseth.github.io/browser-solidity/) or another compatible.*

The first you need **Core** DAO contract but a 
lot of AIRA contracts use the **AddressArray** library and it should be
compiled and loaded to [network](https://github.com/airalab/core/wiki/AIRA-Network) first.

### AddressArray linrary linking

The **AddressArray** deploy code seems like:

    var addressarrayContract = web3.eth.contract([{"constant":true,"inputs":[{"name":"_data","type":"address[]"},{"name":"_to","type":"address[]"}],"name":"isEqual","outputs":[{"name":"","type":"bool"}],"type":"function"},{"constant":false,"inputs":[{"name":"_data","type":"address[] storage"},{"name":"_index","type":"uint256"}],"name":"remove","outputs":[],"type":"function"},{"constant":false,"inputs":[{"name":"_data","type":"address[]"},{"name":"_value","type":"address"}],"name":"indexOf","outputs":[{"name":"","type":"uint256"}],"type":"function"},{"constant":false,"inputs":[{"name":"_data","type":"address[] storage"},{"name":"_index","type":"uint256"},{"name":"_value","type":"address"}],"name":"insert","outputs":[],"type":"function"}]);
    var addressarray = addressarrayContract.new(
       {
         from: web3.eth.accounts[0], 
         data: '6060604052610301806100126000396000b...
         gas: 3000000
       }, function(e, contract){
        console.log(e, contract);
        if (typeof contract.address != 'undefined') {
             console.log('Contract mined! address: ' + contract.address + ' transactionHash: ' + contract.transactionHash);
        }
    })

The next is see Web3 deploy code for **DAO Core**:

    var _name = "MyDAO" ;
    var _description = "My first DAO" ;
    var coreContract = web3.eth.contract([{"constan....
    var core = coreContract.new(
    _name,
    _description,
    {
     from: web3.eth.accounts[0], 
     data: '6060604052604051611ac5380380611ac583398101604.... 
     gas: 3000000
    }, function(e, contract){
    console.log(e, contract);
    if (typeof contract.address != 'undefined') {
         console.log('Contract mined! address: ' + contract.address + ' transactionHash: ' + contract.transactionHash);
    }
    })

Somethere in `data` field you see `__AddressArray__________________________`,
this place reserved for **AddressArray** library address.

*Replace `__AddressArray__________________________` for **AddressArray** 
address given in previous step, deploy.*

### DAO Core basic 

The full information about core methods available at [Core API refs](https://github.com/airalab/core/wiki/Core-API).

The **DAO Core** provide functionality:

* Infrastructure node list
* Contract template list
* Knowledge & contract storage

#### DAO Token

The first create DAO currency based on *Token concept*.
The [Token](https://github.com/airalab/core/wiki/Market-API#token) is 
a contract that store balance of virtual currency for any address.
Also *Token* provide functionality for money transfers and approving
mechanism.

For *Token* creation simple deploy `token.sol` contract from [airalab core repo](https://github.com/airalab/core).

Token `owner` can call `emission` and `burn` methods for increase or decrease
total token values, e.g:

    > token.getTotalSupply()
    0
    > token.owner()
    "0x6fcf49a00de2eec7a5d1c1fc0b82e9f69b0aea1a"
    > eth.accounts[0]
    "0x6fcf49a00de2eec7a5d1c1fc0b82e9f69b0aea1a"
    > token.emission(100, {from: eth.accounts[0], gas: 1000000})
    > token.getTotalSupply()
    100

Now you can [add](https://github.com/airalab/core/wiki/Core-API#setnodestring-_name-address-_node-string-_interface-returns-address) *Token* node into DAO infrastructure:

    > core.setNode("token", token.address, "github://airalab/core/token.sol", {from: eth.accounts[0], gas: 1000000})

#### DAO Market

The next is creating [Market](https://github.com/airalab/core/wiki/Market-API#market) for
DAO internal trading. *Market* is a special infrastructure node for store [Lot](https://github.com/airalab/core/wiki/Market-API#lot) list
and fast search for requered sale/buy tokens.

The *Lot* is a contract for automatical token exchange, the both members of deal
(saler and buyer) approve lot for transfer and lot make a transfer automatical. 

Now you can [add](https://github.com/airalab/core/wiki/Core-API#setnodestring-_name-address-_node-string-_interface-returns-address) *Market* node into DAO infrastructure:

    > core.setNode("market", market.address, "github://airalab/core/market.sol", {from: eth.accounts[0], gas: 1000000})

