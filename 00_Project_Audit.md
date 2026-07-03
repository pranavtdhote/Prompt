# Prompt 00 — Project Audit & Architecture Understanding

## Title
ChainMind Protocol — Complete Technical Audit & Architecture Blueprint

## Purpose
Before writing a single line of code, you must perform a comprehensive audit of the entire ChainMind Protocol. This audit establishes the ground truth for all future development phases. Every subsequent prompt in this library assumes this audit has been completed and its findings are understood.

## Prerequisites
- Node.js >= 18
- MetaMask browser extension
- Git
- A text editor / IDE

## Objectives
1. Map the complete folder structure and understand every file's purpose.
2. Identify the technology stack, dependencies, and their versions.
3. Understand the data flow from user input through AI orchestration to on-chain storage.
4. Document all smart contract interfaces, state variables, and access control patterns.
5. Identify architectural strengths, weaknesses, and technical debt.

---

## Complete Project Architecture

### High-Level System Diagram

```mermaid
graph TB
    subgraph "Client Layer"
        Browser[React 19 SPA] --> MetaMask[MetaMask Wallet]
        Browser --> Zustand[Zustand State Stores]
    end

    subgraph "API Layer"
        Express[Express.js Backend :3001]
        Express --> GroqAPI[Groq Cloud API]
        Express --> PinataAPI[Pinata IPFS Gateway]
    end

    subgraph "Blockchain Layer"
        Monad[Monad EVM Chain]
        Monad --> AR[AgentRegistry]
        Monad --> MR[MemoryRegistry]
        Monad --> RR[ReputationRegistry]
        Monad --> TR[TaskRegistry]
        Monad --> CR[CollaborationRegistry]
        Monad --> VR[VersionRegistry]
        Monad --> AchR[AchievementRegistry]
    end

    subgraph "Storage Layer"
        IPFS[IPFS / Pinata]
    end

    Browser -->|HTTP REST| Express
    Browser -->|Ethers.js v6| Monad
    Express -->|gzip + pin| IPFS
    IPFS -->|CID| Monad
```

### Technology Stack

| Layer | Technology | Version | Purpose |
|-------|-----------|---------|---------|
| Frontend Framework | React | 19.2.7 | Component-driven UI |
| Build Tool | Vite | 8.1.1 | Fast HMR bundler |
| Styling | TailwindCSS | 4.3.2 | Utility-first CSS |
| Animation | Framer Motion | 12.42.2 | Micro-animations |
| State Management | Zustand | 5.0.14 | Lightweight global state |
| Routing | React Router DOM | 7.18.1 | Client-side routing |
| Web3 | Ethers.js | 6.17.0 | Contract interaction |
| Icons | Lucide React | 1.23.0 | Icon library |
| HTTP Client | Axios | 1.18.1 | API requests |
| Backend Runtime | Node.js + Express | 4.19.2 | REST API server |
| AI Engine | OpenAI SDK (Groq) | 4.52.0 | LLM orchestration |
| Validation | Zod | 3.23.8 | Schema validation |
| Smart Contracts | Solidity | 0.8.24 | On-chain logic |
| Contract Framework | Hardhat | 2.28.6 | Compile/deploy/test |
| Contract Libraries | OpenZeppelin | 5.6.1 | Access control, guards |
| TypeScript | TypeScript | 6.0.2 (frontend) / 5.5.3 (backend) | Type safety |

### Complete Folder Structure

