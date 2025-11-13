# Development Environment Setup

Complete guide to setting up your blockchain development environment.

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Node.js and npm](#nodejs)
3. [Code Editor](#code-editor)
4. [Hardhat Setup](#hardhat)
5. [MetaMask Wallet](#metamask)
6. [Getting Test ETH](#test-eth)
7. [Your First Project](#first-project)

---

## Prerequisites

### Required Knowledge
- ✅ JavaScript fundamentals
- ✅ Command line basics
- ✅ Basic understanding of blockchain
- ✅ Solidity basics

### Required Software
- Computer with internet connection
- 4GB+ RAM
- Modern browser (Chrome/Firefox)

---

## Node.js and npm

### What is Node.js?
- JavaScript runtime for your computer
- Lets you run JavaScript outside the browser
- Includes npm (package manager)

### Installation

#### Windows
1. Go to https://nodejs.org/
2. Download LTS version (Long Term Support)
3. Run installer
4. Click "Next" through wizard

#### macOS
```bash
# Using Homebrew (recommended)
brew install node

# Or download from https://nodejs.org/
```

#### Linux
```bash
# Ubuntu/Debian
sudo apt update
sudo apt install nodejs npm

# Fedora
sudo dnf install nodejs npm
```

### Verify Installation
```bash
# Check Node.js version
node --version
# Should show: v18.x.x or higher

# Check npm version
npm --version
# Should show: 9.x.x or higher
```

---

## Code Editor

### Visual Studio Code (Recommended)

**Why VS Code?**
- ✅ Free and open source
- ✅ Great extensions for Solidity
- ✅ Integrated terminal
- ✅ Git integration
- ✅ Large community

**Installation:**
1. Go to https://code.visualstudio.com/
2. Download for your OS
3. Install

**Essential Extensions:**

```bash
# Open VS Code
# Press Ctrl+Shift+X (or Cmd+Shift+X on Mac)
# Search and install these extensions:
```

1. **Solidity** by Juan Blanco
   - Syntax highlighting
   - Code completion
   - Linting

2. **Hardhat Solidity** by Nomic Foundation
   - Enhanced Solidity support
   - Hardhat integration

3. **Prettier - Code formatter**
   - Auto-format code
   - Consistent styling

4. **ESLint**
   - JavaScript linting
   - Catch errors early

### Alternative Editors
- **Remix IDE** - Browser-based, great for learning
- **IntelliJ IDEA** - Full-featured IDE
- **Sublime Text** - Lightweight editor

---

## Hardhat Setup

### What is Hardhat?

**Hardhat** is a development environment for Ethereum:
- Compile contracts
- Run tests
- Deploy contracts
- Debug transactions
- Local blockchain

### Installation

```bash
# Create project directory
mkdir my-first-dapp
cd my-first-dapp

# Initialize npm project
npm init -y

# Install Hardhat
npm install --save-dev hardhat

# Initialize Hardhat project
npx hardhat
```

**Select options:**
```
✔ What do you want to do? · Create a JavaScript project
✔ Hardhat project root: · (current directory)
✔ Do you want to add a .gitignore? · Yes
✔ Do you want to install dependencies? · Yes
```

### Project Structure

```
my-first-dapp/
├── contracts/          # Solidity smart contracts
│   └── Lock.sol
├── scripts/            # Deployment scripts
│   └── deploy.js
├── test/              # Test files
│   └── Lock.js
├── hardhat.config.js  # Configuration
├── package.json       # Dependencies
└── README.md
```

### Hardhat Configuration

**hardhat.config.js:**
```javascript
require("@nomicfoundation/hardhat-toolbox");

/** @type import('hardhat/config').HardhatUserConfig */
module.exports = {
  solidity: "0.8.19",
  networks: {
    // Local network
    hardhat: {
      chainId: 31337
    },
    // Sepolia testnet
    sepolia: {
      url: "https://rpc.sepolia.org",
      accounts: [process.env.PRIVATE_KEY] // We'll add this later
    }
  }
};
```

### Useful Hardhat Commands

```bash
# Compile contracts
npx hardhat compile

# Run tests
npx hardhat test

# Start local blockchain
npx hardhat node

# Deploy to local network
npx hardhat run scripts/deploy.js --network localhost

# Deploy to testnet
npx hardhat run scripts/deploy.js --network sepolia

# Clean artifacts
npx hardhat clean

# Get help
npx hardhat help
```

---

## MetaMask Wallet

### What is MetaMask?

**MetaMask** is a browser wallet:
- Store cryptocurrencies
- Interact with DApps
- Sign transactions
- Multiple networks

### Installation

1. **Install Extension:**
   - Chrome: https://chrome.google.com/webstore
   - Firefox: https://addons.mozilla.org
   - Search "MetaMask"
   - Click "Add to Browser"

2. **Create Wallet:**
   ```
   Click "Get Started"
   → "Create a Wallet"
   → Set password
   → Save seed phrase (VERY IMPORTANT!)
   → Confirm seed phrase
   ```

3. **⚠️ CRITICAL: Save Your Seed Phrase**
   ```
   - Write it down on paper
   - Store in safe place
   - NEVER share with anyone
   - NEVER enter on any website
   - If you lose it, you lose your funds!
   ```

### Adding Networks

#### Add Sepolia Testnet

1. Click MetaMask extension
2. Click network dropdown (top)
3. Click "Add Network"
4. Click "Add Network Manually"
5. Enter details:

```
Network Name: Sepolia
RPC URL: https://rpc.sepolia.org
Chain ID: 11155111
Currency Symbol: ETH
Block Explorer: https://sepolia.etherscan.io
```

6. Click "Save"

#### Add Localhost (for development)

```
Network Name: Localhost
RPC URL: http://127.0.0.1:8545
Chain ID: 31337
Currency Symbol: ETH
```

### Getting Your Address

```
1. Click MetaMask
2. Click account name to copy address
3. Address format: 0x742d35Cc6634C0532925a3b844Bc9e7595f0bEb
```

---

## Getting Test ETH

### Why Test ETH?

- **Free** - No real money needed
- **Safe** - Practice without risk
- **Required** - Deploy and test contracts

### Sepolia Testnet Faucets

**Option 1: Sepolia PoW Faucet**
```
1. Go to: https://sepolia-faucet.pk910.de/
2. Connect your wallet
3. Start mining (runs in browser)
4. Claim when you have enough
```

**Option 2: Alchemy Faucet**
```
1. Go to: https://sepoliafaucet.com/
2. Create free Alchemy account
3. Enter your address
4. Receive 0.5 ETH
```

**Option 3: Infura Faucet**
```
1. Go to: https://www.infura.io/faucet/sepolia
2. Create free Infura account
3. Enter your address
4. Receive ETH
```

### Local Network (Unlimited Free ETH!)

```bash
# Start local Hardhat network
npx hardhat node

# You'll see test accounts with 10,000 ETH each!
Account #0: 0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266 (10000 ETH)
Account #1: 0x70997970C51812dc3A010C7d01b50e0d17dc79C8 (10000 ETH)
...

# Import these accounts to MetaMask for testing
```

**How to Import:**
1. Open MetaMask
2. Click account icon → "Import Account"
3. Paste private key from Hardhat output
4. Now you have 10,000 test ETH!

---

## Your First Project

### Step 1: Create Project

```bash
# Create directory
mkdir hello-blockchain
cd hello-blockchain

# Initialize
npm init -y
npm install --save-dev hardhat
npx hardhat
# Choose "Create a JavaScript project"
```

### Step 2: Write Contract

**contracts/HelloWorld.sol:**
```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.19;

contract HelloWorld {
    string public message;

    constructor(string memory _initialMessage) {
        message = _initialMessage;
    }

    function setMessage(string memory _newMessage) public {
        message = _newMessage;
    }

    function getMessage() public view returns (string memory) {
        return message;
    }
}
```

### Step 3: Write Test

**test/HelloWorld.js:**
```javascript
const { expect } = require("chai");

describe("HelloWorld", function () {
  it("Should return the initial message", async function () {
    const HelloWorld = await ethers.getContractFactory("HelloWorld");
    const hello = await HelloWorld.deploy("Hello, Blockchain!");

    expect(await hello.getMessage()).to.equal("Hello, Blockchain!");
  });

  it("Should update the message", async function () {
    const HelloWorld = await ethers.getContractFactory("HelloWorld");
    const hello = await HelloWorld.deploy("Hello, Blockchain!");

    await hello.setMessage("Updated message");
    expect(await hello.getMessage()).to.equal("Updated message");
  });
});
```

### Step 4: Compile and Test

```bash
# Compile
npx hardhat compile
# ✅ Compiled 1 Solidity file successfully

# Run tests
npx hardhat test
# ✅ All tests passing!
```

### Step 5: Deploy Locally

**scripts/deploy.js:**
```javascript
async function main() {
  const HelloWorld = await ethers.getContractFactory("HelloWorld");
  console.log("Deploying HelloWorld...");

  const hello = await HelloWorld.deploy("Hello, Blockchain!");
  await hello.waitForDeployment();

  console.log("HelloWorld deployed to:", await hello.getAddress());
  console.log("Message:", await hello.getMessage());
}

main()
  .then(() => process.exit(0))
  .catch((error) => {
    console.error(error);
    process.exit(1);
  });
```

**Start local blockchain:**
```bash
# Terminal 1: Start local network
npx hardhat node
```

**Deploy:**
```bash
# Terminal 2: Deploy contract
npx hardhat run scripts/deploy.js --network localhost

# Output:
# Deploying HelloWorld...
# HelloWorld deployed to: 0x5FbDB2315678afecb367f032d93F642f64180aa3
# Message: Hello, Blockchain!
```

### Step 6: Interact with Contract

**scripts/interact.js:**
```javascript
async function main() {
  // Address from deployment
  const contractAddress = "0x5FbDB2315678afecb367f032d93F642f64180aa3";

  // Get contract
  const HelloWorld = await ethers.getContractFactory("HelloWorld");
  const hello = HelloWorld.attach(contractAddress);

  // Read message
  console.log("Current message:", await hello.getMessage());

  // Update message
  console.log("Updating message...");
  const tx = await hello.setMessage("New message!");
  await tx.wait();

  // Read updated message
  console.log("Updated message:", await hello.getMessage());
}

main()
  .then(() => process.exit(0))
  .catch((error) => {
    console.error(error);
    process.exit(1);
  });
```

**Run:**
```bash
npx hardhat run scripts/interact.js --network localhost

# Output:
# Current message: Hello, Blockchain!
# Updating message...
# Updated message: New message!
```

---

## Essential Tools

### 1. Block Explorers

**Etherscan (Mainnet/Testnets):**
- View transactions: https://etherscan.io
- Sepolia: https://sepolia.etherscan.io
- Verify contracts
- Check balances

### 2. OpenZeppelin

**Secure, audited smart contract library:**
```bash
npm install @openzeppelin/contracts
```

**Usage:**
```solidity
import "@openzeppelin/contracts/token/ERC20/ERC20.sol";

contract MyToken is ERC20 {
    constructor() ERC20("MyToken", "MTK") {
        _mint(msg.sender, 1000000 * 10 ** decimals());
    }
}
```

### 3. Ethers.js

**Library for interacting with Ethereum:**
```bash
npm install ethers
```

**Usage:**
```javascript
const { ethers } = require("ethers");

// Connect to network
const provider = new ethers.JsonRpcProvider("http://localhost:8545");

// Get signer
const signer = await provider.getSigner();

// Interact with contract
const contract = new ethers.Contract(address, abi, signer);
```

---

## Troubleshooting

### Issue: "Cannot find module"
```bash
# Solution: Install dependencies
npm install
```

### Issue: "Invalid nonce"
```bash
# Solution: Reset MetaMask account
# Settings → Advanced → Reset Account
```

### Issue: "Gas estimation failed"
```bash
# Solution: Check your contract logic
# Add console.log for debugging
# Use try-catch in tests
```

### Issue: "Insufficient funds"
```bash
# Solution: Get test ETH from faucet
# Or use local network (unlimited ETH)
```

---

## Summary

**You now have:**
- ✅ Node.js and npm installed
- ✅ VS Code with Solidity extension
- ✅ Hardhat development environment
- ✅ MetaMask wallet configured
- ✅ Test ETH for deployment
- ✅ First contract deployed!

**Next steps:**
- [Build Your First DApp →](./02-first-dapp.md)
- [Testing and Deployment →](./03-testing-deployment.md)
- [Best Practices →](./04-best-practices.md)

---

## Quick Reference

```bash
# Create new project
mkdir my-project && cd my-project
npm init -y
npm install --save-dev hardhat
npx hardhat

# Compile
npx hardhat compile

# Test
npx hardhat test

# Start local network
npx hardhat node

# Deploy
npx hardhat run scripts/deploy.js --network localhost

# Clean
npx hardhat clean
```

---

**Previous:** [← CryptoZombies Guide](../03-solidity-programming/04-cryptozombies-guide.md) | **Next:** [Building Your First DApp →](./02-first-dapp.md)
