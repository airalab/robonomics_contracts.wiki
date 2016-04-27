## AddressArray 

Array of addreses extention




#### ```remove(address[] _data, uint256 _index) returns ()```

    
        
* **_data**: is an address array 
        
* **_index**: position of removed element
        
    



Remove item by it position 





#### ```insert(address[] _data, uint256 _index, address _value) returns ()```

    
        
* **_value**: new element value
        
* **_data**: is an address array
        
* **_index**: position for a new element
        
    



Insert item into array by position





#### ```isEqual(address[] _data, address[] _to) returns (bool)```

    
        
* **_data**: first array for compare
        
* **_to**: second array for compare
        
    

 **Return**: `true` when arrays is equal 

Comparation procedure for two arrays 





#### ```indexOf(address[] _data, address _value) returns (uint256)```

    
        
* **_value**: is an target address
        
* **_data**: is an address array  
        
    

 **Return**: position of element or array length if not found 

Search an element position in array 



## AgentStorage 

Storage contains all agent knowledges and active contracts




#### ```kill() returns ()```

    



Destroy contract and scrub a data

**Notice:** `Only owner can kill me`



#### ```removeKnowledge(Knowledge _knowledge) returns ()```

    









#### ```removeContract(address _contract) returns ()```

    









#### ```delegate(address _owner) returns ()```

    
        
* **_owner**: another person address
        
    



Delegate contract to another person





#### ```appendContract(address _contract) returns ()```

    









#### ```getKnowledge(uint256 _index) returns (Knowledge)```

    









#### ```appendKnowledge(Knowledge _knowledge) returns ()```

    









#### ```getContract(uint256 _index) returns (address)```

    









#### ```contractsLength() returns (uint256)```

    









#### ```knowledgesLength() returns (uint256)```

    







## DAOMarketAgent 






#### ```kill() returns ()```

    



Destroy contract and scrub a data

**Notice:** `Only owner can kill me`



#### ```deal(Lot _lot) returns (bool)```

    
        
* **_lot**: target lot address
        
    

 **Return**: `true` when deal is ok 

Take a deal by given lot





#### ```get(uint256 _index) returns (Knowledge, Lot)```

    
        
* **_index**: lot position
        
    

 **Return**: traded item description, lot address 

Get market lot with traded item specification





#### ```put(string _name, SpecToken _token, uint256 _value, uint256 _price) returns (Lot)```

    
        
* **_price**: one item price
        
* **_token**: traded token
        
* **_value**: how much items traded
        
* **_name**: traded item term name
        
    

 **Return**: placed lot address for tracking 

Place lot on the market





#### ```delegate(address _owner) returns ()```

    
        
* **_owner**: another person address
        
    



Delegate contract to another person



## DAOMarketRegulator 

The DAO market regulator is a market regulator with voting procedure




#### ```kill() returns ()```

    



Destroy contract and scrub a data

**Notice:** `Only owner can kill me`



#### ```MarketRegulator(Token _shares, HumanAgentStorage _thesaurus) returns ()```

    









#### ```sign() returns (MarketAgent)```

    

 **Return**: `MarketAgent` instance 

Sign a contract with sender for trading on market





#### ```dealDone(Lot _lot) returns ()```

    
        
* **_lot**: is deal description
        
    



Deal done callback, market regulation is maked according      the rules taked from poll stack





#### ```delegate(address _owner) returns ()```

    
        
* **_owner**: another person address
        
    



Delegate contract to another person





#### ```pollUp(Knowledge _asset, MarketRule _rule, uint256 _count) returns ()```

    
        
* **_count**: how much shares given for increase
        
* **_rule**: the rule is maked for given asset
        
* **_asset**: asset for applying the rule
        
    



Increase poll for given asset





#### ```pollDown(Knowledge _asset, uint256 _count) returns ()```

    
        
* **_count**: count of refunded shares
        
* **_asset**: asset for applying the rule
        
    



Decrease poll for given asset



## HumanAgentStorage 






#### ```getKnowledgeByName(string _name) returns (Knowledge)```

    









#### ```kill() returns ()```

    



Destroy contract and scrub a data

**Notice:** `Only owner can kill me`



#### ```appendKnowledgeByName(string _name, Knowledge _knowledge) returns ()```

    
        
* **_knowledge**: knowledge address
        
