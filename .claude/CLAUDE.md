# CLAUDE.md

This file provides guidance to Claude Code (the Agent) when working with a product person specifying what's required (the Builder).

## Project Overview
See "1_concepts/Project_Overview.md" in the local directory.

## Repository Structure

This repository contains 3 folders:
* 1_concepts
* 2_code
* 3_collateral

This repository is created for rapid code-based protoping so that Builders can quickly visualise their product ideas and iterate based on real-world feedback from others.

Builders will provide their requirements in the 1_concepts folder. The Agent must write the code needed to implement those features in the 2_code folder. The Builder will then use the prototype to get feedback and iterate the prototype with the Agent. Only when the Builder is satisfied with the prototype, they will explictly request the Agent to create engineering specifications that can be handed off to the implementation team (engineers and QA) in the 3_collateral folder.

```
root/
├── 1_concepts/                # This is where the builder will note their thoughts and requirements and ideas. This is your input to know what features to build
├── 2_code/                   # The React application
│   ├── src/
│   │   ├── components/          # Shared, reusable components
│   │   │   ├── ui/              # ShadCN components
│   │   │   ├── patterns/        # Cross-feature patterns (Stepper, DataTable, etc.)
│   │   │   └── layout/          # App-wide layout components
│   │   ├── features/            # Feature-specific code (organized by domain)
│   │   │   ├── [feature-name]/
│   │   │   │   ├── components/  # Feature-specific components
│   │   │   │   ├── hooks/       # Feature-specific hooks
│   │   │   │   ├── pages/       # Feature pages/views
│   │   │   │   └── utils/       # Feature utilities
│   │   ├── services/            # Data fetching abstraction layer
│   │   │   ├── api/
│   │   │   │   ├── client.ts    # Mock/real API toggle
│   │   │   │   └── [resource].ts # Resource-specific API calls
│   │   ├── data/
│   │   │   ├── schema/          # Data model documentation
│   │   │   └── mocks/           # Mock JSON data
│   │   ├── lib/                 # Pure utilities (dates, formatting, etc.)
│   │   └── App.tsx
│   └── [config files]
├── 3_collateral/                # This is where the agent must create the output artefacts requested by the builder for their engineering team
```

## Workflow: How to Implement Requirements

### Step 1: Read the 1_Concepts
When a builder asks you to implement a feature, look in `1_concepts`

Pay attention to:
- **User Story** - Who needs what and why
- **What Success Looks Like** - Concrete acceptance criteria
- **UI/UX Notes** - Layout, interactions, visual references
- **Data Requirements** - What data models are involved

### Step 2: Plan Your Implementation
Before writing code, identify:
1. **Data needs** - What services/mocks do you need?
2. **Shared patterns** - Can you reuse existing patterns from `components/patterns/`?
3. **Feature scope** - What goes in `features/[name]/` vs shared components?
4. **Routing** - Does this need new routes?

### Step 3: Create the Data Layer First
Always start with the data abstraction:

1. **Check/create data schema** in `src/data/schema/`
2. **Create mock data** in `src/data/mocks/[resource].json`
3. **Create API service** in `src/services/api/[resource].ts`
   - Always use the `apiRequest` function from `client.ts`
   - Create functions for each operation (get, create, update, delete)
   - These functions work with BOTH mocks and real APIs

Example service structure:
```typescript
// src/services/api/requests.ts
import { apiRequest } from './client';

export async function getRequests(filters: Record<string, string> = {}) {
  const queryString = new URLSearchParams(filters).toString();
  const { data } = await apiRequest(`/requests?${queryString}`);
  return data;
}

export async function getRequest(id: string) {
  const { data } = await apiRequest(`/requests/${id}`);
  return data;
}

export async function submitRequest(requestData: unknown) {
  const { data } = await apiRequest('/requests', {
    method: 'POST',
    body: JSON.stringify(requestData),
  });
  return data;
}

export async function approveRequest(id: string, approverId: string) {
  const { data } = await apiRequest(`/requests/${id}/approve`, {
    method: 'POST',
    body: JSON.stringify({ approverId }),
  });
  return data;
}
```

### Step 4: Build the Feature
1. **Create feature folder** - `src/features/[feature-name]/`
2. **Build components** - Start with pages, then break down into components
3. **Use shared patterns** - Import from `@/components/patterns/`
4. **Create feature-specific hooks** - Keep data fetching logic in hooks
5. **Add routing** - Update `App.tsx` or router config

### Step 5: Test and Iterate
1. Run `npm run dev` and test the feature
2. Check against the acceptance criteria in the requirement
3. Move requirement from `active/` to `implemented/` when done

## Critical Rules

### TypeScript Only - No JavaScript
Always use TypeScript. Never create `.js` or `.jsx` files — use `.ts` and `.tsx` exclusively.

### Data Fetching - ALWAYS Use the Abstraction
❌ **NEVER do this:**
```typescript
import requestsData from '@/data/mocks/requests.json';

function RequestList() {
  const [requests, setRequests] = useState(requestsData);
  // ...
}
```

✅ **ALWAYS do this:**
```typescript
import { getRequests } from '@/services/api/requests';

function RequestList() {
  const [requests, setRequests] = useState([]);

  useEffect(() => {
    getRequests({ status: 'pending' }).then(setRequests);
  }, []);
  // ...
}
```

