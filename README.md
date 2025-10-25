# Foundry DAO Governance System

A complete decentralized autonomous organization (DAO) governance system built with Solidity and Foundry. This project demonstrates a production-ready on-chain governance mechanism where token holders can propose, vote on, and execute changes to controlled smart contracts.

## 📋 Table of Contents

- [Overview](#overview)
- [Business Case](#business-case)
- [Architecture](#architecture)
- [Technologies Used](#technologies-used)
- [Smart Contracts](#smart-contracts)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [Testing](#testing)
- [Governance Workflow](#governance-workflow)
- [Security Considerations](#security-considerations)
- [License](#license)

## 🎯 Overview

This project implements a fully functional DAO governance system with the following key features:

1. **Democratic Control**: A contract (Box) is controlled entirely by the DAO
2. **Vote-Based Execution**: Every transaction must be voted on and approved by token holders
3. **ERC20 Voting Power**: Governance tokens (ERC20) are used for voting rights
4. **Timelock Security**: A mandatory delay between vote approval and execution for security
5. **Quorum Requirements**: Proposals must meet a minimum participation threshold

## 💼 Business Case

### Problem Statement
Traditional smart contract governance often relies on:
- Single owner control (centralization risk)
- Multi-signature wallets (limited participation)
- Off-chain voting mechanisms (trust assumptions)

### Solution
This DAO governance system provides:
- **Decentralized Decision Making**: No single entity controls the system
- **Transparent Voting**: All votes are recorded on-chain
- **Token-Based Voting Power**: Stake-weighted democratic participation
- **Security Through Delay**: Time-locked execution prevents rushed changes
- **Auditability**: Complete on-chain history of all proposals and votes

### Use Cases
- **Protocol Upgrades**: Community-driven smart contract updates
- **Treasury Management**: Democratic control over DAO funds
- **Parameter Adjustments**: Collective decision on system configurations
- **Emergency Actions**: Coordinated response to critical situations

## 🏗️ Architecture

The system consists of four main components:

```
┌─────────────┐
│  GovToken   │ ← ERC20 token with voting capabilities
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ MyGovernor  │ ← Governance logic & voting mechanism
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  TimeLock   │ ← Delay enforcement before execution
└──────┬──────┘
       │
       ▼
┌─────────────┐
│     Box     │ ← Example controlled contract
└─────────────┘
```

### Governance Flow
1. **Proposal**: Token holder creates a proposal
2. **Voting Delay**: Short period before voting begins
3. **Active Voting**: Token holders cast votes (1 week)
4. **Quorum Check**: Verify minimum participation (4% of supply)
5. **Queue**: Successful proposals queued in timelock
6. **Execution Delay**: 1 hour minimum delay
7. **Execution**: Proposal executed automatically

## 🛠️ Technologies Used

### Core Framework
- **Foundry**: Fast, portable, and modular Ethereum development toolkit
  - `forge`: Ethereum testing framework
  - `cast`: Swiss army knife for interacting with EVM smart contracts

### Smart Contract Libraries
- **OpenZeppelin Contracts v5.x**: Industry-standard secure contract implementations
  - `Governor`: Base governance contract
  - `GovernorSettings`: Configurable voting parameters
  - `GovernorCountingSimple`: Simple voting mechanism (For/Against/Abstain)
  - `GovernorVotes`: Integration with vote-tracking tokens
  - `GovernorVotesQuorumFraction`: Quorum based on token supply percentage
  - `GovernorTimelockControl`: Timelock integration for delayed execution
  - `TimelockController`: Time-delayed transaction execution
  - `ERC20Votes`: ERC20 with voting and delegation

### Development Tools
- **Solidity ^0.8.19**: Smart contract programming language
- **Forge-Std**: Foundry's standard library for testing

## 📜 Smart Contracts

### GovToken.sol
**Purpose**: Governance token with voting capabilities

**Features**:
- ERC20 compliant fungible token
- Vote delegation mechanism
- Checkpoint-based vote tracking
- EIP-2612 permit functionality for gasless approvals

**Key Functions**:
- `mint(address to, uint256 amount)`: Mint new governance tokens
- `delegate(address delegatee)`: Delegate voting power

### MyGovernor.sol
**Purpose**: Core governance logic and voting mechanism

**Configuration**:
- **Voting Delay**: 1 block
- **Voting Period**: 50,400 blocks (~1 week)
- **Proposal Threshold**: 0 tokens
- **Quorum**: 4% of total token supply

**Key Functions**:
- `propose()`: Create a new proposal
- `castVote()`: Cast a vote on an active proposal
- `queue()`: Queue a successful proposal in the timelock
- `execute()`: Execute a queued proposal after delay

### TimeLock.sol
**Purpose**: Enforce execution delays for security

**Configuration**:
- **Minimum Delay**: 3,600 seconds (1 hour)
- **Proposer Role**: MyGovernor contract
- **Executor Role**: Anyone (address(0))

**Features**:
- Mandatory waiting period after vote approval
- Role-based access control
- Proposal cancellation capability

### Box.sol
**Purpose**: Example contract controlled by the DAO

**Features**:
- Simple storage contract with access control
- Owned by the TimeLock contract
- Can only be modified through governance

## 🚀 Getting Started

### Prerequisites

1. **Install Foundry**:
```bash
curl -L https://foundry.paradigm.xyz | bash
foundryup
```

2. **Verify Installation**:
```bash
forge --version
cast --version
```

### Installation

1. **Clone the Repository**:
```bash
git clone <repository-url>
cd foundry-dao
```

2. **Install Dependencies**:
```bash
forge install
```

This will install:
- OpenZeppelin Contracts
- Forge Standard Library

3. **Build the Project**:
```bash
forge build
```

### Configuration

The project uses `foundry.toml` for configuration:

```toml
[profile.default]
src = "src"
out = "out"
libs = ["lib"]
remappings = ["@openzeppelin/contracts=lib/openzeppelin-contracts/contracts"]
```

## 📖 Usage

### Compile Contracts

```bash
forge build
```

### Run Tests

```bash
# Run all tests
forge test

# Run with verbosity
forge test -vvv

# Run specific test
forge test --match-test testGovernanceUpdateBox
```

### Deploy Contracts

1. **Set up environment variables**:
```bash
export PRIVATE_KEY=your_private_key
export RPC_URL=your_rpc_url
```

2. **Deploy** (create a deployment script):
```bash
forge script script/Deploy.s.sol --rpc-url $RPC_URL --broadcast
```

### Interact with Contracts

```bash
# Mint governance tokens
cast send <GOVTOKEN_ADDRESS> "mint(address,uint256)" <USER_ADDRESS> 100000000000000000000 --private-key $PRIVATE_KEY

# Delegate voting power
cast send <GOVTOKEN_ADDRESS> "delegate(address)" <DELEGATEE_ADDRESS> --private-key $PRIVATE_KEY

# Create a proposal
cast send <GOVERNOR_ADDRESS> "propose(address[],uint256[],bytes[],string)" [...] --private-key $PRIVATE_KEY
```

## 🧪 Testing

The project includes comprehensive tests in `test/MyGovernorTest.t.sol`.

### Test Coverage

- ✅ Access control enforcement
- ✅ Complete governance workflow
- ✅ Proposal creation and voting
- ✅ Timelock queuing and execution
- ✅ State transitions

### Example Test Flow

```solidity
function testGovernanceUpdateBox() public {
    // 1. Create proposal
    uint256 proposalId = myGovernor.propose(targets, values, callDatas, description);
    
    // 2. Wait for voting delay
    vm.warp(block.timestamp + VOTING_DELAY + 1);
    
    // 3. Cast votes
    myGovernor.castVote(proposalId, 1); // 1 = For
    
    // 4. Wait for voting period
    vm.warp(block.timestamp + VOTING_PERIOD + 1);
    
    // 5. Queue in timelock
    myGovernor.queue(targets, values, callDatas, descriptionHash);
    
    // 6. Wait for timelock delay
    vm.warp(block.timestamp + MIN_DELAY + 1);
    
    // 7. Execute
    myGovernor.execute(targets, values, callDatas, descriptionHash);
}
```

## 🔄 Governance Workflow

### Step-by-Step Process

1. **Proposal Creation**
   - Token holder creates proposal with target contract, function, and parameters
   - Proposal enters "Pending" state

2. **Voting Delay** (1 block)
   - Brief delay before voting begins
   - Prevents flash-loan attacks

3. **Active Voting** (1 week)
   - Token holders cast votes: For, Against, or Abstain
   - Voting power based on delegated tokens at proposal creation

4. **Proposal Succeeded/Defeated**
   - After voting period, proposal succeeds if:
     - Quorum reached (4% of total supply)
     - More "For" votes than "Against"

5. **Queue** (if succeeded)
   - Proposal queued in TimeLock
   - Enters mandatory waiting period

6. **Timelock Delay** (1 hour minimum)
   - Security buffer for stakeholders
   - Time to review and potentially cancel

7. **Execution**
   - After delay, anyone can execute
   - Changes applied to controlled contracts

### Proposal States

- **Pending**: Created but voting not yet active
- **Active**: Voting is open
- **Canceled**: Proposal was canceled
- **Defeated**: Failed to meet quorum or majority
- **Succeeded**: Passed, ready to queue
- **Queued**: In timelock delay period
- **Expired**: Not executed within timelock window
- **Executed**: Successfully executed

## 🔒 Security Considerations

### Implemented Security Measures

1. **Timelock Delay**: Prevents instant execution of malicious proposals
2. **Quorum Requirements**: Ensures minimum participation
3. **Voting Delay**: Prevents flash-loan voting attacks
4. **Vote Delegation**: Allows secure participation without constant monitoring
5. **Access Control**: Role-based permissions on critical functions

### Best Practices

- ⚠️ **Token Distribution**: Ensure fair initial distribution to prevent centralization
- ⚠️ **Proposal Review**: Community should review all proposals during timelock
- ⚠️ **Emergency Procedures**: Have contingency plans for critical issues
- ⚠️ **Upgradability**: Consider upgrade mechanisms carefully
- ⚠️ **Testing**: Thoroughly test all governance actions before mainnet deployment

### Known Limitations

- Initial token minting has no access control (suitable for testnet only)
- No proposal cancellation mechanism for token holders
- Fixed voting parameters (requires upgrade to change)

## 📝 License

This project is licensed under the MIT License.

## 🤝 Contributing

Contributions are welcome! Please ensure:
- All tests pass: `forge test`
- Code follows Solidity style guide
- New features include tests
- Documentation is updated

## 📚 Additional Resources

- [Foundry Book](https://book.getfoundry.sh/)
- [OpenZeppelin Governor Documentation](https://docs.openzeppelin.com/contracts/4.x/governance)
- [Compound Governor Bravo](https://compound.finance/docs/governance)
- [EIP-2612: Permit Extension](https://eips.ethereum.org/EIPS/eip-2612)

---

**Built with ❤️ using Foundry and OpenZeppelin** 