* **_name**: knowledge name
        
    



Append new knowledge into thesaurus

**Notice:** `knowledge with the same name will be replaced`



#### ```removeKnowledge(Knowledge _knowledge) returns ()```

    









#### ```removeContract(address _contract) returns ()```

    









#### ```delegate(address _owner) returns ()```

    
        
* **_owner**: another person address
        
    



Delegate contract to another person





#### ```appendContract(address _contract) returns ()```

    









#### ```thesaurusLength() returns (uint256)```

    









#### ```getKnowledge(uint256 _index) returns (Knowledge)```

    









#### ```appendKnowledge(Knowledge _knowledge) returns ()```

    









#### ```getNameOf(address _knowledge) returns (string)```

    









#### ```thesaurusGet(uint256 _index) returns (string)```

    









#### ```getContract(uint256 _index) returns (address)```

    









#### ```contractsLength() returns (uint256)```

    









#### ```knowledgesLength() returns (uint256)```

    







## KObject 






#### ```isEqualComponents(KObject _to) returns (bool)```

    









#### ```isEqualProperties(KObject _to) returns (bool)```

    









#### ```delegate(address _owner) returns ()```

    
        
* **_owner**: another person address
        
    



Delegate contract to another person





#### ```appendComponent(KObject _component) returns ()```

    









#### ```insertProperty(string _name, string _value) returns ()```

    
        
* **_value**: property value
        
* **_name**: name of property
        
    





**Notice:** `Insert new property value by name.If the same name exist value will be replaced.`



#### ```componentLength() returns (uint256)```

    









#### ```getProperty(string _name) returns (string)```

    
        
* **_name**: property name
        
    



Get property by name





#### ```isEqualObject(KObject _to) returns (bool)```

    





**Notice:** `Comparation function over knowledge objects describe equal object, the equal objects has: - equal properties - equal components`



#### ```propertyLength() returns (uint256)```

    









#### ```getComponent(uint256 _index) returns (KObject)```

    









#### ```isEqual(Knowledge _to) returns (bool)```

    
        
* **_to**: compared knowledge address
        
    

 **Return**: `true` when knowledges is equal 



**Notice:** `Generic Knowledge comparation procedure`

## KProcess 






#### ```get(uint256 _index) returns (Knowledge)```

    
        
* **_index**: knowledge position in `morphism`
        
    





**Notice:** `Get knowledge by position`



#### ```insert(uint256 _position, Knowledge _knowledge) returns ()```

    
        
* **_knowledge**: new item value
        
* **_position**: new item position
        
    





**Notice:** `Insert knowledge into position`



#### ```delegate(address _owner) returns ()```

    
        
* **_owner**: another person address
        
    



Delegate contract to another person





#### ```append(Knowledge _knowledge) returns ()```

    
        
* **_knowledge**: new item of `morphism` list
        
    





**Notice:** `Append knowledge into line`



#### ```morphismLength() returns (uint256)```

    









#### ```isEqual(Knowledge _to) returns (bool)```

    
        
* **_to**: compared knowledge address
        
    

 **Return**: `true` when knowledges is equal 



**Notice:** `Generic Knowledge comparation procedure`



#### ```isEqualProcess(KProcess _to) returns (bool)```

    







## Knowledge 






#### ```delegate(address _owner) returns ()```

    
        
* **_owner**: another person address
        
    



Delegate contract to another person





#### ```isEqual(Knowledge _to) returns (bool)```

    
        
* **_to**: compared knowledge address
        
    

 **Return**: `true` when knowledges is equal 



**Notice:** `Generic Knowledge comparation procedure`

## Lot 

Token lot for market       presents available deal based on token transfers




#### ```deal(address _buyer) returns (bool)```

    
        
* **_buyer**: address of buyer
        
    

 **Return**: `true` when deal is success 

Lot deal method with buyer in argument





#### ```delegate(address _owner) returns ()```

    
        
* **_owner**: another person address
        
    



Delegate contract to another person





#### ```kill() returns ()```

    



Destroy contract and scrub a data

**Notice:** `Only owner can kill me`



#### ```deal() returns (bool)```

    



Lot deal with buyer is a `sender`, see deal(address)



## Market 

Token based market contract




#### ```kill() returns ()```

    



Destroy contract and scrub a data

**Notice:** `Only owner can kill me`