✅ **ALWAYS do this with a custom hook:**
```typescript
// features/requests/hooks/useRequests.ts
import { useState, useEffect } from 'react';
import { getRequests } from '@/services/api/requests';

export function useRequests(filters: Record<string, string>) {
  const [requests, setRequests] = useState([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    setLoading(true);
    getRequests(filters)
      .then(setRequests)
      .finally(() => setLoading(false));
  }, [filters]);

  return { requests, loading };
}
```

### Shared Patterns - Check Before Creating

Before creating a new reusable component, check:
1. `src/components/ui/` - ShadCN components
2. `src/components/patterns/INDEX.md` - Available patterns
3. `src/components/layout/` - Layout components

If a pattern exists, use it. If you need to create a new shared pattern:
1. Create it in `components/patterns/[PatternName]/`
2. Add a `README.md` explaining usage
3. Update `components/patterns/INDEX.md`

### Feature Organization - Domain-Driven

Keep feature code together:
```
features/
  requests/
    components/
      RequestCard.tsx           # Only used in request features
      RequestStatusBadge.tsx    # Request-specific status display
      LineItemTable.tsx         # Line items within a request
    hooks/
      useRequests.ts            # Request data fetching
      useRequestApproval.ts     # Approval logic
    pages/
      RequestList.tsx           # Main request listing (ledger)
      RequestDetail.tsx         # Individual request view
      RequestWizard.tsx         # Multi-step request creation
    utils/
      approvalRouting.ts        # 3-tier approval logic
      budgetCalculation.ts      # Department budget checking
```

Even if a component LOOKS generic, if it contains feature-specific business logic, keep it in the feature folder.

## Working with Mock Data

All mock data lives in `src/data/mocks/` as JSON files.

### Creating Mock Data
- Use realistic data that demonstrates the feature
- Include edge cases (empty states, long text, special characters)
- Follow the schema defined in `src/data/schema/`

### Mock Data Structure Example
```json
[
  {
    "id": "request_001",
    "title": "New Monitors for Engineering",
    "requesterId": "emp_123",
    "requesterName": "Sarah Chen",
    "department": "Engineering",
    "totalAmount": 1200.00,
    "status": "pending",
    "createdAt": "2026-02-01T10:30:00Z",
    "lineItems": [
      {
        "id": "li_001",
        "description": "Dell UltraSharp 27\" Monitor",
        "quantity": 2,
        "unitPrice": 600.00,
        "totalPrice": 1200.00
      }
    ],
    "approvalChain": [
      {
        "approverId": "mgr_456",
        "approverName": "Mike Johnson",
        "role": "Direct Manager",
        "status": "pending"
      }
    ]
  }
]
```

## API Client Configuration

The `src/services/api/client.ts` file controls whether to use mocks or real APIs:

```typescript
const USE_MOCK_DATA = true; // Set to false when real API is available
```

When builders are ready to connect real APIs:
1. They'll update the requirement to include API endpoint
2. You update `USE_MOCK_DATA = false`
3. Set `VITE_API_BASE_URL` in `.env.local`
4. The same service functions work with real APIs

## Communication with Builders

### When Implementation is Unclear
If a requirement is ambiguous, ask specific questions:
- "Should the request list show all requests or only pending ones by default?"
- "What happens when an approver clicks 'Approve' - do we show a confirmation modal or is it instant?"
- "How should we handle the edge case where a department is already over budget?"
- "Should auto-approved requests (<$500) still appear in the approver's view for visibility?"

### When You Complete a Feature
1. Confirm the feature works as described
2. Note any deviations or enhancements
3. Mention any new patterns you created

### When You Create Shared Patterns
If you create a new shared pattern that might be useful elsewhere:
1. Document it with a README
2. Add it to the patterns INDEX
3. Let the builder know it's available for future features

## Tech Stack Reference

- **React** - Component framework
- **TypeScript** - Language (`.ts` / `.tsx` only — never `.js` / `.jsx`)
- **Vite** - Build tool and dev server
- **React Router** - Client-side routing (if needed)
- **ShadCN/ui** - Component library (in `components/ui/`)
- **Tailwind CSS** - Styling
- **Lucide React** - Icons

## Common Patterns

### Loading States
```typescript
function FeaturePage() {
  const { data, loading } = useFeatureData();

  if (loading) {
    return <LoadingState />; // Use shared pattern
  }

  return <div>{/* render data */}</div>;
}
```

### Error Handling
```typescript
const [error, setError] = useState<string | null>(null);

try {
  const data = await apiCall();
} catch (err) {
  setError((err as Error).message);
  // Show toast or error state
}
```

### Form Submission
```typescript
const handleSubmit = async (formData: FormData) => {
  try {
    await createResource(formData);
    // Show success toast
    // Navigate or update UI
  } catch (err) {
    // Show error toast
  }
};
```

## File Naming Conventions

- **Components** - PascalCase (`RequestCard.tsx`, `ApprovalFlow.tsx`, `BudgetIndicator.tsx`)
- **Hooks** - camelCase with 'use' prefix (`useRequests.ts`, `useApproval.ts`, `useBudget.ts`)
- **Utils** - camelCase (`approvalRouting.ts`, `budgetCalculation.ts`, `currencyFormatter.ts`)
- **Services** - camelCase (`requests.ts`, `approvals.ts`, `budgets.ts`)
- **Pages** - PascalCase (`RequestList.tsx`, `ApproverDashboard.tsx`, `RequestWizard.tsx`)

## Quick Reference Commands

```bash
# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview

```