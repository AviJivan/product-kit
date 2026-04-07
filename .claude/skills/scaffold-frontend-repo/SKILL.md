---
name: scaffold-frontend-repo
description: Scaffolds a new frontend prototype repository named "2_code" using shadcn/vite and sets up the standard project folder structure. Use this skill whenever the user says /scaffold-frontend-repo, asks to scaffold a new project, wants to set up the 2_code folder, or wants to initialise a new prototype repo. Trigger this even if the user just says "scaffold" or "set up the project" or "scaffold the frontend repo" in this repo context.
---

# scaffold-frontend-repo

Scaffold a new `2_code` frontend project in the current repo root. This always runs two phases: (1) create the base Vite + shadcn project, then (2) layer the standard folder structure on top of it.

## Prerequisites

- Run from the **repo root** (the directory containing `1_concepts/`, `2_code/`, `3_collateral/`)
- Node.js and npm must be available
- A `2_code/` folder must NOT already exist (if it does, warn the user before proceeding)

## Phase 1: Create the base project

Run this exact command from the repo root:

```bash
npx shadcn@latest create --name 2_code --preset "https://ui.shadcn.com/init?base=radix&style=vega&baseColor=neutral&theme=neutral&iconLibrary=lucide&font=inter&menuAccent=subtle&menuColor=default&radius=default&template=vite&rtl=false" --template vite
```

This creates `2_code/` with:
- Vite + React + TypeScript
- shadcn/ui configured with the Vega style and neutral theme
- Lucide icons
- A set of pre-installed shadcn components in `src/components/ui/`
- `src/lib/utils.ts`

Wait for the command to complete before moving to Phase 2.

## Phase 2: Layer the standard folder structure

Create all directories and files below. Use TypeScript (`.ts` / `.tsx`) — never `.js` / `.jsx`.

### 2a. Create directories

```bash
mkdir -p 2_code/src/components/patterns \
  2_code/src/components/layout \
  2_code/src/features \
  2_code/src/services/api \
  2_code/src/data/schema \
  2_code/src/data/mocks
```

### 2b. Add .gitkeep to empty directories

```bash
touch 2_code/src/components/layout/.gitkeep \
  2_code/src/features/.gitkeep \
  2_code/src/data/schema/.gitkeep \
  2_code/src/data/mocks/.gitkeep
```

### 2c. Create `src/components/patterns/INDEX.md`

```markdown
# Shared Patterns

Reusable cross-feature components live here. Before creating a new pattern, check this list.

## Available Patterns

_No patterns yet. Add entries here as shared patterns are created._

---

## How to Add a Pattern

1. Create a folder: `src/components/patterns/[PatternName]/`
2. Add the component file(s)
3. Add a `README.md` explaining props and usage
4. Add an entry to this index

## Entry Format

### PatternName
**Path:** `src/components/patterns/PatternName/`
**Description:** One-line description of what it does.
**Usage:** Brief example or link to README.
```

### 2d. Create `src/services/api/client.ts`

Write this file exactly:

```typescript
const USE_MOCK_DATA = true; // Set to false when real API is available

const API_BASE_URL = import.meta.env.VITE_API_BASE_URL || 'http://localhost:3000/api';

interface ApiResponse<T = unknown> {
  data: T;
}

export async function apiRequest<T = unknown>(
  endpoint: string,
  options: RequestInit = {}
): Promise<ApiResponse<T>> {
  if (USE_MOCK_DATA) {
    return handleMockRequest<T>(endpoint, options);
  }

  const response = await fetch(`${API_BASE_URL}${endpoint}`, {
    headers: {
      'Content-Type': 'application/json',
      ...options.headers,
    },
    ...options,
  });

  if (!response.ok) {
    throw new Error(`API error: ${response.status} ${response.statusText}`);
  }

  const data = await response.json();
  return { data };
}

async function handleMockRequest<T>(
  endpoint: string,
  options: RequestInit = {}
): Promise<ApiResponse<T>> {
  // Simulate network latency
  await new Promise((resolve) => setTimeout(resolve, 200));

  const method = options.method || 'GET';
  const [path] = endpoint.split('?');
  const resource = path.split('/').filter(Boolean)[0];

  console.log(`[MOCK] ${method} ${endpoint}`);

  if (method === 'GET') {
    try {
      const module = await import(`../../data/mocks/${resource}.json`);
      return { data: module.default as T };
    } catch {
      throw new Error(`No mock data found for resource: ${resource}`);
    }
  }

  // For POST/PATCH/DELETE, return a simulated success
  return { data: { success: true } as T };
}
```

> **Why this structure?** The `apiRequest` function is the single toggle point between mock and real API. Services (in `src/services/api/[resource].ts`) always call `apiRequest` — they never import JSON directly. Mock GET requests dynamically import from `src/data/mocks/[resource].json`. The import path `../../data/mocks/` is relative to `src/services/api/`.

## Phase 3: Confirm completion

After both phases complete, tell the user:

1. The final directory tree under `2_code/src/`
2. That `USE_MOCK_DATA = true` is set in `client.ts` — flip to `false` and set `VITE_API_BASE_URL` in `.env.local` when connecting a real API
3. How to start the dev server: `cd 2_code && npm run dev`

## What is NOT created (and why)

- No feature folders — features are added when requirements are implemented
- No mock JSON files — these are created per feature
- No schema files — these are created per feature
- No routes — added when features require navigation
- The `src/components/ui/` folder is pre-populated by shadcn; do not touch it manually
