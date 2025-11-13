# Solidity Programming - Complete Beginner's Guide

Welcome to Solidity! This is the programming language for writing smart contracts on Ethereum.

---

## Table of Contents

1. [What is Solidity?](#what-is-solidity)
2. [Setting Up](#setting-up)
3. [Your First Smart Contract](#first-contract)
4. [Data Types](#data-types)
5. [Functions](#functions)
6. [State Variables](#state-variables)
7. [Visibility Modifiers](#visibility)
8. [Constructors](#constructors)
9. [Mappings and Arrays](#mappings-arrays)
10. [Events](#events)
11. [Modifiers](#modifiers)
12. [Complete Examples](#examples)

---

## What is Solidity?

**Solidity** is a programming language for writing **smart contracts** on Ethereum and EVM-compatible blockchains.

### What is a Smart Contract?

Think of it as:
- **Code that lives on the blockchain**
- **Self-executing** - runs automatically when conditions are met
- **Immutable** - once deployed, code cannot be changed
- **Transparent** - anyone can see the code
- **Trustless** - no intermediary needed

**Real-world analogy:**
```
Traditional Contract:
1. You and I sign a contract
2. If I break it, you sue me
3. Court enforces the contract
4. Requires lawyers, judges, trust

Smart Contract:
1. We agree on code
2. Deploy to blockchain
3. Code executes automatically
4. No lawyers, no courts, no trust needed
```

### Examples

```solidity
// Vending machine smart contract
contract VendingMachine {
  // If you pay 1 ETH, you get a soda
  // Automatic - no human needed!
}

// Lottery smart contract
contract Lottery {
  // Collect entries
  // Randomly select winner
  // Automatically pay winner
  // No one can cheat!
}

// Token smart contract
contract MyToken {
  // Create digital tokens
  // Transfer between users
  // Track all balances
  // Transparent and secure
}
```

---

## Setting Up

### Online (Recommended for Beginners)

**Remix IDE** - Browser-based Solidity IDE

1. Go to https://remix.ethereum.org
2. No installation needed!
3. Start coding immediately

### Local Setup (Advanced)

```bash
# Install Node.js first (https://nodejs.org)

# Install Hardhat (development framework)
npm install --save-dev hardhat

# Or install Truffle
npm install -g truffle
```

---

## Your First Smart Contract

Let's build a "Hello World" smart contract!

```solidity
// SPDX-License-Identifier: MIT
// Specifies the license (required)

pragma solidity ^0.8.0;
// Specifies Solidity version

// Define a contract (like a class in other languages)
contract HelloWorld {

  // State variable (stored on blockchain)
  string public message;

  // Constructor - runs once when deployed
  constructor() {
    message = "Hello, Blockchain World!";
  }

  // Function to update message
  function setMessage(string memory newMessage) public {
    message = newMessage;
  }

  // Function to get message (free to call)
  function getMessage() public view returns (string memory) {
    return message;
  }
}
```

### Let's Break It Down

```solidity
// SPDX-License-Identifier: MIT
```
- Specifies the license for the code
- MIT = open source, free to use
- Required by Solidity compiler

```solidity
pragma solidity ^0.8.0;
```
- Specifies which Solidity version to use
- `^0.8.0` means "0.8.0 or higher, but not 0.9.0"
- Different versions may have different features

```solidity
contract HelloWorld {
  // Your code here
}
```
- `contract` keyword defines a smart contract
- Like a `class` in JavaScript or Python
- Contains state variables and functions

```solidity
string public message;
```
- **State variable** - stored permanently on blockchain
- `string` - data type (text)
- `public` - anyone can read it
- Solidity auto-creates a getter function

```solidity
constructor() {
  message = "Hello, Blockchain World!";
}
```
- Runs once when contract is deployed
- Initializes state variables
- Cannot be called again

```solidity
function setMessage(string memory newMessage) public {
  message = newMessage;
}
```
- Function to change the message
- `string memory` - parameter stored in memory (temporary)
- `public` - anyone can call it
- Costs gas (modifies blockchain state)

```solidity
function getMessage() public view returns (string memory) {
  return message;
}
```
- Function to read the message
- `view` - doesn't modify state (free to call!)
- `returns (string memory)` - specifies return type

---

## Data Types

### 1. Value Types

#### Booleans
```solidity
bool public isActive = true;
bool public hasAccess = false;

// Operations
bool result = true && false;  // false (AND)
bool result2 = true || false; // true (OR)
bool result3 = !true;         // false (NOT)
```

#### Integers
```solidity
// Unsigned integers (positive only)
uint8 public smallNumber = 255;        // 0 to 255
uint256 public bigNumber = 123456789;  // 0 to 2^256-1
uint public defaultUint = 100;         // Same as uint256

// Signed integers (positive and negative)
int8 public temperature = -30;         // -128 to 127
int256 public balance = -1000;         // -2^255 to 2^255-1
int public defaultInt = -100;          // Same as int256

// Operations
uint a = 10;
uint b = 3;
uint sum = a + b;       // 13
uint diff = a - b;      // 7
uint product = a * b;   // 30
uint quotient = a / b;  // 3 (integer division)
uint remainder = a % b; // 1 (modulo)
```

**⚠️ Integer Overflow (Solidity < 0.8.0):**
```solidity
uint8 maxValue = 255;
maxValue = maxValue + 1;  // Used to overflow to 0!
// Solidity 0.8+ automatically reverts on overflow ✅
```

#### Addresses
```solidity
// Ethereum address (20 bytes)
address public owner;
address public wallet = 0x742d35Cc6634C0532925a3b844Bc9e7595f0bEb;

// Special address type for receiving Ether
address payable public recipient;

// Get address balance
uint balance = owner.balance;  // Returns balance in Wei

// Transfer Ether
recipient.transfer(1 ether);  // Sends 1 ETH
recipient.send(1 ether);      // Returns bool (safer to use transfer)
```

#### Strings and Bytes
```solidity
// String (UTF-8 encoded)
string public name = "Alice";
string public description = "My first smart contract";

// Bytes (fixed size)
bytes1 public singleByte = 0x12;
bytes32 public hash = 0x1234567890abcdef...;

// Bytes (dynamic size)
bytes public data = "Hello";

// Note: Strings are expensive! Use bytes32 when possible
bytes32 public cheaperName = "Alice";  // More gas efficient
```

### 2. Reference Types

#### Arrays
```solidity
// Fixed size array
uint[5] public numbers = [1, 2, 3, 4, 5];

// Dynamic array
uint[] public dynamicArray;

// Add element
dynamicArray.push(10);  // [10]
dynamicArray.push(20);  // [10, 20]

// Remove last element
dynamicArray.pop();     // [10]

// Get length
uint len = dynamicArray.length;  // 1

// Access element
uint first = dynamicArray[0];    // 10

// Array of addresses
address[] public users;

// Array of strings
string[] public names;
```

#### Structs
```solidity
// Define custom data type
struct Person {
  string name;
  uint age;
  address wallet;
}

// Create instances
Person public alice;

function createPerson() public {
  // Method 1: Direct assignment
  alice = Person("Alice", 25, 0x123...);

  // Method 2: Named fields
  alice = Person({
    name: "Alice",
    age: 25,
    wallet: 0x123...
  });

  // Method 3: Update fields
  alice.name = "Alice";
  alice.age = 25;
  alice.wallet = 0x123...;
}

// Array of structs
Person[] public people;

function addPerson(string memory _name, uint _age) public {
  people.push(Person(_name, _age, msg.sender));
}
```

#### Mappings
```solidity
// Key-value store (like dictionary/hashmap)
mapping(address => uint) public balances;

// Set value
balances[0x123...] = 100;

// Get value
uint balance = balances[0x123...];  // 100
uint notFound = balances[0x999...]; // 0 (default value)

// Nested mapping
mapping(address => mapping(address => uint)) public allowances;

// Usage
allowances[owner][spender] = 100;

// Common patterns
mapping(address => bool) public isRegistered;
mapping(uint => address) public tokenOwner;
mapping(address => string) public usernames;
```

---

## Functions

### Function Declaration

```solidity
function functionName(
  parameterType parameterName
) visibility mutability returns (returnType) {
  // Function body
}
```

### Example
```solidity
function add(uint a, uint b) public pure returns (uint) {
  return a + b;
}
```

### Visibility Modifiers

```solidity
// 1. public - Anyone can call (external + internal)
function publicFunction() public {
  // Can be called from anywhere
}

// 2. external - Only from outside the contract
function externalFunction() external {
  // Can only be called externally
  // More gas efficient than public
}

// 3. internal - Only from this contract or derived contracts
function internalFunction() internal {
  // Can be called from within the contract
  // Like "protected" in other languages
}

// 4. private - Only from this contract
function privateFunction() private {
  // Can only be called from within this contract
  // Like "private" in other languages
}
```

**Visualization:**
```
           │ Contract │ Derived │ External
───────────┼──────────┼─────────┼──────────
public     │    ✅    │   ✅    │    ✅
external   │    ❌    │   ❌    │    ✅
internal   │    ✅    │   ✅    │    ❌
private    │    ✅    │   ❌    │    ❌
```

### State Mutability

```solidity
// 1. view - Reads state, doesn't modify (free!)
function getBalance() public view returns (uint) {
  return balance;  // Just reading
}

// 2. pure - Doesn't read or modify state (free!)
function add(uint a, uint b) public pure returns (uint) {
  return a + b;  // Pure calculation
}

// 3. payable - Can receive Ether
function deposit() public payable {
  // msg.value = amount of Ether sent
  balance += msg.value;
}

// 4. default - Modifies state (costs gas)
function updateBalance(uint newBalance) public {
  balance = newBalance;  // Modifying state
}
```

### Function Parameters

```solidity
// By value (copied)
function updateNumber(uint _number) public {
  number = _number;
}

// Memory (temporary, for complex types)
function setName(string memory _name) public {
  name = _name;
}

// Calldata (read-only, most gas efficient)
function getName(string calldata _name) external pure returns (string memory) {
  return _name;
}

// Storage (reference to state variable)
function updatePerson() internal {
  Person storage person = people[0];
  person.age = 30;  // Modifies state
}
```

### Return Values

```solidity
// Single return
function getNumber() public view returns (uint) {
  return 42;
}

// Multiple returns
function getPersonInfo() public view returns (string memory, uint, address) {
  return (name, age, owner);
}

// Named returns
function calculate(uint a, uint b) public pure returns (uint sum, uint product) {
  sum = a + b;
  product = a * b;
  // No need for explicit return statement
}

// Using returned values
function example() public view {
  (string memory _name, uint _age,) = getPersonInfo();
  // Use _name and _age, ignore third value
}
```

---

## State Variables

Variables stored permanently on the blockchain.

```solidity
contract MyContract {
  // State variables (stored on blockchain)
  uint public number;          // Default: 0
  string public name;          // Default: ""
  bool public isActive;        // Default: false
  address public owner;        // Default: 0x0

  // Constants (cannot be changed, very cheap!)
  uint public constant MAX_SUPPLY = 1000000;
  string public constant NAME = "MyToken";

  // Immutable (set once in constructor, cheaper than regular variables)
  address public immutable deployer;

  constructor() {
    deployer = msg.sender;  // Set once
    // deployer = address(0); // ❌ Cannot change again
  }
}
```

### Special Global Variables

```solidity
function specialVariables() public payable {
  // Message (transaction) information
  address sender = msg.sender;      // Address calling the function
  uint value = msg.value;           // Amount of Ether sent (in Wei)
  bytes memory data = msg.data;     // Complete calldata

  // Block information
  uint blockNumber = block.number;          // Current block number
  uint timestamp = block.timestamp;         // Current block timestamp
  address miner = block.coinbase;          // Current block miner
  uint difficulty = block.difficulty;       // Current block difficulty

  // Transaction information
  uint gasPrice = tx.gasprice;     // Gas price of transaction
  address origin = tx.origin;      // Original sender (can be different from msg.sender)

  // Contract information
  address contractAddress = address(this);  // This contract's address
  uint contractBalance = address(this).balance;  // This contract's ETH balance
}
```

---

## Constructors

Runs once when contract is deployed.

```solidity
contract Token {
  string public name;
  address public owner;
  uint public totalSupply;

  // Constructor with parameters
  constructor(string memory _name, uint _initialSupply) {
    name = _name;
    owner = msg.sender;
    totalSupply = _initialSupply;
  }
}

// Deploy with:
// new Token("MyToken", 1000000)
```

---

## Mappings and Arrays in Detail

### Mappings

```solidity
contract Bank {
  // Mapping: address => balance
  mapping(address => uint) public balances;

  // Deposit function
  function deposit() public payable {
    balances[msg.sender] += msg.value;
  }

  // Withdraw function
  function withdraw(uint amount) public {
    require(balances[msg.sender] >= amount, "Insufficient balance");
    balances[msg.sender] -= amount;
    payable(msg.sender).transfer(amount);
  }

  // Check balance
  function getBalance() public view returns (uint) {
    return balances[msg.sender];
  }
}
```

### Arrays

```solidity
contract TodoList {
  // Array of tasks
  string[] public tasks;

  // Add task
  function addTask(string memory task) public {
    tasks.push(task);
  }

  // Get task count
  function getTaskCount() public view returns (uint) {
    return tasks.length;
  }

  // Get all tasks
  function getAllTasks() public view returns (string[] memory) {
    return tasks;
  }

  // Remove task (expensive!)
  function removeTask(uint index) public {
    require(index < tasks.length, "Index out of bounds");

    // Shift elements (expensive for large arrays!)
    for (uint i = index; i < tasks.length - 1; i++) {
      tasks[i] = tasks[i + 1];
    }
    tasks.pop();
  }

  // Better: Mark as completed instead of deleting
  bool[] public completed;

  function completeTask(uint index) public {
    require(index < completed.length, "Index out of bounds");
    completed[index] = true;
  }
}
```

---

## Events

Events allow logging information to the blockchain (cheap and efficient).

```solidity
contract Token {
  // Declare events
  event Transfer(address indexed from, address indexed to, uint amount);
  event Approval(address indexed owner, address indexed spender, uint amount);

  mapping(address => uint) public balances;

  function transfer(address to, uint amount) public {
    require(balances[msg.sender] >= amount, "Insufficient balance");

    balances[msg.sender] -= amount;
    balances[to] += amount;

    // Emit event
    emit Transfer(msg.sender, to, amount);
  }
}
```

**Why use events?**
- ✅ Cheap way to store data
- ✅ Can't be accessed from smart contracts (read-only from outside)
- ✅ Indexed parameters allow filtering
- ✅ Perfect for frontend listening

**Listening to events (JavaScript):**
```javascript
// Listen for Transfer events
contract.on("Transfer", (from, to, amount) => {
  console.log(`${from} sent ${amount} to ${to}`);
});
```

---

## Modifiers

Reusable code that can modify function behavior.

```solidity
contract Ownable {
  address public owner;

  constructor() {
    owner = msg.sender;
  }

  // Define modifier
  modifier onlyOwner() {
    require(msg.sender == owner, "Not the owner");
    _;  // Continue with function execution
  }

  // Use modifier
  function sensitiveFunction() public onlyOwner {
    // Only owner can call this
  }

  function transferOwnership(address newOwner) public onlyOwner {
    owner = newOwner;
  }
}
```

### Common Modifiers

```solidity
contract ModifierExamples {
  address public owner;
  bool public paused;
  mapping(address => bool) public registered;

  constructor() {
    owner = msg.sender;
  }

  // Only owner can call
  modifier onlyOwner() {
    require(msg.sender == owner, "Not owner");
    _;
  }

  // Contract must not be paused
  modifier whenNotPaused() {
    require(!paused, "Contract is paused");
    _;
  }

  // User must be registered
  modifier onlyRegistered() {
    require(registered[msg.sender], "Not registered");
    _;
  }

  // Minimum payment required
  modifier costs(uint price) {
    require(msg.value >= price, "Insufficient payment");
    _;
  }

  // Multiple modifiers
  function buyItem() public payable costs(1 ether) whenNotPaused {
    // Purchase logic
  }

  // Modifier with refund
  modifier refundExcess(uint price) {
    _;  // Execute function first
    uint excessPayment = msg.value - price;
    if (excessPayment > 0) {
      payable(msg.sender).transfer(excessPayment);
    }
  }
}
```

---

## Complete Examples

### Example 1: Simple Storage

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

contract SimpleStorage {
  // State variable
  uint public storedData;

  // Set value
  function set(uint x) public {
    storedData = x;
  }

  // Get value (auto-generated by "public")
  // function get() public view returns (uint) {
  //   return storedData;
  // }
}
```

### Example 2: Counter

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

contract Counter {
  uint public count;

  // Increment
  function increment() public {
    count += 1;
  }

  // Decrement
  function decrement() public {
    require(count > 0, "Counter cannot go below 0");
    count -= 1;
  }

  // Reset
  function reset() public {
    count = 0;
  }

  // Get current count
  function getCount() public view returns (uint) {
    return count;
  }
}
```

### Example 3: Simple Bank

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

contract SimpleBank {
  // Track balances
  mapping(address => uint) public balances;

  // Deposit event
  event Deposit(address indexed user, uint amount);
  event Withdrawal(address indexed user, uint amount);

  // Deposit Ether
  function deposit() public payable {
    require(msg.value > 0, "Must send Ether");
    balances[msg.sender] += msg.value;
    emit Deposit(msg.sender, msg.value);
  }

  // Withdraw Ether
  function withdraw(uint amount) public {
    require(balances[msg.sender] >= amount, "Insufficient balance");

    balances[msg.sender] -= amount;
    payable(msg.sender).transfer(amount);

    emit Withdrawal(msg.sender, amount);
  }

  // Check balance
  function getBalance() public view returns (uint) {
    return balances[msg.sender];
  }

  // Get contract balance
  function getContractBalance() public view returns (uint) {
    return address(this).balance;
  }
}
```

### Example 4: Voting System

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

contract Voting {
  // Candidate struct
  struct Candidate {
    string name;
    uint voteCount;
  }

  // Store candidates
  Candidate[] public candidates;

  // Track who voted
  mapping(address => bool) public hasVoted;

  // Events
  event VoteCast(address indexed voter, uint candidateIndex);

  // Add candidate (only during deployment for simplicity)
  constructor(string[] memory candidateNames) {
    for (uint i = 0; i < candidateNames.length; i++) {
      candidates.push(Candidate({
        name: candidateNames[i],
        voteCount: 0
      }));
    }
  }

  // Vote for candidate
  function vote(uint candidateIndex) public {
    require(!hasVoted[msg.sender], "Already voted");
    require(candidateIndex < candidates.length, "Invalid candidate");

    hasVoted[msg.sender] = true;
    candidates[candidateIndex].voteCount += 1;

    emit VoteCast(msg.sender, candidateIndex);
  }

  // Get candidate count
  function getCandidateCount() public view returns (uint) {
    return candidates.length;
  }

  // Get winner
  function getWinner() public view returns (string memory winnerName, uint winnerVotes) {
    uint winningVoteCount = 0;
    uint winningIndex = 0;

    for (uint i = 0; i < candidates.length; i++) {
      if (candidates[i].voteCount > winningVoteCount) {
        winningVoteCount = candidates[i].voteCount;
        winningIndex = i;
      }
    }

    winnerName = candidates[winningIndex].name;
    winnerVotes = candidates[winningIndex].voteCount;
  }

  // Get all results
  function getResults() public view returns (Candidate[] memory) {
    return candidates;
  }
}
```

---

## Common Pitfalls

### 1. Integer Division
```solidity
uint a = 5;
uint b = 2;
uint result = a / b;  // 2, not 2.5! (no decimals)

// Solution: Use larger units
uint result = (a * 100) / b;  // 250 (represents 2.50)
```

### 2. Ether Units
```solidity
// Don't do this
uint price = 1;  // 1 Wei, not 1 ETH!

// Do this
uint price = 1 ether;  // 1 ETH = 1000000000000000000 Wei
uint price = 1 gwei;   // Common for gas prices
```

### 3. Array Length
```solidity
uint[] public numbers;

// Wrong
for (uint i = 0; i <= numbers.length; i++) {  // ❌ Off by one!
  // ...
}

// Correct
for (uint i = 0; i < numbers.length; i++) {  // ✅
  // ...
}
```

### 4. String Comparison
```solidity
// Wrong
if (name == "Alice") {  // ❌ Doesn't work!
  // ...
}

// Correct
if (keccak256(bytes(name)) == keccak256(bytes("Alice"))) {  // ✅
  // ...
}
```

---

## Gas Optimization Tips

```solidity
// 1. Use uint256 instead of smaller uints (unless packing)
uint256 public better;  // ✅ More gas efficient
uint8 public worse;     // ❌ More expensive (unless packed)

// 2. Use constants
uint public constant MAX = 100;  // ✅ Very cheap

// 3. Use immutable for values set in constructor
address public immutable owner;  // ✅ Cheaper than regular variables

// 4. Avoid loops when possible
// ❌ Expensive
function sumArray(uint[] memory arr) public pure returns (uint) {
  uint sum = 0;
  for (uint i = 0; i < arr.length; i++) {
    sum += arr[i];
  }
  return sum;
}

// 5. Use events instead of storage when possible
// ❌ Expensive
uint[] public history;

// ✅ Cheaper
event ValueChanged(uint newValue);
```

---

## Next Steps

1. **Practice** - Try modifying the examples above
2. **CryptoZombies** - https://cryptozombies.io/ (highly recommended!)
3. **Read** - Solidity documentation
4. **Build** - Start with simple projects

**Next Guide:** [Smart Contracts 101 →](./02-smart-contracts.md)

---

## Summary

**Key Concepts:**
- ✅ Smart contracts are code on the blockchain
- ✅ State variables stored permanently (expensive)
- ✅ Functions can read/modify state
- ✅ Visibility: public, external, internal, private
- ✅ Mutability: view, pure, payable
- ✅ Events for logging
- ✅ Modifiers for reusable code
- ✅ Gas costs money!

**Remember:**
- Code is immutable once deployed
- Test thoroughly before deploying
- Security is critical
- Every operation costs gas

---

**Previous:** [← Ethereum Explained](../02-blockchain-basics/05-ethereum.md) | **Next:** [Smart Contracts 101 →](./02-smart-contracts.md)
