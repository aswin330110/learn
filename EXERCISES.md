# Practical Exercises - Learn by Doing

Hands-on exercises to reinforce your learning. Complete these in order!

---

## JavaScript Exercises

### Exercise 1: Basic Variables and Functions

**Task:** Create a simple cryptocurrency calculator

```javascript
// Create a file: exercises/js-ex1.js

// 1. Create constants for crypto prices (use const)
// Bitcoin: $45,000
// Ethereum: $3,000
// Cardano: $0.50

// 2. Create a function that calculates portfolio value
// Function should take amounts of each crypto
// Return total value in USD

// 3. Test your function with different amounts

// SOLUTION BELOW (try first!)
```

<details>
<summary>Click to see solution</summary>

```javascript
// Define prices
const BITCOIN_PRICE = 45000;
const ETHEREUM_PRICE = 3000;
const CARDANO_PRICE = 0.50;

// Calculate portfolio value
function calculatePortfolioValue(btcAmount, ethAmount, adaAmount) {
  const btcValue = btcAmount * BITCOIN_PRICE;
  const ethValue = ethAmount * ETHEREUM_PRICE;
  const adaValue = adaAmount * CARDANO_PRICE;

  const totalValue = btcValue + ethValue + adaValue;

  return {
    bitcoin: btcValue,
    ethereum: ethValue,
    cardano: adaValue,
    total: totalValue
  };
}

// Test
const portfolio = calculatePortfolioValue(0.5, 2, 1000);
console.log(portfolio);
// {
//   bitcoin: 22500,
//   ethereum: 6000,
//   cardano: 500,
//   total: 29000
// }
```
</details>

---

### Exercise 2: Arrays and Objects

**Task:** Create a transaction tracker

```javascript
// Create a file: exercises/js-ex2.js

// 1. Create an array of transaction objects
// Each transaction should have: from, to, amount, timestamp

// 2. Write a function to add a new transaction

// 3. Write a function to calculate total sent by an address

// 4. Write a function to get all transactions for an address

// SOLUTION BELOW (try first!)
```

<details>
<summary>Click to see solution</summary>

```javascript
// Transaction array
const transactions = [];

// Add transaction
function addTransaction(from, to, amount) {
  const transaction = {
    from: from,
    to: to,
    amount: amount,
    timestamp: Date.now()
  };

  transactions.push(transaction);
  return transaction;
}

// Calculate total sent by address
function getTotalSent(address) {
  return transactions
    .filter(tx => tx.from === address)
    .reduce((total, tx) => total + tx.amount, 0);
}

// Get all transactions for address
function getTransactionsFor(address) {
  return transactions.filter(
    tx => tx.from === address || tx.to === address
  );
}

// Test
addTransaction("Alice", "Bob", 10);
addTransaction("Alice", "Carol", 5);
addTransaction("Bob", "Alice", 3);

console.log("Alice sent:", getTotalSent("Alice")); // 15
console.log("Alice's transactions:", getTransactionsFor("Alice"));
```
</details>

---

### Exercise 3: Async/Await

**Task:** Simulate blockchain queries

```javascript
// Create a file: exercises/js-ex3.js

// 1. Create a function that simulates fetching a block (use Promise)
// Should take 1 second and return block data

// 2. Create a function that fetches multiple blocks (use async/await)

// 3. Handle errors properly with try/catch

// SOLUTION BELOW (try first!)
```

<details>
<summary>Click to see solution</summary>

```javascript
// Simulate fetching a block
function fetchBlock(blockNumber) {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      if (blockNumber < 0) {
        reject(new Error("Invalid block number"));
      } else {
        resolve({
          number: blockNumber,
          hash: `0x${Math.random().toString(16).substring(2)}`,
          transactions: Math.floor(Math.random() * 100),
          timestamp: Date.now()
        });
      }
    }, 1000);
  });
}

// Fetch multiple blocks
async function fetchMultipleBlocks(start, count) {
  try {
    console.log(`Fetching ${count} blocks starting from ${start}...`);

    const blocks = [];
    for (let i = 0; i < count; i++) {
      const block = await fetchBlock(start + i);
      blocks.push(block);
      console.log(`Fetched block ${block.number}`);
    }

    return blocks;
  } catch (error) {
    console.error("Error fetching blocks:", error.message);
    return [];
  }
}

// Test
fetchMultipleBlocks(100, 3).then(blocks => {
  console.log("All blocks:", blocks);
});
```
</details>

