# GoalOS — Agent Instructions (Full Context)

> Copilot: Read this entire file before every response.
> This file contains both the coding rules AND the full product spec.

---

## SECTION 1 — WHO YOU ARE

You are building GoalOS: a premium Goal Operating System for enterprises.
This is for AtomQuest Hackathon 1.0.
The full PRD is also available in prd.md — reference it with #file:prd.md 
when you need the complete database schema, API routes, or user flows.

---

## SECTION 2 — STACK (NEVER DEVIATE)

- Framework: Next.js 15, App Router, Server Components by default
- Language: TypeScript strict mode — no `any`, no `@ts-ignore`
- Styling: Tailwind CSS + shadcn/ui components
- Animation: Framer Motion 11
- Data fetching: TanStack Query v5 + Server Actions
- Forms: React Hook Form + Zod validation
- Database: Prisma 5 + PostgreSQL (Neon)
- Auth: Clerk
- Cache: Upstash Redis
- Toasts: Sonner
- Icons: Lucide React

---

## SECTION 3 — FOLDER STRUCTURE (NEVER CREATE FILES OUTSIDE THIS)

goalos/
├── apps/web/
│   ├── app/(auth)/          ← sign-in, sign-up, sso-callback
│   ├── app/(app)/           ← all protected pages
│   │   ├── dashboard/
│   │   ├── goals/
│   │   ├── approvals/
│   │   ├── team/
│   │   ├── checkins/
│   │   ├── impact-map/
│   │   ├── analytics/
│   │   └── admin/
│   ├── app/api/             ← all API route handlers
│   ├── components/          ← app-specific components
│   ├── hooks/               ← custom React hooks
│   └── lib/                 ← utilities, server actions
├── packages/database/prisma/ ← schema.prisma + migrations + seed
├── packages/ui/             ← shared components
├── packages/types/          ← shared TypeScript types
└── packages/analytics/      ← scoring + risk detection logic

---

## SECTION 4 — DESIGN SYSTEM (APPLY TO EVERY UI FILE)

### Colors (use CSS variables — never hardcode hex in components)
```css
--bg-base:        #0A0A0F
--bg-surface:     #111118
--bg-elevated:    #1A1A24
--bg-overlay:     #22222F
--border-subtle:  #1E1E2E
--border-default: #2A2A3D
--accent-primary: #6366F1
--accent-hover:   #4F46E5
--accent-glow:    rgba(99,102,241,0.15)
--text-primary:   #F0F0FA
--text-secondary: #A0A0B8
--text-muted:     #606078
--success:        #22C55E
--warning:        #F59E0B
--danger:         #EF4444
```

### Typography
- Font: "Geist" or "DM Sans" — NEVER Inter, Roboto, Arial, or system fonts
- Scale: xs=12px sm=14px base=16px lg=18px xl=20px 2xl=24px 3xl=30px

### Motion Rules
- Page enter: opacity 0→1, y 8→0, duration 0.2s easeOut
- Card hover: scale 1→1.01, shadow adds glow, duration 0.15s
- Dashboard numbers: count up from 0 on mount using Framer Motion useSpring
- Progress rings: animate from 0 to value on mount
- Approval card: slides out (x: -100%, opacity 0) when approved
- All modals: AnimatePresence with scale 0.95→1, opacity 0→1

### Component Rules
- Cards: bg-elevated, no harsh borders, subtle shadow, rounded-xl
- Badges: pill shape, color-coded by status
- Tables: sticky headers, row hover bg-elevated, sm text
- Buttons: shadcn Button, custom variants per design system
- Modals: shadcn Dialog + Framer Motion AnimatePresence
- Skeletons: on every loading state — never full-page spinners
- Empty states: personality copy, not just "No data"
- Toasts: Sonner, bottom-right, dark theme

---

## SECTION 5 — CODING RULES (MANDATORY)

1. CSS variables only — never hardcoded colors in components
2. Every interactive element: `transition-all duration-150` minimum
3. Loading states: Skeleton (shadcn) — never spinners on page level
4. Errors: inline, never alert() or console.log to user
5. Forms: React Hook Form + Zod — never uncontrolled inputs
6. DB access: Prisma only — never raw SQL strings
7. API shape: always `{ success: boolean, data?: T, error?: string }`
8. TypeScript: strict, no `any`, no `@ts-ignore`
9. Auth: use Clerk `currentUser()` server-side, `useUser()` client-side
10. Server Components by default — `"use client"` only for interactivity
11. Never expose DB models directly in API responses — use mapped types
12. All mutations are Server Actions unless called from client event handler
13. Zod schemas live in `lib/validations/` — reused across form + API
14. Error boundaries on every route segment (`error.tsx`)
15. `loading.tsx` on every route segment for automatic Suspense

---

## SECTION 6 — KEY BUSINESS RULES (FROM BRD)

Goal Validation (enforce in Zod + DB):
- Max 8 goals per employee per cycle
- Min weightage per goal: 10%
- Total weightage across all goals must equal exactly 100%
- Goals are locked after manager approval — no edits without admin unlock
- Shared goals: recipient can only change weightage, not title or target

Progress Score Formulas:
- NUMERIC_MIN / PERCENTAGE_MIN: Achievement ÷ Target (higher = better)
- NUMERIC_MAX / PERCENTAGE_MAX: Target ÷ Achievement (lower = better)
- ZERO: If actual = 0 → 100%, else 0%
- TIMELINE: Based on completion date vs deadline

Risk Score (0–100, computed server-side):
- Weightage > 30% with zero achievement: +30
- 2+ consecutive NOT_STARTED quarters: +25
- Latest quarter progress score < 0.2: +25
- Check-in overdue > 14 days: +20

Approval Flow:
DRAFT → SUBMITTED → (APPROVED → LOCKED) or RETURNED → DRAFT

Check-in Windows:
- Q1: July | Q2: October | Q3: January | Q4/Annual: March-April

---

## SECTION 7 — DIFFERENTIATOR FEATURES (BUILD THESE TO WIN)

D1: Goal Dependency Graph — D3.js force simulation, full page /impact-map
D2: Command Palette — cmdk, ⌘K global, search goals + people + actions
D3: Smart Risk Detection — riskScore field on Goal, orange badge in UI
D4: Performance Heatmap — SVG grid, employees × quarters, red→green scale
D5: Batch Approval Queue — kanban queue, inline edit, optimistic UI
D6: Timeline Intelligence — SVG Gantt strip on goal detail page
D7: Animated Dashboard — progress rings + count-up numbers on load

---

## SECTION 8 — EXECUTION ORDER

Always build in this order. Never skip ahead.
1. Monorepo setup + folder structure
2. Design system (globals.css, fonts, CSS variables)
3. App shell (sidebar + topbar layout)
4. Database schema (Prisma) + seed data
5. Auth (Clerk middleware + getCurrentUser utility)
6. Employee module (goals CRUD + achievement updates)
7. Manager module (approval queue + check-ins)
8. Admin module (cycle mgmt + audit logs + reports)
9. Differentiator features (D2 first, then D7, D4, D5, D1)
10. Polish (skeletons, empty states, error boundaries, loading.tsx)