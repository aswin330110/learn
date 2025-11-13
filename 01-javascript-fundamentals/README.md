# JavaScript Fundamentals for Blockchain Development

## Why JavaScript?

JavaScript is essential for blockchain development because:
1. **Web3 Libraries**: Interact with blockchains (ethers.js, web3.js)
2. **Frontend Development**: Build DApp user interfaces
3. **Backend Development**: Node.js for blockchain tools
4. **Smart Contract Testing**: Write tests for your contracts

## 📚 Table of Contents

1. [Setting Up Your Environment](#setting-up)
2. [Variables and Data Types](#variables-and-data-types)
3. [Functions](#functions)
4. [Objects and Arrays](#objects-and-arrays)
5. [Asynchronous JavaScript](#asynchronous-javascript)
6. [ES6+ Features](#es6-features)
7. [Node.js Basics](#nodejs-basics)
8. [Practical Exercises](#exercises)

---

## Setting Up

### Install Node.js

```bash
# Check if Node.js is installed
node --version
npm --version

# If not installed, download from https://nodejs.org/
# Recommended: LTS (Long Term Support) version
```

### Create Your First JavaScript File

```bash
# Create a project folder
mkdir blockchain-learning
cd blockchain-learning

# Initialize npm project
npm init -y

# Create your first JavaScript file
touch hello.js
```

**hello.js**
```javascript
// This is a comment - your first JavaScript program!
console.log("Hello, Blockchain World!");
```

Run it:
```bash
node hello.js
```

---

## Variables and Data Types

### 1. Understanding Variables

Variables are containers that store data. Think of them as labeled boxes.

```javascript
// Three ways to declare variables

// let - can be changed (mutable)
let name = "Satoshi";
name = "Vitalik"; // ✅ This works

// const - cannot be changed (immutable)
const blockchain = "Ethereum";
// blockchain = "Bitcoin"; // ❌ Error! Cannot reassign const

// var - old way (avoid using)
var oldWay = "Don't use this";
```

**When to use what?**
- Use `const` by default
- Use `let` when you need to change the value
- Never use `var` in modern JavaScript

### 2. Data Types

JavaScript has 7 primitive data types:

```javascript
// 1. Number - integers and decimals
const age = 25;
const price = 99.99;
const ethereum = 1.5;

// 2. String - text
const name = "Blockchain";
const address = '0x742d35Cc6634C0532925a3b844Bc9e7595f0bEb';
const template = `Hello ${name}`; // Template literal

// 3. Boolean - true or false
const isDeployed = true;
const hasErrors = false;

// 4. Undefined - variable declared but not assigned
let transaction;
console.log(transaction); // undefined

// 5. Null - intentionally empty
const deletedData = null;

// 6. BigInt - very large numbers (important for blockchain!)
const weiAmount = 1000000000000000000n; // Note the 'n'

// 7. Symbol - unique identifier (advanced)
const uniqueId = Symbol('id');
```

### 3. Operators

```javascript
// Arithmetic
const a = 10;
const b = 3;
console.log(a + b);  // 13 - Addition
console.log(a - b);  // 7  - Subtraction
console.log(a * b);  // 30 - Multiplication
console.log(a / b);  // 3.333... - Division
console.log(a % b);  // 1  - Remainder (modulo)
console.log(a ** b); // 1000 - Exponentiation

// Comparison
console.log(5 == "5");   // true  - Equal value (avoid)
console.log(5 === "5");  // false - Equal value AND type (use this!)
console.log(5 !== "5");  // true  - Not equal
console.log(10 > 5);     // true
console.log(10 <= 10);   // true

// Logical
const hasETH = true;
const hasNFT = false;
console.log(hasETH && hasNFT);  // false - AND
console.log(hasETH || hasNFT);  // true  - OR
console.log(!hasETH);           // false - NOT
```

---

## Functions

Functions are reusable blocks of code. Critical for smart contract interaction!

### 1. Function Declaration

```javascript
// Basic function
function greet(name) {
  return `Hello, ${name}!`;
}

console.log(greet("Satoshi")); // "Hello, Satoshi!"

// Function with multiple parameters
function calculateGasCost(gasPrice, gasLimit) {
  return gasPrice * gasLimit;
}

const cost = calculateGasCost(20, 21000);
console.log(cost); // 420000
```

### 2. Arrow Functions (Modern Way)

```javascript
// Arrow function - shorter syntax
const greet = (name) => {
  return `Hello, ${name}!`;
};

// Even shorter - implicit return
const greet = (name) => `Hello, ${name}!`;

// No parameters
const sayHello = () => "Hello!";

// One parameter - parentheses optional
const double = x => x * 2;

// Blockchain example
const weiToEth = (wei) => wei / 1000000000000000000;
console.log(weiToEth(1000000000000000000)); // 1
```

### 3. Default Parameters

```javascript
function sendTransaction(to, amount = 0, gasPrice = 20) {
  console.log(`Sending ${amount} to ${to}`);
  console.log(`Gas price: ${gasPrice}`);
}

sendTransaction("0x123...");
// Sending 0 to 0x123...
// Gas price: 20
```

---

## Objects and Arrays

### 1. Objects - Key-Value Pairs

Objects store related data together. Similar to structs in Solidity!

```javascript
// Creating an object
const user = {
  name: "Alice",
  address: "0x742d35Cc6634C0532925a3b844Bc9e7595f0bEb",
  balance: 10.5,
  isVerified: true
};

// Accessing properties
console.log(user.name);           // "Alice" - dot notation
console.log(user["address"]);     // "0x742..." - bracket notation

// Adding properties
user.nftCount = 5;

// Methods in objects
const wallet = {
  balance: 100,
  deposit: function(amount) {
    this.balance += amount;
  },
  // Shorthand method
  withdraw(amount) {
    this.balance -= amount;
  }
};

wallet.deposit(50);
console.log(wallet.balance); // 150
```

### 2. Arrays - Ordered Lists

Arrays store multiple values in a single variable.

```javascript
// Creating arrays
const numbers = [1, 2, 3, 4, 5];
const wallets = ["0x123...", "0x456...", "0x789..."];
const mixed = [1, "hello", true, null];

// Accessing elements (0-indexed)
console.log(numbers[0]);  // 1
console.log(numbers[4]);  // 5

// Array length
console.log(numbers.length); // 5

// Common array methods
const blockchains = ["Bitcoin", "Ethereum"];

// Add to end
blockchains.push("Cardano");
console.log(blockchains); // ["Bitcoin", "Ethereum", "Cardano"]

// Remove from end
const last = blockchains.pop();
console.log(last);         // "Cardano"
console.log(blockchains);  // ["Bitcoin", "Ethereum"]

// Add to beginning
blockchains.unshift("Polkadot");
console.log(blockchains); // ["Polkadot", "Bitcoin", "Ethereum"]

// Remove from beginning
const first = blockchains.shift();
console.log(first); // "Polkadot"
```

### 3. Array Iteration (VERY IMPORTANT!)

```javascript
const prices = [100, 200, 150, 300];

// forEach - execute function for each element
prices.forEach((price) => {
  console.log(`Price: ${price}`);
});

// map - transform each element, return new array
const doubled = prices.map((price) => price * 2);
console.log(doubled); // [200, 400, 300, 600]

// filter - keep elements that pass test
const expensive = prices.filter((price) => price > 150);
console.log(expensive); // [200, 300]

// find - return first element that passes test
const found = prices.find((price) => price > 150);
console.log(found); // 200

// reduce - combine all elements into single value
const total = prices.reduce((sum, price) => sum + price, 0);
console.log(total); // 750

// Blockchain example: Calculate total gas cost
const transactions = [
  { gas: 21000, price: 20 },
  { gas: 50000, price: 25 },
  { gas: 30000, price: 22 }
];

const totalCost = transactions.reduce((sum, tx) => {
  return sum + (tx.gas * tx.price);
}, 0);

console.log(totalCost); // 2530000
```

---

## Asynchronous JavaScript

**Critical for blockchain development!** Blockchain operations take time.

### 1. Understanding Async

```javascript
// Synchronous - blocks execution
console.log("First");
console.log("Second");
console.log("Third");
// Output: First, Second, Third

// Asynchronous - doesn't block
console.log("First");
setTimeout(() => {
  console.log("Second");
}, 1000);
console.log("Third");
// Output: First, Third, Second (after 1 second)
```

### 2. Promises

A Promise represents a value that will be available in the future.

```javascript
// Creating a promise
const fetchBlockNumber = () => {
  return new Promise((resolve, reject) => {
    // Simulate API call
    setTimeout(() => {
      const blockNumber = 12345678;
      resolve(blockNumber); // Success!
      // reject("Error!"); // Failure!
    }, 1000);
  });
};

// Using a promise
fetchBlockNumber()
  .then((blockNum) => {
    console.log(`Current block: ${blockNum}`);
  })
  .catch((error) => {
    console.error(`Error: ${error}`);
  });
```

### 3. Async/Await (Modern Way)

```javascript
// Async function automatically returns a Promise
async function getBalance(address) {
  // Simulate blockchain call
  return new Promise((resolve) => {
    setTimeout(() => {
      resolve(100.5);
    }, 1000);
  });
}

// Using async/await
async function displayBalance() {
  try {
    console.log("Fetching balance...");
    const balance = await getBalance("0x123...");
    console.log(`Balance: ${balance} ETH`);
  } catch (error) {
    console.error(`Error: ${error}`);
  }
}

displayBalance();
```

### 4. Practical Blockchain Example

```javascript
// Simulating multiple blockchain calls
async function getAccountInfo(address) {
  try {
    // Multiple async operations
    const balance = await getBalance(address);
    const nftCount = await getNFTCount(address);
    const transactions = await getTransactions(address);

    return {
      address,
      balance,
      nftCount,
      transactionCount: transactions.length
    };
  } catch (error) {
    console.error("Failed to get account info:", error);
  }
}

// Helper functions
async function getBalance(address) {
  return new Promise(resolve => setTimeout(() => resolve(10.5), 100));
}

async function getNFTCount(address) {
  return new Promise(resolve => setTimeout(() => resolve(5), 100));
}

async function getTransactions(address) {
  return new Promise(resolve => setTimeout(() => resolve([1,2,3]), 100));
}

// Use it
getAccountInfo("0x123...").then(info => console.log(info));
```

---

## ES6+ Features

Modern JavaScript features you'll use constantly in blockchain development.

### 1. Destructuring

```javascript
// Object destructuring
const user = {
  name: "Alice",
  address: "0x123...",
  balance: 10.5
};

const { name, balance } = user;
console.log(name);    // "Alice"
console.log(balance); // 10.5

// Array destructuring
const [first, second, third] = [1, 2, 3];
console.log(first);  // 1
console.log(second); // 2
```

### 2. Spread Operator

```javascript
// Array spreading
const arr1 = [1, 2, 3];
const arr2 = [4, 5, 6];
const combined = [...arr1, ...arr2];
console.log(combined); // [1, 2, 3, 4, 5, 6]

// Object spreading
const defaults = { gasPrice: 20, gasLimit: 21000 };
const custom = { gasPrice: 30 };
const txConfig = { ...defaults, ...custom };
console.log(txConfig); // { gasPrice: 30, gasLimit: 21000 }
```

### 3. Template Literals

```javascript
const name = "Ethereum";
const version = 2.0;

// Old way
const message = "Welcome to " + name + " " + version;

// New way
const betterMessage = `Welcome to ${name} ${version}`;

// Multi-line
const contract = `
  contract MyToken {
    string public name = "${name}";
  }
`;
```

### 4. Optional Chaining

```javascript
const user = {
  name: "Alice",
  wallet: {
    address: "0x123..."
  }
};

// Without optional chaining
const address = user && user.wallet && user.wallet.address;

// With optional chaining
const address = user?.wallet?.address;
console.log(address); // "0x123..."

const missing = user?.profile?.bio;
console.log(missing); // undefined (no error!)
```

---

## Node.js Basics

Node.js lets you run JavaScript outside the browser.

### 1. Modules - Exporting

**math.js**
```javascript
// Exporting functions
export const add = (a, b) => a + b;
export const subtract = (a, b) => a - b;

// Or export object
export default {
  add: (a, b) => a + b,
  subtract: (a, b) => a - b
};
```

### 2. Modules - Importing

**main.js**
```javascript
// Import named exports
import { add, subtract } from './math.js';
console.log(add(5, 3)); // 8

// Import default export
import math from './math.js';
console.log(math.add(5, 3)); // 8

// CommonJS style (older)
const math = require('./math.js');
```

### 3. NPM Packages

```bash
# Install a package
npm install ethers

# Install as dev dependency
npm install --save-dev hardhat
```

**Using installed package:**
```javascript
// Import from node_modules
import { ethers } from 'ethers';

// Use it
const provider = new ethers.JsonRpcProvider("http://localhost:8545");
```

---

## Exercises

### Exercise 1: Variables and Data Types

```javascript
// Create variables for a crypto wallet
const walletAddress = "0x742d35Cc6634C0532925a3b844Bc9e7595f0bEb";
let balance = 10.5;
const isActive = true;

// Update the balance
balance = balance + 5;
console.log(`New balance: ${balance}`);
```

### Exercise 2: Functions

```javascript
// Create a function that converts ETH to Wei
function ethToWei(eth) {
  return eth * 1000000000000000000;
}

// Create an arrow function that converts Wei to ETH
const weiToEth = (wei) => wei / 1000000000000000000;

// Test them
console.log(ethToWei(1));           // 1000000000000000000
console.log(weiToEth(1000000000000000000)); // 1
```

### Exercise 3: Arrays and Objects

```javascript
// Create an array of transactions
const transactions = [
  { from: "0x111...", to: "0x222...", amount: 1.5 },
  { from: "0x333...", to: "0x444...", amount: 2.0 },
  { from: "0x555...", to: "0x666...", amount: 0.5 }
];

// Calculate total transaction volume
const totalVolume = transactions.reduce((sum, tx) => sum + tx.amount, 0);
console.log(`Total volume: ${totalVolume} ETH`);

// Find transactions over 1 ETH
const largeTxs = transactions.filter(tx => tx.amount > 1);
console.log(largeTxs);
```

### Exercise 4: Async/Await

```javascript
// Simulate fetching data from blockchain
async function fetchTransactionData(txHash) {
  return new Promise((resolve) => {
    setTimeout(() => {
      resolve({
        hash: txHash,
        from: "0x111...",
        to: "0x222...",
        value: 1.5,
        timestamp: Date.now()
      });
    }, 1000);
  });
}

// Use the function
async function displayTransaction(hash) {
  try {
    console.log("Fetching transaction...");
    const tx = await fetchTransactionData(hash);
    console.log("Transaction found:");
    console.log(tx);
  } catch (error) {
    console.error("Error:", error);
  }
}

displayTransaction("0xabc123...");
```

---

## Next Steps

Once you're comfortable with JavaScript:
1. Complete the practice exercises
2. Build a simple Node.js project
3. Move to [Web Basics](./web-basics.md)
4. Then start [Blockchain Basics](../02-blockchain-basics/01-what-is-blockchain.md)

## Additional Resources

- [MDN JavaScript Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide)
- [JavaScript.info](https://javascript.info/)
- [Node.js Documentation](https://nodejs.org/docs/)

---

**Next:** [Web Development Basics →](./web-basics.md)