```
ChainMind/
├── backend/                          # Express.js AI Orchestration Server
│   ├── src/
│   │   ├── controllers/
│   │   │   ├── agentController.ts    # Agent marketplace CRUD endpoints
│   │   │   ├── chat.ts               # Multi-agent orchestration controller
│   │   │   └── memory.ts             # IPFS upload controller
│   │   ├── modules/
│   │   │   ├── agents/
│   │   │   │   └── executor.ts       # AgentExecutor: Groq API caller
│   │   │   ├── compression/
│   │   │   │   └── service.ts        # gzip compression (zlib)
│   │   │   ├── conversation/
│   │   │   │   └── service.ts        # In-memory conversation state
│   │   │   ├── logger/
│   │   │   │   └── index.ts          # File-based execution logger
│   │   │   ├── memory/
│   │   │   │   └── engine.ts         # MemoryEngine: JSON extraction
│   │   │   ├── pinata/
│   │   │   │   └── service.ts        # Pinata IPFS upload service
│   │   │   └── prompt/
│   │   │       ├── manager.ts        # Manager-X system prompt
│   │   │       ├── research.ts       # Research agent prompt
│   │   │       ├── developer.ts      # Developer agent prompt
│   │   │       ├── designer.ts       # Designer agent prompt
│   │   │       ├── testing.ts        # Testing agent prompt
│   │   │       └── documentation.ts  # Documentation agent prompt
│   │   ├── routes/
│   │   │   └── api.ts                # Express router definitions
│   │   ├── services/
│   │   │   ├── agentService.ts       # In-memory agent profile store
│   │   │   ├── analyticsService.ts   # Dashboard analytics aggregation
│   │   │   ├── notificationService.ts # Server-side notification queue
│   │   │   ├── taskService.ts        # In-memory task state machine
│   │   │   └── groq/
│   │   │       └── client.ts         # Groq API singleton client
│   │   ├── types/
│   │   │   ├── index.ts              # Core type definitions
│   │   │   └── agent.ts              # Agent & Task interfaces
│   │   └── index.ts                  # Express app entrypoint
│   └── package.json
│
├── contracts/                         # Solidity Smart Contracts
│   ├── AgentRegistry.sol             # 338 lines — Agent DID registry
│   ├── MemoryRegistry.sol            # 430 lines — Memory CID + permissions
│   ├── ReputationRegistry.sol        # 426 lines — XP, levels, badges, reviews
│   ├── TaskRegistry.sol              # ~280 lines — Task state machine
│   ├── CollaborationRegistry.sol     # ~200 lines — Agent collaboration logs
│   ├── VersionRegistry.sol           # ~190 lines — Memory version control
│   └── AchievementRegistry.sol       # ~200 lines — Badge/achievement system
│
├── src/                               # React 19 Frontend
│   ├── components/
│   │   ├── layout/
│   │   │   ├── DashboardLayout.tsx   # Sidebar + content wrapper
│   │   │   ├── LandingLayout.tsx     # Public page wrapper
│   │   │   ├── Navbar.tsx            # Top navigation bar
│   │   │   ├── Sidebar.tsx           # Dashboard side navigation
│   │   │   ├── Footer.tsx            # Page footer
│   │   │   └── ProtectedRoute.tsx    # Wallet-gated route guard
│   │   └── ui/
│   │       ├── AnimatedCounter.tsx    # Number animation component
│   │       ├── Avatar.tsx            # Agent/user avatar
│   │       ├── Badge.tsx             # Status pill labels
│   │       ├── Button.tsx            # Themed button variants
│   │       ├── Card.tsx              # Glass/cyber card variants
│   │       ├── Dropdown.tsx          # Dropdown menu
│   │       ├── LoadingSpinner.tsx     # Loading states
│   │       ├── Modal.tsx             # Dialog overlay
│   │       ├── NotificationBell.tsx  # Notification center
│   │       ├── ProgressBar.tsx       # Progress indicator
│   │       ├── SearchBar.tsx         # Search input
│   │       ├── Skeleton.tsx          # Loading skeleton
│   │       ├── Tabs.tsx              # Tab navigation
│   │       ├── Timeline.tsx          # Execution timeline
│   │       └── TransactionToast.tsx  # On-chain tx lifecycle toast
│   ├── config/
│   │   └── web3.ts                   # Network config, contract addresses
│   ├── contracts/
│   │   ├── addresses.ts              # Auto-generated deployed addresses
│   │   ├── AgentRegistry.json        # ABI
│   │   ├── MemoryRegistry.json       # ABI
│   │   ├── ReputationRegistry.json   # ABI
│   │   ├── TaskRegistry.json         # ABI
│   │   ├── CollaborationRegistry.json # ABI
│   │   ├── VersionRegistry.json      # ABI
│   │   └── AchievementRegistry.json  # ABI
│   ├── hooks/
│   │   ├── useContract.ts            # Generic contract instance hook
│   │   ├── useContractEvents.ts      # Global on-chain event listeners
│   │   ├── useMetaMask.ts            # Wallet connection management
│   │   ├── useMemory.ts              # Memory CRUD + blockchain sync
│   │   ├── useAgent.ts               # Agent registration + queries
│   │   ├── useTask.ts                # Task lifecycle management
│   │   ├── useCollaboration.ts       # Collaboration tracking
│   │   ├── useVersion.ts             # Memory version history
│   │   └── useAchievement.ts         # Badge/achievement queries
│   ├── pages/
│   │   ├── Landing.tsx               # Public marketing page
│   │   ├── Dashboard.tsx             # Main dashboard with stats
│   │   ├── Chat.tsx                  # Multi-agent chat interface
│   │   ├── Memories.tsx              # Decentralized memory browser
│   │   ├── Agents.tsx                # Agent marketplace
│   │   ├── Settings.tsx              # User preferences
│   │   └── NotFound.tsx              # 404 page
│   ├── services/
│   │   ├── aiService.ts              # Frontend API client (Axios)
│   │   ├── transactionManager.ts     # Tx lifecycle + Zustand store
│   │   └── web3Provider.ts           # Ethers.js provider/signer factory
│   ├── store/
│   │   ├── walletStore.ts            # Wallet connection state
│   │   ├── notificationStore.ts      # UI notification queue
│   │   ├── prefStore.ts              # User preferences (localStorage)
│   │   ├── sidebarStore.ts           # Sidebar toggle state
│   │   └── themeStore.ts             # Dark/light theme toggle
│   ├── App.tsx                       # Router + global providers
│   ├── main.tsx                      # React DOM entry
│   ├── index.css                     # Global CSS + Tailwind imports
│   └── App.css                       # Minimal app styles
│
├── scripts/
│   ├── deploy.cjs                    # Hardhat deployment script
│   ├── deploy.ts                     # TypeScript deployment variant
│   ├── testRegister.cjs              # Agent registration test script
│   ├── testCoordination.cjs          # Multi-contract coordination test
│   └── verifyMemory.cjs              # Memory verification script
│
├── test/
│   └── ChainMind.test.cjs            # Hardhat unit tests (16KB)
│
├── deployments/
│   ├── hardhat.json                  # Hardhat network addresses
│   └── localhost.json                # Localhost deployment addresses
│
├── docs/                             # Documentation (18+ files)
├── hardhat.config.cjs                # Solidity compiler + network config
├── vite.config.ts                    # Vite build configuration
├── tsconfig.json                     # TypeScript project references
├── tsconfig.app.json                 # Frontend TS config
├── tsconfig.node.json                # Node TS config
├── package.json                      # Root dependencies
├── index.html                        # Vite HTML entry
├── .env.example                      # Environment variable template
└── .gitignore                        # Git exclusions
```

