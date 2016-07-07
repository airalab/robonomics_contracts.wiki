* [AddressList](#addresslist-library)
* [AddressMap](#addressmap-library)
* [BoardOfDirectors](#boardofdirectors)
* [BoardOfDirectorsFund](#boardofdirectorsfund)
* [Builder](#builder)
* [BuilderCashFlow](#buildercashflow)
* [BuilderCore](#buildercore)
* [BuilderCrowdSale](#buildercrowdsale)
* [BuilderDAO](#builderdao)
* [BuilderDAOKnowledgeStorage](#builderdaoknowledgestorage)
* [BuilderDAOMarketRegulator](#builderdaomarketregulator)
* [BuilderKObject](#builderkobject)
* [BuilderKProcess](#builderkprocess)
* [BuilderKnowledgeStorage](#builderknowledgestorage)
* [BuilderMarket](#buildermarket)
* [BuilderMarketRuleConstant](#buildermarketruleconstant)
* [BuilderShareSale](#buildersharesale)
* [BuilderToken](#buildertoken)
* [BuilderTokenEmission](#buildertokenemission)
* [BuilderTokenEther](#buildertokenether)
* [BuilderTokenSpec](#buildertokenspec)
* [CashFlow](#cashflow)
* [Core](#core)
* [CoreModify](#coremodify)
* [CreatorCashFlow](#creatorcashflow-library)
* [CreatorCore](#creatorcore-library)
* [CreatorCrowdSale](#creatorcrowdsale-library)
* [CreatorDAOKnowledgeStorage](#creatordaoknowledgestorage-library)
* [CreatorDAOMarketAgent](#creatordaomarketagent-library)
* [CreatorDAOMarketRegulator](#creatordaomarketregulator-library)
* [CreatorInfo](#creatorinfo-library)
* [CreatorKObject](#creatorkobject-library)
* [CreatorKProcess](#creatorkprocess-library)
* [CreatorKnowledgeStorage](#creatorknowledgestorage-library)
* [CreatorMarket](#creatormarket-library)
* [CreatorMarketRuleConstant](#creatormarketruleconstant-library)
* [CreatorShareSale](#creatorsharesale-library)
* [CreatorToken](#creatortoken-library)
* [CreatorTokenEmission](#creatortokenemission-library)
* [CreatorTokenEther](#creatortokenether-library)
* [CreatorTokenSpec](#creatortokenspec-library)
* [CrowdSale](#crowdsale)
* [DAOKnowledgeStorage](#daoknowledgestorage)
* [DAOMarketAgent](#daomarketagent)
* [DAOMarketRegulator](#daomarketregulator)
* [FiniteTime](#finitetime)
* [KObject](#kobject)
* [KProcess](#kprocess)
* [Knowledge](#knowledge)
* [KnowledgeStorage](#knowledgestorage)
* [Lot](#lot)
* [Market](#market)
* [MarketAgent](#marketagent)
* [MarketRegulator](#marketregulator)
* [MarketRule](#marketrule)
* [MarketRuleConstant](#marketruleconstant)
* [Modify](#modify)
* [Mortal](#mortal)
* [Object](#object)
* [Owned](#owned)
* [Proposal](#proposal)
* [ProposalDoneReceiver](#proposaldonereceiver)
* [ShareSale](#sharesale)
* [TestCase](#testcase)
* [Token](#token)
* [TokenEmission](#tokenemission)
* [TokenEther](#tokenether)
* [TokenSpec](#tokenspec)
* [UnitTests](#unittests)
* [Voting](#voting-library)
* [Voting51](#voting51)

### AddressList `library`


Double linked list with address items
#### first
```js
first(_data) returns (address)
```

##### Parameters

1. `AddressList.Data _data` 

##### Returns

1. `address ` - 

#### last
```js
last(_data) returns (address)
```

##### Parameters

1. `AddressList.Data _data` 

##### Returns

1. `address ` - 

#### contains
```js
contains(_data, _item) returns (bool)
```
Chec list for element
##### Parameters

1. `AddressList.Data _data` is list storage ref
1. `address _item` is an element

##### Returns

1. `bool ` - `true` when element in list

#### next
```js
next(_data, _item) returns (address)
```
Next element of list
##### Parameters

1. `AddressList.Data _data` is list storage ref
1. `address _item` is current element of list

##### Returns

1. `address ` - next elemen of list

#### prev
```js
prev(_data, _item) returns (address)
```
Previous element of list
##### Parameters

1. `AddressList.Data _data` is list storage ref
1. `address _item` is current element of list

##### Returns

1. `address ` - previous element of list 

#### append
```js
append(_data, _item)
```
Append element to end of list
##### Parameters

1. `AddressList.Data _data` is list storage ref
1. `address _item` is a new list element  

#### append
```js
append(_data, _item, _to)
```
Append element to end of element
##### Parameters

1. `AddressList.Data _data` is list storage ref
1. `address _item` is a new list element  
1. `address _to` is a item element before new 

#### prepend
```js
prepend(_data, _item)
```
Prepend element to begin of list
##### Parameters

1. `AddressList.Data _data` is list storage ref
1. `address _item` is a new list element  

#### prepend
```js
prepend(_data, _item, _to)
```
Prepend element to element of list
##### Parameters

1. `AddressList.Data _data` is list storage ref
1. `address _item` is a new list element  
1. `address _to` is a item element before new 

#### remove
```js
remove(_data, _item)
```
Remove element from list
##### Parameters

1. `AddressList.Data _data` is list storage ref
1. `address _item` is a removed list element

#### replace
```js
replace(_data, _from, _to)
```
Replace element on list
##### Parameters

1. `AddressList.Data _data` is list storage ref
1. `address _from` is old element
1. `address _to` is a new element

#### swap
```js
swap(_data, _a, _b)
```
Swap two elements of list
##### Parameters

1. `AddressList.Data _data` is list storage ref
1. `address _a` is a first element
1. `address _b` is a second element


---

### AddressMap `library`


Iterable by index (string => address) mapping structure     with reverse resolve and fast element remove
#### get
```js
get(_data, _key) returns (address)
```
Get element by name
##### Parameters

1. `AddressMap.Data _data` is an map storage ref
1. `string _key` is a item key

##### Returns

1. `address ` - item value

#### getKey
```js
getKey(_data, _item) returns (string)
```


**Notice:**Get key of element

##### Parameters

1. `AddressMap.Data _data` is an map storage ref
1. `address _item` is a item

##### Returns

1. `string ` - item key

#### set
```js
set(_data, _key, _value)
```
Set element value for given key

**Notice:**by design you can't set different keys with same value

##### Parameters

1. `AddressMap.Data _data` is an map storage ref
1. `string _key` is a item key
1. `address _value` is a item value

#### remove
```js
remove(_data, _key)
```
Remove item from map by key
##### Parameters

1. `AddressMap.Data _data` is an map storage ref
1. `string _key` is and item key


---

### BoardOfDirectors



#### Constructor
```js
BoardOfDirectors(_dao_core, _shares, _credits)
```
Board of directors constructor
##### Parameters

1. `Core _dao_core` is a DAO core register
1. `Token _shares` is a share holders token
1. `Token _credits` is a fund token

#### removeCoreModule
```js
removeCoreModule(_name, _description, _start_time, _duration_sec)
```
Make a proposal for remove module from DAO register
##### Parameters

1. `string _name` is a module name
1. `string _description` is a proposal description
1. `uint256 _start_time` is start time of voting
1. `uint256 _duration_sec` is duration of voting

#### setCoreModule
```js
setCoreModule(_name, _module, _interface, _constant, _description, _start_time, _duration_sec)
```
Make a proposal for set new module for the DAO register 
##### Parameters

1. `string _name` is a module name
1. `address _module` is a module address
1. `string _interface` is a link for module interface
1. `bool _constant` is a flag for constant modules
1. `string _description` is a proposal description
1. `uint256 _start_time` is start time of voting
1. `uint256 _duration_sec` is duration of voting

#### fund
```js
fund(_target, _value, _description, _start_time, _duration_sec)
```
Make a proposal for funding address
##### Parameters

1. `address _target` is a target of fund
1. `uint256 _value` is a value of fund
1. `string _description` is a proposal description
1. `uint256 _start_time` is start time of voting
1. `uint256 _duration_sec` is duration of voting

#### proposalDone
```js
proposalDone(_index)
```
Service callback function for proposal done tracking
##### Parameters

1. `uint256 _index` 

#### pollUp
```js
pollUp(_new_voting, _count)
```
Vote for the new directors token

**Notice:**shares should be approved for this contract

##### Parameters

1. `Token _new_voting` is a new voting token
1. `uint256 _count` is a count of shares

#### pollDown
```js
pollDown(_count)
```
Refund shares
##### Parameters

1. `uint256 _count` is a count of refunded shares

#### checkVotingToken
```js
checkVotingToken()
```


---

### BoardOfDirectorsFund



#### Constructor
```js
BoardOfDirectorsFund(_target, _value)
```

##### Parameters

1. `address _target` 
1. `uint256 _value` 


---

### Builder
Builder based contract


#### Constructor
```js
Builder(_buildingCostWei, _cashflow, _proposal)
```
Builder constructor
##### Parameters

1. `uint256 _buildingCostWei` is module name
1. `address _cashflow` is address cashflow
1. `address _proposal` is address proposal

#### getLastContract
```js
getLastContract() returns (address)
```
Get last address
##### Returns

1. `address ` - last address contract

#### setCashflow
```js
setCashflow(_cashflow)
```
Set cashflow
##### Parameters

1. `address _cashflow` is address cashflow

#### setProposal
```js
setProposal(_proposal)
```
Set proposal
##### Parameters

1. `address _proposal` is address proposal

#### setCost
```js
setCost(_buildingCostWei)
```
Set building cost
##### Parameters

1. `uint256 _buildingCostWei` is cost

#### deal
```js
deal(_contract)
```
Payment for builded contract and a request for release of shares

**Notice:**Called after builded contract

##### Parameters

1. `address _contract` is address contract


---

### BuilderCashFlow
BuilderCashFlow contract


#### Constructor
```js
BuilderCashFlow(_buildingCost, _cashflow, _proposal)
```

##### Parameters

1. `uint256 _buildingCost` 
1. `address _cashflow` 
1. `address _proposal` 

#### create
```js
create(_credits, _shares) returns (address)
```
Run script creation contract
##### Parameters

1. `address _credits` is address credits token
1. `address _shares` is address shares token

##### Returns

1. `address ` - address new contract


---

### BuilderCore
BuilderCore contract


#### Constructor
```js
BuilderCore(_buildingCost, _cashflow, _proposal)
```

##### Parameters

1. `uint256 _buildingCost` 
1. `address _cashflow` 
1. `address _proposal` 

#### create
```js
create(_name, _description) returns (address)
```
Run script creation contract
##### Parameters

1. `string _name` is DAO name
1. `string _description` is DAO description

##### Returns

1. `address ` - address new contract


---

### BuilderCrowdSale
BuilderStart contract


#### Constructor
```js
BuilderCrowdSale(_buildingCost, _cashflow, _proposal)
```

##### Parameters

1. `uint256 _buildingCost` 
1. `address _cashflow` 
1. `address _proposal` 

#### create
```js
create(_cashflow, _sale, _start_time_sec, _duration_sec, _start_price, _step, _period_sec, _min_value, _end_value) returns (address)
```
Run script creation contract
##### Parameters

1. `address _cashflow` is a cashflow contract
1. `address _sale` is a saled token
1. `uint256 _start_time_sec` is start time  in seconds
1. `uint256 _duration_sec` is a duration in seconds
1. `uint256 _start_price` is a start price of shares in credits
1. `uint256 _step` is a step of price in percents
1. `uint256 _period_sec` is a period of price step in seconds
1. `uint256 _min_value` is a minimal received value of credits for success finish
1. `uint256 _end_value` is a complete value of credits for success termination

##### Returns

1. `address ` - address new contract


---

### BuilderDAO



#### Constructor
```js
BuilderDAO(_price, _cashflow, _proposal)
```

##### Parameters

1. `uint256 _price` 
1. `address _cashflow` 
1. `address _proposal` 

#### create
```js
create(_dao_name, _dao_description, _shares_name, _shares_symbol, _shares_count)
```

##### Parameters

1. `string _dao_name` 
1. `string _dao_description` 
1. `string _shares_name` 
1. `string _shares_symbol` 
1. `uint256 _shares_count` 


---

### BuilderDAOKnowledgeStorage
BuilderDAOKnowledgeStorage contract


#### Constructor
```js
BuilderDAOKnowledgeStorage(_buildingCost, _cashflow, _proposal)
```

##### Parameters

1. `uint256 _buildingCost` 
1. `address _cashflow` 
1. `address _proposal` 

#### create
```js
create(_thesaurus, _shares) returns (address)
```
Run script creation contract
##### Parameters

1. `address _thesaurus` is address thesaurus
1. `address _shares` is address shares token

##### Returns

1. `address ` - address new contract


---

### BuilderDAOMarketRegulator
BuilderDAOMarketRegulator contract


#### Constructor
```js
BuilderDAOMarketRegulator(_buildingCost, _cashflow, _proposal)
```

##### Parameters

1. `uint256 _buildingCost` 
1. `address _cashflow` 
1. `address _proposal` 

#### create
```js
create(_shares, _core, _market, _dao_credits) returns (address)
```
Run script creation contract
##### Parameters

1. `address _shares` is address shares token
1. `address _core` is DAO core address
1. `address _market` is DAO market address
1. `address _dao_credits` is address credits token

##### Returns

1. `address ` - address new contract


---

### BuilderKObject
BuilderKObject contract


#### Constructor
```js
BuilderKObject(_buildingCost, _cashflow, _proposal)
```

##### Parameters

1. `uint256 _buildingCost` 
1. `address _cashflow` 
1. `address _proposal` 

#### create
```js
create() returns (address)
```
Run script creation contract
##### Returns

1. `address ` - address new contract


---

### BuilderKProcess
BuilderKProcess contract


#### Constructor
```js
BuilderKProcess(_buildingCost, _cashflow, _proposal)
```

##### Parameters

1. `uint256 _buildingCost` 
1. `address _cashflow` 
1. `address _proposal` 

#### create
```js
create() returns (address)
```
Run script creation contract
##### Returns

1. `address ` - address new contract


---

### BuilderKnowledgeStorage
BuilderKnowledgeStorage contract


#### Constructor
```js
BuilderKnowledgeStorage(_buildingCost, _cashflow, _proposal)
```

##### Parameters

1. `uint256 _buildingCost` 
1. `address _cashflow` 
1. `address _proposal` 

#### create
```js
create() returns (address)
```
Run script creation contract
##### Returns

1. `address ` - address new contract


---

### BuilderMarket
BuilderMarket contract


#### Constructor
```js
BuilderMarket(_buildingCost, _cashflow, _proposal)
```

##### Parameters

1. `uint256 _buildingCost` 
1. `address _cashflow` 
1. `address _proposal` 

#### create
```js
create() returns (address)
```
Run script creation contract
##### Returns

1. `address ` - address new contract


---

### BuilderMarketRuleConstant
BuilderMarketRuleConstant contract


#### Constructor
```js
BuilderMarketRuleConstant(_buildingCost, _cashflow, _proposal)
```

##### Parameters

1. `uint256 _buildingCost` 
1. `address _cashflow` 
1. `address _proposal` 

#### create
```js
create(_emission) returns (address)
```
Run script creation contract
##### Parameters

1. `uint256 _emission` is how amount of tokens should be emissed

##### Returns

1. `address ` - address new contract


---

### BuilderShareSale
ShareSale contract builder


#### Constructor
```js
BuilderShareSale(_buildingCost, _cashflow, _proposal)
```

##### Parameters

1. `uint256 _buildingCost` 
1. `address _cashflow` 
1. `address _proposal` 

#### create
```js
create(_target, _etherFund, _shares, _price_wei) returns (address)
```
Run script creation contract
##### Parameters

1. `address _target` is a target of funds
1. `address _etherFund` is a ether wallet token
1. `address _shares` is a shareholders token contract 
1. `uint256 _price_wei` is price of one share in wei

##### Returns

1. `address ` - address new contract


---

### BuilderToken
BuilderToken contract


#### Constructor
```js
BuilderToken(_buildingCost, _cashflow, _proposal)
```

##### Parameters

1. `uint256 _buildingCost` 
1. `address _cashflow` 
1. `address _proposal` 

#### create
```js
create(_name, _symbol, _decimals, _count) returns (address)
```
Run script creation contract
##### Parameters

1. `string _name` is name token
1. `string _symbol` is symbol token
1. `uint8 _decimals` is fixed point position
1. `uint256 _count` is count of tokens exist

##### Returns

1. `address ` - address new contract


---

### BuilderTokenEmission
BuilderTokenEmission contract


#### Constructor
```js
BuilderTokenEmission(_buildingCost, _cashflow, _proposal)
```

##### Parameters

1. `uint256 _buildingCost` 
1. `address _cashflow` 
1. `address _proposal` 

#### create
```js
create(_name, _symbol, _decimals, _start_count) returns (address)
```
Run script creation contract
##### Parameters

1. `string _name` is name token
1. `string _symbol` is symbol token
1. `uint8 _decimals` is fixed point position
1. `uint256 _start_count` is count of tokens exist

##### Returns

1. `address ` - address new contract


---

### BuilderTokenEther
BuilderTokenEther contract


#### Constructor
```js
BuilderTokenEther(_buildingCost, _cashflow, _proposal)
```

##### Parameters

1. `uint256 _buildingCost` 
1. `address _cashflow` 
1. `address _proposal` 

#### create
```js
create(_name, _symbol) returns (address)
```
Run script creation contract
##### Parameters

1. `string _name` is name token
1. `string _symbol` is symbol token

##### Returns

1. `address ` - address new contract


---

### BuilderTokenSpec
BuilderTokenSpec contract


#### Constructor
```js
BuilderTokenSpec(_buildingCost, _cashflow, _proposal)
```

##### Parameters

1. `uint256 _buildingCost` 
1. `address _cashflow` 
1. `address _proposal` 

#### create
```js
create(_name, _symbol, _decimals, _count, _spec) returns (address)
```
Run script creation contract
##### Parameters

1. `string _name` is name token
1. `string _symbol` is symbol token
1. `uint8 _decimals` is fixed point position
1. `uint256 _count` is count of tokens exist
1. `address _spec` is specification

##### Returns

1. `address ` - address new contract


---

### CashFlow



#### Constructor
```js
CashFlow(_credits, _shares)
```

##### Parameters

1. `address _credits` 
1. `address _shares` 

#### nominalSharePrice
```js
nominalSharePrice() returns (uint256)
```
Nominal price of one share in credits
##### Returns

1. `uint256 ` - amount of credits in one share

#### proposal
```js
proposal(_target, _total, _description) returns (Proposal)
```
Initial new proposal
##### Parameters

1. `address _target` is a destination address
1. `uint256 _total` is a credits goal
1. `string _description` is a short description of new proposal

##### Returns

1. `Proposal ` - proposal address

#### fund
```js
fund(_proposal, _value)
```
Vote for the proposal
##### Parameters

1. `Proposal _proposal` is an proposal instance
1. `uint256 _value` is a count of given shares

#### refund
```js
refund(_proposal, _value)
```
Refund shares from proposal 

**Notice:**target proposal should be open

##### Parameters

1. `Proposal _proposal` is a proposal instance 
1. `uint256 _value` is how amount shares will be refunded

#### fundback
```js
fundback(_proposal, _value)
```
Request for release shares by sending
##### Parameters

1. `Proposal _proposal` is a proposal instance
1. `uint256 _value` is a value of returned credits


---

### Core
The DAO core contract basicaly describe the organisation and contain:         agent storage,         infrastructure nodes,         contract templates


#### Constructor
```js
Core(_name, _description)
```
DAO constructor
##### Parameters

1. `string _name` is a DAO name
1. `string _description` is a short DAO description

#### contains
```js
contains(_module) returns (bool)
```
Fast module exist check
##### Parameters

1. `address _module` is a module address

##### Returns

1. `bool ` - `true` wnen core contains module

#### isConstant
```js
isConstant(_name) returns (bool)
```
Check for module have permanent name
##### Parameters

1. `string _name` is a module name

##### Returns

1. `bool ` - `true` when module have permanent name

#### getModule
```js
getModule(_name) returns (address)
```
Get module by name
##### Parameters

1. `string _name` is module name

##### Returns

1. `address ` - module address

#### getModuleName
```js
getModuleName(_module) returns (string)
```
Get module name by address
##### Parameters

1. `address _module` is a module address

##### Returns

1. `string ` - module name

#### firstModule
```js
firstModule() returns (address)
```
Get first module
##### Returns

1. `address ` - first address

#### nextModule
```js
nextModule(_current) returns (address)
```
Get next module
##### Parameters

1. `address _current` is an current address

##### Returns

1. `address ` - next address

#### setModule
```js
setModule(_name, _module, _interface, _constant)
```
Set new module for given name
##### Parameters

1. `string _name` infrastructure node name
1. `address _module` infrastructure node address
1. `string _interface` node interface URI
1. `bool _constant` have a `true` value when you create permanent name of module

#### removeModule
```js
removeModule(_name)
```
Remove module by name
##### Parameters

1. `string _name` module name


---

### CoreModify
DAO Core modificator

  It's contract can modify core by set/remove modules
#### Constructor
```js
CoreModify(_target)
```

##### Parameters

1. `Core _target` 

#### modify
```js
modify()
```

#### setModule
```js
setModule(_name, _module, _interface, _constant)
```
Set core module
##### Parameters

1. `string _name` is a module name
1. `address _module` is a module address
1. `string _interface` is a module interface
1. `bool _constant` is a flag for set module constant

#### removeModule
```js
removeModule(_name)
```
Remove module from core register
##### Parameters

1. `string _name` is a module name


---

### CreatorCashFlow `library`



#### create
```js
create(_credits, _shares) returns (CashFlow)
```

##### Parameters

1. `address _credits` 
1. `address _shares` 

##### Returns

1. `CashFlow ` - 

#### version
```js
version() returns (string)
```

##### Returns

1. `string ` - 

#### interface
```js
interface() returns (string)
```

##### Returns

1. `string ` - 


---

### CreatorCore `library`



#### create
```js
create(_name, _description) returns (Core)
```

##### Parameters

1. `string _name` 
1. `string _description` 

##### Returns

1. `Core ` - 

#### version
```js
version() returns (string)
```

##### Returns

1. `string ` - 

#### interface
```js
interface() returns (string)
```

##### Returns

1. `string ` - 


---

### CreatorCrowdSale `library`



#### create
```js
create(_cashflow, _sale, _start_time_sec, _duration_sec, _start_price, _step, _period_sec, _min_value, _end_value) returns (CrowdSale)
```

##### Parameters

1. `address _cashflow` 
1. `address _sale` 
1. `uint256 _start_time_sec` 
1. `uint256 _duration_sec` 
1. `uint256 _start_price` 
1. `uint256 _step` 
1. `uint256 _period_sec` 
1. `uint256 _min_value` 
1. `uint256 _end_value` 

##### Returns

1. `CrowdSale ` - 

#### version
```js
version() returns (string)
```

##### Returns

1. `string ` - 

#### interface
```js
interface() returns (string)
```

##### Returns

1. `string ` - 


---

### CreatorDAOKnowledgeStorage `library`



#### create
```js
create(_thesaurus, _shares) returns (DAOKnowledgeStorage)
```

##### Parameters

1. `address _thesaurus` 
1. `address _shares` 

##### Returns

1. `DAOKnowledgeStorage ` - 

#### version
```js
version() returns (string)
```

##### Returns

1. `string ` - 

#### interface
```js
interface() returns (string)
```

##### Returns

1. `string ` - 


---

### CreatorDAOMarketAgent `library`



#### create
```js
create(_regulator) returns (DAOMarketAgent)
```

##### Parameters

1. `address _regulator` 

##### Returns

1. `DAOMarketAgent ` - 

#### version
```js
version() returns (string)
```

##### Returns

1. `string ` - 

#### interface
```js
interface() returns (string)
```

##### Returns

1. `string ` - 


---

### CreatorDAOMarketRegulator `library`



#### create
```js
create(_shares, _core, _market, _dao_credits) returns (DAOMarketRegulator)
```

##### Parameters

1. `address _shares` 
1. `address _core` 
1. `address _market` 
1. `address _dao_credits` 

##### Returns

1. `DAOMarketRegulator ` - 

#### version
```js
version() returns (string)
```

##### Returns

1. `string ` - 

#### interface
```js
interface() returns (string)
```

##### Returns

1. `string ` - 


---

### CreatorInfo `library`



#### version
```js
version() returns (string)
```
Get version of created contract
##### Returns

1. `string ` - 

#### interface
```js
interface() returns (string)
```
Get ABI of created contract
##### Returns

1. `string ` - 


---

### CreatorKObject `library`



#### create
```js
create() returns (KObject)
```

##### Returns

1. `KObject ` - 

#### version
```js
version() returns (string)
```

##### Returns

1. `string ` - 

#### interface
```js
interface() returns (string)
```

##### Returns

1. `string ` - 


---

### CreatorKProcess `library`



#### create
```js
create() returns (KProcess)
```

##### Returns

1. `KProcess ` - 

#### version
```js
version() returns (string)
```

##### Returns

1. `string ` - 

#### interface
```js
interface() returns (string)
```

##### Returns

1. `string ` - 


---

### CreatorKnowledgeStorage `library`



#### create
```js
create() returns (KnowledgeStorage)
```

##### Returns

1. `KnowledgeStorage ` - 

#### version
```js
version() returns (string)
```

##### Returns

1. `string ` - 

#### interface
```js
interface() returns (string)
```

##### Returns

1. `string ` - 


---

### CreatorMarket `library`



#### create
```js
create() returns (Market)
```

##### Returns

1. `Market ` - 

#### version
```js
version() returns (string)
```

##### Returns

1. `string ` - 

#### interface
```js
interface() returns (string)
```

##### Returns

1. `string ` - 


---

### CreatorMarketRuleConstant `library`



#### create
```js
create(_emission) returns (MarketRuleConstant)
```

##### Parameters

1. `uint256 _emission` 

##### Returns

1. `MarketRuleConstant ` - 

#### version
```js
version() returns (string)
```

##### Returns

1. `string ` - 

#### interface
```js
interface() returns (string)
```

##### Returns

1. `string ` - 


---

### CreatorShareSale `library`



#### create
```js
create(_target, _etherFund, _shares, _price_wei) returns (ShareSale)
```

##### Parameters

1. `address _target` 
1. `address _etherFund` 
1. `address _shares` 
1. `uint256 _price_wei` 

##### Returns

1. `ShareSale ` - 

#### version
```js
version() returns (string)
```

##### Returns

1. `string ` - 

#### interface
```js
interface() returns (string)
```

##### Returns

1. `string ` - 


---

### CreatorToken `library`



#### create
```js
create(_name, _symbol, _decimals, _count) returns (Token)
```

##### Parameters

1. `string _name` 
1. `string _symbol` 
1. `uint8 _decimals` 
1. `uint256 _count` 

##### Returns

1. `Token ` - 

#### version
```js
version() returns (string)
```

##### Returns

1. `string ` - 

#### interface
```js
interface() returns (string)
```

##### Returns

1. `string ` - 


---

### CreatorTokenEmission `library`



#### create
```js
create(_name, _symbol, _decimals, _start_count) returns (TokenEmission)
```

##### Parameters

1. `string _name` 
1. `string _symbol` 
1. `uint8 _decimals` 
1. `uint256 _start_count` 

##### Returns

1. `TokenEmission ` - 

#### version
```js
version() returns (string)
```

##### Returns

1. `string ` - 

#### interface
```js
interface() returns (string)
```

##### Returns

1. `string ` - 


---

### CreatorTokenEther `library`



#### create
```js
create(_name, _symbol) returns (TokenEther)
```

##### Parameters

1. `string _name` 
1. `string _symbol` 

##### Returns

1. `TokenEther ` - 

#### version
```js
version() returns (string)
```

##### Returns

1. `string ` - 

#### interface
```js
interface() returns (string)
```

##### Returns

1. `string ` - 


---

### CreatorTokenSpec `library`



#### create
```js
create(_name, _symbol, _decimals, _count, _spec) returns (TokenSpec)
```

##### Parameters

1. `string _name` 
1. `string _symbol` 
1. `uint8 _decimals` 
1. `uint256 _count` 
1. `address _spec` 

##### Returns

1. `TokenSpec ` - 

#### version
```js
version() returns (string)
```

##### Returns

1. `string ` - 

#### interface
```js
interface() returns (string)
```

##### Returns

1. `string ` - 


---

### CrowdSale



#### Constructor
```js
CrowdSale(_cashflow, _sale, _start_time_sec, _duration_sec, _start_price, _step, _period_sec, _min_value, _end_value)
```
Crowdsale contract constructor
##### Parameters

1. `address _cashflow` is a Cashflow address for send given credits of success end
1. `address _sale` is a saled token
1. `uint256 _start_time_sec` is a start time of Crowdsale in UNIX time
1. `uint256 _duration_sec` is a duration of Crowdsale in seconds
1. `uint256 _start_price` is a start price of one `_sale` token in cashflow credits
1. `uint256 _step` is a step of price up in percent
1. `uint256 _period_sec` is a period of price grown in seconds
1. `uint256 _min_value` is a minimal value for successfull Crowdsale ending
1. `uint256 _end_value` is a value when given for immediate Crowdsale ending

#### deal
```js
deal()
```
This method is called when user accept

**Notice:**Some credits should be approved for before call 

#### priceCalc
```js
priceCalc()
```

#### done
```js
done()
```
This internal method should be called when closed success
#### fail
```js
fail()
```
This internal method should be called when closed fail
#### refund
```js
refund()
```
Refund sended credits when is fail

---

### DAOKnowledgeStorage



#### Constructor
```js
DAOKnowledgeStorage(_thesaurus, _shares)
```

##### Parameters

1. `address _thesaurus` 
1. `address _shares` 

#### update
```js
update(_termName)
```
Calc poll of target term and set thesaurus according     to high vote results
##### Parameters

1. `string _termName` the name of calc term

#### pollUp
```js
pollUp(_termName, _value, _count)
```
Increase poll for given term

**Notice:**Given knownledge should be delegated to me

##### Parameters

1. `string _termName` name of term
1. `Knowledge _value` knowledge presents given term
1. `uint256 _count` how much shares given for increase

#### pollDown
```js
pollDown(_termName, _count)
```
Decrease shares for given term
##### Parameters

1. `string _termName` name of term
1. `uint256 _count` count of refunded shares


---

### DAOMarketAgent



#### Constructor
```js
DAOMarketAgent(_regulator)
```

##### Parameters

1. `address _regulator` 

#### deal
```js
deal(_lot) returns (bool)
```
Take a deal by given lot
##### Parameters

1. `Lot _lot` target lot address

##### Returns

1. `bool ` - `true` when deal is ok


---

### DAOMarketRegulator
The DAO market regulator is a market regulator with voting procedure


#### currentRuleOf
```js
currentRuleOf(_asset) returns (address)
```
Rule by asset getter
##### Parameters

1. `address _asset` is asset address

##### Returns

1. `address ` - rule address or `0x` when no rule setted

#### Constructor
```js
DAOMarketRegulator(_shares, _core, _market, _dao_credits)
```
DAO Market regulator
##### Parameters

1. `address _shares` is a share holders token for voting actions
1. `address _core` is a DAO core ref for asset exist checks
1. `address _market` is a DAO market address
1. `address _dao_credits` is a common traded asset

#### sale
```js
sale(_sale, _quantity, _price) returns (Lot)
```
Append new lot into the market for sale
##### Parameters

1. `Token _sale` the token to sale by this lot
1. `uint256 _quantity` amount of tokens to sale;
1. `uint256 _price` price of one in credits 

##### Returns

1. `Lot ` - new lot address

#### buy
```js
buy(_buy, _quantity, _price) returns (Lot)
```
Append new lot into the market for buy
##### Parameters

1. `Token _buy` the token to buy by this lot
1. `uint256 _quantity` amount of tokens to sale;
1. `uint256 _price` price of one in credits 

##### Returns

1. `Lot ` - new lot address

#### sign
```js
sign() returns (MarketAgent)
```
Sign a contract with sender for trading on market
##### Returns

1. `MarketAgent ` - `MarketAgent` instance

#### notifyDeal
```js
notifyDeal(_lot)
```
Deal notify callback, market regulation is maked according      the rules taked from poll stack
##### Parameters

1. `Lot _lot` is deal description

#### pollUp
```js
pollUp(_asset, _rule, _count)
```
Increase poll for given asset
##### Parameters

1. `address _asset` asset for applying the rule
1. `MarketRule _rule` the rule is maked for given asset
1. `uint256 _count` how much shares given for increase

#### pollDown
```js
pollDown(_asset, _count)
```
Decrease poll for given asset
##### Parameters

1. `address _asset` asset for applying the rule
1. `uint256 _count` count of refunded shares


---

### FiniteTime


Finite time contract
#### Constructor
```js
FiniteTime(_start_sec, _duration_sec)
```

##### Parameters

1. `uint256 _start_sec` 
1. `uint256 _duration_sec` 

#### checkTime
```js
checkTime()
```
This method runs start and finish events
#### onStart
```js
onStart()
```

#### onFinish
```js
onFinish()
```


---

### KObject



#### Constructor
```js
KObject()
```

#### propertyLength
```js
propertyLength() returns (uint256)
```

##### Returns

1. `uint256 ` - 

#### insertProperty
```js
insertProperty(_name, _value)
```


**Notice:**Insert new property value by name.If the same name exist value will be replaced.

##### Parameters

1. `string _name` name of property
1. `string _value` property value

#### getProperty
```js
getProperty(_name) returns (string)
```
Get property by name
##### Parameters

1. `string _name` property name

##### Returns

1. `string ` - 

#### componentLength
```js
componentLength() returns (uint256)
```

##### Returns

1. `uint256 ` - 

#### appendComponent
```js
appendComponent(_component)
```

##### Parameters

1. `KObject _component` 

#### getComponent
```js
getComponent(_index) returns (KObject)
```

##### Parameters

1. `uint256 _index` 

##### Returns

1. `KObject ` - 

#### isEqual
```js
isEqual(_to) returns (bool)
```


**Notice:**Comparation function over knowledge objects describe equal object, the equal objects has: - equal properties - equal components

##### Parameters

1. `Knowledge _to` 

##### Returns

1. `bool ` - 

#### isEqualProperties
```js
isEqualProperties(_to) returns (bool)
```

##### Parameters

1. `KObject _to` 

##### Returns

1. `bool ` - 

#### isEqualComponents
```js
isEqualComponents(_to) returns (bool)
```

##### Parameters

1. `KObject _to` 

##### Returns

1. `bool ` - 


---

### KProcess



#### Constructor
```js
KProcess()
```

#### morphismLength
```js
morphismLength() returns (uint256)
```

##### Returns

1. `uint256 ` - 

#### append
```js
append(_knowledge)
```


**Notice:**Append knowledge into line

##### Parameters

1. `Knowledge _knowledge` new item of `morphism` list

#### get
```js
get(_index) returns (Knowledge)
```


**Notice:**Get knowledge by position

##### Parameters

1. `uint256 _index` knowledge position in `morphism`

##### Returns

1. `Knowledge ` - 

#### isEqual
```js
isEqual(_to) returns (bool)
```

##### Parameters

1. `Knowledge _to` 

##### Returns

1. `bool ` - 


---

### Knowledge



#### Constructor
```js
Knowledge(_type)
```

##### Parameters

1. `int8 _type` 

#### isEqual
```js
isEqual(_to) returns (bool)
```


**Notice:**Generic Knowledge comparation procedure

##### Parameters

1. `Knowledge _to` compared knowledge address

##### Returns

1. `bool ` - `true` when knowledges is equal


---

### KnowledgeStorage
Contract for access to knowledges by index or term name


#### first
```js
first() returns (Knowledge)
```
Get first knowledge
##### Returns

1. `Knowledge ` - first knowledge of list

#### next
```js
next(_current) returns (Knowledge)
```
Get next knowledge of list
##### Parameters

1. `Knowledge _current` is a current knowledge

##### Returns

1. `Knowledge ` - next knowledge

#### get
```js
get(_name) returns (Knowledge)
```
Get knowledge by name
##### Parameters

1. `string _name` is a knowledge name

##### Returns

1. `Knowledge ` - knowledge address

#### getName
```js
getName(_knowledge) returns (string)
```
Get name of knowledge
##### Parameters

1. `Knowledge _knowledge` is a knowledge address

##### Returns

1. `string ` - knowledge name

#### set
```js
set(_name, _knowledge)
```
Append new knowledge into thesaurus

**Notice:**knowledge with the same name will be replaced

##### Parameters

1. `string _name` knowledge name
1. `Knowledge _knowledge` knowledge address


---

### Lot
Token lot for market       presents available deal based on token transfers


#### Constructor
```js
Lot(_seller, _sale, _buy, _quantity_sale, _quantity_buy)
```
Market lot contruction
##### Parameters

1. `address _seller` is a seller address
1. `address _sale` the token to sale by this lot
1. `address _buy` the token to buy by this lot
1. `uint256 _quantity_sale` amount of tokens to sale;
1. `uint256 _quantity_buy` amount of tokens to buy 

#### deal
```js
deal(_buyer) returns (bool)
```
Lot deal method with buyer in argument
##### Parameters

1. `address _buyer` address of buyer

##### Returns

1. `bool ` - `true` when deal is success

#### deal
```js
deal() returns (bool)
```
Lot deal with buyer is a `sender`, see deal(address)
##### Returns

1. `bool ` - 


---

### Market
Token based market contract


#### setRegulator
```js
setRegulator(_enable)
```
Market mode modifier, the regulator disabled by defaul allow anyone place lot on market     in another case only owner can place a lot, this sute is used for market regulator
##### Parameters

1. `bool _enable` is new regulator mode value

#### first
```js
first() returns (Lot)
```
Take a first lot from market
##### Returns

1. `Lot ` - first lot

#### next
```js
next(_current) returns (Lot)
```
Take next lot from market
##### Parameters

1. `Lot _current` is a current lot

##### Returns

1. `Lot ` - next lot

#### contains
```js
contains(_lot) returns (bool)
```
Check for lot placed on market
##### Parameters

1. `Lot _lot` is a lot

##### Returns

1. `bool ` - `true` when lot already placed on

#### append
```js
append(_seller, _sale, _buy, _quantity_sale, _quantity_buy) returns (Lot)
```
Append new lot into market lot list
##### Parameters

1. `address _seller` is a seller address
1. `address _sale` the token to sale by this lot
1. `address _buy` the token to buy by this lot
1. `uint256 _quantity_sale` amount of tokens to sale;
1. `uint256 _quantity_buy` amount of tokens to buy 

##### Returns

1. `Lot ` - new lot address

#### remove
```js
remove(_lot)
```
Remove lot by address from market lot list

**Notice:**only seller can remove lot from market

##### Parameters

1. `Lot _lot` market lot address


---

### MarketAgent
The market agent interface,       market agent is contract presents a person on the market


#### deal
```js
deal(_lot) returns (bool)
```
Take a deal by given lot
##### Parameters

1. `Lot _lot` target lot address

##### Returns

1. `bool ` - `true` when deal is ok


---

### MarketRegulator
Market regulator abstract contract,       this contract creates market and `credits` token       for market trade


#### Constructor
```js
MarketRegulator(_market, _credits)
```

##### Parameters

1. `address _market` 
1. `address _credits` 

#### sign
```js
sign() returns (MarketAgent)
```
Sign a contract with sender for trading on market
##### Returns

1. `MarketAgent ` - `MarketAgent` instance

#### notifyDeal
```js
notifyDeal(_lot)
```
Deal notify callback, this called by market agent      after call deal of `Lot`
##### Parameters

1. `Lot _lot` is deal description


---

### MarketRule
The market rule interface 


#### getEmission
```js
getEmission(_deal) returns (uint256)
```
How amount of token emission needed when given lot is deal
##### Parameters

1. `Lot _deal` lot address

##### Returns

1. `uint256 ` - count of emission token value


---

### MarketRuleConstant
The constant market rule, return constant emission value for every deal


#### Constructor
```js
MarketRuleConstant(_emission)
```

##### Parameters

1. `uint256 _emission` 

#### getEmission
```js
getEmission(_deal) returns (uint256)
```
How amount of token emission needed when given lot is deal
##### Parameters

1. `Lot _deal` lot address

##### Returns

1. `uint256 ` - count of emission token value


---

### Modify
Owned contract modificator

  It's abstract contract is a way to make some actions with `Owned` contract delayed.       The use case typically have three steps:         - create modify contract with owned target         - (optional) setup `Modify` contract         - delegate owned contract to `Modify` and `run()` modification
#### Constructor
```js
Modify(_target)
```
Contract constructor
##### Parameters

1. `Owned _target` is a owned target of modification

#### run
```js
run()
```
Modification runner

**Notice:**the `target` should be delegated to this first

#### modify
```js
modify()
```


---

### Mortal
Contract for objects that can be morder


#### kill
```js
kill()
```
Destroy contract and scrub a data

**Notice:**Only owner can kill me


---

### Object



#### 
```js
()
```


---

### Owned
Contract for object that have an owner


#### Constructor
```js
Owned()
```
Store owner on creation
#### delegate
```js
delegate(_owner)
```
Delegate contract to another person
##### Parameters

1. `address _owner` another person address


---

### Proposal



#### Constructor
```js
Proposal(_destination, _targetValue, _description)
```

##### Parameters

1. `address _destination` 
1. `uint256 _targetValue` 
1. `string _description` 

#### close
```js
close()
```

#### setSummaryShares
```js
setSummaryShares(_summary)
```

##### Parameters

1. `uint256 _summary` 

#### setSharesOf
```js
setSharesOf(_funder, _shares)
```

##### Parameters

1. `address _funder` 
1. `uint256 _shares` 

#### setBackValue
```js
setBackValue(_backValue)
```

##### Parameters

1. `uint256 _backValue` 

#### setRefunSharesOf
```js
setRefunSharesOf(_funder, _shares)
```

##### Parameters

1. `address _funder` 
1. `uint256 _shares` 

#### appendFunder
```js
appendFunder(_funder)
```

##### Parameters

1. `address _funder` 

#### setSharePrice
```js
setSharePrice(_sharePrice)
```

##### Parameters

1. `uint256 _sharePrice` 


---

### ProposalDoneReceiver



#### proposalDone
```js
proposalDone(_index)
```

##### Parameters

1. `uint256 _index` 


---

### ShareSale
Contract for direct sale shares for cashflow 


#### setPrice
```js
setPrice(_price_wei)
```
Set price of one share in Wei
##### Parameters

1. `uint256 _price_wei` is share price

#### Constructor
```js
ShareSale(_target, _etherFund, _shares, _price_wei)
```
Create the contract for given cashflow and start price

**Notice:**After creation you should send shares to contract for sale

##### Parameters

1. `address _target` is a target of funds
1. `address _etherFund` is a ether wallet token
1. `address _shares` is a shareholders token contract 
1. `uint256 _price_wei` is a price of one share

#### 
```js
()
```
This fallback method receive ethers and exchange available shares      by price, setted by owner.

**Notice:**only full packet of shares can be saled

#### kill
```js
kill()
```


---

### TestCase
Unit test interface 


#### run
```js
run() returns (bool)
```
This method contains single check      and returns true when all is OK 
##### Returns

1. `bool ` - 


---

### Token
Token contract represents any asset in digital economy


#### getBalance
```js
getBalance() returns (uint256)
```

##### Returns

1. `uint256 ` - available balance of `sender` account (self balance)

#### getBalance
```js
getBalance(_address) returns (uint256)
```
This method returns non zero result when sender is approved by     argument address and target address have non zero self balance
##### Parameters

1. `address _address` target address 

##### Returns

1. `uint256 ` - available for `sender` balance of given address

#### Constructor
```js
Token(_name, _symbol, _decimals, _count)
```

##### Parameters

1. `string _name` 
1. `string _symbol` 
1. `uint8 _decimals` 
1. `uint256 _count` 

#### transfer
```js
transfer(_to, _value) returns (bool)
```
Transfer self tokens to given address

**Notice:**`_value` tokens will be sended to `_to`

##### Parameters

1. `address _to` destination address
1. `uint256 _value` amount of token values to send

##### Returns

1. `bool ` - `true` when transfer done

#### transferFrom
```js
transferFrom(_from, _to, _value) returns (bool)
```
Transfer with approvement mechainsm

**Notice:**from `_from` will be sended `_value` tokens to `_to`

##### Parameters

1. `address _from` source address, `_value` tokens shold be approved for `sender`
1. `address _to` destination address
1. `uint256 _value` amount of token values to send 

##### Returns

1. `bool ` - `true` when transfer is done

#### approve
```js
approve(_address, _value)
```
Give to target address ability for self token manipulation without sending
##### Parameters

1. `address _address` target address
1. `uint256 _value` amount of token values for approving

#### unapprove
```js
unapprove(_address)
```
Reset count of tokens approved for given address
##### Parameters

1. `address _address` target address


---

### TokenEmission



#### Constructor
```js
TokenEmission(_name, _symbol, _decimals, _start_count)
```

##### Parameters

1. `string _name` 
1. `string _symbol` 
1. `uint8 _decimals` 
1. `uint256 _start_count` 

#### emission
```js
emission(_value)
```
Token emission

**Notice:**owner balance will be increased by `_value`

##### Parameters

1. `uint256 _value` amount of token values to emit

#### burn
```js
burn(_value)
```
Burn the token values from owner balance and from total

**Notice:**owner balance will be decreased by `_value`

##### Parameters

1. `uint256 _value` amount of token values for burn 


---

### TokenEther
Ethereum crypto currency extention for Token contract


#### Constructor
```js
TokenEther(_name, _symbol)
```

##### Parameters

1. `string _name` 
1. `string _symbol` 

#### withdraw
```js
withdraw(_value)
```
This is the way to withdraw money from token
##### Parameters

1. `uint256 _value` how many tokens withdraw from balance

#### refill
```js
refill()
```
This is the way to refill your token balance by ethers
#### 
```js
()
```
This method is called when money sended to contract address,     a synonym for refill()

---

### TokenSpec
Token with specification is a same as `Token` but       have a permanent link to presented asset


#### Constructor
```js
TokenSpec(_name, _symbol, _decimals, _count, _spec)
```
SpecToken constructor
##### Parameters

1. `string _name` is a token name
1. `string _symbol` is a token short name
1. `uint8 _decimals` is a fixed point position
1. `uint256 _count` is a start count of tokens
1. `address _spec` is a knowledge which present single token value 


---

### UnitTests



#### run
```js
run() returns (bool)
```

##### Returns

1. `bool ` - 


---

### Voting `library`


The library for voting actions.     This data contains stack of voters, its opinion and count of shares.
#### current
```js
current(_poll) returns (address)
```
Current high value poll
##### Parameters

1. `Voting.Poll _poll` ref to `Poll` structure

##### Returns

1. `address ` - current value

#### up
```js
up(_poll, _voter, _variant, _shares, _count)
```
Increase poll shares for given variant
##### Parameters

1. `Voting.Poll _poll` ref to `Poll` structure
1. `address _voter` 
1. `address _variant` voter variant value
1. `Token _shares` token represents vote
1. `uint256 _count` how much votes are given

#### down
```js
down(_poll, _voter, _shares, _count)
```
Decrease poll shares of given voter
##### Parameters

1. `Voting.Poll _poll` ref to `Poll` structure
1. `address _voter` 
1. `Token _shares` 
1. `uint256 _count` how much shares will decreased

#### shiftLeft
```js
shiftLeft(_poll, _variant)
```

##### Parameters

1. `Voting.Poll _poll` 
1. `address _variant` 

#### shiftRight
```js
shiftRight(_poll, _variant)
```

##### Parameters

1. `Voting.Poll _poll` 
1. `address _variant` 


---

### Voting51


The 51% voting
#### Constructor
```js
Voting51(_voting_token, _receiver)
```
Create voting contract for given voting token
##### Parameters

1. `Token _voting_token` is a token used for voting actions
1. `ProposalDoneReceiver _receiver` is a receiver for proposal done actions

#### proposal
```js
proposal(_target, _description, _start_time, _duration_sec)
```
Append new proposal for voting

**Notice:**only voters (accounts with positive voting token balance) can call it

##### Parameters

1. `address _target` is a proposal target
1. `string _description` is a proposal description
1. `uint256 _start_time` is a start time of voting
1. `uint256 _duration_sec` is a duration of voting

#### vote
```js
vote(_count)
```
Voting for current proposal

**Notice:**`voting_token` should be approved for voting

##### Parameters

1. `uint256 _count` is how amount of `voting_token` used

#### refund
```js
refund(_proposal, _count)
```
Refund voting tokens
##### Parameters

1. `uint256 _proposal` is a proposal id
1. `uint256 _count` is how amount of tokens should be refunded


---

