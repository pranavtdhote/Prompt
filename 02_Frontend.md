# Prompt 02 — Frontend Foundation

## Title
ChainMind Protocol — Frontend Foundation, Page Routing, Layouts & Themes

## Purpose
This prompt establishes the client-side layouts, styling foundation, theme management, and page-routing system. After completing this prompt, the application will render a responsive shell containing the navbar, sidebar, footer, and the placeholder page nodes for the Landing, Dashboard, Chat, Memories, Agents, and Settings views.

## Prerequisites
- Completion of Prompt 01: Project Setup.
- A clean React 19 codebase with the packages (`react-router-dom`, `zustand`, `lucide-react`, `framer-motion`) installed.

## This project already contains:
- Configured Vite + React + TypeScript compiler toolchain.
- TailwindCSS v4 with core utility mappings.
- Root project structure (blank source tree).

---

## Objectives
1. Set up path alias resolution in `tsconfig.json` and `tsconfig.app.json`.
2. Implement routing in `src/App.tsx` and route-guards inside `src/components/layout/ProtectedRoute.tsx`.
3. Create the responsive page shell layouts (`DashboardLayout.tsx` & `LandingLayout.tsx`).
4. Implement component shells for `Navbar.tsx`, `Sidebar.tsx`, and `Footer.tsx`.
5. Establish Zustand theme store (`themeStore.ts`) to toggle Dark and Light modes on the `document` node.
6. Create empty page placeholder nodes under `src/pages/`.

---

## Step-by-Step Implementation

### 1. Configure Path Aliases (`tsconfig.app.json`)
Verify alias configuration matches root settings:
```json
{
  "compilerOptions": {
    "composite": true,
    "tsBuildInfoFile": "./node_modules/.cache/tsconfig.app.tsbuildinfo",
    "target": "ES2022",
    "useDefineForClassFields": true,
    "lib": ["DOM", "DOM.Iterable", "ES2022"],
    "module": "ESNext",
    "skipLibCheck": true,

    /* Bundler mode */
    "moduleResolution": "bundler",
    "allowImportingTsExtensions": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "jsx": "react-jsx",

    /* Linting */
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noFallthroughCasesInSwitch": true,
    "noUncheckedSideEffectImports": true,

    /* Paths */
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    }
  },
  "include": ["src"]
}
```

### 2. Implement Theme Store (`src/store/themeStore.ts`)
```typescript
import { create } from 'zustand';

interface ThemeState {
  theme: 'dark' | 'light';
  toggleTheme: () => void;
}

export const useThemeStore = create<ThemeState>((set) => ({
  theme: (localStorage.getItem('cm_theme') as 'dark' | 'light') || 'dark',
  toggleTheme: () => set((state) => {
    const newTheme = state.theme === 'dark' ? 'light' : 'dark';
    localStorage.setItem('cm_theme', newTheme);
    if (newTheme === 'dark') {
      document.documentElement.classList.add('dark');
    } else {
      document.documentElement.classList.remove('dark');
    }
    return { theme: newTheme };
  }),
}));
```

### 3. Implement Sidebar Store (`src/store/sidebarStore.ts`)
```typescript
import { create } from 'zustand';

interface SidebarState {
  isOpenDesktop: boolean;
  isOpenMobile: boolean;
  toggleDesktop: () => void;
  toggleMobile: () => void;
  closeMobile: () => void;
}

export const useSidebarStore = create<SidebarState>((set) => ({
  isOpenDesktop: true,
  isOpenMobile: false,
  toggleDesktop: () => set((state) => ({ isOpenDesktop: !state.isOpenDesktop })),
  toggleMobile: () => set((state) => ({ isOpenMobile: !state.isOpenMobile })),
  closeMobile: () => set({ isOpenMobile: false }),
}));
```

### 4. Create Protected Route Component (`src/components/layout/ProtectedRoute.tsx`)
```typescript
import React from 'react';
import { Navigate } from 'react-router-dom';
import { useWalletStore } from '@/store/walletStore';

interface ProtectedRouteProps {
  children: React.ReactNode;
}

export const ProtectedRoute: React.FC<ProtectedRouteProps> = ({ children }) => {
  const { isConnected } = useWalletStore();

  // If wallet is not connected, redirect back to landing
  if (!isConnected) {
    return <Navigate to="/" replace />;
  }

  return <>{children}</>;
};
```

