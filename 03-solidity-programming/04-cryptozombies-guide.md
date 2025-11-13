# CryptoZombies Course Guide

## What is CryptoZombies?

**CryptoZombies** (https://cryptozombies.io/) is a **free**, **interactive** course that teaches you Solidity by building a zombie game!

---

## Why CryptoZombies?

### ✅ Pros
- **Free** - Completely free
- **Interactive** - Learn by doing
- **Fun** - Game-based learning
- **Comprehensive** - Covers most Solidity concepts
- **Progressive** - Starts easy, gets advanced
- **Gamified** - Earn achievements and collectibles

### 📚 What You'll Learn
- Smart contract basics
- Functions and state variables
- Structs and arrays
- Mappings
- Events
- Inheritance
- Interfaces
- ERC721 (NFTs)
- Security best practices
- Gas optimization

---

## Course Structure

### Lesson 1: Making the Zombie Factory (1-2 hours)
**Topics:**
- Contract structure
- State variables
- Structs
- Arrays
- Functions
- Events

**What You'll Build:**
```solidity
// Create zombies with DNA
contract ZombieFactory {
  struct Zombie {
    string name;
    uint dna;
  }

  Zombie[] public zombies;

  function createZombie(string memory _name, uint _dna) public {
    zombies.push(Zombie(_name, _dna));
  }
}
```

**Key Takeaways:**
- How to structure a smart contract
- Creating custom types with structs
- Dynamic arrays
- Creating and emitting events

---

### Lesson 2: Zombies Attack Their Victims (1-2 hours)
**Topics:**
- Mappings
- msg.sender
- Require statements
- Inheritance
- Import
- Storage vs Memory

**What You'll Build:**
```solidity
// Feed zombies to change their DNA
contract ZombieFeeding is ZombieFactory {
  function feedOnKitty(uint _zombieId, uint _kittyId) public {
    // Zombie eats CryptoKitty and gets new DNA!
  }
}
```

**Key Takeaways:**
- Using mappings for key-value storage
- Contract inheritance
- Interacting with other contracts
- Storage vs memory keywords

---

### Lesson 3: Advanced Solidity Concepts (2-3 hours)
**Topics:**
- Immutability of contracts
- Ownable contracts
- Gas optimization
- Time units
- Function modifiers
- Saving gas with view functions

**What You'll Build:**
```solidity
contract ZombieHelper is ZombieFeeding {
  modifier aboveLevel(uint _level, uint _zombieId) {
    require(zombies[_zombieId].level >= _level);
    _;
  }

  function changeName(uint _zombieId, string _newName)
    external
    aboveLevel(2, _zombieId)
  {
    // Only high-level zombies can change name
  }
}
```

**Key Takeaways:**
- Creating reusable modifiers
- Gas optimization techniques
- Working with time
- Making contracts upgradeable

---

### Lesson 4: Zombie Battle System (2-3 hours)
**Topics:**
- Payable functions
- Withdrawals
- Random numbers
- Preventing overflows

**What You'll Build:**
```solidity
contract ZombieAttack is ZombieHelper {
  function attack(uint _zombieId, uint _targetId)
    external
    ownerOf(_zombieId)
  {
    // Battle logic
    // Winner gets experience
  }
}
```

**Key Takeaways:**
- Accepting Ether payments
- Withdrawing Ether safely
- Random number generation (and its limitations)
- Security considerations

---

### Lesson 5: ERC721 & Crypto-Collectibles (2-3 hours)
**Topics:**
- Token standards
- ERC721 standard
- Implementing interfaces
- Libraries

**What You'll Build:**
```solidity
contract ZombieOwnership is ZombieAttack, ERC721 {
  function balanceOf(address _owner) public view returns (uint256) {
    // Return number of zombies owned
  }

  function transferFrom(address _from, address _to, uint256 _tokenId) public {
    // Transfer zombie
  }
}
```

**Key Takeaways:**
- Understanding token standards
- Implementing ERC721 (NFT standard)
- Making your tokens compatible with marketplaces
- Using libraries

---

### Lesson 6: App Front-ends & Web3.js (2-3 hours)
**Topics:**
- Web3.js
- Connecting to MetaMask
- Calling contract functions
- Listening to events

**What You'll Build:**
```javascript
// Frontend JavaScript code
async function createZombie(name) {
  const tx = await zombieContract.methods
    .createRandomZombie(name)
    .send({ from: userAccount });

  console.log("Zombie created!");
}
```

**Key Takeaways:**
- Connecting frontend to smart contracts
- Using Web3.js or Ethers.js
- Handling transactions
- Real-time updates with events

---

## Tips for Success

### 1. Take Your Time
- Don't rush through lessons
- Make sure you understand each concept
- Re-read explanations if needed

### 2. Experiment
- Try modifying the code
- See what breaks and why
- Test different values

### 3. Take Notes
- Write down new concepts
- Create your own examples
- Build a personal reference guide

### 4. Complete All Lessons
- Each lesson builds on previous ones
- Don't skip ahead
- Practice makes perfect

### 5. After Each Lesson
- Review what you learned
- Try to build something similar
- Explain concepts in your own words

---

## Beyond CryptoZombies

### After Completing the Course:

#### 1. Build Your Own Projects
Start simple:
- Todo list smart contract
- Simple voting system
- Basic token
- Simple game

#### 2. Study Real Contracts
Look at popular contracts on Etherscan:
- Uniswap
- AAVE
- OpenSea
- ERC20 tokens

#### 3. Learn Security
- Common vulnerabilities
- Reentrancy attacks
- Integer overflow/underflow
- Access control issues

Study resources:
- SWC Registry (Smart Contract Weakness Classification)
- Ethernaut (security challenges)
- Damn Vulnerable DeFi

#### 4. Practice More
- Speedrun Ethereum (https://speedrunethereum.com/)
- Ethernaut (https://ethernaut.openzeppelin.com/)
- More CryptoZombies lessons

#### 5. Join Communities
- Discord servers
- Reddit (r/ethdev)
- Stack Exchange
- Twitter developers

---

## Supplementary Learning

### While Doing CryptoZombies

#### Concept: Structs
**CryptoZombies teaches:**
```solidity
struct Zombie {
  string name;
  uint dna;
}
```

**Practice exercise:**
```solidity
// Create a struct for a Car
struct Car {
  string brand;
  string model;
  uint year;
  address owner;
}

Car[] public cars;
```

#### Concept: Mappings
**CryptoZombies teaches:**
```solidity
mapping (address => uint) public ownerZombieCount;
```

**Practice exercise:**
```solidity
// Create mapping for student grades
mapping (address => uint) public studentGrades;
mapping (address => bool) public hasPassedExam;

function submitGrade(uint grade) public {
  studentGrades[msg.sender] = grade;
  if (grade >= 50) {
    hasPassedExam[msg.sender] = true;
  }
}
```

#### Concept: Events
**CryptoZombies teaches:**
```solidity
event NewZombie(uint zombieId, string name, uint dna);
```

**Practice exercise:**
```solidity
// Events for a simple marketplace
event ItemListed(uint itemId, address seller, uint price);
event ItemSold(uint itemId, address buyer, uint price);
event ItemRemoved(uint itemId);
```

---

## Common Questions

### Q: Is CryptoZombies enough to become a Solidity developer?
**A:** It's an excellent start, but not enough. You'll need:
- Study more advanced topics (DeFi, security)
- Build your own projects
- Learn testing and deployment
- Study real-world contracts
- Practice continuously

### Q: Should I do CryptoZombies before or after learning basics?
**A:** Either works!
- **Before:** Fun introduction, learn by doing
- **After:** Reinforces concepts, practical application

This guide recommends learning basics first, then CryptoZombies.

### Q: How long does CryptoZombies take?
**A:**
- **Lesson 1-6:** 10-15 hours total
- **With practice:** 20-30 hours
- Pace yourself, don't rush!

### Q: What if I get stuck?
**A:**
1. Re-read the lesson
2. Check the hints
3. Look at the solution
4. Ask in the community
5. Google the concept
6. Come back later with fresh eyes

### Q: Do I need to pay for CryptoZombies?
**A:** No! It's completely free. Some advanced lessons may require a small fee, but the core curriculum is free.

---

## Checklist

### Before Starting
- [ ] Complete JavaScript fundamentals
- [ ] Understand blockchain basics
- [ ] Read Solidity basics guide
- [ ] Set up Remix IDE
- [ ] Have MetaMask installed

### During the Course
- [ ] Complete Lesson 1 (Zombie Factory)
- [ ] Complete Lesson 2 (Zombie Feeding)
- [ ] Complete Lesson 3 (Advanced Solidity)
- [ ] Complete Lesson 4 (Battle System)
- [ ] Complete Lesson 5 (ERC721)
- [ ] Complete Lesson 6 (Web3.js)
- [ ] Take notes on key concepts
- [ ] Build practice exercises

### After Completing
- [ ] Build a simple project from scratch
- [ ] Deploy to testnet
- [ ] Read Bitcoin whitepaper
- [ ] Read Ethereum whitepaper
- [ ] Study security best practices
- [ ] Join developer communities

---

## Additional Resources

### Official Documentation
- Solidity Docs: https://docs.soliditylang.org/
- Ethereum Docs: https://ethereum.org/developers

### Video Courses
- Patrick Collins: Solidity, Blockchain, and Smart Contract Course
- Eat The Blocks: DeFi tutorials
- Dapp University: Full-stack blockchain development

### Practice Platforms
- Remix IDE: https://remix.ethereum.org/
- Ethernaut: https://ethernaut.openzeppelin.com/
- Capture the Ether: https://capturetheether.com/

### Communities
- r/ethdev (Reddit)
- Ethereum Stack Exchange
- Discord servers (Ethereum, OpenZeppelin, etc.)

---

## Summary

**CryptoZombies is:**
- ✅ Perfect for beginners
- ✅ Fun and engaging
- ✅ Comprehensive coverage
- ✅ Free and accessible
- ✅ Industry-recognized

**But remember:**
- It's a starting point, not the endpoint
- Practice building your own projects
- Study security thoroughly
- Join the community
- Never stop learning

**Ready to start?** Head to https://cryptozombies.io/ and begin your journey!

---

**Previous:** [← Advanced Solidity](./03-advanced-solidity.md) | **Next:** [Development Setup →](../04-practical-development/01-setup.md)
