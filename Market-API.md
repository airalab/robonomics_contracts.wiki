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



#### ```delegate(address _owner) returns ()```

    
        
* **_owner**: another person address
        
    



Delegate contract to another person





#### ```removeLot(Lot _lot) returns ()```

    
        
* **_lot**: market lot address
        
    



Remove lot by address from market lot list





#### ```bestDeal(Token _buy, Token _sell, uint256 _value) returns (Lot)```

    
        
* **_value**: amount of tokens to buy
        
* **_sell**: the token to sell
        
* **_buy**: the token to buy
        
    

 **Return**: market lot address or zero if not found 

Take a best lot for given sale and buy tokens with minimal value

**Notice:** `The best lot is a cheapest lot`



#### ```appendLot(Lot _lot) returns ()```

    
        
* **_lot**: new market lot
        
    



Append new lot into market lot list



## MarketAgent 

Very usefull abstract contract       presents autonomous agent that use the market and self created tokens


## Mortal 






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

