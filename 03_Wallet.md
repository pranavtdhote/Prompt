# Prompt 03 — Wallet Integration & Network Switcher

## Title
ChainMind Protocol — MetaMask Integration, Chain ID Validation & Wallet Store

## Purpose
Integrate MetaMask injected wallet client connectivity to control app-wide workspace authentication. This prompt creates the Zustand wallet state store, binds window-level event listeners to react to account swaps or network switches, and implements a mandatory Monad Testnet validation check that prompts the user to switch networks automatically.

## Prerequisites
- Completion of Prompt 02: Frontend Foundation.
- MetaMask extension configured in your browser.

## This project already contains:
- Responsive navigation layout shell.
- Dark/Light theme switching system.
- Zustand global stores directory (`src/store/`).

---

## Objectives
1. Create `walletStore.ts` to manage wallet address, chainId, connection loaders, and error states.
2. Implement `useMetaMask.ts` connection hook.
3. Configure the `web3Provider.ts` service with ethers.js v6 helper wrappers.
4. Set up auto-connection hooks on mounting page views.
5. Create standard network switch alerts if the user selects a chain other than Monad Testnet (`0x2039`) or local hardhat node (`0x7a69`).

---

## Step-by-Step Implementation

### 1. Create Wallet Store (`src/store/walletStore.ts`)
```typescript
import { create } from 'zustand';

interface WalletState {
  address: string | null;
  chainId: string | null;
  isConnected: boolean;
  isConnecting: boolean;
  error: string | null;
  setAddress: (address: string | null) => void;
  setChainId: (chainId: string | null) => void;
  setIsConnected: (connected: boolean) => void;
  setIsConnecting: (connecting: boolean) => void;
  setError: (error: string | null) => void;
  reset: () => void;
}

export const useWalletStore = create<WalletState>((set) => ({
  address: null,
  chainId: null,
  isConnected: false,
  isConnecting: false,
  error: null,
  setAddress: (address) => set({ address }),
  setChainId: (chainId) => set({ chainId }),
  setIsConnected: (isConnected) => set({ isConnected }),
  setIsConnecting: (isConnecting) => set({ isConnecting }),
  setError: (error) => set({ error }),
  reset: () => set({ address: null, chainId: null, isConnected: false, isConnecting: false, error: null }),
}));
```

### 2. Implement provider service helpers (`src/services/web3Provider.ts`)
```typescript
import { ethers } from 'ethers';
import { MONAD_TESTNET } from '@/config/web3';

export const getProvider = (): ethers.BrowserProvider | null => {
  if (typeof window === 'undefined' || !window.ethereum) return null;
  return new ethers.BrowserProvider(window.ethereum);
};

export const getSigner = async (): Promise<ethers.JsonRpcSigner | null> => {
  const provider = getProvider();
  if (!provider) return null;
  try {
    return await provider.getSigner();
  } catch {
    return null;
  }
};

export const switchToMonad = async (): Promise<boolean> => {
  if (!window.ethereum) return false;
  try {
    await window.ethereum.request({
      method: 'wallet_switchEthereumChain',
      params: [{ chainId: MONAD_TESTNET.chainId }],
    });
    return true;
  } catch (err: any) {
    if (err.code === 4902) {
      try {
        await window.ethereum.request({
          method: 'wallet_addEthereumChain',
          params: [
            {
              chainId: MONAD_TESTNET.chainId,
              chainName: MONAD_TESTNET.chainName,
              nativeCurrency: MONAD_TESTNET.nativeCurrency,
              rpcUrls: [MONAD_TESTNET.rpcUrl],
              blockExplorerUrls: [MONAD_TESTNET.explorerUrl],
            },
          ],
        });
        return true;
      } catch {
        return false;
      }
    }
    return false;
  }
};
```

### 3. Create MetaMask Interaction Hook (`src/hooks/useMetaMask.ts`)
```typescript
import { useEffect, useCallback } from 'react';
import { useWalletStore } from '@/store/walletStore';

export const useMetaMask = () => {
  const store = useWalletStore();

  const handleAccountsChanged = useCallback((accounts: string[]) => {
    if (accounts.length === 0) {
      store.reset();
    } else {
      store.setAddress(accounts[0]);
    }
  }, [store]);

  const handleChainChanged = useCallback((hexChainId: string) => {
    store.setChainId(hexChainId);
  }, [store]);

  const connect = useCallback(async () => {
    if (!window.ethereum) {
      store.setError('MetaMask not installed');
      return;
    }
    try {
      store.setIsConnecting(true);
      const accounts = await window.ethereum.request({ method: 'eth_requestAccounts' });
      const chainId = await window.ethereum.request({ method: 'eth_chainId' });
      
      store.setAddress(accounts[0]);
      store.setChainId(chainId);
      store.setIsConnected(true);
    } catch (err: any) {
      store.setError(err.message);
    } finally {
      store.setIsConnecting(false);
    }
  }, [store]);

  const disconnect = useCallback(() => {
    store.reset();
  }, [store]);

  useEffect(() => {
    if (!window.ethereum) return;
    window.ethereum.on('accountsChanged', handleAccountsChanged);
    window.ethereum.on('chainChanged', handleChainChanged);

    window.ethereum.request({ method: 'eth_accounts' }).then((accounts: string[]) => {
      if (accounts.length > 0) {
        store.setAddress(accounts[0]);
        window.ethereum.request({ method: 'eth_chainId' }).then((cid: string) => {
          store.setChainId(cid);
          store.setIsConnected(true);
        });
      }
    });

    return () => {
      if (window.ethereum?.removeListener) {
        window.ethereum.removeListener('accountsChanged', handleAccountsChanged);
        window.ethereum.removeListener('chainChanged', handleChainChanged);
      }
    };
  }, [handleAccountsChanged, handleChainChanged]);

  return { ...store, connect, disconnect };
};
```

---

## Acceptance Criteria
- [ ] Clicking "Connect Wallet" prompts MetaMask wallet connection requests.
- [ ] Changing account addresses automatically updates store elements.
- [ ] Connecting to incorrect networks triggers a switch network popup to Monad.
- [ ] Store state variables correctly guard page elements and redirect unauthenticated routes back to home.
