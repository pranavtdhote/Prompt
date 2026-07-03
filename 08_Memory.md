# Prompt 08 — Memory Engine

## Title
ChainMind Protocol — System prompts validation, parsing fallbacks & state sync

## Purpose
Deploy the parser logic to extract structural JSON memory records from arbitrary LLM response outputs. This prompt configures custom prompt rules to force LLMs to output schema-compliant memory blocks and sets up the parser helper scripts to extract blocks safely even when formatting deviates.

## Prerequisites
- Completion of Prompt 06: AI Multi Agent System.
- Basic memory interfaces set up inside `backend/src/types/index.ts`.

## This project already contains:
- Groq client connection wrappers.
- In-memory conversation trackers.

---

## Objectives
1. Implement `MemoryEngine.extractMemoryFromResponse()` with robust parsing fallbacks (regular expressions + braces search).
2. Set up prompt injection templates using `MemoryEngine.getMemoryInstructionSnippet()`.
3. Create local storage database syncing on the frontend to persist conversation timeline trees.
4. Establish validation filters to sanitize parsed arrays (like tags, completedTasks, pendingTasks).

---

## Step-by-Step Implementation

### 1. Implement Memory Engine (`backend/src/modules/memory/engine.ts`)
Parses assistant output streams and returns clean MemoryRecord elements.
```typescript
import { v4 as uuidv4 } from 'uuid';
import type { AgentRole, MemoryRecord } from '../../types/index.js';

export class MemoryEngine {
  public static extractMemoryFromResponse(response: string, agent: AgentRole): MemoryRecord | null {
    try {
      // 1. Target codeblock wrappers
      const jsonMatch = response.match(/```json\n([\s\S]*?)\n```/) || response.match(/```\n([\s\S]*?)\n```/);
      let jsonString = response;
      
      if (jsonMatch && jsonMatch[1]) {
        jsonString = jsonMatch[1];
      } else {
        // 2. Fallback search using brace boundaries
        const firstBrace = response.indexOf('{');
        const lastBrace = response.lastIndexOf('}');
        if (firstBrace !== -1 && lastBrace !== -1) {
          jsonString = response.substring(firstBrace, lastBrace + 1);
        }
      }

      const parsed = JSON.parse(jsonString);
      
      if (parsed && typeof parsed === 'object') {
        return {
          id: parsed.id || `mem_${uuidv4()}`,
          title: parsed.title || 'Untitled Memory',
          description: parsed.description || parsed.summary || 'Generated Memory segment',
          agent: parsed.agent || agent,
          conversationSummary: parsed.conversationSummary || 'Ongoing chat orchestration',
          goal: parsed.goal || 'Complete user task',
          completedTasks: Array.isArray(parsed.completedTasks) ? parsed.completedTasks : [],
          pendingTasks: Array.isArray(parsed.pendingTasks) ? parsed.pendingTasks : [],
          nextAgent: parsed.nextAgent || 'Complete',
          tags: Array.isArray(parsed.tags) ? parsed.tags : [],
          timestamp: parsed.timestamp || new Date().toISOString(),
          owner: parsed.owner || 'User_Wallet',
          version: parsed.version || 1,
          parentMemory: parsed.parentMemory || '',
          status: parsed.status || 'ACTIVE',
          encrypted: parsed.encrypted || false
        };
      }
      return null;
    } catch (e) {
      console.error(`[MemoryEngine] Failed to extract memory block for ${agent}:`, e);
      return null;
    }
  }

  public static getMemoryInstructionSnippet(): string {
    return `
IMPORTANT FORMATTING REQUIREMENT:
At the very end of your response, you MUST include a structured JSON memory object summarizing your work. 
Wrap it in \`\`\`json markdown blocks. Use exactly this format:
\`\`\`json
{
  "title": "Short title of what you did",
  "description": "1-2 sentence description of your contribution",
  "agent": "Your Role",
  "conversationSummary": "Brief overview of conversation thus far",
  "goal": "Overall goal being solved",
  "completedTasks": ["Task 1 you finished", "Task 2 you finished"],
  "pendingTasks": ["Task 1 left for the next agent"],
  "nextAgent": "Name of the next agent (or 'Complete' if finished)",
  "tags": ["tag1", "tag2"],
  "owner": "User_Wallet",
  "version": 1,
  "parentMemory": "",
  "status": "ACTIVE",
  "encrypted": false
}
\`\`\`
`;
  }
}
```

---

## Acceptance Criteria
- [ ] Memory Engine successfully extracts embedded JSON blocks from text streams.
- [ ] Incomplete or malformed JSON blocks return `null` without throwing fatal errors.
- [ ] System prompt appends standard instructions to all agent requests.