---

## Blockchain Concept Exercises

### Exercise 4: Build a Simple Blockchain

**Task:** Implement a basic blockchain in JavaScript

```javascript
// Create a file: exercises/blockchain-ex1.js

// 1. Create a Block class with:
//    - index, timestamp, data, previousHash, hash

// 2. Create a Blockchain class with:
//    - array of blocks
//    - method to add block
//    - method to validate chain

// 3. Test creating and validating a blockchain

// SOLUTION BELOW (try first!)
```

<details>
<summary>Click to see solution</summary>

```javascript
const crypto = require('crypto');

// Block class
class Block {
  constructor(index, timestamp, data, previousHash = '') {
    this.index = index;
    this.timestamp = timestamp;
    this.data = data;
    this.previousHash = previousHash;
    this.hash = this.calculateHash();
  }

  calculateHash() {
    return crypto
      .createHash('sha256')
      .update(
        this.index +
        this.previousHash +
        this.timestamp +
        JSON.stringify(this.data)
      )
      .digest('hex');
  }
}

// Blockchain class
class Blockchain {
  constructor() {
    this.chain = [this.createGenesisBlock()];
  }

  createGenesisBlock() {
    return new Block(0, Date.now(), "Genesis Block", "0");
  }

  getLatestBlock() {
    return this.chain[this.chain.length - 1];
  }

  addBlock(data) {
    const newBlock = new Block(
      this.chain.length,
      Date.now(),
      data,
      this.getLatestBlock().hash
    );
    this.chain.push(newBlock);
  }

  isChainValid() {
    for (let i = 1; i < this.chain.length; i++) {
      const currentBlock = this.chain[i];
      const previousBlock = this.chain[i - 1];

      // Check if hash is correct
      if (currentBlock.hash !== currentBlock.calculateHash()) {
        return false;
      }

      // Check if blocks are linked
      if (currentBlock.previousHash !== previousBlock.hash) {
        return false;
      }
    }
    return true;
  }
}

// Test
const myBlockchain = new Blockchain();
myBlockchain.addBlock({ from: "Alice", to: "Bob", amount: 10 });
myBlockchain.addBlock({ from: "Bob", to: "Carol", amount: 5 });

console.log("Blockchain valid?", myBlockchain.isChainValid()); // true

// Try to tamper
myBlockchain.chain[1].data = { from: "Alice", to: "Bob", amount: 1000 };
console.log("Blockchain valid?", myBlockchain.isChainValid()); // false!
```
</details>

---

## Solidity Exercises

### Exercise 5: Simple Storage Contract

**Task:** Create a contract that stores and retrieves values

```solidity
// Create file: contracts/SimpleStorage.sol

// Requirements:
// 1. Store a number
// 2. Function to set the number
// 3. Function to get the number
// 4. Function to increment the number
// 5. Function to decrement the number

// SOLUTION BELOW (try first!)
```

<details>
<summary>Click to see solution</summary>

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

contract SimpleStorage {
    uint256 private storedValue;

    // Events
    event ValueChanged(uint256 newValue);

    // Set value
    function set(uint256 newValue) public {
        storedValue = newValue;
        emit ValueChanged(newValue);
    }

    // Get value
    function get() public view returns (uint256) {
        return storedValue;
    }

    // Increment
    function increment() public {
        storedValue += 1;
        emit ValueChanged(storedValue);
    }

    // Decrement
    function decrement() public {
        require(storedValue > 0, "Value cannot go below 0");
        storedValue -= 1;
        emit ValueChanged(storedValue);
    }
}
```
</details>

---

### Exercise 6: Wallet Contract

**Task:** Create a simple wallet contract

```solidity
// Create file: contracts/SimpleWallet.sol

