# How Blockchains Work - Deep Technical Dive

Now that you know **what** blockchain is, let's understand **how** it actually works under the hood.

---

## Table of Contents

1. [Hashing - The Foundation](#hashing)
2. [Mining and Proof of Work](#mining)
3. [Transactions](#transactions)
4. [Consensus Mechanisms](#consensus)
5. [Network and Nodes](#network)
6. [Forks](#forks)
7. [Building a Real Blockchain](#building-a-blockchain)

---

## Hashing

### What is a Hash?

A hash is a **one-way function** that converts any input into a fixed-size output.

```
Input (any size) → Hash Function → Output (fixed size)

"Hello" → SHA256 → "185f8db32271fe25f561a6fc938b2e264306ec304eda518007d1764826381969"

"Hello World" → SHA256 → "a591a6d40bf420404a011733cfb7b190d62c65bf0bcda32b57b277d9ad9f146e"
```

### Properties of Hash Functions

#### 1. Deterministic
Same input always produces same output:
```javascript
SHA256("Hello") // Always: "185f8db32..."
SHA256("Hello") // Always: "185f8db32..."
```

#### 2. Quick to Compute
Hashing is fast, regardless of input size:
```javascript
SHA256("Hi")              // 0.001ms
SHA256("Entire book...")  // 0.001ms (still fast!)
```

#### 3. Avalanche Effect
Tiny change in input → completely different output:
```javascript
SHA256("Hello")  // "185f8db32271fe25f561..."
SHA256("hello")  // "2cf24dba5fb0a30e26e8..." (Completely different!)
                 // Only changed capital H to lowercase h
```

#### 4. One-Way Function
Cannot reverse engineer input from hash:
```javascript
// Easy
input = "Hello"
hash = SHA256(input) // "185f8db32..."

// Impossible
hash = "185f8db32..."
input = ???  // Cannot find original input!
```

#### 5. Collision Resistant
Nearly impossible to find two inputs with same hash:
```javascript
SHA256("Hello") // "185f8db32..."
SHA256("???")   // Want same hash - virtually impossible!
```

### Hashing in JavaScript

```javascript
// Using Node.js crypto module
const crypto = require('crypto');

function hash(data) {
  return crypto.createHash('sha256')
    .update(data)
    .digest('hex');
}

console.log(hash("Hello"));        // "185f8db32271fe25..."
console.log(hash("Hello World"));  // "a591a6d40bf42040..."

// Hash an object
const block = {
  timestamp: "2024-01-01",
  data: "Alice → Bob: 10 BTC",
  previousHash: "000000"
};

const blockHash = hash(JSON.stringify(block));
console.log(blockHash);
```

### Why Hashing Matters for Blockchain

1. **Block Identification**: Each block has a unique hash
2. **Data Integrity**: If data changes, hash changes
3. **Linking Blocks**: Each block stores previous block's hash
4. **Mining**: Finding hash with specific properties (more below)

---

## Mining and Proof of Work

### The Problem: Anyone Can Add Blocks

If anyone could add blocks instantly:
- Spam blocks
- Create fake transactions
- Rewrite history

**Solution: Make it hard (but not impossible) to add blocks**

### How Mining Works

#### Step 1: The Challenge

Find a hash that starts with specific number of zeros:

```
EASY (1 zero):
Hash must start with: 0...
Example: 0abc123...

MEDIUM (3 zeros):
Hash must start with: 000...
Example: 000abc1...

HARD (5 zeros):
Hash must start with: 00000...
Example: 00000ab...

VERY HARD (10 zeros):
Hash must start with: 0000000000...
Example: 0000000000abc...
```

Bitcoin currently requires about **19 leading zeros**!

#### Step 2: The Nonce

Problem: Block data is fixed (transactions, previous hash, timestamp)
If you hash it, you always get same hash

Solution: Add a **nonce** (number used once) that you can change:

```javascript
const block = {
  data: "Alice → Bob: 10 BTC",
  previousHash: "000000abc...",
  nonce: 0  // ← Change this!
};

// Try different nonces
block.nonce = 0;
hash(block); // "abc123..." ❌ Doesn't start with 0000

block.nonce = 1;
hash(block); // "def456..." ❌ Doesn't start with 0000

block.nonce = 2;
hash(block); // "ghi789..." ❌ Doesn't start with 0000

// Keep trying...

block.nonce = 35293;
hash(block); // "0000ab7..." ✅ Found it!
```

#### Step 3: The Race

```
Miner 1: Trying nonce 0, 1, 2, 3...
Miner 2: Trying nonce 1000, 1001, 1002...
Miner 3: Trying nonce 5000, 5001, 5002...

↓ (10 minutes of computing)

Miner 2: Found it! Nonce = 4,582,193
Broadcast to network: "I found a valid block!"

Other miners verify: "Yes, this hash is valid!"
Add block to blockchain
Start mining next block
```

### Mining Implementation

```javascript
const crypto = require('crypto');

class Block {
  constructor(timestamp, data, previousHash = '') {
    this.timestamp = timestamp;
    this.data = data;
    this.previousHash = previousHash;
    this.nonce = 0;
    this.hash = this.calculateHash();
  }

  calculateHash() {
    return crypto.createHash('sha256')
      .update(
        this.previousHash +
        this.timestamp +
        JSON.stringify(this.data) +
        this.nonce
      )
      .digest('hex');
  }

  mineBlock(difficulty) {
    // Create target: "000..." (difficulty zeros)
    const target = Array(difficulty + 1).join('0');

    console.log(`Mining block... Target: ${target}...`);

    // Keep trying until hash starts with target
    while (this.hash.substring(0, difficulty) !== target) {
      this.nonce++;
      this.hash = this.calculateHash();
    }

    console.log(`Block mined! Nonce: ${this.nonce}`);
    console.log(`Hash: ${this.hash}`);
  }
}

// Try it!
const block = new Block("2024-01-01", "Alice → Bob: 10 BTC");

console.log("\n--- Difficulty 2 ---");
block.mineBlock(2);  // Takes milliseconds

console.log("\n--- Difficulty 4 ---");
block.nonce = 0;  // Reset
block.mineBlock(4);  // Takes seconds

console.log("\n--- Difficulty 5 ---");
block.nonce = 0;  // Reset
block.mineBlock(5);  // Takes longer!
```

**Output:**
```
--- Difficulty 2 ---
Mining block... Target: 00...
Block mined! Nonce: 143
Hash: 00ae48b9...

--- Difficulty 4 ---
Mining block... Target: 0000...
Block mined! Nonce: 25137
Hash: 0000c12f...

--- Difficulty 5 ---
Mining block... Target: 00000...
Block mined! Nonce: 856327
Hash: 00000b7a...
```

### Why Mining Works

1. **Security**: Expensive to create blocks (electricity, hardware)
2. **Decentralization**: Anyone with computing power can mine
3. **Rate Control**: Difficulty adjusts to maintain ~10 min per block (Bitcoin)
4. **Incentive**: Miners get rewarded (block reward + transaction fees)

### Mining Difficulty Adjustment

Bitcoin adjusts difficulty every 2,016 blocks (~2 weeks):

```
If blocks are mined too fast:
  Increase difficulty (more zeros required)

If blocks are mined too slow:
  Decrease difficulty (fewer zeros required)

Goal: ~10 minutes per block
```

---

## Transactions

### Transaction Structure

```javascript
{
  "from": "0x742d35Cc6634C0532925a3b844Bc9e7595f0bEb",
  "to": "0x5A0b54D5dc17e0AadC383d2db43B0a0D3E029c4c",
  "amount": 10.5,
  "timestamp": "2024-01-01T12:00:00Z",
  "signature": "304502210098...",
  "hash": "a7f8bc2..."
}
```

### Transaction Lifecycle

#### 1. Create Transaction

```javascript
const transaction = {
  from: "Alice",
  to: "Bob",
  amount: 10
};
```

#### 2. Sign Transaction

```javascript
// Alice signs with her private key
const signature = sign(transaction, alicePrivateKey);
transaction.signature = signature;
```

#### 3. Broadcast to Network

```javascript
// Send to network
broadcastTransaction(transaction);
```

#### 4. Transaction Pool (Mempool)

```
[Pending Transactions]
- Alice → Bob: 10 (fee: 0.001)
- Carol → Dave: 5 (fee: 0.002)
- Eve → Frank: 20 (fee: 0.003)
```

Miners select transactions (usually highest fees first)

#### 5. Include in Block

```javascript
const block = {
  transactions: [
    { from: "Eve", to: "Frank", amount: 20 },    // Highest fee
    { from: "Carol", to: "Dave", amount: 5 },    // Medium fee
    { from: "Alice", to: "Bob", amount: 10 }     // Lower fee
  ],
  // ... other block data
};
```

#### 6. Mine Block

Miner finds valid nonce, broadcasts block

#### 7. Confirmation

```
1 confirmation: Block added to blockchain
2 confirmations: One more block added after yours
3 confirmations: Two more blocks...
6 confirmations: Generally considered final (Bitcoin)
```

### UTXO Model (Bitcoin)

Bitcoin uses **Unspent Transaction Outputs**:

```
Alice has: [10 BTC from previous transaction]

Alice sends 6 BTC to Bob:

Transaction:
  Inputs:  [10 BTC from previous transaction]
  Outputs: [6 BTC to Bob, 4 BTC back to Alice (change)]

Result:
  Alice has: [4 BTC]
  Bob has:   [6 BTC]
```

Think of it like cash:
- You have a $10 bill
- Want to pay $6
- Give the $10 bill
- Get $4 change

### Account Model (Ethereum)

Ethereum uses **accounts with balances**:

```
Before:
  Alice: 10 ETH
  Bob:   5 ETH

Alice sends 6 ETH to Bob:

After:
  Alice: 4 ETH
  Bob:   11 ETH
```

More intuitive, like a bank account.

---

## Consensus Mechanisms

How do distributed nodes agree on what's valid?

### 1. Proof of Work (PoW)

**Used by:** Bitcoin, Ethereum (before 2022)

**How it works:**
- Solve computational puzzle (mining)
- First to solve gets to add block
- Others verify solution (quick)

**Pros:**
- ✅ Very secure
- ✅ Truly decentralized
- ✅ Tested at scale

**Cons:**
- ❌ Energy intensive
- ❌ Slow (Bitcoin: ~7 tx/sec)
- ❌ Expensive hardware needed

### 2. Proof of Stake (PoS)

**Used by:** Ethereum (after 2022), Cardano, Polkadot

**How it works:**
- Lock up coins as "stake"
- Selected to propose blocks based on stake
- Bad behavior = lose stake (slashing)

**Example:**
```
Validators:
- Alice: 1000 ETH staked (10% chance to propose)
- Bob:   2000 ETH staked (20% chance to propose)
- Carol: 500 ETH staked  (5% chance to propose)

Random selection weighted by stake
```

**Pros:**
- ✅ Energy efficient (99.95% less than PoW)
- ✅ Lower barrier to entry
- ✅ Faster transactions

**Cons:**
- ❌ "Rich get richer"
- ❌ Less battle-tested
- ❌ More complex

### 3. Other Mechanisms

**Delegated Proof of Stake (DPoS):**
- Vote for delegates who validate
- Faster, but more centralized

**Proof of Authority (PoA):**
- Trusted validators
- Very fast, but centralized
- Good for private blockchains

**Proof of Space:**
- Use hard drive space instead of computation
- Used by Chia

---

## Network and Nodes

### Types of Nodes

#### 1. Full Nodes
```
[Full Node]
- Stores entire blockchain
- Validates all transactions
- Can relay transactions
- Size: ~500GB (Bitcoin)
```

#### 2. Light Nodes (SPV)
```
[Light Node]
- Stores only block headers
- Trusts full nodes for validation
- Mobile-friendly
- Size: ~1GB
```

#### 3. Mining Nodes
```
[Mining Node]
- Full node + mining software
- Creates new blocks
- Requires specialized hardware
```

### Peer-to-Peer Network

```
         Node A
         /    \
        /      \
    Node B -- Node C
      |         |
      |         |
    Node D -- Node E
        \      /
         \    /
         Node F
```

**How it works:**
1. Node A creates transaction
2. Broadcasts to connected peers (B, C)
3. B and C validate and broadcast to their peers
4. Propagates through entire network
5. Eventually all nodes have the transaction

### Network Communication

```javascript
// Simplified P2P communication

// Node receives new transaction
function onNewTransaction(transaction) {
  // Validate
  if (validateTransaction(transaction)) {
    // Add to mempool
    mempool.add(transaction);

    // Broadcast to peers
    peers.forEach(peer => {
      peer.send(transaction);
    });
  }
}

// Node receives new block
function onNewBlock(block) {
  // Validate
  if (validateBlock(block)) {
    // Add to blockchain
    blockchain.addBlock(block);

    // Remove transactions from mempool
    block.transactions.forEach(tx => {
      mempool.remove(tx);
    });

    // Broadcast to peers
    peers.forEach(peer => {
      peer.send(block);
    });
  }
}
```

---

## Forks

### What is a Fork?

When the blockchain splits into two paths:

```
Block 1 → Block 2 → Block 3
                      ↓
                    Block 4a (Miner A finds this)
                      ↓
                    Block 4b (Miner B finds this at same time)
```

### Soft Fork vs Hard Fork

#### Soft Fork (Backward Compatible)
```
Old rules: Block size ≤ 2MB
New rules: Block size ≤ 1MB (stricter)

Old nodes: Can still validate new blocks ✅
New nodes: Will reject old blocks if > 1MB
```

**Example:** SegWit in Bitcoin

#### Hard Fork (Not Backward Compatible)
```
Old rules: Block size ≤ 1MB
New rules: Block size ≤ 8MB (less strict)

Old nodes: Will reject new blocks > 1MB ❌
New nodes: Accept larger blocks ✅

Result: Chain splits!
```

**Example:** Bitcoin → Bitcoin Cash (2017)

### Resolving Forks - Longest Chain Rule

```
         → Block 4a → Block 5a (2 blocks)
        /
Block 3
        \
         → Block 4b → Block 5b → Block 6b (3 blocks)

Longest chain (4b-5b-6b) wins!
Block 4a and 5a are orphaned
```

**This is why we wait for confirmations!**

---

## Building a Real Blockchain

Let's put it all together:

```javascript
const crypto = require('crypto');

// Transaction class
class Transaction {
  constructor(fromAddress, toAddress, amount) {
    this.fromAddress = fromAddress;
    this.toAddress = toAddress;
    this.amount = amount;
    this.timestamp = Date.now();
  }

  calculateHash() {
    return crypto.createHash('sha256')
      .update(this.fromAddress + this.toAddress + this.amount + this.timestamp)
      .digest('hex');
  }

  signTransaction(signingKey) {
    if (signingKey.getPublic('hex') !== this.fromAddress) {
      throw new Error('You cannot sign transactions for other wallets!');
    }

    const hashTx = this.calculateHash();
    const sig = signingKey.sign(hashTx, 'base64');
    this.signature = sig.toDER('hex');
  }

  isValid() {
    if (this.fromAddress === null) return true; // Mining reward

    if (!this.signature || this.signature.length === 0) {
      throw new Error('No signature in this transaction');
    }

    const publicKey = ec.keyFromPublic(this.fromAddress, 'hex');
    return publicKey.verify(this.calculateHash(), this.signature);
  }
}

// Block class
class Block {
  constructor(timestamp, transactions, previousHash = '') {
    this.timestamp = timestamp;
    this.transactions = transactions;
    this.previousHash = previousHash;
    this.hash = this.calculateHash();
    this.nonce = 0;
  }

  calculateHash() {
    return crypto.createHash('sha256')
      .update(
        this.previousHash +
        this.timestamp +
        JSON.stringify(this.transactions) +
        this.nonce
      )
      .digest('hex');
  }

  mineBlock(difficulty) {
    const target = Array(difficulty + 1).join('0');

    while (this.hash.substring(0, difficulty) !== target) {
      this.nonce++;
      this.hash = this.calculateHash();
    }

    console.log(`Block mined: ${this.hash}`);
  }

  hasValidTransactions() {
    for (const tx of this.transactions) {
      if (!tx.isValid()) {
        return false;
      }
    }
    return true;
  }
}

// Blockchain class
class Blockchain {
  constructor() {
    this.chain = [this.createGenesisBlock()];
    this.difficulty = 2;
    this.pendingTransactions = [];
    this.miningReward = 100;
  }

  createGenesisBlock() {
    return new Block(Date.parse('2024-01-01'), [], '0');
  }

  getLatestBlock() {
    return this.chain[this.chain.length - 1];
  }

  minePendingTransactions(miningRewardAddress) {
    // Create reward transaction
    const rewardTx = new Transaction(null, miningRewardAddress, this.miningReward);
    this.pendingTransactions.push(rewardTx);

    // Create and mine new block
    const block = new Block(Date.now(), this.pendingTransactions, this.getLatestBlock().hash);
    block.mineBlock(this.difficulty);

    console.log('Block successfully mined!');
    this.chain.push(block);

    // Reset pending transactions
    this.pendingTransactions = [];
  }

  addTransaction(transaction) {
    if (!transaction.fromAddress || !transaction.toAddress) {
      throw new Error('Transaction must include from and to address');
    }

    if (!transaction.isValid()) {
      throw new Error('Cannot add invalid transaction to chain');
    }

    if (transaction.amount <= 0) {
      throw new Error('Transaction amount should be higher than 0');
    }

    // Check if sender has enough balance
    const balance = this.getBalanceOfAddress(transaction.fromAddress);
    if (balance < transaction.amount) {
      throw new Error('Not enough balance');
    }

    this.pendingTransactions.push(transaction);
  }

  getBalanceOfAddress(address) {
    let balance = 0;

    for (const block of this.chain) {
      for (const trans of block.transactions) {
        if (trans.fromAddress === address) {
          balance -= trans.amount;
        }

        if (trans.toAddress === address) {
          balance += trans.amount;
        }
      }
    }

    return balance;
  }

  getAllTransactionsForWallet(address) {
    const txs = [];

    for (const block of this.chain) {
      for (const tx of block.transactions) {
        if (tx.fromAddress === address || tx.toAddress === address) {
          txs.push(tx);
        }
      }
    }

    return txs;
  }

  isChainValid() {
    // Check genesis block
    const realGenesis = JSON.stringify(this.createGenesisBlock());
    if (realGenesis !== JSON.stringify(this.chain[0])) {
      return false;
    }

    // Check all other blocks
    for (let i = 1; i < this.chain.length; i++) {
      const currentBlock = this.chain[i];
      const previousBlock = this.chain[i - 1];

      // Check if transactions are valid
      if (!currentBlock.hasValidTransactions()) {
        return false;
      }

      // Check if hash is valid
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

// Usage example
const myBlockchain = new Blockchain();

// Create some transactions
console.log('\n Starting the miner...');
myBlockchain.minePendingTransactions('miner-address');

console.log('\n Creating transaction...');
const tx1 = new Transaction('address1', 'address2', 10);
myBlockchain.addTransaction(tx1);

console.log('\n Starting the miner again...');
myBlockchain.minePendingTransactions('miner-address');

console.log(`\nBalance of miner: ${myBlockchain.getBalanceOfAddress('miner-address')}`);

console.log('\n Blockchain valid?', myBlockchain.isChainValid());
```

---

## Summary

**How Blockchain Works:**

1. **Transactions** are created and broadcast
2. **Miners** collect transactions into blocks
3. **Mining** finds valid hash (Proof of Work)
4. **Block** is broadcast to network
5. **Nodes** validate and add to chain
6. **Consensus** ensures all nodes agree
7. **Chain** continues growing

**Key Mechanisms:**
- **Hashing**: Creates unique fingerprints
- **Mining**: Makes blocks expensive to create
- **Consensus**: Nodes agree on truth
- **P2P Network**: Decentralized communication
- **Cryptography**: Secures transactions

---

## Next Steps

Now you understand how blockchains work! Next:

1. [Cryptography Basics →](./03-cryptography.md) - Deep dive into the crypto
2. [Bitcoin Deep Dive →](./04-bitcoin.md) - How Bitcoin implements these concepts
3. [Ethereum Explained →](./05-ethereum.md) - Smart contracts and the EVM

## Practice Exercises

1. Modify the mining difficulty and see how it affects mining time
2. Add transaction fees to the blockchain
3. Implement a simple wallet that can create and sign transactions
4. Create a visualization of the blockchain structure
5. Add a simple proof-of-stake mechanism

---

**Previous:** [← What is Blockchain?](./01-what-is-blockchain.md) | **Next:** [Cryptography Basics →](./03-cryptography.md)
