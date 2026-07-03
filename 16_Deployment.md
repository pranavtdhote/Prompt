# Prompt 16 — Production Deployment & Environment Hardening

## Title
ChainMind Protocol — Monad Testnet deployment, Frontend optimization & PM2 processes

## Purpose
Deploy the application to production hosting infrastructure. This prompt details compiling production assets, deploying contracts to Monad Testnet, and configuring Node.js backend processes using PM2 process managers.

## Prerequisites
- Completion of Prompt 15: Documentation.
- Valid RPC nodes and wallet key variables configured in production environments.

## This project already contains:
- Configured hardhat deploy scripts.
- Multi-stage build variables.

---

## Objectives
1. Build optimized frontend production packages (`npm run build`).
2. Deploy Smart Contracts to the remote Monad Testnet.
3. Configure PM2 configurations to manage the Node.js backend cluster.
4. Set up production-hardening headers (CORS checks, security policies).
5. Establish health monitoring loops.

---

## Step-by-Step Implementation

### 1. Compile Frontend Assets
Run the Vite compilation toolchain:
```bash
npm run build
```
Verify the output assets compiled successfully inside the `dist/` directory.

### 2. Smart Contract Deployment (Monad Testnet)
Execute Hardhat deployment target loops:
```bash
npx hardhat run scripts/deploy.cjs --network monadTestnet --config hardhat.config.cjs
```
Record contract addresses and verify balances using Monad block explorer links.

### 3. Backend PM2 Process Configuration (`ecosystem.config.cjs`)
Create PM2 clustering layouts:
```javascript
module.exports = {
  apps: [
    {
      name: 'chainmind-api',
      script: './dist/index.js',
      instances: 'max',
      exec_mode: 'cluster',
      env: {
        NODE_ENV: 'production',
        PORT: 3001
      }
    }
  ]
};
```

---

## Acceptance Criteria
- [ ] Contracts deploy to the target network without transaction failures.
- [ ] Frontend bundle successfully compiles without TypeScript compiler errors.
- [ ] Deployed address values are dynamically mapped to VITE env configurations.
- [ ] Health checks return status ok under load testing simulations.