#### ```append(Lot _lot) returns ()```

    
        
* **_lot**: new market lot
        
    



Append new lot into market lot list





#### ```remove(Lot _lot) returns ()```

    
        
* **_lot**: market lot address
        
    



Remove lot by address from market lot list





#### ```size() returns (uint256)```

    

 **Return**: count of lots 

Market size getter





#### ```delegate(address _owner) returns ()```

    
        
* **_owner**: another person address
        
    



Delegate contract to another person



## MarketAgent 

The market agent interface,       market agent is contract presents a person on the market




#### ```kill() returns ()```

    



Destroy contract and scrub a data

**Notice:** `Only owner can kill me`



#### ```deal(Lot _lot) returns (bool)```

    
        
* **_lot**: target lot address
        
    

 **Return**: `true` when deal is ok 

Take a deal by given lot





#### ```get(uint256 _index) returns (Knowledge, Lot)```

    
        
* **_index**: lot position
        
    

 **Return**: traded item description, lot address 

Get market lot with traded item name





#### ```put(string _name, SpecToken _token, uint256 _value, uint256 _price) returns (Lot)```

    
        
* **_price**: one item price
        
* **_token**: traded token
        
* **_value**: how much items traded
        
* **_name**: traded item term name
        
    

 **Return**: placed lot address for tracking 

Place lot on the market





#### ```delegate(address _owner) returns ()```

    
        
* **_owner**: another person address
        
    



Delegate contract to another person



## MarketRegulator 

Market regulator abstract contract,       this contract creates market and `credits` token       for market trade




#### ```kill() returns ()```

    



Destroy contract and scrub a data

**Notice:** `Only owner can kill me`



#### ```dealDone(Lot _lot) returns ()```

    
        
* **_lot**: is deal description
        
    



Deal done callback, this called by market agent      after call deal of `Lot`





#### ```sign() returns (MarketAgent)```

    

 **Return**: `MarketAgent` instance 

Sign a contract with sender for trading on market





#### ```delegate(address _owner) returns ()```

    
        
* **_owner**: another person address
        
    



Delegate contract to another person



## MarketRule 

The market rule interface 




#### ```getEmission(Lot _deal) returns (uint256)```

    
        
* **_deal**: lot address
        
    

 **Return**: count of emission token value 

How amount of token emission needed when given lot is deal



## Mortal 

Contract for objects that can be morder




#### ```kill() returns ()```

    



Destroy contract and scrub a data

**Notice:** `Only owner can kill me`



#### ```delegate(address _owner) returns ()```

    
        
* **_owner**: another person address
        
    



Delegate contract to another person



## Owned 

Contract for object that have an owner




#### ```delegate(address _owner) returns ()```

    
        
* **_owner**: another person address
        
    



Delegate contract to another person



## SpecToken 

Token with specification is a same as `Token` but       have a permanent link to presented asset




#### ```isApproved(address _address) returns (bool)```

    

 **Return**: `true` wnen `sender` have non zero available balance for target address  

Synonym for getBalance(address _address)





#### ```kill() returns ()```

    



Destroy contract and scrub a data

**Notice:** `Only owner can kill me`



#### ```approve(address _address, uint256 _value) returns ()```

    
        
* **_value**: amount of token values for approving
        
* **_address**: target address
        
    



Give to target address ability for self token manipulation without sending





#### ```delegate(address _owner) returns ()```

    
        
* **_owner**: another person address
        
    



Delegate contract to another person





#### ```unapprove(address _address) returns ()```

    
        
* **_address**: target address
        
    



Reset count of tokens approved for given address





#### ```emission(uint256 _value) returns ()```

    
        
* **_value**: amount of token values to emit
        
    



Token emission

**Notice:** `owner balance will be increased by `_value``



#### ```getBalance(address _address) returns (uint256)```

    
        
* **_address**: target address 
        
    

 **Return**: available for `sender` balance of given address 

This method returns non zero result when sender is approved by     argument address and target address have non zero self balance





#### ```getBalance() returns (uint256)```

    

 **Return**: available balance of `sender` account (self balance) 







#### ```transferFrom(address _from, address _to, uint256 _value) returns (bool)```

    
        
* **_value**: amount of token values to send 
        
* **_from**: source address, `_value` tokens shold be approved for `sender`
        