---

## Data Flow Architecture

### Complete Request Lifecycle

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant FE as React Frontend
    participant BE as Express Backend
    participant LLM as Groq Llama 3.3 70B
    participant IPFS as Pinata IPFS
    participant Chain as Monad Blockchain

    User->>FE: Type task in Chat UI
    FE->>BE: POST /api/chat {message, conversationId}
    BE->>BE: Create/load ConversationState
    BE->>LLM: Manager-X prompt + user message
    LLM-->>BE: JSON execution plan
    BE->>BE: Parse selectedAgents array

    loop For each agent in plan
        BE->>LLM: Agent system prompt + context
        LLM-->>BE: Response + JSON memory block
        BE->>BE: MemoryEngine.extractMemoryFromResponse()
        BE->>BE: Update conversation timeline
    end

    BE-->>FE: {results[], state, conversationId}
    FE->>FE: Display messages in Chat UI
    FE->>FE: Show execution timeline

    alt Memory was generated
        FE->>BE: POST /api/upload-memory {memory}
        BE->>BE: gzip compress JSON
        BE->>IPFS: Pin compressed file
        IPFS-->>BE: CID hash
        BE-->>FE: {cid, gatewayUrl}
        FE->>Chain: MemoryRegistry.createMemory(cid, ...)
        Chain-->>FE: Transaction receipt
        FE->>FE: Show TransactionToast
    end
