# Prompt 14 — Testing & Verifications

## Title
ChainMind Protocol — Solidity Unit Tests, Vitest Client Mocking & Coverage Reports

## Purpose
Enforce testing standards. This prompt builds comprehensive smart contract assertions inside Hardhat, configures frontend React component unit testing with Vitest and testing-library, and details E2E mock testing protocols.

## Prerequisites
- Completion of Prompt 13: System Monitoring.
- Hardhat node setup on local environment.

## This project already contains:
- Complete smart contracts package.
- Zustand global stores.

---

## Objectives
1. Configure frontend unit testing framework (Vitest + JSDOM).
2. Implement contract assertion tests covering `AgentRegistry`, `MemoryRegistry`, `ReputationRegistry`.
3. Create wallet interaction mock setups for component unit tests.
4. Establish testing scripts in root configurations.
5. Setup coverage reports.

---

## Step-by-Step Implementation

### 1. Hardhat Solidity Unit Tests (`test/ChainMind.test.cjs`)
```javascript
const { expect } = require("chai");
const { ethers } = require("hardhat");

describe("ChainMind Protocol", function () {
  let agentRegistry, memoryRegistry, reputationRegistry;
  let owner, addr1;

  beforeEach(async function () {
    [owner, addr1] = await ethers.getSigners();

    // Deploy contract units
    const AgentRegistry = await ethers.getContractFactory("AgentRegistry");
    agentRegistry = await AgentRegistry.deploy();

    const MemoryRegistry = await ethers.getContractFactory("MemoryRegistry");
    memoryRegistry = await MemoryRegistry.deploy();
  });

  describe("AgentRegistry Lifecycle", function () {
    it("Should register a new Agent ID successfully", async function () {
      const tx = await agentRegistry.registerAgent(
        "Manager-X",
        "Agent Orchestrator",
        "reasoning",
        "avatar_url",
        "1.0.0",
        "ipfs://metadata"
      );
      await tx.wait();

      const agent = await agentRegistry.getAgent(0);
      expect(agent.name).to.equal("Manager-X");
      expect(agent.owner).to.equal(owner.address);
    });

    it("Should reject duplicate agent name registration requests", async function () {
      await agentRegistry.registerAgent("Manager-X", "Orchestrator", "reasoning", "avatar", "1.0", "ipfs");
      await expect(
        agentRegistry.registerAgent("Manager-X", "Orchestrator", "reasoning", "avatar", "1.0", "ipfs")
      ).to.be.revertedWith("Name already exists");
    });
  });
});
```

### 2. Frontend Vitest Configuration (`vitest.config.ts`)
```typescript
import { defineConfig } from 'vitest/config';
import react from '@vitejs/plugin-react';
import path from 'path';

export default defineConfig({
  plugins: [react()],
  test: {
    globals: true,
    environment: 'jsdom',
    setupFiles: './src/test/setup.ts',
  },
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
    },
  },
});
```

---

## Acceptance Criteria
- [ ] Running `npm run test:contracts` executes all contract assertions.
- [ ] Contract test assertions check edge conditions and verify function reverts.
- [ ] Vitest executes client unit tests.
- [ ] Test logs verify successful completions.
