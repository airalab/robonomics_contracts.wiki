## My first DAO

This page describe easy steps for creation your DAO with **AIRA DAO Factory**.

### DAO Factory Core

This contract contains public builder contracts.

*Ethereum Testnet address:* `0x4b94c11ff4b118cad6d0d1831ecb60586a9241df`

*ABI:* `[{"constant":true,"inputs":[],"name":"name","outputs":[{"name":"","type":"string"}],"type":"function"},{"constant":true,"inputs":[{"name":"_name","type":"string"}],"name":"getModule","outputs":[{"name":"","type":"address"}],"type":"function"},{"constant":true,"inputs":[{"name":"_module","type":"address"}],"name":"getModuleName","outputs":[{"name":"","type":"string"}],"type":"function"},{"constant":false,"inputs":[],"name":"kill","outputs":[],"type":"function"},{"constant":true,"inputs":[{"name":"","type":"address"}],"name":"interfaceOf","outputs":[{"name":"","type":"string"}],"type":"function"},{"constant":true,"inputs":[],"name":"founder","outputs":[{"name":"","type":"address"}],"type":"function"},{"constant":false,"inputs":[{"name":"_name","type":"string"}],"name":"removeModule","outputs":[],"type":"function"},{"constant":false,"inputs":[{"name":"_owner","type":"address"}],"name":"delegate","outputs":[],"type":"function"},{"constant":true,"inputs":[],"name":"firstModule","outputs":[{"name":"","type":"address"}],"type":"function"},{"constant":true,"inputs":[],"name":"description","outputs":[{"name":"","type":"string"}],"type":"function"},{"constant":true,"inputs":[{"name":"_name","type":"string"}],"name":"isConstant","outputs":[{"name":"","type":"bool"}],"type":"function"},{"constant":true,"inputs":[],"name":"owner","outputs":[{"name":"","type":"address"}],"type":"function"},{"constant":false,"inputs":[{"name":"_name","type":"string"},{"name":"_module","type":"address"},{"name":"_interface","type":"string"},{"name":"_constant","type":"bool"}],"name":"setModule","outputs":[],"type":"function"},{"constant":true,"inputs":[{"name":"_current","type":"address"}],"name":"nextModule","outputs":[{"name":"","type":"address"}],"type":"function"},{"inputs":[{"name":"_name","type":"string"},{"name":"_description","type":"string"}],"type":"constructor"}]`

Lets take a list of modules by `geth`:

    > var Core = [{"constant":true,"inputs":[],"name":"name","outputs":[{"nam...
    > var c = eth.contract(Core).at("0x4b94c11ff4b118cad6d0d1831ecb60586a9241df")
    > for (var m = c.firstModule(); m != 0; m = c.nextModule(m)) console.log(c.getModuleName(m))
    Aira Shares ledger
    Aira Ether account ledger
    Aira BuilderCore
    Aira BuilderCashFlow
    Aira BuilderDAOMarketRegulator
    Aira BuilderDAOKnowledgeStorage
    Aira BuilderKnowledgeStorage
    Aira BuilderKProcess
    Aira BuilderKObject
    Aira BuilderMarket
    Aira BuilderToken
    Aira BuilderTokenSpec
    Aira BuilderTokenEther
    Aira BuilderTokenEmission
    Aira Cashflow
    undefined

All builders ABI defs available [there](https://github.com/airalab/core/tree/master/abi/builder).

### Making DAO Core 

The **Core** is the entrance point to your organisation. It contract contains all modules for fully organisation identity. Owner of **Core** can append new module or remove unused.

The full information about core methods available at [API refs](https://github.com/airalab/core/wiki/API-Reference).

Lets create `Core` contract for our future DAO by the **BuilderCore** DAO factory module:

    var builderCore = eth.contract(BuilderCore).at(c.getModule("Aira BuilderCore"))

Taking a price of creating in ethers:

    > web3.fromWei(builderCore.buildingCost(), "ether")
    0.01

This value should be sended to builder for contract creation.

So your also should listen the `Builded` event for catching created contract address:

    builderCore.Builded({},'',function(e,r){console.log('Builded by '+r.args.sender+' at '+r.args.instance)})
    builderCore.create("MyDAO", "My first DAO created by Aira builder", {from: eth.accounts[0], gas: 1000000, value: web3.toWei(0.1, "ether")})