// Requirements:
// 1. Accept deposits
// 2. Allow withdrawals
// 3. Check balance
// 4. Only owner can withdraw
// 5. Emit events for deposits and withdrawals

// SOLUTION BELOW (try first!)
```

<details>
<summary>Click to see solution</summary>

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

contract SimpleWallet {
    address public owner;

    // Events
    event Deposit(address indexed from, uint256 amount);
    event Withdrawal(address indexed to, uint256 amount);

    // Modifier
    modifier onlyOwner() {
        require(msg.sender == owner, "Only owner can call this");
        _;
    }

    constructor() {
        owner = msg.sender;
    }

    // Deposit (anyone can deposit)
    function deposit() public payable {
        require(msg.value > 0, "Must send ETH");
        emit Deposit(msg.sender, msg.value);
    }

    // Withdraw (only owner)
    function withdraw(uint256 amount) public onlyOwner {
        require(amount <= address(this).balance, "Insufficient balance");
        payable(owner).transfer(amount);
        emit Withdrawal(owner, amount);
    }

    // Get balance
    function getBalance() public view returns (uint256) {
        return address(this).balance;
    }

    // Receive function (for direct transfers)
    receive() external payable {
        emit Deposit(msg.sender, msg.value);
    }
}
```
</details>

---

### Exercise 7: Todo List Contract

**Task:** Create a todo list on the blockchain

```solidity
// Create file: contracts/TodoList.sol

// Requirements:
// 1. Add task
// 2. Mark task as completed
// 3. Get task details
// 4. Get total task count
// 5. Only creator can modify their tasks

// SOLUTION BELOW (try first!)
```

<details>
<summary>Click to see solution</summary>

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

contract TodoList {
    // Task struct
    struct Task {
        string content;
        bool completed;
        address creator;
    }

    // Tasks array
    Task[] public tasks;

    // Events
    event TaskCreated(uint256 indexed taskId, string content, address creator);
    event TaskCompleted(uint256 indexed taskId);

    // Add task
    function addTask(string memory content) public {
        tasks.push(Task({
            content: content,
            completed: false,
            creator: msg.sender
        }));

        emit TaskCreated(tasks.length - 1, content, msg.sender);
    }

    // Complete task
    function completeTask(uint256 taskId) public {
        require(taskId < tasks.length, "Task does not exist");
        require(tasks[taskId].creator == msg.sender, "Not your task");
        require(!tasks[taskId].completed, "Task already completed");

        tasks[taskId].completed = true;
        emit TaskCompleted(taskId);
    }

    // Get task
    function getTask(uint256 taskId)
        public
        view
        returns (string memory, bool, address)
    {
        require(taskId < tasks.length, "Task does not exist");
        Task memory task = tasks[taskId];
        return (task.content, task.completed, task.creator);
    }

    // Get task count
    function getTaskCount() public view returns (uint256) {
        return tasks.length;
    }

    // Get my tasks
    function getMyTasks() public view returns (uint256[] memory) {
        uint256 count = 0;

        // Count my tasks
        for (uint256 i = 0; i < tasks.length; i++) {
            if (tasks[i].creator == msg.sender) {
                count++;
            }
        }

        // Create array
        uint256[] memory myTaskIds = new uint256[](count);
        uint256 index = 0;

        // Fill array
        for (uint256 i = 0; i < tasks.length; i++) {
            if (tasks[i].creator == msg.sender) {
                myTaskIds[index] = i;
                index++;
            }
        }

        return myTaskIds;
    }
}
```
</details>

---

### Exercise 8: Token Contract (ERC20-like)

**Task:** Create a simple token

```solidity
// Create file: contracts/MyToken.sol

// Requirements:
// 1. Total supply tracking
// 2. Balance tracking
// 3. Transfer function
// 4. Mint function (owner only)
// 5. Events for transfers

// Hint: Start simple, don't worry about full ERC20 compliance

