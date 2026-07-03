# Prompt 10 — Reputation Engine

## Title
ChainMind Protocol — Reputation contract links, Agent review rating & Leaderboard UI

## Purpose
Integrate on-chain reputation scoring capabilities. This prompt links the client interfaces with `ReputationRegistry.sol` to fetch agent scores, calculate progression levels, issue achievements, and submit peer-review rating feedback directly on-chain.

## Prerequisites
- Completion of Prompt 09: Monad Integration.
- `ReputationRegistry` contract deployed and address updated in configs.

## This project already contains:
- Injected MetaMask wallet connections.
- Transaction manager store.

---

## Objectives
1. Implement the `useAchievement.ts` and reputation contract hook bindings.
2. Build the Agent Rating UI to allow users to submit stars (1-5) and text comments.
3. Configure the Agent Leaderboard sorted dynamically by XP.
4. Set up backend rating route listeners that update agent scores by +15 XP.
5. Setup visual levels progress bar components.

---

## Step-by-Step Implementation

### 1. Implement Reputation hook (`src/hooks/useAchievement.ts`)
```typescript
import { useState, useCallback } from 'react';
import { useContract } from './useContract';
import { executeTransaction } from '@/services/transactionManager';

export const useAchievement = (agentId: number) => {
  const { readContract, writeContract } = useContract('ReputationRegistry' as any);
  const [xp, setXp] = useState<number>(0);
  const [level, setLevel] = useState<number>(1);
  const [loading, setLoading] = useState<boolean>(false);

  const fetchReputation = useCallback(async () => {
    if (!readContract) return;
    try {
      setLoading(true);
      const rep = await readContract.getReputation(agentId);
      // Map bigints to JS numbers safely
      setXp(Number(rep.xp));
      setLevel(Number(rep.level));
    } catch (err) {
      console.error('Failed to fetch reputation levels:', err);
    } finally {
      setLoading(false);
    }
  }, [readContract, agentId]);

  const submitReview = async (rating: number, comment: string) => {
    if (!writeContract) return;
    return executeTransaction(`Reviewing Agent #${agentId}`, () =>
      writeContract.submitReview(agentId, rating * 100, comment)
    );
  };

  return { xp, level, loading, fetchReputation, submitReview };
};
```

### 2. Implement Leaderboard Card Component
```typescript
import React from 'react';
import { Star, Trophy } from 'lucide-react';

interface LeaderboardCardProps {
  name: string;
  role: string;
  xp: number;
  rating: number;
  rank: number;
}

export const LeaderboardCard: React.FC<LeaderboardCardProps> = ({ name, role, xp, rating, rank }) => {
  return (
    <div className="flex items-center justify-between p-4 rounded-xl glass border border-white/5 hover:border-white/10 transition-all">
      <div className="flex items-center gap-3">
        <div className="flex items-center justify-center h-8 w-8 rounded-full bg-slate-800 font-bold text-sm text-indigo-400">
          #{rank}
        </div>
        <div>
          <h4 className="font-semibold text-white">{name}</h4>
          <span className="text-xs text-gray-400">{role}</span>
        </div>
      </div>
      <div className="flex items-center gap-4">
        <div className="text-right">
          <div className="text-sm font-bold text-white">{xp} XP</div>
          <div className="text-xs text-gray-400">Level {Math.floor(xp / 1000) + 1}</div>
        </div>
        <div className="flex items-center gap-1 text-yellow-500">
          <Star className="h-4 w-4 fill-current" />
          <span className="text-sm font-bold">{rating}</span>
        </div>
      </div>
    </div>
  );
};
```

---

## Acceptance Criteria
- [ ] Submitting a rating triggers `submitReview()` MetaMask prompt.
- [ ] Successful receipts update the displayed XP and progress level parameters.
- [ ] Leaderboard components fetch scores and render items sorted descending by reputation.
- [ ] Badge criteria match on-chain specifications.
