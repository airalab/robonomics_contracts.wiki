## Intro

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
* The `Builder` is a smart contract that can call many `Creators` and care about first prepare (setup) for contract for caller (and take a fee for author too :).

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

