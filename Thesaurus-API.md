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

    







## Finalable 

Contract can be frozed, e.g. specified functions (state changers)       can not be called in the future after call `froze` function




#### ```froze() returns ()```

    



Change contract state to `frozen` state

**Notice:** ``finalized` functions is unaccessable after call this`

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






#### ```kill() returns ()```

    



Destroy contract and scrub a data

**Notice:** `Only owner can kill me`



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





#### ```froze() returns ()```

    



Change contract state to `frozen` state

**Notice:** ``finalized` functions is unaccessable after call this`



#### ```isEqualObject(KObject _to) returns (bool)```

    





**Notice:** `Comparation function over knowledge objects describe equal object, the equal objects has: - equal properties - equal components`



#### ```propertyLength() returns (uint256)```

    









#### ```getComponent(uint256 _index) returns (KObject)```

    









#### ```isEqual(Knowledge _to) returns (bool)```

    
        
* **_to**: compared knowledge address
        
    

 **Return**: `true` when knowledges is equal 



**Notice:** `Generic Knowledge comparation procedure`

## KProcess 






#### ```kill() returns ()```

    



Destroy contract and scrub a data

**Notice:** `Only owner can kill me`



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



#### ```froze() returns ()```

    



Change contract state to `frozen` state

**Notice:** ``finalized` functions is unaccessable after call this`



#### ```morphismLength() returns (uint256)```

    









#### ```isEqual(Knowledge _to) returns (bool)```

    
        
* **_to**: compared knowledge address
        
    

 **Return**: `true` when knowledges is equal 



**Notice:** `Generic Knowledge comparation procedure`



#### ```isEqualProcess(KProcess _to) returns (bool)```

    







## Knowledge 






#### ```kill() returns ()```

    



Destroy contract and scrub a data

**Notice:** `Only owner can kill me`



#### ```delegate(address _owner) returns ()```

    
        
* **_owner**: another person address
        
    



Delegate contract to another person





#### ```froze() returns ()```

    



Change contract state to `frozen` state

**Notice:** ``finalized` functions is unaccessable after call this`



#### ```isEqual(Knowledge _to) returns (bool)```

    
        
* **_to**: compared knowledge address
        
    

 **Return**: `true` when knowledges is equal 



**Notice:** `Generic Knowledge comparation procedure`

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



## Thesaurus 






#### ```set(Thesaurus.Index _ix, string _name, Knowledge _knowledge) returns (Knowledge)```

    





**Notice:** `Insert knowledge by nameKnowledge instance with the same name will be replaced`



#### ```get(Thesaurus.Index _ix, string _name) returns (Knowledge)```

    







## ThesaurusPoll 






#### ```kill() returns ()```

    



Destroy contract and scrub a data

**Notice:** `Only owner can kill me`



#### ```delegate(address _owner) returns ()```

    
        
* **_owner**: another person address
        
    



Delegate contract to another person





#### ```pollDown(string _termName, uint256 _shares) returns ()```

    
        
* **_shares**: count of shares
        
* **_termName**: name of term
        
    



Decrease shares for given term





#### ```pollUp(string _termName, Knowledge _poll, uint256 _shares) returns ()```

    
        
* **_shares**: how much shares given for increase
        
* **_poll**: knowledge presents given term
        
* **_termName**: name of term
        
    



Increase poll for given term

**Notice:** `Given knownledge should be `finalized``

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

    



Synonym for approve(_address, 0)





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

