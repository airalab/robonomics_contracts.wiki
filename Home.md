# DAO Core

## My first DAO

The first you need **Core** DAO contract, it may be compiled with any *Solidity* compiler, e.g. [online](http://chriseth.github.io/browser-solidity/).

You see Web3 deploy code seems to:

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

