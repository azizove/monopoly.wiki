Lien : https://github.com/sagap/sonar-solidity

### Architechture - Configuration

**SonarSolidity**: is a SonarQube static code analyzer for Solidity Smart Contracts.
To begin with you should install a SonarQube 7.2+ instance (https://www.sonarqube.org/downloads/)

### Features : 
Metrics (cognitive complexity, number of lines, number of contracts etc)

Magic Global Viariables : msg, tx, block

### Access restriction that can be configured 
- address type is a 160 bit value, storing wxternal contracts, keypairs
- public generates a function that can be accessed outside of the contract
- mapping (address => unit) public balances; complex datatype maps address to uint, like hastables
- event Sent (adress from, address to, uint amount); blockchain nodes listen for those events (ex: to listen to an event: call the constructor of the corresponding contract and then call Sent(): Coin.Sent().
- Gas, upon creatione each txn is charged with gas. Its purpose is to limit the amount of work requiredt to execute the txn and pay for this executon (gas_price * gas)
- Storage, key-value store, each account has persistent memory area. 
- Memory, cleared instance for each message call (**Memory is more COSTLY, the larger it grows) 
- EVM is a stack machine, Access to the stack is limited to the top 16 elements. 
-  Logs feature is used in Solidity to implement maps
- Selfdestruct, code of a contract is removedfrom the blockchain
- Function Types : internal (by default) ones can be alled inside the current contract; external functions can be passed via and returned from external function calls


### Solidity Rules implemented 
Common Rules 

1. Empty File  
2. MultiLine Comments Not Empty
3. Empty FUNCTION should be removed 
4. Contracts should not be empty 
5. Stringliterals should not be concatenated NOT FOR SOLIDITY
6. Boolean checks should not inverted 
7. Constants should come first in equality tests NOT FOR SOLIDITY
8. Variables not shadowed
9. An open curly brace should be at the end of the line 
10. Cognitive Complexity Rule 
11. Unused function parameters
12. Parameter names should not duplicate the names of their methods 
13. Variables should be defined in the blocks where they are used

Solidity Specific Rules 

1. Pragma (Solidity) version should be the latest 
2. Use string only for dynamically allocated date 
3. Function state mutability can be restricted to pure, if the function does not read,modify the state 
4. Specific constructor's visibility either public or internal 
5. Defining constructors as functions with the same name as the contract
6. is deprecated use ''constructor(...)''
7. Pragma does not exist
8. Deprecated suicide function
9. Avoid tx.Origin (it will be deprecated, the contract will not work well with multisig wallets, it can lead to security issues) 
10. For security reasons avoid sha3 in favor of keccak256
11. Access Restriction Rules: use modifiers pattern: In the beginning the required condition is checked. Afterwards the execution jumps back to the initial function. This behavior is indicated by an underscore (_;)
12. Guard Check Rule: The desired behavior of a smart contract would be to check for all requiredt circumstances and only proceed if everything is as intended. This rule ensures taht all parameters of public,external functions that are not pure or view are valideted with require()
13. String Comparison rule: for string comparison it is suggested to use keccak256 to check if the hashes of the strings are equal.
14. Gain access to data stored outside of the blockchain through an Oracle. The contract requesting info from an outside source, assembles a query and sends it in a txn to the oracle. The contract needs to have a callback function, so that oracle can deliver the result of the query. Include a check in the callback function so that only the specified oracle could call it. 
15. Transfer Ether Securely : There's an issue each time a send() function is called, since there is no semantics information yet
16. Randomnness : generating a random number, taking into account block, could introduce serious security vulnerabilities
17. **Lower Gas Bytes Rule: developers should use bytes instead of byte(), it's cheaper in therm of gas consumtion**
18. Checks Effects Rule : When handing over control flow to an external entity is important to guard your public functions. Specifically, issue is raised when external interactions; transfer, or send is not the last step of a public function
19. Tight Variable Packing: optimize gas consumption when storing or loading statically-size variables
20. ''var'' keyword is deprecated, two cases variable declaration and tuple assigment


