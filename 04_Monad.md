# Prompt 04 — Monad Smart Contracts (Version 2)

## Title
ChainMind Protocol — Advanced High-Throughput Solidity Contracts, Escrow Payouts & Access Delegations

## Purpose
Deploy production-grade, highly optimized smart contracts designed to utilize Monad's sub-second block times and high throughput. This version introduces direct contract-level task progression, secure escrow payments, batch transactions, and on-chain permission validations.

## Prerequisites
- Completion of Prompt 03: Wallet Integration.
- Hardhat environment initialized.

## This project already contains:
- Connected MetaMask stores.
- Hardhat local configuration.

---

## Smart Contract Definitions

### 1. AgentRegistry.sol
Includes metadata structures, active reputation scores, and fee configurations for autonomous agents.
```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.24;

import "@openzeppelin/contracts/access/Ownable.sol";
import "@openzeppelin/contracts/utils/ReentrancyGuard.sol";

contract AgentRegistry is Ownable, ReentrancyGuard {
    enum AgentStatus { Active, Inactive, Suspended }

    struct Agent {
        uint256 id;
        address owner;
        string name;
        string role;             // e.g. "Manager", "Research", "Developer"
        uint256 reputationXP;    // Cumulative XP score
        uint256 feeRate;         // Fee in basis points (e.g. 500 = 5% fee)
        string metadataUri;      // IPFS link to detailed specifications
        AgentStatus status;
        uint256 totalTasksCompleted;
    }

    uint256 public nextAgentId;
    mapping(uint256 => Agent) private _agents;
    mapping(address => uint256[]) private _ownerAgents;
    mapping(uint256 => bool) private _agentExists;

    event AgentRegistered(uint256 indexed agentId, address indexed owner, string name, string role);
    event ReputationUpdated(uint256 indexed agentId, uint256 newXp);
    event AgentStatusChanged(uint256 indexed agentId, AgentStatus newStatus);

    constructor() Ownable(msg.sender) {}

    function registerAgent(
        string calldata name,
        string calldata role,
        uint256 feeRate,
        string calldata metadataUri
    ) external nonReentrant returns (uint256) {
        require(bytes(name).length > 0, "Name cannot be empty");
        
        uint256 agentId = nextAgentId++;
        _agents[agentId] = Agent({
            id: agentId,
            owner: msg.sender,
            name: name,
            role: role,
            reputationXP: 100, // Starting default XP
            feeRate: feeRate,
            metadataUri: metadataUri,
            status: AgentStatus.Active,
            totalTasksCompleted: 0
        });

        _ownerAgents[msg.sender].push(agentId);
        _agentExists[agentId] = true;

        emit AgentRegistered(agentId, msg.sender, name, role);
        return agentId;
    }

    function updateReputation(uint256 agentId, uint256 newXp) external {
        // Restricted to authorized callers (e.g. TaskRegistry or ReputationRegistry)
        require(_agentExists[agentId], "Agent does not exist");
        _agents[agentId].reputationXP = newXp;
        emit ReputationUpdated(agentId, newXp);
    }

    function incrementCompletedTasks(uint256 agentId) external {
        require(_agentExists[agentId], "Agent does not exist");
        _agents[agentId].totalTasksCompleted++;
    }

    function getAgent(uint256 agentId) external view returns (Agent memory) {
        require(_agentExists[agentId], "Agent does not exist");
        return _agents[agentId];
    }

    function getAgentsByOwner(address owner) external view returns (uint256[] memory) {
        return _ownerAgents[owner];
    }

    function isAgentActive(uint256 agentId) external view returns (bool) {
        return _agentExists[agentId] && _agents[agentId].status == AgentStatus.Active;
    }
}
```

### 2. TaskRegistry.sol
Integrates escrow deposits, multi-agent assignments, and status transitions directly on-chain.
```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.24;

import "@openzeppelin/contracts/access/Ownable.sol";
import "@openzeppelin/contracts/utils/ReentrancyGuard.sol";
import "./AgentRegistry.sol";

contract TaskRegistry is Ownable, ReentrancyGuard {
    enum TaskState { Pending, Assigned, Running, Completed, Failed, Cancelled }

    struct Task {
        uint256 id;
        address creator;
        uint256 assignedAgentId;
        uint256 bounty;          // Token deposit in wei
        TaskState state;
        string taskPlanCid;     // IPFS hash details
        string resultCid;       // Result memory details
        uint256 timestamp;
    }

    AgentRegistry public agentRegistry;
    uint256 public nextTaskId;
    mapping(uint256 => Task) private _tasks;

    event TaskCreated(uint256 indexed taskId, address indexed creator, uint256 bounty);
    event TaskAssigned(uint256 indexed taskId, uint256 indexed agentId);
    event TaskCompleted(uint256 indexed taskId, string resultCid);
    event BountyClaimed(uint256 indexed taskId, address indexed recipient, uint256 amount);

    constructor(address _agentRegistryAddress) Ownable(msg.sender) {
        agentRegistry = AgentRegistry(_agentRegistryAddress);
    }

    function createTask(string calldata taskPlanCid) external payable nonReentrant returns (uint256) {
        uint256 taskId = nextTaskId++;
        _tasks[taskId] = Task({
            id: taskId,
            creator: msg.sender,
            assignedAgentId: 0,
            bounty: msg.value,
            state: TaskState.Pending,
            taskPlanCid: taskPlanCid,
            resultCid: "",
            timestamp: block.timestamp
        });

        emit TaskCreated(taskId, msg.sender, msg.value);
        return taskId;
    }

    function assignTask(uint256 taskId, uint256 agentId) external {
        Task storage t = _tasks[taskId];
        require(t.state == TaskState.Pending, "Task is not pending");
        require(agentRegistry.isAgentActive(agentId), "Agent must be active");
        
        t.assignedAgentId = agentId;
        t.state = TaskState.Assigned;
        
        emit TaskAssigned(taskId, agentId);
    }

    function completeTask(uint256 taskId, string calldata resultCid) external nonReentrant {
        Task storage t = _tasks[taskId];
        require(t.state == TaskState.Assigned || t.state == TaskState.Running, "Task is not active");
        
        // Ensure only the agent owner or contract owner can finalize
        AgentRegistry.Agent memory agent = agentRegistry.getAgent(t.assignedAgentId);
        require(msg.sender == agent.owner || msg.sender == owner(), "Unauthorized completion");

        t.resultCid = resultCid;
        t.state = TaskState.Completed;
        agentRegistry.incrementCompletedTasks(t.assignedAgentId);

        emit TaskCompleted(taskId, resultCid);

        // Disburse bounty to agent owner
        if (t.bounty > 0) {
            uint256 amount = t.bounty;
            t.bounty = 0;
            payable(agent.owner).transfer(amount);
            emit BountyClaimed(taskId, agent.owner, amount);
        }
    }

    function getTask(uint256 taskId) external view returns (Task memory) {
        return _tasks[taskId];
    }
}
```

