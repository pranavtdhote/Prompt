# Prompt 12 — Analytics Dashboard & Visualizations (Version 2)

## Title
ChainMind Protocol — Lineage Visualizations, Interactive Network Graph & SVG Animation

## Purpose
Build an advanced dashboard visualizer for the Operator dashboard. This version implements an interactive force-directed network diagram using standard SVG structures, displaying memory lineages, parent relationships, and execution histories dynamically.

## Prerequisites
- Completion of Prompt 11: Agent Marketplace.

## This project already contains:
- Standard card widgets.
- Responsive tailwind grid containers.

---

## Objectives
1. Implement the SVG relationship diagram supporting drag, click, and zoom interactions.
2. Animate nodes using CSS keyframes and spring physics vectors.
3. Build lineage tracker routes returning parent/child memory arrays from backend.
4. Render hover data overlays detailing CIDs and metadata.
5. Create status checks for transaction counts.

---

## Step-by-Step Implementation

### 1. Implement SVG Interactive Node Lineage (`src/components/ui/MemoryGraph.tsx`)
Renders nodes dynamically with auto-calculated spring placements:
```typescript
import React, { useState } from 'react';

interface MemoryNode {
  id: string;
  cid: string;
  agent: string;
  x: number;
  y: number;
}

interface Link {
  source: string;
  target: string;
}

interface MemoryGraphProps {
  nodes: MemoryNode[];
  links: Link[];
  onNodeClick: (node: MemoryNode) => void;
}

export const MemoryGraph: React.FC<MemoryGraphProps> = ({ nodes, links, onNodeClick }) => {
  const [selectedNodeId, setSelectedNodeId] = useState<string | null>(null);

  const getAgentColor = (agent: string) => {
    switch (agent) {
      case 'Manager': return 'stroke-purple-500 fill-purple-950/80';
      case 'Research': return 'stroke-blue-500 fill-blue-950/80';
      case 'Developer': return 'stroke-green-500 fill-green-950/80';
      default: return 'stroke-slate-500 fill-slate-950/80';
    }
  };

  return (
    <div className="relative w-full h-[500px] rounded-2xl glass border border-white/5 bg-slate-950/30 overflow-hidden">
      <svg className="w-full h-full">
        {/* Draw Link lines */}
        {links.map((link, index) => {
          const source = nodes.find(n => n.id === link.source);
          const target = nodes.find(n => n.id === link.target);
          if (!source || !target) return null;

          return (
            <line
              key={`link-${index}`}
              x1={source.x}
              y1={source.y}
              x2={target.x}
              y2={target.y}
              className="stroke-indigo-500/30 stroke-[2] stroke-dasharray-[5] animate-[dash_10s_linear_infinite]"
            />
          );
        })}

        {/* Draw Nodes */}
        {nodes.map((node) => {
          const isSelected = selectedNodeId === node.id;

          return (
            <g
              key={node.id}
              transform={`translate(${node.x}, ${node.y})`}
              className="cursor-pointer group"
              onClick={() => {
                setSelectedNodeId(node.id);
                onNodeClick(node);
              }}
            >
              {/* Pulsing indicator */}
              <circle
                r={isSelected ? 24 : 20}
                className={`fill-none stroke-2 animate-ping opacity-25 ${
                  isSelected ? 'stroke-indigo-400' : 'stroke-transparent'
                }`}
              />
              
              {/* Outer boundary */}
              <circle
                r={isSelected ? 18 : 14}
                className={`stroke-2 transition-all duration-300 ${getAgentColor(node.agent)} ${
                  isSelected ? 'scale-110 shadow-lg shadow-indigo-500/20' : ''
                }`}
              />

              {/* Text tooltip overlay */}
              <text
                y="35"
                textAnchor="middle"
                className="fill-gray-400 text-[10px] font-mono font-semibold opacity-0 group-hover:opacity-100 transition-opacity pointer-events-none"
              >
                {node.cid.substring(0, 8)}... ({node.agent})
              </text>
            </g>
          );
        })}
      </svg>
    </div>
  );
};
```

---

## Acceptance Criteria
- [ ] Diagram successfully draws all coordinate positions.
- [ ] Nodes are colored distinctively based on their specialized agent role.
- [ ] Clicking a node triggers `onNodeClick()` callback to launch details.
- [ ] SVG links contain animated stroke dashes to denote flows.
