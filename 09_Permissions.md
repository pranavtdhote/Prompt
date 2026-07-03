# Prompt 09 — Monad Integration & Encryption (Version 2)

## Title
ChainMind Protocol — Ethers.js write bindings, AES-GCM Memory Encryption & Access Requests

## Purpose
Build production-grade transaction execution loops coupled with client-side data privacy guards. This version integrates symmetric AES-GCM encryption for memory payloads, stores encrypted values on IPFS, registers permissions on Monad, and executes on-chain authorization checks before local decryption.

## Prerequisites
- Completion of Prompt 04: Monad Smart Contracts & Prompt 07: IPFS Integration.

## This project already contains:
- Connected MetaMask states.
- IPFS upload API routes.

---

## Objectives
1. Implement client-side cryptographic utilities using the native Web Crypto API.
2. Build AES-GCM key generation and text encryption helpers.
3. Configure `useMemory.ts` to encrypt payloads before IPFS upload.
4. Set up on-chain checking logic using `MemoryRegistry.checkAccess()`.
5. Display decrypt controls on the UI details page.

---

## Step-by-Step Implementation

### 1. Implement Cryptographic Utilities (`src/services/crypto.ts`)
```typescript
export class CryptoService {
  /**
   * Generates a random cryptographic key for AES-GCM encryption.
   */
  public static async generateKey(): Promise<CryptoKey> {
    return window.crypto.subtle.generateKey(
      {
        name: 'AES-GCM',
        length: 256,
      },
      true,
      ['encrypt', 'decrypt']
    );
  }

  /**
   * Encrypts plaintext using AES-GCM.
   * Returns base64 encoded ciphertext and initialization vector (IV).
   */
  public static async encrypt(plaintext: string, key: CryptoKey): Promise<{ ciphertext: string; iv: string }> {
    const encoder = new TextEncoder();
    const iv = window.crypto.getRandomValues(new Uint8Array(12));
    const encrypted = await window.crypto.subtle.encrypt(
      {
        name: 'AES-GCM',
        iv,
      },
      key,
      encoder.encode(plaintext)
    );

    return {
      ciphertext: btoa(String.fromCharCode(...new Uint8Array(encrypted))),
      iv: btoa(String.fromCharCode(...iv)),
    };
  }

  /**
   * Decrypts ciphertext using AES-GCM and base64 components.
   */
  public static async decrypt(ciphertext: string, iv: string, key: CryptoKey): Promise<string> {
    const decoder = new TextDecoder();
    const cipherBuffer = Uint8Array.from(atob(ciphertext), (c) => c.charCodeAt(0));
    const ivBuffer = Uint8Array.from(atob(iv), (c) => c.charCodeAt(0));

    const decrypted = await window.crypto.subtle.decrypt(
      {
        name: 'AES-GCM',
        iv: ivBuffer,
      },
      key,
      cipherBuffer
    );

    return decoder.decode(decrypted);
  }
}
```

### 2. Implement Memory Sync Hook (`src/hooks/useMemory.ts`)
```typescript
import { useState } from 'react';
import { useContract } from './useContract';
import { executeTransaction } from '@/services/transactionManager';
import { CryptoService } from '@/services/crypto';

export const useMemory = () => {
  const { writeContract, readContract } = useContract('MemoryRegistry' as any);
  const [loading, setLoading] = useState(false);

  const saveMemory = async (
    creatorAgentId: number,
    name: string,
    description: string,
    tags: string[],
    rawMemoryText: string
  ) => {
    if (!writeContract) throw new Error('Contract is not initialized');
    setLoading(true);

    try {
      // 1. Generate key and encrypt payload
      const key = await CryptoService.generateKey();
      const { ciphertext, iv } = await CryptoService.encrypt(rawMemoryText, key);

      // Export key to save inside securely stored metadata files
      const exportedKey = await window.crypto.subtle.exportKey('raw', key);
      const keyBase64 = btoa(String.fromCharCode(...new Uint8Array(exportedKey)));

      // 2. Upload to IPFS via backend
      const uploadPayload = {
        name,
        encryptedPayload: { ciphertext, iv, key: keyBase64 }
      };

      const response = await fetch('/api/memory/upload', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ memory: uploadPayload })
      });

      const { cid } = await response.json();

      // 3. Log CID on-chain
      await executeTransaction('Register Memory CID', () =>
        writeContract.registerMemory(cid, 0, creatorAgentId, true)
      );
    } catch (err) {
      console.error('Failed to encrypt and save memory:', err);
    } finally {
      setLoading(false);
    }
  };

  return { saveMemory, loading };
};
```

---

## Acceptance Criteria
- [ ] Raw text memory payloads are encrypted before being uploaded to IPFS.
- [ ] IPFS file records contain base64 encrypted structures.
- [ ] On-chain permissions authorize users before key decryption.
- [ ] Decrypt actions render the plaintext output successfully.