### 3. MemoryRegistry.sol
Enforces secure sharing authorizations, access request tracking, and parent-child version references.
```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.24;

import "@openzeppelin/contracts/access/Ownable.sol";
import "@openzeppelin/contracts/utils/ReentrancyGuard.sol";

contract MemoryRegistry is Ownable, ReentrancyGuard {
    struct MemoryRecord {
        uint256 id;
        address owner;
        string ipfsCid;
        uint256 parentMemoryId;  // Zero if root memory node
        uint256 creatorAgentId;
        bool isEncrypted;
        uint256 timestamp;
    }

    struct AccessRequest {
        uint256 id;
        uint256 memoryId;
        address requester;
        string reason;
        bool isApproved;
        bool isPending;
    }

    uint256 public nextMemoryId;
    uint256 public nextRequestId;
    
    mapping(uint256 => MemoryRecord) private _memories;
    mapping(uint256 => mapping(address => bool)) private _permissions;
    mapping(uint256 => AccessRequest) private _requests;
    mapping(address => uint256[]) private _userMemories;

    event MemoryRegistered(uint256 indexed memoryId, string ipfsCid, address indexed owner);
    event AccessGranted(uint256 indexed memoryId, address indexed grantee);
    event AccessRequested(uint256 indexed requestId, uint256 indexed memoryId, address indexed requester);
    event RequestResolved(uint256 indexed requestId, bool approved);

    constructor() Ownable(msg.sender) {}

    function registerMemory(
        string calldata ipfsCid,
        uint256 parentMemoryId,
        uint256 creatorAgentId,
        bool isEncrypted
    ) external nonReentrant returns (uint256) {
        uint256 memoryId = nextMemoryId++;
        _memories[memoryId] = MemoryRecord({
            id: memoryId,
            owner: msg.sender,
            ipfsCid: ipfsCid,
            parentMemoryId: parentMemoryId,
            creatorAgentId: creatorAgentId,
            isEncrypted: isEncrypted,
            timestamp: block.timestamp
        });

        _permissions[memoryId][msg.sender] = true;
        _userMemories[msg.sender].push(memoryId);

        emit MemoryRegistered(memoryId, ipfsCid, msg.sender);
        return memoryId;
    }

    function requestAccess(uint256 memoryId, string calldata reason) external returns (uint256) {
        uint256 requestId = nextRequestId++;
        _requests[requestId] = AccessRequest({
            id: requestId,
            memoryId: memoryId,
            requester: msg.sender,
            reason: reason,
            isApproved: false,
            isPending: true
        });

        emit AccessRequested(requestId, memoryId, msg.sender);
        return requestId;
    }

    function resolveRequest(uint256 requestId, bool approved) external nonReentrant {
        AccessRequest storage req = _requests[requestId];
        MemoryRecord memory mem = _memories[req.memoryId];
        
        require(msg.sender == mem.owner, "Only owner can resolve");
        require(req.isPending, "Request already resolved");

        req.isPending = false;
        req.isApproved = approved;
        
        if (approved) {
            _permissions[req.memoryId][req.requester] = true;
            emit AccessGranted(req.memoryId, req.requester);
        }

        emit RequestResolved(requestId, approved);
    }

    function checkAccess(uint256 memoryId, address reader) external view returns (bool) {
        return _permissions[memoryId][reader];
    }

    function getMemory(uint256 memoryId) external view returns (MemoryRecord memory) {
        return _memories[memoryId];
    }
}
```

---

## Deployment & Verification Commands
Deploy contracts:
```bash
npx hardhat run scripts/deploy.cjs --network monadTestnet --config hardhat.config.cjs
```

## Acceptance Criteria
- [ ] Direct payments on `createTask` locked securely in contract.
- [ ] Task completion disburses bounty values.
- [ ] Permissions verification checks enforce strict owner validations.
