---
name: add-shadcn
description: Installs shadcn UI components using the strict registry-first workflow. Use this skill whenever the user or a requirement asks to add, install, or use a UI component — including when reading specs or concepts that call for a specific UI component. Always trigger this before installing any shadcn component, even if the component name seems obvious.
---

# add-shadcn

Install shadcn components using the official registry as the single source of truth. This prevents mismatches between what's requested and what actually exists in the registry.

## The workflow (always follow in order)

### Step 1: Search the registry

Run this first — every time, without exception:

```bash
npx shadcn@latest search @shadcn --limit 300
```

This returns the full list of available components, blocks, and examples with their exact `addCommandArgument` values. Cache this output mentally for the rest of the conversation — you don't need to re-run it unless the user starts a new session.

### Step 2: Match the request to the registry

Find the component the user or spec is asking for in the results. Match against the `name` field. The `type` field tells you what kind of item it is:

- `registry:ui` — installable UI components (what you'll use most)
- `registry:block` — full page/layout blocks (e.g. `sidebar-07`, `dashboard-01`)
- `registry:example` — usage examples, not usually installed directly
- `registry:hook` — standalone hooks (e.g. `use-mobile`)

### Step 3a: If the component exists — install it

Use the **exact** `addCommandArgument` value from the search results. Never guess or shorten it.

```bash
npx shadcn@latest add @shadcn/<name> --yes
```

Example: if the user asks for a sidebar, the result shows `"addCommandArgument": "@shadcn/sidebar"`, so run:

```bash
npx shadcn@latest add @shadcn/sidebar --yes
```

After installing, tell the user:
- Which files were created (from the command output)
- Any required wiring steps mentioned in the output (e.g. wrapping with a provider)

### Step 3b: If the component does NOT exist — stop and inform

Do not build a custom component. Instead:

1. Tell the Builder clearly: "There is no official `[name]` component in the shadcn registry."
2. Look at the registry results and suggest the closest available alternatives by name and description.
3. Ask the Builder which direction they want to go before writing any code.

**Why this matters:** Rolling a custom component silently means the Builder ends up with something non-standard that's harder to maintain, may not match the design system, and diverges from what they actually asked for. Better to surface the gap early.

## Run from the right directory

Always run shadcn commands from `2_code/` (where `package.json` and `components.json` live):

```bash
cd /path/to/repo/2_code && npx shadcn@latest add @shadcn/<name> --yes
```

