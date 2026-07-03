# Prompt 05 — Backend Foundation

## Title
ChainMind Protocol — Express.js Service, Middlewares, Logging & Error Handler

## Purpose
Set up the Express.js runtime backend service, incorporating request body validation schema parsers (Zod), detailed audit logger utilities to output file execution histories, global error boundaries, and standard middleware configs.

## Prerequisites
- Completion of Prompt 02: Frontend Foundation.
- In-memory data types established inside `backend/src/types/index.ts`.

## This project already contains:
- Frontend layout shell.
- Compiled Solidity ABI specifications.
- Empty folders inside `backend/src/`.

---

## Objectives
1. Configure `backend/package.json` to support ES Modules (`"type": "module"`).
2. Set up CORS policies that restrict client access strictly to authorized frontend origins.
3. Build the global Express error-handler middleware.
4. Establish the file execution logger (`logger.ts`) to write usage entries to `/logs/execution.log`.
5. Define Zod validation schemas to filter incoming `/api/chat` requests.

---

## Step-by-Step Implementation

### 1. Configure Backend package dependencies (`backend/package.json`)
```json
{
  "name": "chainmind-backend",
  "version": "1.0.0",
  "type": "module",
  "main": "dist/index.js",
  "scripts": {
    "dev": "tsx watch src/index.ts",
    "build": "tsc",
    "start": "node dist/index.js"
  },
  "dependencies": {
    "cors": "^2.8.5",
    "dotenv": "^16.4.5",
    "express": "^4.19.2",
    "uuid": "^9.0.1",
    "zod": "^3.23.8"
  },
  "devDependencies": {
    "@types/cors": "^2.8.17",
    "@types/express": "^4.17.21",
    "@types/node": "^20.11.30",
    "@types/uuid": "^9.0.8",
    "tsx": "^4.7.1",
    "typescript": "^5.4.3"
  }
}
```

### 2. Implement Logger Module (`backend/src/modules/logger/index.ts`)
Creates a clean runtime execution file tracker.
```typescript
import fs from 'fs';
import path from 'path';

interface LogEntry {
  timestamp: string;
  agent: string;
  promptSize: number;
  responseSize: number;
  processingTimeMs: number;
  tokens: number;
  memoryGenerated: boolean;
  errors?: string;
}

export class Logger {
  private logFile: string;

  constructor() {
    const logsDir = path.join(process.cwd(), 'logs');
    if (!fs.existsSync(logsDir)) {
      fs.mkdirSync(logsDir, { recursive: true });
    }
    this.logFile = path.join(logsDir, 'execution.log');
  }

  public logExecution(entry: Omit<LogEntry, 'timestamp'>) {
    const logData: LogEntry = {
      timestamp: new Date().toISOString(),
      ...entry
    };

    const logLine = JSON.stringify(logData) + '\n';
    fs.appendFile(this.logFile, logLine, (err) => {
      if (err) console.error('[Logger] Failed to write to log file:', err);
    });

    console.log(`[${logData.timestamp}] [${entry.agent}] ${entry.tokens} tokens used in ${entry.processingTimeMs}ms`);
  }
}

export const logger = new Logger();
```

### 3. Create Zod Validation Middleware (`backend/src/middlewares/validate.ts`)
```typescript
import { Request, Response, NextFunction } from 'express';
import { AnyZodObject } from 'zod';

export const validateRequest = (schema: AnyZodObject) => {
  return async (req: Request, res: Response, next: NextFunction): Promise<void> => {
    try {
      await schema.parseAsync({
        body: req.body,
        query: req.query,
        params: req.params,
      });
      next();
    } catch (error: any) {
      res.status(400).json({ success: false, error: error.errors });
    }
  };
};
```

### 4. Create Chat Input Schema (`backend/src/types/schemas.ts`)
```typescript
import { z } from 'zod';

export const chatRequestSchema = z.object({
  body: z.object({
    message: z.string().min(1, 'Message query cannot be empty'),
    conversationId: z.string().uuid().optional(),
  }),
});
```

---

## Acceptance Criteria
- [ ] Running `npm run dev` in the backend starts without errors.
- [ ] Submitting empty bodies to validated endpoints returns `400 Bad Request`.
- [ ] CORS rejects queries originating outside local client development domains.
- [ ] Calling the health endpoint `/health` returns `{ "status": "ok" }`.