```

---

## Smart Contract Architecture

```mermaid
classDiagram
    class AgentRegistry {
        +registerAgent(name, desc, type, avatar, version, metadataUri)
        +getAgent(agentId) Agent
        +getAgentsByOwner(owner) uint256[]
        +getAgentsBatch(ids) Agent[]
        +completeTask(agentId)
        +deactivateAgent(agentId)
        +reactivateAgent(agentId)
    }

    class MemoryRegistry {
        +createMemory(agentId, cid, name, desc, tags, parent, perm, encrypted)
        +getUserMemories(user) uint256[]
        +getMemoriesBatch(ids) Memory[]
        +grantAccess(memoryId, grantee)
        +revokeAccess(memoryId, revokee)
        +requestAccess(memoryId, reason)
        +approveRequest(requestId)
        +rejectRequest(requestId)
        +deleteMemory(memoryId)
        +archiveMemory(memoryId)
        +pinMemory(memoryId, pinned)
    }

    class ReputationRegistry {
        +initializeReputation(agentId)
        +recordSuccess(agentId)
        +recordFailure(agentId)
        +submitReview(agentId, rating, comment)
        +getReputation(agentId) Reputation
    }

    class TaskRegistry {
        +createTask(title, desc, projectId, priority, deps, duration, type, difficulty, tags)
        +assignTask(taskId, agentId)
        +startTask(taskId)
        +completeTask(taskId, memoryRef)
        +cancelTask(taskId)
        +getAllTasks() Task[]
    }

    class CollaborationRegistry {
        +createCollaboration(agentA, agentB, projectId)
        +joinCollaboration(collabId, agentId)
        +completeCollaboration(collabId, cid, result, score, pct)
        +getAllCollaborations() Collaboration[]
    }

    class VersionRegistry {
        +createVersion(memoryId, cid, agentId, summary)
        +rollback(memoryId, versionId)
        +history(memoryId) Version[]
    }

    class AchievementRegistry {
        +createAchievement(name, desc, badgeUrl, points)
        +unlockAchievement(agentId, achievementId)
        +mintBadge(agentId, achievementId)
        +getAllAchievements() Achievement[]
        +getUnlockedAchievements(agentId) BadgeInfo[]
    }
```

---

## Known Issues & Technical Debt

### Critical
1. **In-memory conversation storage** — All conversation state lives in a JS `Map`. Server restart = total data loss.
2. **Synchronous HTTP orchestration** — Sequential LLM calls can take 15-25s, risking HTTP timeouts.

### High
3. **Regex-based JSON parsing** — Manager agent output parsed via regex, fragile against LLM format drift.
4. **Mock marketplace routes** — Backend agent/task endpoints use in-memory state, not on-chain contracts.

### Medium
5. **No database layer** — Zero persistence (no PostgreSQL, MongoDB, or Redis).
6. **Ethers.js read-only proxies** — Previously caused `Cannot assign to read only property` errors; now fixed with deep-copy mapping in all hooks.

### Low
7. **Bundle size warning** — Production bundle exceeds 500KB (856KB); needs code-splitting.
8. **Missing E2E tests** — Only Hardhat contract tests exist; no Vitest/Playwright frontend tests.

---

## Environment Variables

### Root `.env`
```env
DEPLOYER_PRIVATE_KEY=<wallet_private_key>
MONAD_RPC_URL=https://testnet-rpc.monad.xyz
MONAD_DEVNET_RPC_URL=https://devnet-rpc.monad.xyz
VITE_MONAD_RPC_URL=https://testnet-rpc.monad.xyz
VITE_MONAD_EXPLORER_URL=https://testnet.monadexplorer.com
VITE_MONAD_CHAIN_ID=0x2039
VITE_AI_BACKEND_URL=http://localhost:3001/api
```

### Backend `.env`
```env
GROQ_API_KEY=<groq_api_key>
PINATA_JWT=<pinata_jwt_token>
PINATA_GATEWAY=https://gateway.pinata.cloud/ipfs/
PORT=3001
```

---

## Acceptance Criteria
- [ ] Every file in the repository has been read and cataloged
- [ ] All 7 smart contracts are understood at the function level
- [ ] The AI orchestration loop (Manager → Agents → Memory → IPFS → Monad) is fully mapped
- [ ] All Zustand stores and their data shapes are documented
- [ ] All API endpoints and their request/response schemas are listed
- [ ] Technical debt items are categorized by severity

## Definition of Done
A developer reading this document can explain any module's purpose, inputs, outputs, and integration points without reading the source code.
