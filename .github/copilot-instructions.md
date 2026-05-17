# GoalOS — Copilot Persistent Instructions

## Project
GoalOS: A premium Goal Operating System for enterprises.
Stack: Next.js 15 App Router, TypeScript, Tailwind CSS, shadcn/ui, 
Framer Motion, TanStack Query, Prisma, PostgreSQL, Clerk auth.
Full spec is in prd.md at root.

## Frontend Design Principles (CRITICAL — follow for every UI file)

This project must produce distinctive, production-grade frontend 
interfaces that avoid generic "AI slop" aesthetics.

### Aesthetic Direction: Linear × Stripe Dashboard
- Dark-first UI. Background: #0A0A0F. Surface: #111118. Elevated: #1A1A24
- Accent: Indigo #6366F1 with glow effects rgba(99,102,241,0.15)
- Typography: Use "Geist" or "DM Sans" — NEVER Inter, Roboto, or Arial
- Motion: Framer Motion for all state transitions. Staggered reveals on mount.
  One well-orchestrated page load beats scattered micro-interactions.
- Spacing: 8px base unit. Generous negative space in headers.
- Borders: Subtle, dark. --border-default: #2A2A3D
- Cards: No harsh borders. Use background elevation + subtle shadow instead.

### What Makes This UNFORGETTABLE for judges
- Progress rings animate from 0 on dashboard load
- Command palette (⌘K) feels instant and snappy
- Heatmap grid has smooth color transitions
- Approval queue has satisfying optimistic UI (card slides out on approve)
- Empty states have personality — not just "No data found"

### Rules Copilot Must Follow
1. Every component uses CSS variables from prd.md Section 8 — no hardcoded colors
2. Every interactive element has a hover state with transition-all duration-150
3. Loading states use Skeleton components (shadcn), never spinners on full page
4. Error states are inline, never alert() or console.log
5. All forms use React Hook Form + Zod — never uncontrolled inputs
6. All DB access goes through Prisma — never raw SQL
7. All API responses follow: { success: boolean, data?: T, error?: string }
8. TypeScript strict mode — no `any`, no `@ts-ignore`
9. Never create files outside the structure in prd.md Section 3
10. Server Components by default. Add "use client" only when needed for interactivity.

## Component Patterns
- Buttons: Use shadcn Button with custom variant styles matching design system
- Tables: shadcn Table with sticky headers, row hover highlight #1A1A24
- Badges: Pill shape, color-coded per status (see prd.md Section 8)
- Modals: shadcn Dialog with Framer Motion AnimatePresence for enter/exit
- Toasts: Sonner — always bottom-right, dark theme

## File Naming Conventions
- Components: PascalCase.tsx (GoalCard.tsx, ApprovalQueue.tsx)
- Hooks: camelCase with use prefix (useGoals.ts, useCurrentUser.ts)
- Server actions: camelCase with action suffix (createGoal.ts, approveGoal.ts)
- API routes: route.ts inside folder named by resource