### 5. Create Navbar (`src/components/layout/Navbar.tsx`)
```typescript
import React from 'react';
import { Link, useLocation } from 'react-router-dom';
import { Menu, X, Cpu } from 'lucide-react';
import { useSidebarStore } from '@/store/sidebarStore';

export const Navbar: React.FC = () => {
  const location = useLocation();
  const { toggleMobile, isOpenMobile } = useSidebarStore();
  const isDashboardView = location.pathname !== '/';

  return (
    <nav className="sticky top-0 z-40 w-full bg-slate-900/80 border-b border-white/5 backdrop-blur-md">
      <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div className="flex items-center justify-between h-16">
          <div className="flex items-center gap-3">
            {isDashboardView && (
              <button onClick={toggleMobile} className="p-1.5 md:hidden text-gray-400 hover:text-white rounded-lg">
                {isOpenMobile ? <X className="h-5 w-5" /> : <Menu className="h-5 w-5" />}
              </button>
            )}
            <Link to="/" className="flex items-center gap-2">
              <Cpu className="h-6 w-6 text-indigo-500" />
              <span className="font-bold text-lg tracking-wider text-white">ChainMind</span>
            </Link>
          </div>
          <div>
            {/* Wallet button will go here in next prompt */}
            <span className="text-xs text-gray-400">Sandbox Active</span>
          </div>
        </div>
      </div>
    </nav>
  );
};
```

### 6. Create Sidebar (`src/components/layout/Sidebar.tsx`)
```typescript
import React from 'react';
import { NavLink } from 'react-router-dom';
import { Cpu, MessageSquare, Database, Settings, LayoutDashboard } from 'lucide-react';
import { useSidebarStore } from '@/store/sidebarStore';

export const Sidebar: React.FC = () => {
  const { isOpenDesktop, isOpenMobile, closeMobile } = useSidebarStore();

  const links = [
    { label: 'Dashboard', path: '/dashboard', icon: <LayoutDashboard className="h-5 w-5" /> },
    { label: 'Chat', path: '/chat', icon: <MessageSquare className="h-5 w-5" /> },
    { label: 'Memories', path: '/memories', icon: <Database className="h-5 w-5" /> },
    { label: 'Agents', path: '/agents', icon: <Cpu className="h-5 w-5" /> },
    { label: 'Settings', path: '/settings', icon: <Settings className="h-5 w-5" /> },
  ];

  const sidebarClass = `fixed top-16 bottom-0 left-0 z-30 w-64 bg-slate-900 border-r border-white/5 transform transition-transform duration-300 md:translate-x-0 ${
    isOpenMobile ? 'translate-x-0' : '-translate-x-full'
  }`;

  return (
    <>
      {isOpenMobile && (
        <div onClick={closeMobile} className="fixed inset-0 z-20 bg-black/50 md:hidden" />
      )}
      <aside className={sidebarClass}>
        <nav className="p-4 space-y-2">
          {links.map((link) => (
            <NavLink
              key={link.path}
              to={link.path}
              onClick={closeMobile}
              className={({ isActive }) =>
                `flex items-center gap-3 px-4 py-2.5 rounded-lg text-sm font-medium transition-all ${
                  isActive ? 'bg-indigo-600 text-white shadow-md' : 'text-gray-400 hover:bg-white/5 hover:text-white'
                }`
              }
            >
              {link.icon}
              {link.label}
            </NavLink>
          ))}
        </nav>
      </aside>
    </>
  );
};
```

### 7. Create Layout Wrappers (`src/components/layout/`)
Create `LandingLayout.tsx` for public links and `DashboardLayout.tsx` for workspace views:
*   `LandingLayout.tsx` renders only the standard `<Navbar />` followed by nested routes.
*   `DashboardLayout.tsx` embeds the sidebar, handles left margin alignments on desktop screen widths, and loads the active page sub-components.

---

## Testing & Verification
Verify layout and routing works:
```bash
npm run dev
```
Navigate to `http://localhost:5173`. Check that the navbar renders. Navigate manually via address bar to check routing responses.

## Expected Output
A running page shell showing correct menus and responsive behaviors, ready for MetaMask hook integration.