* **_to**: destination address
        
    

 **Return**: `true` when transfer is done 

Transfer with approvement mechainsm

**Notice:** `from `_from` will be sended `_value` tokens to `_to``



#### ```burn(uint256 _value) returns ()```

    
        
* **_value**: amount of token values for burn 
        
    



Burn the token values from owner balance and from total

**Notice:** `owner balance will be decreased by `_value``



#### ```getTotalSupply() returns (uint256)```

    

 **Return**: amount of token values are emitted 







#### ```getSymbol() returns (string)```

    









#### ```getName() returns (string)```

    









#### ```transfer(address _to, uint256 _value) returns (bool)```

    
        
* **_value**: amount of token values to send
        
* **_to**: destination address
        
    

 **Return**: `true` when transfer done 

Transfer self tokens to given address

**Notice:** ``_value` tokens will be sended to `_to``

## Thesaurus 






#### ```set(Thesaurus.Index _ix, string _name, Knowledge _knowledge) returns (Knowledge)```

    





**Notice:** `Insert knowledge by nameKnowledge instance with the same name will be replaced`



#### ```get(Thesaurus.Index _ix, string _name) returns (Knowledge)```

    







## Token 

Token contract represents any asset in digital economy




#### ```isApproved(address _address) returns (bool)```

    

 **Return**: `true` wnen `sender` have non zero available balance for target address  

Synonym for getBalance(address _address)





#### ```kill() returns ()```

    



Destroy contract and scrub a data

**Notice:** `Only owner can kill me`



#### ```approve(address _address, uint256 _value) returns ()```

    
        
* **_value**: amount of token values for approving
        
* **_address**: target address
        
    



Give to target address ability for self token manipulation without sending





#### ```delegate(address _owner) returns ()```

    
        
* **_owner**: another person address
        
    



Delegate contract to another person





#### ```unapprove(address _address) returns ()```

    
        
* **_address**: target address
        
    



Reset count of tokens approved for given address





#### ```emission(uint256 _value) returns ()```

    
        
* **_value**: amount of token values to emit
        
    



Token emission

**Notice:** `owner balance will be increased by `_value``



#### ```getBalance(address _address) returns (uint256)```

    
        
* **_address**: target address 
        
    

 **Return**: available for `sender` balance of given address 

This method returns non zero result when sender is approved by     argument address and target address have non zero self balance





#### ```getBalance() returns (uint256)```

    

 **Return**: available balance of `sender` account (self balance) 







#### ```transferFrom(address _from, address _to, uint256 _value) returns (bool)```

    
        
* **_value**: amount of token values to send 
        
* **_from**: source address, `_value` tokens shold be approved for `sender`
        
* **_to**: destination address
        
    

 **Return**: `true` when transfer is done 

Transfer with approvement mechainsm

**Notice:** `from `_from` will be sended `_value` tokens to `_to``



#### ```burn(uint256 _value) returns ()```

    
        
* **_value**: amount of token values for burn 
        
    



Burn the token values from owner balance and from total

**Notice:** `owner balance will be decreased by `_value``



#### ```getTotalSupply() returns (uint256)```

    

 **Return**: amount of token values are emitted 







#### ```getSymbol() returns (string)```

    









#### ```getName() returns (string)```

    









#### ```transfer(address _to, uint256 _value) returns (bool)```

    
        
* **_value**: amount of token values to send
        
* **_to**: destination address
        
    

 **Return**: `true` when transfer done 

Transfer self tokens to given address

**Notice:** ``_value` tokens will be sended to `_to``

## Voting 






#### ```up(Voting.Poll _poll, address _voter, address _value, Token _shares, uint256 _count) returns ()```

    
        
* **_value**: voter variant value
        
* **_count**: how much votes are given
        
* **_shares**: token represents vote
        
* **_poll**: ref to `Poll` structure
        
    



Increase poll shares for given variant





#### ```kingOfMountain(Voting.Poll _poll) returns ()```

    
        
* **_poll**: ref to `Poll` structure
        
    



Calc poll of target and set current according     to high vote results





#### ```down(Voting.Poll _poll, address _voter, Token _shares, uint256 _count) returns ()```

    
        
* **_count**: how much shares will decreased
        
* **_poll**: ref to `Poll` structure
        
    



Decrease poll shares of given voter



