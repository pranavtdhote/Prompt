# Prompt 07 — IPFS Integration

## Title
ChainMind Protocol — Pinata SDK client, gzip Compression & IPFS CID Gateway

## Purpose
Integrate decentralized storage interfaces to store agent execution records securely on IPFS. This prompt creates the Pinata service wrapper, builds a gzip memory compression utility to minimize file size footprints, and maps Express routes to return IPFS hash identifiers (CIDs).

## Prerequisites
- Completion of Prompt 06: AI Multi Agent System.
- Pinata API credentials (`PINATA_JWT`) configured in backend `.env` variables.

## This project already contains:
- AI execution loop controller.
- Standard memory record types.

---

## Objectives
1. Build `pinata/service.ts` to connect to Pinata Pinning services using standard JWT credentials.
2. Implement gzip buffer compression helper scripts using Node's native `zlib` library.
3. Configure target JSON memory serialization pipelines.
4. Establish POST `/api/memory/upload` routes on the backend.
5. Setup frontend client fetch wrappers.

---

## Step-by-Step Implementation

### 1. Implement compression utility (`backend/src/modules/compression/service.ts`)
```typescript
import zlib from 'zlib';

export class CompressionService {
  /**
   * Compresses a string payload using Gzip compression.
   */
  public static compress(data: string): Promise<Buffer> {
    return new Promise((resolve, reject) => {
      zlib.gzip(data, (error, buffer) => {
        if (error) reject(error);
        else resolve(buffer);
      });
    });
  }

  /**
   * Decompresses a compressed Gzip buffer back to standard text.
   */
  public static decompress(buffer: Buffer): Promise<string> {
    return new Promise((resolve, reject) => {
      zlib.gunzip(buffer, (error, result) => {
        if (error) reject(error);
        else resolve(result.toString('utf-8'));
      });
    });
  }
}
```

### 2. Implement IPFS Pinata Service (`backend/src/modules/pinata/service.ts`)
```typescript
import axios from 'axios';
import FormData from 'form-data';
import { CompressionService } from '../compression/service.js';

export class PinataService {
  private jwt: string;
  private apiUri: string = 'https://api.pinata.cloud/pinning/pinFileToIPFS';

  constructor() {
    this.jwt = process.env.PINATA_JWT || '';
    if (!this.jwt) {
      console.warn('[PinataService] Warning: PINATA_JWT is not set. IPFS pinning will fail.');
    }
  }

  public async uploadRecord(memoryData: any, filename: string): Promise<string> {
    if (!this.jwt) {
      throw new Error('Pinata credentials are not configured');
    }

    const jsonString = JSON.stringify(memoryData);
    const compressedBuffer = await CompressionService.compress(jsonString);

    const formData = new FormData();
    // Append compressed buffer as a file attachment
    formData.append('file', compressedBuffer, {
      filename: `${filename}.json.gz`,
      contentType: 'application/gzip',
    });

    const metadata = { name: filename };
    formData.append('pinataMetadata', JSON.stringify(metadata));

    const response = await axios.post(this.apiUri, formData, {
      headers: {
        Authorization: `Bearer ${this.jwt}`,
        ...formData.getHeaders(),
      },
      maxBodyLength: Infinity,
    });

    return response.data.IpfsHash;
  }
}

export const pinataService = new PinataService();
```

### 3. Create Memory Controller Route (`backend/src/controllers/memory.ts`)
```typescript
import { Request, Response } from 'express';
import { pinataService } from '../modules/pinata/service.js';

export const uploadMemory = async (req: Request, res: Response) => {
  try {
    const { memory } = req.body;
    if (!memory) {
      return res.status(400).json({ success: false, error: 'Memory object is required' });
    }

    const cid = await pinataService.uploadRecord(memory, `cm_mem_${Date.now()}`);
    return res.json({
      success: true,
      cid,
      gatewayUrl: `${process.env.PINATA_GATEWAY || 'https://gateway.pinata.cloud/ipfs/'}${cid}`
    });
  } catch (error: any) {
    return res.status(500).json({ success: false, error: error.message });
  }
};
```

---

## Acceptance Criteria
- [ ] Submitting JSON payloads to `/api/memory/upload` pins them to IPFS.
- [ ] Response payloads contain a valid IPFS Hash CID string.
- [ ] IPFS file records contain compressed Gzip data structures.
- [ ] In the absence of credentials, fallback handles errors gracefully.
