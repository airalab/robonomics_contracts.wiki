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

    







## Core 

The DAO core contract basicaly describe the organisation and contain: 	  agent storage, 	  infrastructure nodes, 	  contract templates




#### ```kill() returns ()```

    



Destroy contract and scrub a data

**Notice:** `Only owner can kill me`



#### ```removeNode(string _name) returns (address)```

    
        
* **_name**: node name
        
    

 **Return**: removed node address 

Remove node by name





#### ```getTemplateLength() returns (uint256)```

    









#### ```getNodeName(address _node) returns (string)```

    









#### ```removeTemplate(address _template) returns ()```

    
        
* **_template**: target template address
        
    



Remove template by address





#### ```getNodeLength() returns (uint256)```

    









#### ```delegate(address _owner) returns ()```

    
        
* **_owner**: another person address
        
    



Delegate contract to another person





#### ```removeNode(address _node) returns ()```

    
        
* **_node**: target node address
        
    



Remove node by address





#### ```removeTemplate(string _name) returns (address)```

    
        
* **_name**: template name
        
    

 **Return**: removed template address 

Remove template by name





#### ```setTemplate(string _name, address _template, string _interface) returns (address)```

    
        
* **_template**: contract template address
        
* **_interface**: contract template interface URI
        
* **_name**: contract template name
        
    



DAO templates setter

**Notice:** `set new template for given name, replaced address will returned`



#### ```getNode(string _name) returns (address)```

    









#### ```getTemplateName(address _node) returns (string)```

    









#### ```getNodeByIndex(uint256 _index) returns (address)```

    









#### ```getTemplateByIndex(uint256 _index) returns (address)```

    









#### ```setNode(string _name, address _node, string _interface) returns (address)```

    
        
* **_interface**: node interface URI
        
* **_node**: infrastructure node address
        
* **_name**: infrastructure node name
        
    



DAO nodes setter

**Notice:** `set new node for given name, replaced address will returned`



#### ```getStorage() returns (AgentStorage)```

    









#### ```getTemplate(string _name) returns (address)```

    









#### ```getName() returns (string)```

    









#### ```getFounder() returns (address)```

    









#### ```getDescription() returns (string)```

    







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





#### ```isEqual(Knowledge _to) returns (bool)```

    
        
* **_to**: compared knowledge address
        
    

 **Return**: `true` when knowledges is equal 



**Notice:** `Generic Knowledge comparation procedure`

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



## Thesaurus 






#### ```set(Thesaurus.Index _ix, string _name, Knowledge _knowledge) returns (Knowledge)```

    





**Notice:** `Insert knowledge by nameKnowledge instance with the same name will be replaced`



#### ```get(Thesaurus.Index _ix, string _name) returns (Knowledge)```

    