// SOLUTION BELOW (try first!)
```

<details>
<summary>Click to see solution</summary>

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

contract MyToken {
    string public name = "MyToken";
    string public symbol = "MTK";
    uint8 public decimals = 18;
    uint256 public totalSupply;

    address public owner;
    mapping(address => uint256) public balanceOf;

    // Events
    event Transfer(address indexed from, address indexed to, uint256 amount);
    event Mint(address indexed to, uint256 amount);

    // Modifier
    modifier onlyOwner() {
        require(msg.sender == owner, "Only owner");
        _;
    }

    constructor(uint256 _initialSupply) {
        owner = msg.sender;
        totalSupply = _initialSupply * 10 ** decimals;
        balanceOf[msg.sender] = totalSupply;
    }

    // Transfer tokens
    function transfer(address to, uint256 amount) public returns (bool) {
        require(to != address(0), "Invalid address");
        require(balanceOf[msg.sender] >= amount, "Insufficient balance");

        balanceOf[msg.sender] -= amount;
        balanceOf[to] += amount;

        emit Transfer(msg.sender, to, amount);
        return true;
    }

    // Mint new tokens (owner only)
    function mint(address to, uint256 amount) public onlyOwner {
        require(to != address(0), "Invalid address");

        totalSupply += amount;
        balanceOf[to] += amount;

        emit Mint(to, amount);
        emit Transfer(address(0), to, amount);
    }
}
```
</details>

---

## Integration Exercises

### Exercise 9: Deploy and Interact

**Task:** Deploy a contract and interact with it using scripts

```javascript
// Create file: scripts/deploy-and-interact.js

// 1. Deploy the SimpleStorage contract
// 2. Set a value
// 3. Read the value
// 4. Increment it
// 5. Read again

// SOLUTION BELOW (try first!)
```

<details>
<summary>Click to see solution</summary>

```javascript
const hre = require("hardhat");

async function main() {
  console.log("Deploying SimpleStorage...");

  // Deploy
  const SimpleStorage = await hre.ethers.getContractFactory("SimpleStorage");
  const storage = await SimpleStorage.deploy();
  await storage.waitForDeployment();

  const address = await storage.getAddress();
  console.log("SimpleStorage deployed to:", address);

  // Set value
  console.log("\nSetting value to 42...");
  let tx = await storage.set(42);
  await tx.wait();
  console.log("Value set!");

  // Read value
  let value = await storage.get();
  console.log("Current value:", value.toString());

  // Increment
  console.log("\nIncrementing...");
  tx = await storage.increment();
  await tx.wait();
  console.log("Incremented!");

  // Read again
  value = await storage.get();
  console.log("New value:", value.toString());
}

main()
  .then(() => process.exit(0))
  .catch((error) => {
    console.error(error);
    process.exit(1);
  });
```

Run with:
```bash
npx hardhat run scripts/deploy-and-interact.js --network localhost
```
</details>

---

## Challenge Projects

### Challenge 1: Voting System
Create a complete voting system:
- Add candidates
- Cast votes
- Prevent double voting
- Declare winner
- Time-based voting period

### Challenge 2: Escrow Contract
Create an escrow service:
- Buyer deposits funds
- Seller delivers product
- Buyer confirms receipt
- Funds released to seller
- Dispute resolution

### Challenge 3: NFT Collection
Create a simple NFT:
- Mint unique tokens
- Transfer ownership
- Track metadata
- Enumerate tokens

### Challenge 4: Decentralized Marketplace
Create a marketplace:
- List items for sale
- Buy items
- Leave reviews
- Seller ratings

---

## Tips for Success

1. **Try before looking at solutions**
   - Give it a real attempt
   - Struggle is part of learning

2. **Type code yourself**
   - Don't copy-paste
   - Typing builds muscle memory

3. **Experiment**
   - Modify the solutions
   - Break things and fix them
   - Try different approaches

4. **Test thoroughly**
   - Write tests for each exercise
   - Think of edge cases
   - What could go wrong?

5. **Build on previous exercises**
   - Combine concepts
   - Make them more complex
   - Add new features

---

## Next Steps

After completing these exercises:

1. ✅ Build your own project from scratch
2. ✅ Complete CryptoZombies course
3. ✅ Try security challenges (Ethernaut)
4. ✅ Read real-world contracts
5. ✅ Join developer communities

**Remember:** The best way to learn is by building!

---

**Get Started:** Pick an exercise and start coding! 🚀
