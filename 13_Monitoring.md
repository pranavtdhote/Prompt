# Prompt 13 — System Monitoring, Sandbox Mode & RPC Latency

## Title
ChainMind Protocol — Log reader API, RPC latency checks & Mock-mode toggle

## Purpose
Build developer monitoring capabilities. This prompt creates backend endpoints to tail and parse local execution logs, sets up live RPC block latency metrics, and builds a "Sandbox Mock Mode" configuration setting to swap between in-memory testing models and live blockchain RPC nodes.

## Prerequisites
- Completion of Prompt 12: Analytics Dashboard.

## This project already contains:
- Local file execution logger.
- Global theme store preferences.

---

## Objectives
1. Implement a backend GET `/api/monitoring/logs` endpoint returning structured log entries.
2. Build an RPC latency checking utility measuring query response times.
3. Build the Sandbox Mock-mode toggle logic in Zustand/localStorage.
4. Set up the UI layout for Settings tab panel configurations.
5. Create block heights status indicator widgets.

---

## Step-by-Step Implementation

### 1. Create Monitoring Route Controller (`backend/src/controllers/monitoring.ts`)
```typescript
import { Request, Response } from 'express';
import fs from 'fs';
import path from 'path';

export const getSystemLogs = async (req: Request, res: Response) => {
  try {
    const logPath = path.join(process.cwd(), 'logs', 'execution.log');
    if (!fs.existsSync(logPath)) {
      return res.json({ success: true, logs: [] });
    }

    const rawContent = fs.readFileSync(logPath, 'utf-8');
    const lines = rawContent.trim().split('\n').filter(Boolean);
    const parsedLogs = lines.map((line) => JSON.parse(line));
    
    // Return only the 50 most recent execution logs
    return res.json({ success: true, logs: parsedLogs.slice(-50).reverse() });
  } catch (error: any) {
    return res.status(500).json({ success: false, error: error.message });
  }
};
```

### 2. Implement Settings Store (`src/store/prefStore.ts`)
Allows users to switch between mock simulation providers and actual Monad contracts:
```typescript
import { create } from 'zustand';

interface PrefState {
  isMockMode: boolean;
  rpcUrl: string;
  setMockMode: (val: boolean) => void;
  setRpcUrl: (url: string) => void;
}

export const usePrefStore = create<PrefState>((set) => ({
  isMockMode: localStorage.getItem('cm_mock_mode') !== 'false', // Defaults to mock sandbox mode
  rpcUrl: localStorage.getItem('cm_rpc_url') || 'https://testnet-rpc.monad.xyz',
  setMockMode: (val) => set(() => {
    localStorage.setItem('cm_mock_mode', String(val));
    return { isMockMode: val };
  }),
  setRpcUrl: (url) => set(() => {
    localStorage.setItem('cm_rpc_url', url);
    return { rpcUrl: url };
  }),
}));
```

---

## Acceptance Criteria
- [ ] Backend routes stream log histories accurately.
- [ ] Toggle controls successfully update preference settings.
- [ ] The app dynamically switches between mock calls and actual ethers.js transaction dispatches.
- [ ] Network status overlays correctly render RPC latencies.
