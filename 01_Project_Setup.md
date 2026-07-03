# Prompt 01 — Project Initialization & Foundation Setup

## Title
ChainMind Protocol — Project Scaffolding, Toolchain Configuration & Development Environment

## Purpose
Initialize the complete development environment from scratch. This prompt establishes the monorepo structure, installs all dependencies, configures TypeScript, Vite, Tailwind, Hardhat, and the Express backend. After this prompt, the developer has a running skeleton with zero features but a fully operational toolchain.

## Prerequisites
- Node.js >= 18 installed globally
- npm >= 9
- Git initialized repository
- MetaMask browser extension installed
- Code editor with TypeScript support

## This project starts from nothing.
This is Prompt 01. No previous code exists.

---

## Objectives
1. Create root project using Vite + React + TypeScript.
2. Create `backend/` Express.js server with TypeScript (tsx).
3. Configure TailwindCSS v4 with custom design tokens.
4. Configure Hardhat for Solidity 0.8.24 with optimizer + viaIR.
5. Set up path aliases (`@/` → `./src/`).
6. Create `.env.example` files for both root and backend.
7. Establish folder structure for all future modules.

---

## Step-by-Step Implementation

### 1. Create Vite React Project
```bash
npx -y create-vite@latest ./ --template react-ts
npm install
```

### 2. Install Frontend Dependencies
```bash
npm install react-router-dom@^7 zustand@^5 ethers@^6 framer-motion@^12 lucide-react axios react-hook-form react-icons @tanstack/react-query
```

### 3. Install Frontend Dev Dependencies
```bash
npm install -D tailwindcss@^4 @tailwindcss/vite @types/node hardhat @nomicfoundation/hardhat-toolbox @openzeppelin/contracts dotenv oxlint
```

### 4. Configure Vite (`vite.config.ts`)
```typescript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import tailwindcss from '@tailwindcss/vite'
import path from 'path'

export default defineConfig({
  plugins: [react(), tailwindcss()],
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
    },
  },
})
```

### 5. Configure Hardhat (`hardhat.config.cjs`)
```javascript
require("@nomicfoundation/hardhat-toolbox");
require("dotenv").config();

const PRIVATE_KEY = process.env.DEPLOYER_PRIVATE_KEY || "0x" + "0".repeat(64);
const MONAD_RPC_URL = process.env.MONAD_RPC_URL || "https://testnet-rpc.monad.xyz";

module.exports = {
  solidity: {
    version: "0.8.24",
    settings: {
      optimizer: { enabled: true, runs: 200 },
      viaIR: true,
    },
  },
  networks: {
    hardhat: { chainId: 31337 },
    monadTestnet: {
      url: MONAD_RPC_URL,
      chainId: 0x2039,
      accounts: [PRIVATE_KEY],
      gasPrice: "auto",
    },
  },
  paths: {
    sources: "./contracts",
    tests: "./test",
    cache: "./cache",
    artifacts: "./artifacts",
  },
};
```

### 6. Create Backend (`backend/`)
```bash
mkdir -p backend/src/{controllers,modules,routes,services,types}
cd backend
npm init -y
npm install express cors dotenv openai axios form-data uuid zod
npm install -D @types/express @types/cors @types/node @types/uuid tsx typescript
```

### 7. Backend Entry (`backend/src/index.ts`)
```typescript
import express from 'express';
import cors from 'cors';
import dotenv from 'dotenv';
import apiRoutes from './routes/api.js';

dotenv.config();

const app = express();
const PORT = process.env.PORT || 3001;

app.use(cors());
app.use(express.json());
app.use('/api', apiRoutes);

app.get('/health', (req, res) => {
  res.json({ status: 'ok', service: 'ChainMind AI Orchestration Backend' });
});

app.listen(PORT, () => {
  console.log(`🚀 ChainMind AI Backend listening on port ${PORT}`);
});
```

### 8. Create Folder Structure Skeleton
```bash
mkdir -p src/{components/{layout,ui},config,contracts,hooks,pages,services,store,assets}
mkdir -p contracts scripts test docs deployments
```

### 9. Package.json Scripts
```json
{
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "preview": "vite preview",
    "compile": "npx hardhat compile --config hardhat.config.cjs",
    "deploy:local": "npx hardhat run scripts/deploy.cjs --network hardhat --config hardhat.config.cjs",
    "deploy:monad": "npx hardhat run scripts/deploy.cjs --network monadTestnet --config hardhat.config.cjs",
    "test:contracts": "npx hardhat test --config hardhat.config.cjs",
    "node": "npx hardhat node --config hardhat.config.cjs"
  }
}
```

### 10. Environment Files

**Root `.env.example`:**
```env
DEPLOYER_PRIVATE_KEY=your_private_key_here
MONAD_RPC_URL=https://testnet-rpc.monad.xyz
VITE_MONAD_RPC_URL=https://testnet-rpc.monad.xyz
VITE_MONAD_EXPLORER_URL=https://testnet.monadexplorer.com
VITE_MONAD_CHAIN_ID=0x2039
VITE_AI_BACKEND_URL=http://localhost:3001/api
```

**Backend `.env.example`:**
```env
GROQ_API_KEY=your_groq_api_key
PINATA_JWT=your_pinata_jwt
PINATA_GATEWAY=https://gateway.pinata.cloud/ipfs/
PORT=3001
```

---

## Design System Foundation (`src/index.css`)
```css
@import "tailwindcss";

:root {
  --color-primary: oklch(0.65 0.25 280);
  --color-secondary: oklch(0.55 0.20 320);
  --color-surface: oklch(0.15 0.01 270);
  --color-surface-alt: oklch(0.18 0.01 270);
  --color-border: oklch(0.25 0.02 270);
}

body {
  @apply bg-[var(--color-surface)] text-white antialiased;
  font-family: 'Inter', system-ui, sans-serif;
}

.glass {
  background: rgba(255, 255, 255, 0.03);
  backdrop-filter: blur(16px);
  border: 1px solid rgba(255, 255, 255, 0.06);
}
```

---

## Acceptance Criteria
- [ ] `npm run dev` starts the Vite dev server on port 5173
- [ ] `cd backend && npm run dev` starts Express on port 3001
- [ ] `npx hardhat compile --config hardhat.config.cjs` compiles without errors
- [ ] Path alias `@/` resolves correctly in imports
- [ ] TailwindCSS utility classes render correctly
- [ ] Both `.env.example` files are created

## Expected Output
A skeleton project with no pages, no contracts, and no AI — but a fully configured toolchain ready for feature development.

## Definition of Done
Running `npm run dev` in both root and backend directories shows zero errors. `npm run build` completes successfully.
