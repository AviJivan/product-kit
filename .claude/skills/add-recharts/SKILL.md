---
name: add-recharts
description: Installs the recharts library for this project's scaffold. Use this skill whenever the user wants to add recharts, install recharts, use recharts for charts/graphs/data visualization, or when a requirement calls for Recharts. Always trigger this before writing any recharts import or component code. Trigger even if the user just says "add recharts" or "I need charts".
---

# Add Recharts

Recharts is the charting library used in this project. The code always lives in `2_code/` — that is the only correct install location for this scaffold.

## Install

Run this exact command in the `2_code` directory:

```bash
npm install recharts
```

## After Installing

Confirm success by checking that `recharts` appears in `2_code/package.json` under `dependencies`. Then let the user know it's ready to use.

## Usage Note

No additional setup is needed. Import directly in components:

```tsx
import { LineChart, Line, XAxis, YAxis, Tooltip, ResponsiveContainer } from 'recharts';
```
