### Intro

Ethereum-driven smart contracts have ability to instantiate new contracts by execute special opcode. By example:

```
contract A {}

contract B {
  function foo() {
    var a = new A();
    ...
  }
}
```

The first, this feature require incapsulate into contract `B` code of contract `A` at all.
Therefore the binary code of sophisticated contracts with a lot of instantied deps grows up too fast.

The second, accounts should compile contracts by source code and send transaction for deployment all the same. No author rewards and overhead by deployment system for customers.

AIRA **Core** provide `Creator / Builder` approach to smart contract creation. This is a way to compile and deploy contract binary code at once (maybe verify it by etherscan) and use it. 

* The `Creator` is a Solidity library that holds contract binary code and only can do instantiate contract for caller.
* The `Builder` is a smart contract that can call many `Creators` and care about first prepare (setup) of contract for client (and take a fee for author too :).

### Let's write your own Builder

> The first, clone and install [AIRA Deploy](https://github.com/airalab/core/wiki/AIRA-Deploy).

Init your project dirs and create minimalistic token contract from [Ethereum Foundation](https://ethereum.org/token).

    $ mkdir -p ~/MyProject/contracts/{builder,creator}
    $ cat > ~/MyProject/contracts/MyToken.sol
    pragma solidity ^0.4.2;
    contract MyToken {
        /* This creates an array with all balances */
        mapping (address => uint256) public balanceOf;

        /* Initializes contract with initial supply tokens to the creator of the contract */
        function MyToken(
            uint256 initialSupply
            ) {
            balanceOf[msg.sender] = initialSupply;              // Give the creator all initial tokens
        }
    
        /* Send coins */
        function transfer(address _to, uint256 _value) {
            if (balanceOf[msg.sender] < _value) throw;           // Check if the sender has enough
            if (balanceOf[_to] + _value < balanceOf[_to]) throw; // Check for overflows
            balanceOf[msg.sender] -= _value;                     // Subtract from the sender
            balanceOf[_to] += _value;                            // Add the same to the recipient
        }
    }

Go to AIRA **Core** dir and try to compile your token:

    $ cd ~/core && ./aira_deploy.sh -O -I ~/MyProject/contracts -C MyToken --abi
    Compile...
    (compiled)
    
    Contract:       MyToken
    Binary size:    0.275390625K

    var MyToken = [{"constant":true,"inputs":[{"name":"","type":"address"}],"name":"balanceOf","outputs":[{"name":"","type":"uint256"}],"payable":false,"type":"function"},{"constant":false,"inputs":[{"name":"_to","type":"address"},{"name":"_value","type":"uint256"}],"name":"transfer","outputs":[],"payable":false,"type":"function"},{"inputs":[{"name":"initialSupply","type":"uint256"}],"type":"constructor"}];

#### Creator

Let's make a `Creator` for your own token:

    $ ./aira_deploy.sh -O -I ~/MyProject/contracts -C MyToken --creator 
    Compile...
    (cache)
    
    Contract:       MyToken
    Binary size:    0.275390625K
    
    Creator writen in /home/akru/MyProject/contracts/creator/CreatorMyToken.sol

Resulted `CreatorMyToken.sol`:

```
pragma solidity ^0.4.2;

import 'contracts/MyToken.sol';

library CreatorMyToken {
    function create(uint256 initialSupply) returns (MyToken)
    { return new MyToken(initialSupply); }

    function version() constant returns (string)
    { return "v0.5.0 (3be593b4)"; }

    function abi() constant returns (string)
    { return '[{"constant":true,"inputs":[{"name":"","type":"address"}],"name":"balanceOf","outputs":[{"name":"","type":"uint256"}],"payable":false,"type":"function"},{"constant":false,"inputs":[{"name":"_to","type":"address"},{"name":"_value","type":"uint256"}],"name":"transfer","outputs":[],"payable":false,"type":"function"},{"inputs":[{"name":"initialSupply","type":"uint256"}],"type":"constructor"}]'; }
}
```

This `Creator` exports `create` method for instantiate `MyToken` contract, it can be used by your own `Builder` or any another.

#### Builder

`Builder` is a contract inherit by `Builder.sol` base contract and have name `Builder%CONTRACT%`.

Let's write your own by copy/paste already exist builder from **Core**:

    $ cat > ~/MyProject/contracts/builder/BuilderMyToken.sol
    pragma solidity ^0.4.2;
    import 'creator/CreatorMyToken.sol';
    import './Builder.sol';

    contract BuilderMyToken is Builder {
        function create(uint256 _initialSupply, address _client) payable returns (address) {
            if (buildingCostWei > 0 && beneficiary != 0) {
                // Too low value
                if (msg.value < buildingCostWei) throw;
                // Beneficiary send
                if (!beneficiary.send(buildingCostWei)) throw;
                // Refund
                if (msg.value > buildingCostWei) {
                    if (!msg.sender.send(msg.value - buildingCostWei)) throw;
                }
            } else {
                // Refund all
                if (msg.value > 0) {
                    if (!msg.sender.send(msg.value)) throw;
                }
            }
    
            if (_client == 0)
                _client = msg.sender;
    
            var inst = CreatorMyToken.create(_initialSupply);
            getContractsOf[_client].push(inst);
            Builded(_client, inst);
            inst.transfer(_client, _count);
            return inst;
        }
    }

Explain parts of `Builder` code:

    function create(uint256 _initialSupply) payable returns (address) {

Builder entry point that can catch ethers and give one argument for creator and optional `_client` parameter for contract creation to another person (non sender).

            if (buildingCostWei > 0 && beneficiary != 0) {
                // Too low value
                if (msg.value < buildingCostWei) throw;
                // Beneficiary send
                if (!beneficiary.send(buildingCostWei)) throw;
                // Refund
                if (msg.value > buildingCostWei) {
                    if (!msg.sender.send(msg.value - buildingCostWei)) throw;
                }
            } else {
                // Refund all
                if (msg.value > 0) {
                    if (!msg.sender.send(msg.value)) throw;
                }
            } 

This part is payment scheme, only if `buildingCostWei` is positive and `beneficiary` address then payment requered in other case contract creation is free (except txfee). By default contract creation free, if you want to take a fee call `setCost` and `setBeneficiary` from `owner` address.

            var inst = CreatorMyToken.create(_initialSupply);
            getContractsOf[_client].push(inst);
            Builded(_client, inst);

Instantiate contract, throw an event and store for future access by `getContractsOf` mapping.

            inst.transfer(_client, _count);
            return inst;

This code is first setup of instantiated contract. After creation tokens emitted to builder address, `transfer` to `_client` is requered. And finally return contract address.

#### Deployment

The first, you should deploy `Creator` library and write it address into `~/core/.libs.json` library list as pair name/address.

    $ ./aira_deploy.sh -O -I ~/MyProject/contracts -C CreatorMyToken

And edit `.libs.json`:

    $ vi .libs.json
    {"CreatorMyToken":"0x..."}

The last is deploy `BuilderMyToken`:

    $ ./aira_deploy.sh -O -I ~/MyProject/contracts -C BuilderMyToken

Done. Have a nice day!