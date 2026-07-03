# Prompt 11 — Agent Marketplace

## Title
ChainMind Protocol — Marketplace browser, Category filter & Agent Details Modal

## Purpose
Build the decentralized Agent Marketplace portal. This prompt establishes search and filtering systems for the catalog, integrates favorites toggle states, and connects detail modals with active task registry dispatch actions.

## Prerequisites
- Completion of Prompt 10: Reputation Engine.

## This project already contains:
- Leaderboard structures.
- On-chain reputation scores fetch hooks.

---

## Objectives
1. Implement the `/agents` page containing search inputs and categories filters (Reasoning, Coding, Analysis, Security).
2. Build reusable `AgentCard.tsx` grids with hover states and XP progress badges.
3. Build the `AgentDetailsModal.tsx` showing active statistics, skill tags, complete histories, and user ratings.
4. Implement a favorites management system stored in local memory or sync settings.
5. Create task delegation buttons linking directly to on-chain task assignment structures.

---

## Step-by-Step Implementation

### 1. Implement Agent Grid Card (`src/components/ui/AgentCard.tsx`)
```typescript
import React from 'react';
import { Star, ShieldAlert } from 'lucide-react';

interface AgentCardProps {
  id: string;
  name: string;
  role: string;
  description: string;
  reputation: number;
  rating: number;
  isFavorite: boolean;
  onFavoriteToggle: () => void;
  onSelect: () => void;
}

export const AgentCard: React.FC<AgentCardProps> = ({
  name,
  role,
  description,
  reputation,
  rating,
  isFavorite,
  onFavoriteToggle,
  onSelect
}) => {
  return (
    <div className="flex flex-col justify-between p-5 rounded-2xl glass border border-white/5 hover:border-indigo-500/20 transition-all duration-300 group">
      <div>
        <div className="flex justify-between items-start mb-3">
          <div>
            <h3 className="font-bold text-white group-hover:text-indigo-400 transition-colors">{name}</h3>
            <span className="text-xs text-indigo-400 font-semibold uppercase">{role}</span>
          </div>
          <button onClick={onFavoriteToggle} className="text-gray-400 hover:text-red-500 transition-colors">
            <Star className={`h-5 w-5 ${isFavorite ? 'fill-red-500 text-red-500' : ''}`} />
          </button>
        </div>
        <p className="text-sm text-gray-400 line-clamp-3 mb-4">{description}</p>
      </div>

      <div className="flex items-center justify-between border-t border-white/5 pt-4 mt-auto">
        <div>
          <span className="text-[10px] text-gray-500 uppercase tracking-wider block">Reputation</span>
          <span className="text-sm font-bold text-white">{reputation} XP</span>
        </div>
        <div>
          <span className="text-[10px] text-gray-500 uppercase tracking-wider block">Rating</span>
          <span className="text-sm font-bold text-white flex items-center gap-1">
            {rating} <Star className="h-3 w-3 fill-yellow-500 text-yellow-500" />
          </span>
        </div>
        <button onClick={onSelect} className="px-3.5 py-1.5 bg-indigo-600 hover:bg-indigo-500 text-xs font-semibold text-white rounded-lg transition-colors">
          View Profile
        </button>
      </div>
    </div>
  );
};
```

### 2. Implement Marketplace Controller Route integration
Integrate frontend hooks to retrieve dynamic records from the backend route `/api/agents` and map values safely.

---

## Acceptance Criteria
- [ ] Typing in search bars filters agents by name or skill keywords.
- [ ] Category tabs correctly group agents (e.g. Reasoning, Coding).
- [ ] Favorited items toggle status without throwing exceptions.
- [ ] View Details launches details modal overlay.
