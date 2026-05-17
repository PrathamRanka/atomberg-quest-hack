# GoalOS — Product Requirements Document
### AtomQuest Hackathon 1.0 · Goal Setting & Tracking Portal
> **Version:** 1.0 · **Status:** Ready for Engineering · **Audience:** GitHub Copilot / Cursor Agent

---

## Table of Contents

1. [Product Vision & Philosophy](#1-product-vision--philosophy)
2. [Standout Differentiators](#2-standout-differentiators)
3. [Monorepo Architecture](#3-monorepo-architecture)
4. [Tech Stack](#4-tech-stack)
5. [Full Database Schema](#5-full-database-schema)
6. [Full User Flows](#6-full-user-flows)
7. [Complete API Architecture](#7-complete-api-architecture)
8. [UI/UX Design System](#8-uiux-design-system)
9. [Pages & Routing](#9-pages--routing)
10. [Deployment Architecture](#10-deployment-architecture)
11. [Hackathon Prioritization](#11-hackathon-prioritization)
12. [Copilot / Cursor Execution Plan](#12-copilot--cursor-execution-plan)

---

## 1. Product Vision & Philosophy

### Tagline
**"Your organization's goals, finally alive."**

### What We Are Building
Not an HR portal. Not a CRUD form with a table. We are building **GoalOS** — a **Goal Operating System** for modern enterprises. Think of it as the intersection of:

- **Linear** (keyboard-first, snappy, developer-loved UX)
- **Stripe Dashboard** (data-dense, trustworthy, enterprise-grade)
- **Notion** (structured yet flexible, beautiful empty states)

GoalOS transforms goal management from a once-a-year compliance exercise into a living, breathing system where every employee sees exactly how their work moves the organization forward.

### Core Problem (From BRD)
Organizations using spreadsheets and email for goal tracking suffer from:
- Zero real-time visibility for managers
- No connection between individual goals and org strategy
- Appraisal time chaos — data pieced together manually
- No accountability or audit trail post goal-lock

### Our Answer
A premium web application with:
- **Instant, real-time goal progress visibility** across the entire org
- **Goal dependency graph** — see how goals cascade from org → department → individual
- **Smart risk detection** — automatic flags for at-risk goals before they fail
- **Command palette** — power-user navigation for managers handling large teams
- **Performance heatmaps** — visual org-wide achievement landscape
- **Timeline intelligence** — predictive completion based on current velocity

---

## 2. Standout Differentiators

### Selected Feature Set (Feasible in 24–48hr Hackathon)

> Chosen for maximum demo impact with realistic build time.

---

### D1 — Goal Dependency Graph (KILLER FEATURE)
**What:** An interactive force-directed graph (D3.js) showing how goals connect across the org. Org KPI → Department goal → Individual goal. Click a node to inspect. Zoom, pan, highlight paths.

**Why it wins:** No other team will have this. Judges will spend 60 seconds at this screen.

**Implementation:** `D3.js` force simulation. Nodes = goals, edges = dependency relationships. Color-coded by health status. Rendered in a full-page "Impact Map" view.

---

### D2 — Command Palette (⌘K / Ctrl+K)
**What:** Global command palette powered by `cmdk`. Search goals, jump to any employee, trigger approvals, navigate pages — all from keyboard.

**Why it wins:** Feels like Linear/Vercel. Immediately signals "premium product" to any technical judge.

**Implementation:** `cmdk` library. Commands populated from React Query cache. Fuzzy search over goals, employees, departments. Keyboard shortcut registered globally.

---

### D3 — Smart Risk Detection (AI-ADJACENT, NOT A CHATBOT)
**What:** Rule-based + heuristic engine that flags goals at risk. Criteria:
- Q1 completion < 20% of annual target
- 2 consecutive quarters of "Not Started"
- Goal weightage > 30% with zero achievement
- Check-in overdue by > 14 days

**Why it wins:** Proactive intelligence, not reactive reporting. Managers see risk before it becomes a miss.

**Implementation:** Server-side computed field on goal aggregation query. Risk score (0–100) stored in DB. Dashboard shows "At Risk" badge, risk breakdown panel.

---

### D4 — Performance Heatmap
**What:** An org-wide grid heatmap (like GitHub contribution graph) showing achievement percentages by employee × quarter. Color intensity = performance level.

**Why it wins:** Instantly communicates org health at a glance. Screenshot-worthy for the demo.

**Implementation:** Custom SVG heatmap component in React. Data from analytics aggregation API. Color scale: red (0–40%) → amber (40–70%) → green (70–100%).

---

### D5 — Manager Productivity Workflow (Batch Approvals)
**What:** Manager can view ALL pending goal submissions in a kanban-like queue. Inline edit, approve-all, or return-with-comment in bulk. Never navigate away from the queue.

**Why it wins:** Solves a real pain point. Evaluators are managers — they feel this immediately.

**Implementation:** Optimistic UI updates with React Query mutations. Inline editable cells with `contentEditable` + Framer Motion transitions.

---

### D6 — Timeline Intelligence Strip
**What:** A horizontal Gantt-style timeline on each goal showing: planned trajectory vs actual trajectory. If actual is lagging, a predictive "estimated completion" date is shown.

**Why it wins:** Transforms boring number fields into a visual story of progress. Memorable.

**Implementation:** Custom SVG timeline component. Linear interpolation for prediction. Rendered on Goal Detail page.

---

### D7 — Animated Achievement Dashboard
**What:** Employee dashboard with animated circular progress rings (like Apple Fitness), live-counting numbers on load, and a "Goal Health Score" prominently displayed.

**Why it wins:** First impression on demo. Judges see this before anything else.

**Implementation:** Framer Motion + `react-circular-progressbar`. Numbers count up on mount using `useSpring` from Framer Motion.

---

## 3. Monorepo Architecture

```
goalos/
├── apps/
│   ├── web/                          # Next.js 15 frontend (primary app)
│   │   ├── app/                      # App Router
│   │   │   ├── (auth)/               # Auth pages group
│   │   │   ├── (app)/                # Protected app pages group
│   │   │   │   ├── dashboard/
│   │   │   │   ├── goals/
│   │   │   │   ├── team/
│   │   │   │   ├── approvals/
│   │   │   │   ├── analytics/
│   │   │   │   ├── impact-map/
│   │   │   │   └── admin/
│   │   │   └── api/                  # Next.js API routes
│   │   ├── components/               # App-specific components
│   │   ├── hooks/                    # Custom React hooks
│   │   ├── lib/                      # App utilities
│   │   └── public/
│   │
│   └── (optional) worker/            # Background job worker (can be Next.js route handler)
│
├── packages/
│   ├── ui/                           # Shared shadcn/ui component library
│   │   ├── components/
│   │   ├── hooks/
│   │   └── index.ts
│   │
│   ├── database/                     # Prisma schema + client
│   │   ├── prisma/
│   │   │   ├── schema.prisma
│   │   │   ├── migrations/
│   │   │   └── seed.ts
│   │   └── index.ts
│   │
│   ├── types/                        # Shared TypeScript types
│   │   └── index.ts
│   │
│   ├── config/                       # Shared config (eslint, tailwind, tsconfig)
│   │   ├── eslint/
│   │   ├── tailwind/
│   │   └── typescript/
│   │
│   ├── analytics/                    # Analytics helpers & aggregation logic
│   │   └── index.ts
│   │
│   └── ai/                          # Risk detection engine & smart features
│       └── index.ts
│
├── .env.example
├── package.json                      # Root package.json (pnpm workspaces)
├── pnpm-workspace.yaml
├── turbo.json                        # Turborepo config
└── README.md
```

### Root `pnpm-workspace.yaml`
```yaml
packages:
  - "apps/*"
  - "packages/*"
```

### Root `turbo.json`
```json
{
  "$schema": "https://turbo.build/schema.json",
  "tasks": {
    "build": { "dependsOn": ["^build"], "outputs": [".next/**", "dist/**"] },
    "dev": { "cache": false, "persistent": true },
    "lint": {},
    "type-check": {}
  }
}
```

---

## 4. Tech Stack

### Frontend — `apps/web`
| Concern | Technology | Version |
|---|---|---|
| Framework | Next.js App Router | 15.x |
| Language | TypeScript | 5.x |
| Styling | Tailwind CSS | 3.x |
| Component Library | shadcn/ui | latest |
| Animation | Framer Motion | 11.x |
| Data Fetching | TanStack Query v5 + Server Actions | latest |
| Forms | React Hook Form + Zod | latest |
| Charts | Recharts + custom D3 | latest |
| Graph Viz | D3.js (force simulation) | 7.x |
| Command Palette | cmdk | latest |
| Date Handling | date-fns | latest |
| Icons | Lucide React | latest |
| Notifications | Sonner (toast) | latest |

### Backend — Next.js API Routes (`apps/web/app/api`)
| Concern | Technology |
|---|---|
| Runtime | Node.js 20 (Vercel Edge where possible) |
| ORM | Prisma 5.x |
| Validation | Zod |
| Auth | Clerk (fastest for hackathon) or Auth.js v5 |
| Caching | Redis via Upstash (serverless) |
| Background jobs | Vercel Cron Jobs (built-in) |
| Email | Resend |

### Database
| Concern | Technology |
|---|---|
| Primary DB | PostgreSQL (Neon — serverless, free tier generous) |
| ORM | Prisma |
| Migrations | Prisma Migrate |
| Cache | Upstash Redis |

### Auth
**Recommended: Clerk** — fastest setup, beautiful UI out of box, handles sessions, JWTs, organizations. Auth.js if open-source is required.

### Deployment
| Concern | Platform |
|---|---|
| Frontend + API | Vercel |
| Database | Neon (PostgreSQL) |
| Redis | Upstash |
| Monitoring | Sentry |
| CI/CD | GitHub Actions → Vercel |

---

## 5. Full Database Schema

> File: `packages/database/prisma/schema.prisma`

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

// ─── ENUMS ────────────────────────────────────────────────────────────────────

enum UserRole {
  EMPLOYEE
  MANAGER
  ADMIN
}

enum GoalStatus {
  DRAFT
  SUBMITTED
  APPROVED
  RETURNED
  LOCKED
}

enum ProgressStatus {
  NOT_STARTED
  ON_TRACK
  AT_RISK
  COMPLETED
  MISSED
}

enum UoMType {
  NUMERIC_MIN     // Higher is better (e.g. Sales Revenue)
  NUMERIC_MAX     // Lower is better (e.g. TAT, Cost)
  TIMELINE        // Date-based completion
  ZERO            // Zero = success (e.g. Safety incidents)
  PERCENTAGE_MIN
  PERCENTAGE_MAX
}

enum CheckinQuarter {
  Q1
  Q2
  Q3
  Q4_ANNUAL
}

enum AuditAction {
  GOAL_CREATED
  GOAL_SUBMITTED
  GOAL_APPROVED
  GOAL_RETURNED
  GOAL_LOCKED
  GOAL_UNLOCKED
  GOAL_EDITED
  ACHIEVEMENT_UPDATED
  CHECKIN_SUBMITTED
  APPROVAL_EDITED
  SHARED_GOAL_PUSHED
  USER_ROLE_CHANGED
  CYCLE_CREATED
  CYCLE_UPDATED
}

enum CyclePhase {
  GOAL_SETTING
  Q1_CHECKIN
  Q2_CHECKIN
  Q3_CHECKIN
  Q4_ANNUAL
  CLOSED
}

enum DependencyType {
  ALIGNED_TO     // Individual goal supports parent goal
  CONTRIBUTES_TO // Partial contribution
  SHARED         // Shared KPI from manager/admin
}

// ─── CORE ENTITIES ────────────────────────────────────────────────────────────

model User {
  id              String    @id @default(cuid())
  clerkId         String    @unique  // Clerk external user ID
  email           String    @unique
  name            String
  avatarUrl       String?
  role            UserRole  @default(EMPLOYEE)
  departmentId    String?
  managerId       String?   // Self-referential: who is this user's L1 manager
  azureAdId       String?   // For Microsoft Entra SSO
  isActive        Boolean   @default(true)
  createdAt       DateTime  @default(now())
  updatedAt       DateTime  @updatedAt

  department      Department?       @relation(fields: [departmentId], references: [id])
  manager         User?             @relation("ReportsTo", fields: [managerId], references: [id])
  directReports   User[]            @relation("ReportsTo")
  goals           Goal[]            @relation("GoalOwner")
  sharedGoals     SharedGoalLink[]
  checkIns        CheckIn[]
  approvals       Approval[]        @relation("ApproverUser")
  comments        Comment[]
  auditLogs       AuditLog[]
  notifications   Notification[]

  @@index([departmentId])
  @@index([managerId])
  @@index([role])
}

model Department {
  id          String   @id @default(cuid())
  name        String
  code        String   @unique
  parentId    String?
  headUserId  String?
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt

  parent      Department?  @relation("DeptHierarchy", fields: [parentId], references: [id])
  children    Department[] @relation("DeptHierarchy")
  users       User[]
  goals       Goal[]

  @@index([parentId])
}

model GoalCycle {
  id              String      @id @default(cuid())
  name            String      // e.g. "FY 2025–26"
  fiscalYear      Int
  currentPhase    CyclePhase  @default(GOAL_SETTING)
  goalSettingOpen DateTime
  goalSettingClose DateTime
  q1Open          DateTime
  q1Close         DateTime
  q2Open          DateTime
  q2Close         DateTime
  q3Open          DateTime
  q3Close         DateTime
  q4Open          DateTime
  q4Close         DateTime
  isActive        Boolean     @default(false)
  createdAt       DateTime    @default(now())
  updatedAt       DateTime    @updatedAt

  goals           Goal[]
}

model ThrustArea {
  id          String   @id @default(cuid())
  name        String   // e.g. "Revenue Growth", "Customer Experience", "Operational Excellence"
  description String?
  color       String?  // Hex for UI color coding
  isActive    Boolean  @default(true)
  cycleId     String?
  createdAt   DateTime @default(now())

  goals       Goal[]
}

// ─── GOALS ────────────────────────────────────────────────────────────────────

model Goal {
  id              String        @id @default(cuid())
  title           String
  description     String?
  thrustAreaId    String
  ownerId         String
  departmentId    String?
  cycleId         String
  uomType         UoMType
  targetValue     Float?        // Numeric/Percentage target
  targetDate      DateTime?     // For TIMELINE type
  weightage       Float         // 10–100, sum across owner's goals = 100
  status          GoalStatus    @default(DRAFT)
  isShared        Boolean       @default(false)
  isLocked        Boolean       @default(false)
  riskScore       Int           @default(0) // 0–100, computed
  riskFlags       Json?         // Array of risk reasons
  createdAt       DateTime      @default(now())
  updatedAt       DateTime      @updatedAt
  submittedAt     DateTime?
  approvedAt      DateTime?
  lockedAt        DateTime?

  owner           User          @relation("GoalOwner", fields: [ownerId], references: [id])
  thrustArea      ThrustArea    @relation(fields: [thrustAreaId], references: [id])
  department      Department?   @relation(fields: [departmentId], references: [id])
  cycle           GoalCycle     @relation(fields: [cycleId], references: [id])
  sharedLinks     SharedGoalLink[]
  achievements    Achievement[]
  checkIns        CheckIn[]     @relation("GoalCheckIns")
  approval        Approval?
  comments        Comment[]
  auditLogs       AuditLog[]
  dependenciesFrom GoalDependency[] @relation("DependencyFrom")
  dependenciesTo   GoalDependency[] @relation("DependencyTo")

  @@index([ownerId])
  @@index([cycleId])
  @@index([thrustAreaId])
  @@index([departmentId])
  @@index([status])
}

model SharedGoalLink {
  id              String   @id @default(cuid())
  goalId          String
  recipientId     String
  customWeightage Float    // Only field recipient can change
  isActive        Boolean  @default(true)
  createdAt       DateTime @default(now())

  goal            Goal     @relation(fields: [goalId], references: [id], onDelete: Cascade)
  recipient       User     @relation(fields: [recipientId], references: [id])

  @@unique([goalId, recipientId])
}

model GoalDependency {
  id              String         @id @default(cuid())
  fromGoalId      String         // Child goal
  toGoalId        String         // Parent goal it depends on / contributes to
  dependencyType  DependencyType @default(ALIGNED_TO)
  weight          Float?         // Contribution weight (0–1)
  createdAt       DateTime       @default(now())

  fromGoal        Goal           @relation("DependencyFrom", fields: [fromGoalId], references: [id])
  toGoal          Goal           @relation("DependencyTo", fields: [toGoalId], references: [id])

  @@unique([fromGoalId, toGoalId])
}

// ─── ACHIEVEMENTS & CHECK-INS ─────────────────────────────────────────────────

model Achievement {
  id              String         @id @default(cuid())
  goalId          String
  quarter         CheckinQuarter
  actualValue     Float?
  completionDate  DateTime?      // For TIMELINE type
  progressStatus  ProgressStatus @default(NOT_STARTED)
  progressScore   Float?         // System-computed: 0–1 (stored for history)
  notes           String?
  createdAt       DateTime       @default(now())
  updatedAt       DateTime       @updatedAt

  goal            Goal           @relation(fields: [goalId], references: [id], onDelete: Cascade)

  @@unique([goalId, quarter])
  @@index([goalId])
}

model CheckIn {
  id              String         @id @default(cuid())
  goalId          String
  managerId       String
  quarter         CheckinQuarter
  managerComment  String
  rating          Int?           // Optional 1–5 manager rating
  submittedAt     DateTime       @default(now())
  updatedAt       DateTime       @updatedAt

  goal            Goal           @relation("GoalCheckIns", fields: [goalId], references: [id], onDelete: Cascade)
  manager         User           @relation(fields: [managerId], references: [id])

  @@unique([goalId, quarter])
  @@index([managerId])
}

// ─── APPROVALS ────────────────────────────────────────────────────────────────

model Approval {
  id              String    @id @default(cuid())
  goalId          String    @unique
  approverId      String
  status          GoalStatus @default(SUBMITTED)
  returnReason    String?
  inlineEdits     Json?     // Snapshot of edits made by manager during approval
  reviewedAt      DateTime?
  createdAt       DateTime  @default(now())
  updatedAt       DateTime  @updatedAt

  goal            Goal      @relation(fields: [goalId], references: [id], onDelete: Cascade)
  approver        User      @relation("ApproverUser", fields: [approverId], references: [id])
}

// ─── COMMENTS ─────────────────────────────────────────────────────────────────

model Comment {
  id          String   @id @default(cuid())
  goalId      String
  authorId    String
  content     String
  parentId    String?  // For threaded replies
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
  deletedAt   DateTime?

  goal        Goal     @relation(fields: [goalId], references: [id], onDelete: Cascade)
  author      User     @relation(fields: [authorId], references: [id])
  parent      Comment? @relation("CommentReplies", fields: [parentId], references: [id])
  replies     Comment[] @relation("CommentReplies")

  @@index([goalId])
  @@index([authorId])
}

// ─── AUDIT LOGS ───────────────────────────────────────────────────────────────

model AuditLog {
  id          String      @id @default(cuid())
  goalId      String?
  userId      String
  action      AuditAction
  entityType  String      // "goal", "achievement", "checkin", "user"
  entityId    String
  before      Json?       // Snapshot before change
  after       Json?       // Snapshot after change
  ipAddress   String?
  userAgent   String?
  createdAt   DateTime    @default(now())

  goal        Goal?       @relation(fields: [goalId], references: [id])
  user        User        @relation(fields: [userId], references: [id])

  @@index([goalId])
  @@index([userId])
  @@index([createdAt])
  @@index([action])
}

// ─── NOTIFICATIONS ────────────────────────────────────────────────────────────

model Notification {
  id          String   @id @default(cuid())
  userId      String
  title       String
  body        String
  type        String   // "approval_needed", "goal_returned", "checkin_reminder", "at_risk"
  entityType  String?
  entityId    String?
  isRead      Boolean  @default(false)
  actionUrl   String?
  createdAt   DateTime @default(now())

  user        User     @relation(fields: [userId], references: [id])

  @@index([userId, isRead])
  @@index([createdAt])
}

// ─── ANALYTICS (MATERIALIZED / COMPUTED) ─────────────────────────────────────

model AnalyticsSnapshot {
  id              String         @id @default(cuid())
  cycleId         String
  quarter         CheckinQuarter
  userId          String?
  departmentId    String?
  avgProgressScore Float
  goalsCompleted  Int
  goalsAtRisk     Int
  goalsOnTrack    Int
  goalsNotStarted Int
  checkInCompletion Float        // 0–1
  snapshotDate    DateTime       @default(now())

  @@index([cycleId, quarter])
  @@index([userId])
  @@index([departmentId])
}

model EscalationLog {
  id              String   @id @default(cuid())
  userId          String
  escalationType  String   // "goal_not_submitted", "approval_pending", "checkin_overdue"
  escalationLevel Int      @default(1) // 1=employee, 2=manager, 3=HR
  resolvedAt      DateTime?
  createdAt       DateTime @default(now())

  @@index([userId])
}
```

---

## 6. Full User Flows

### 6.1 Employee Flow

```
LOGIN
  └─► Dashboard (Goal Health Score + Progress Rings + Risk Alerts)
        ├─► [Cycle Open] Create New Goal
        │     ├─► Select Thrust Area
        │     ├─► Enter Title, Description
        │     ├─► Select UoM Type
        │     ├─► Set Target Value / Target Date
        │     ├─► Set Weightage (validate: min 10%, total must = 100% across all goals)
        │     ├─► Validate max 8 goals
        │     ├─► Save as Draft OR Submit for Approval
        │     └─► [On Submit] → Notification to Manager
        │
        ├─► View My Goals (list/card view, status badges)
        │     ├─► [DRAFT] Edit goal → Submit
        │     ├─► [RETURNED] View return reason → Edit → Resubmit
        │     └─► [APPROVED/LOCKED] View-only + Timeline strip
        │
        ├─► [Quarter Open] Update Achievement
        │     ├─► Select Quarter
        │     ├─► Enter Actual Value / Completion Date
        │     ├─► Select Progress Status
        │     ├─► View computed progress score
        │     └─► Save Update
        │
        ├─► Notifications Panel (bell icon)
        └─► Profile Settings
```

### 6.2 Manager Flow

```
LOGIN
  └─► Manager Dashboard
        ├─► Team Overview (Performance Heatmap + At-Risk flags)
        │
        ├─► Approval Queue (Batch Approval Workflow — D5)
        │     ├─► See all pending submissions (kanban queue)
        │     ├─► [Per goal] Inline edit targets/weightage
        │     ├─► Add reviewer notes
        │     ├─► Approve → Goal locked for employee
        │     ├─► Return → Enter reason → Employee notified
        │     └─► Bulk Approve All (with confirmation)
        │
        ├─► Team Goals View
        │     ├─► Filter by employee / thrust area / status
        │     ├─► Drill into individual goal detail + timeline strip
        │     └─► View achievement history per goal
        │
        ├─► Quarterly Check-In Module
        │     ├─► See employees with pending check-ins (sorted by overdue)
        │     ├─► Open check-in for employee
        │     │     ├─► View Planned vs Actual for each goal
        │     │     ├─► Progress bars + computed scores
        │     │     └─► Add structured check-in comment per goal
        │     └─► Submit check-in → confirmation
        │
        ├─► Impact Map (Goal Dependency Graph — D1)
        │     └─► Visual graph: my goals → team goals → department KPIs
        │
        └─► Command Palette (⌘K) → navigate anywhere instantly
```

### 6.3 Admin Flow

```
LOGIN
  └─► Admin Control Center
        ├─► Org Overview
        │     ├─► Completion Dashboard (who has/hasn't submitted/checked-in)
        │     ├─► Performance Heatmap (org-wide — D4)
        │     └─► Analytics Module (QoQ trends, distributions)
        │
        ├─► Cycle Management
        │     ├─► Create / Edit Goal Cycles
        │     ├─► Set phase dates (Goal Setting, Q1-Q4)
        │     ├─► Activate/deactivate cycle
        │     └─► Force-close phases
        │
        ├─► Thrust Area Management
        │     ├─► Create / edit / archive thrust areas
        │     └─► Assign colors
        │
        ├─► Shared Goals
        │     ├─► Create dept-level KPI goal
        │     ├─► Push to multiple employees
        │     └─► Manage shared goal links
        │
        ├─► Goal Unlock (Exception Handling)
        │     ├─► Search for locked goal
        │     ├─► Unlock for employee edit
        │     └─► Audit entry auto-created
        │
        ├─► User Management
        │     ├─► View all users, roles, departments
        │     ├─► Change roles
        │     └─► Sync org hierarchy
        │
        ├─► Audit Log Explorer
        │     ├─► Filter by user / action / date range
        │     └─► Export to CSV
        │
        └─► Reports
              ├─► Achievement Report (CSV/Excel export)
              ├─► Check-in Completion Report
              └─► Escalation Log
```

---

## 7. Complete API Architecture

> All routes under `apps/web/app/api/`. Using Next.js Route Handlers.
> Auth middleware validates session on all protected routes.
> All responses follow: `{ success: boolean, data?: T, error?: string, meta?: PaginationMeta }`

### Auth
```
POST   /api/auth/[...clerk]     → Clerk webhook handler
GET    /api/auth/me             → Current user + role
POST   /api/auth/switch-role    → Dev-only role switcher (DEMO USE)
```

### Users & Org
```
GET    /api/users               → List users (admin only, paginated)
GET    /api/users/:id           → Get user profile
PATCH  /api/users/:id           → Update user (role, department, manager)
GET    /api/users/me/reports    → Direct reports of current manager
GET    /api/departments         → List all departments + hierarchy
POST   /api/departments         → Create department (admin)
```

### Goal Cycles
```
GET    /api/cycles              → List all cycles
GET    /api/cycles/active       → Get active cycle + current phase
POST   /api/cycles              → Create cycle (admin)
PATCH  /api/cycles/:id          → Update cycle dates / phase (admin)
POST   /api/cycles/:id/activate → Set as active cycle (admin)
```

### Thrust Areas
```
GET    /api/thrust-areas        → List active thrust areas
POST   /api/thrust-areas        → Create (admin)
PATCH  /api/thrust-areas/:id    → Update (admin)
DELETE /api/thrust-areas/:id    → Archive (admin)
```

### Goals
```
GET    /api/goals               → List goals (filtered by role: own / team / dept / all)
POST   /api/goals               → Create goal (employee)
GET    /api/goals/:id           → Get goal detail + achievements + comments
PATCH  /api/goals/:id           → Update goal (draft only, or admin unlock)
DELETE /api/goals/:id           → Delete goal (draft only)

POST   /api/goals/:id/submit    → Submit goal for approval
POST   /api/goals/:id/unlock    → Admin unlock locked goal

GET    /api/goals/validate-weightage → Check if weightage sums to 100% for current user

POST   /api/goals/shared        → Admin/manager push shared goal to employees
PATCH  /api/goals/shared/:linkId → Recipient update their weightage only
```

### Approvals
```
GET    /api/approvals           → Manager's pending approval queue
GET    /api/approvals/:id       → Approval detail
POST   /api/approvals/:id/approve → Approve goal (with optional inline edits)
POST   /api/approvals/:id/return  → Return goal with reason
POST   /api/approvals/bulk-approve → Bulk approve array of goal IDs
```

### Achievements
```
GET    /api/achievements?goalId=&quarter= → Get achievement for goal+quarter
POST   /api/achievements        → Create/upsert achievement entry
PATCH  /api/achievements/:id    → Update achievement

GET    /api/achievements/scores → Compute progress scores for current user (all goals × quarters)
```

### Check-Ins
```
GET    /api/checkins?teamMemberId=&quarter= → Manager: get pending check-ins
POST   /api/checkins            → Submit check-in comment (manager)
PATCH  /api/checkins/:id        → Update check-in
GET    /api/checkins/completion → Get check-in completion rates (admin)
```

### Analytics
```
GET    /api/analytics/overview         → Org-wide summary stats
GET    /api/analytics/heatmap          → Employee × quarter achievement matrix
GET    /api/analytics/department/:id   → Dept-level performance
GET    /api/analytics/qoq-trends       → Quarter-on-Quarter trend data
GET    /api/analytics/goal-distribution → By thrust area, UoM, status
GET    /api/analytics/manager-effectiveness → Check-in rates by manager
GET    /api/analytics/risk-flags       → Goals flagged as at-risk
```

### Dependency Graph
```
GET    /api/graph/nodes         → All goal nodes for current user's scope
GET    /api/graph/edges         → All dependency edges
POST   /api/graph/dependency    → Create dependency link
DELETE /api/graph/dependency/:id → Remove dependency
```

### Reports & Exports
```
GET    /api/reports/achievement → Achievement report (query params: cycle, dept, quarter)
GET    /api/reports/achievement/export → CSV/XLSX download
GET    /api/reports/completion  → Check-in completion report
GET    /api/reports/completion/export → CSV download
GET    /api/reports/escalations → Escalation log
```

### Audit Logs
```
GET    /api/audit?entityId=&userId=&action=&from=&to= → Query audit logs (admin)
GET    /api/audit/export        → Export as CSV
```

### Notifications
```
GET    /api/notifications       → Current user's notifications (paginated)
PATCH  /api/notifications/:id/read → Mark as read
POST   /api/notifications/mark-all-read → Bulk mark read
DELETE /api/notifications/:id   → Delete notification
```

---

## 8. UI/UX Design System

### Theme Choice: **Option A — Linear Dark (Primary) with Light Mode Toggle**

Premium dark-first UI. Feels alive. Perfect for demo in a conference room.

---

### Color Palette

```css
/* CSS Variables — globals.css */
:root {
  /* Background layers */
  --bg-base:       #0A0A0F;   /* Near black — primary canvas */
  --bg-surface:    #111118;   /* Card / panel backgrounds */
  --bg-elevated:   #1A1A24;   /* Elevated cards, modals */
  --bg-overlay:    #22222F;   /* Hover states, tooltips */

  /* Borders */
  --border-subtle: #1E1E2E;
  --border-default:#2A2A3D;
  --border-strong: #3D3D55;

  /* Brand / Accent */
  --accent-primary: #6366F1;  /* Indigo — primary actions */
  --accent-hover:   #4F46E5;
  --accent-glow:    rgba(99, 102, 241, 0.15);

  /* Text */
  --text-primary:  #F0F0FA;
  --text-secondary:#A0A0B8;
  --text-muted:    #6060780;
  --text-disabled: #40404A;

  /* Semantic */
  --success:       #22C55E;
  --warning:       #F59E0B;
  --danger:        #EF4444;
  --info:          #3B82F6;

  /* Status colors (goal status) */
  --status-draft:     #6060780;
  --status-submitted: #F59E0B;
  --status-approved:  #22C55E;
  --status-returned:  #EF4444;
  --status-locked:    #6366F1;

  /* Progress / Risk */
  --risk-low:     #22C55E;
  --risk-medium:  #F59E0B;
  --risk-high:    #EF4444;

  /* Thrust area colors (configurable, defaults) */
  --thrust-1: #6366F1;
  --thrust-2: #EC4899;
  --thrust-3: #14B8A6;
  --thrust-4: #F59E0B;
  --thrust-5: #8B5CF6;
}
```

### Typography

```css
/* Font Stack */
--font-sans: 'Inter Variable', system-ui, -apple-system, sans-serif;
--font-mono: 'JetBrains Mono', 'Fira Code', monospace;

/* Scale */
--text-xs:   0.75rem;    /* 12px — metadata, labels */
--text-sm:   0.875rem;   /* 14px — body, table cells */
--text-base: 1rem;       /* 16px — default */
--text-lg:   1.125rem;   /* 18px — section headers */
--text-xl:   1.25rem;    /* 20px — card titles */
--text-2xl:  1.5rem;     /* 24px — page titles */
--text-3xl:  1.875rem;   /* 30px — dashboard hero numbers */
--text-4xl:  2.25rem;    /* 36px — landing/onboarding */
```

### Spacing System
8px base unit. All spacing multiples of 4px.
```
4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80, 96, 128
```

### Border Radius
```css
--radius-sm:   4px;
--radius-md:   8px;
--radius-lg:   12px;
--radius-xl:   16px;
--radius-full: 9999px;
```

### Shadows (Subtle glow for dark theme)
```css
--shadow-sm:  0 1px 3px rgba(0,0,0,0.4);
--shadow-md:  0 4px 12px rgba(0,0,0,0.5);
--shadow-lg:  0 8px 32px rgba(0,0,0,0.6);
--shadow-glow: 0 0 20px rgba(99,102,241,0.2);  /* Accent glow */
```

### Key Components

#### GoalCard
```
┌─────────────────────────────────────────┐
│  [ThrustArea Badge] [Status Badge]      │
│  Goal Title                             │
│  Description excerpt                    │
│                                         │
│  [Progress Bar: ████████░░ 72%]         │
│  Target: 100 units · Actual: 72         │
│                                         │
│  Weightage: 25% · Q2 · At Risk ⚠        │
└─────────────────────────────────────────┘
```

#### Progress Ring (Dashboard hero)
- Large animated SVG circle
- Percentage in center, bold
- Color interpolated: red → amber → green
- Animates from 0 on page load (Framer Motion)

#### Command Palette
- `⌘K` trigger
- Dark overlay, frosted glass effect
- Search input at top
- Grouped results: Goals, People, Actions, Pages
- Keyboard navigation (↑↓ Enter)

#### Timeline Strip (Goal Detail)
- Horizontal bar spanning quarters
- Planned trajectory: dashed line
- Actual trajectory: solid line
- Current quarter highlighted
- Predicted end date shown if lagging

### Animations
```typescript
// Page transitions
const pageVariants = {
  initial: { opacity: 0, y: 8 },
  animate: { opacity: 1, y: 0, transition: { duration: 0.2, ease: "easeOut" } },
  exit:    { opacity: 0, y: -8, transition: { duration: 0.15 } }
}

// Card hover
const cardVariants = {
  rest:  { scale: 1, boxShadow: "var(--shadow-sm)" },
  hover: { scale: 1.01, boxShadow: "var(--shadow-glow)", transition: { duration: 0.15 } }
}

// Count-up numbers (dashboard stats)
// Use framer-motion useSpring or react-countup
```

### Layout
- **Left Sidebar:** 240px fixed, collapsible to 64px icon rail
- **Top Bar:** 56px — breadcrumbs + notifications + user avatar
- **Main Content:** fluid, max-width 1280px centered
- **Dashboard Grid:** 12-column CSS Grid

---

## 9. Pages & Routing

```
apps/web/app/
│
├── (auth)/
│   ├── sign-in/page.tsx          → /sign-in
│   ├── sign-up/page.tsx          → /sign-up (if applicable)
│   └── sso-callback/page.tsx     → /sso-callback (Clerk)
│
├── (app)/
│   ├── layout.tsx                → Shell: sidebar + topbar + command palette
│   │
│   ├── dashboard/
│   │   └── page.tsx              → /dashboard (role-adaptive)
│   │   ── EMPLOYEE: Progress rings, goal list, risk alerts, recent activity
│   │   ── MANAGER: Team heatmap, approval queue badge, check-in overview
│   │   ── ADMIN: Org completion rates, escalation summary, cycle status
│   │
│   ├── goals/
│   │   ├── page.tsx              → /goals (my goals list)
│   │   ├── new/page.tsx          → /goals/new (goal creation wizard)
│   │   └── [id]/
│   │       ├── page.tsx          → /goals/[id] (goal detail + timeline strip)
│   │       └── edit/page.tsx     → /goals/[id]/edit (edit draft goal)
│   │
│   ├── achievements/
│   │   └── page.tsx              → /achievements (log quarterly actuals)
│   │
│   ├── approvals/
│   │   ├── page.tsx              → /approvals (manager: batch queue)
│   │   └── [id]/page.tsx         → /approvals/[id] (single approval review)
│   │
│   ├── team/
│   │   ├── page.tsx              → /team (manager: all direct reports + goals)
│   │   └── [userId]/page.tsx     → /team/[userId] (employee goal detail for manager)
│   │
│   ├── checkins/
│   │   ├── page.tsx              → /checkins (manager: pending check-ins list)
│   │   └── [userId]/page.tsx     → /checkins/[userId] (submit check-in)
│   │
│   ├── impact-map/
│   │   └── page.tsx              → /impact-map (DIFFERENTIATOR: D3 dependency graph)
│   │
│   ├── analytics/
│   │   ├── page.tsx              → /analytics (org-wide analytics hub)
│   │   ├── heatmap/page.tsx      → /analytics/heatmap (performance heatmap)
│   │   └── trends/page.tsx       → /analytics/trends (QoQ trend charts)
│   │
│   ├── notifications/
│   │   └── page.tsx              → /notifications (all notifications list)
│   │
│   └── admin/
│       ├── page.tsx              → /admin (admin overview)
│       ├── cycles/
│       │   ├── page.tsx          → /admin/cycles
│       │   └── [id]/page.tsx     → /admin/cycles/[id]
│       ├── thrust-areas/
│       │   └── page.tsx          → /admin/thrust-areas
│       ├── users/
│       │   ├── page.tsx          → /admin/users
│       │   └── [id]/page.tsx     → /admin/users/[id]
│       ├── shared-goals/
│       │   └── page.tsx          → /admin/shared-goals
│       ├── audit/
│       │   └── page.tsx          → /admin/audit
│       └── reports/
│           └── page.tsx          → /admin/reports
│
├── layout.tsx                    → Root layout (fonts, theme)
├── not-found.tsx                 → 404 page
└── error.tsx                     → Global error boundary
```

### Route Protection Middleware
```typescript
// middleware.ts (Next.js)
// Clerk middleware protects all (app) routes
// Role-based guard in layout: redirect if insufficient permissions
// e.g. /admin → redirect to /dashboard if not ADMIN
// e.g. /approvals → redirect if not MANAGER or ADMIN
```

---

## 10. Deployment Architecture

### Infrastructure Overview
```
GitHub Repo
    │
    ├── Push to main → GitHub Actions CI
    │       ├── pnpm install + turbo build
    │       ├── prisma generate + type-check
    │       ├── ESLint + format check
    │       └── Deploy to Vercel (auto on pass)
    │
    ├── Vercel (Frontend + API Routes)
    │       ├── Edge Middleware (auth)
    │       ├── API Routes (Node.js runtime)
    │       └── Static assets + RSC
    │
    ├── Neon (PostgreSQL)
    │       ├── Main branch DB (production)
    │       └── Dev branch DB (preview deploys)
    │
    ├── Upstash Redis
    │       └── Caching layer (analytics, session data)
    │
    └── Clerk
            └── Auth provider (user management, JWTs)
```

### Environment Variables
```bash
# .env.example

# Database
DATABASE_URL="postgresql://..."
DIRECT_URL="postgresql://..."       # Neon direct connection (for migrations)

# Auth (Clerk)
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=""
CLERK_SECRET_KEY=""
NEXT_PUBLIC_CLERK_SIGN_IN_URL="/sign-in"
NEXT_PUBLIC_CLERK_SIGN_UP_URL="/sign-up"
NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL="/dashboard"

# Redis (Upstash)
UPSTASH_REDIS_REST_URL=""
UPSTASH_REDIS_REST_TOKEN=""

# Email (Resend)
RESEND_API_KEY=""
EMAIL_FROM="noreply@goalos.app"

# App
NEXT_PUBLIC_APP_URL="https://goalos.vercel.app"
NODE_ENV="production"

# Sentry
NEXT_PUBLIC_SENTRY_DSN=""
SENTRY_AUTH_TOKEN=""
```

### GitHub Actions CI/CD
```yaml
# .github/workflows/ci.yml
name: CI
on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v3
        with: { version: 9 }
      - uses: actions/setup-node@v4
        with: { node-version: 20, cache: pnpm }
      - run: pnpm install --frozen-lockfile
      - run: pnpm turbo type-check
      - run: pnpm turbo lint
      - run: pnpm turbo build
        env:
          DATABASE_URL: ${{ secrets.DATABASE_URL }}
          NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY: ${{ secrets.CLERK_PUB_KEY }}
```

### Database Setup Commands
```bash
# Initial setup
cd packages/database
pnpm prisma migrate dev --name init
pnpm prisma db seed

# Production migration
pnpm prisma migrate deploy

# Generate client after schema change
pnpm prisma generate
```

---

## 11. Hackathon Prioritization

### 🔴 MUST BUILD — Demo Breaks Without These

| Feature | Why Critical |
|---|---|
| Auth (Clerk) with 3 roles | Judges must demo all 3 user journeys |
| Goal creation form with all validations | Core BRD requirement, weightage rules |
| Manager approval workflow (single goal) | Core BRD, live demo moment |
| Achievement update (quarterly actuals) | Core BRD, phase 2 requirement |
| Employee dashboard with progress | First screen judges see |
| Goal list with status badges | Basic visibility |
| Cycle management (admin) | Must show admin capability |
| Audit logs basic view | BRD governance requirement |
| CSV export (achievement report) | Explicitly in BRD |
| Responsive layout + design system | Premium feel = judge impression |

### 🟡 GOOD TO HAVE — Build If Time Permits (Significant Points)

| Feature | Estimated Time | Impact |
|---|---|---|
| Command Palette (⌘K) | 2 hrs | Very high — memorable |
| Performance Heatmap (D4) | 3 hrs | High — visual wow |
| Batch Approval Queue (D5) | 2 hrs | High — practical diff |
| Timeline Intelligence Strip (D6) | 3 hrs | High — per-goal page |
| Animated progress rings (D7) | 1 hr | High — first impression |
| Smart Risk Detection (D3) | 2 hrs | High — enterprise feel |
| Notifications system (basic) | 2 hrs | Medium — polish |
| Check-in completion dashboard | 1 hr | Medium — BRD bonus |
| QoQ trend charts | 2 hrs | Medium — analytics |
| Shared goals functionality | 3 hrs | Medium — BRD requirement |

### 🟢 CAN MOCK — Show in UI, Fake the Data

| Feature | Mock Strategy |
|---|---|
| Goal Dependency Graph (D1) | Hardcode sample nodes/edges in seed data, render real D3 graph |
| Microsoft Entra SSO | Show "Login with Microsoft" button that falls back to Clerk; no real Azure config needed |
| Teams notification | Show a screenshot/mockup in the admin panel, describe in presentation |
| Email notifications | Wire up Resend for 1 real email (submission), mock the rest with toast notifications |
| Escalation module | Show escalation rules config UI; have 1 trigger working (overdue submission) |
| AI-powered suggestions | Hardcode "smart" suggestions based on UoM type selection |

---

## 12. Copilot / Cursor Execution Plan

> Execute steps in this order. Each step builds on the last. Do not skip steps.

---

### Step 1 — Monorepo Bootstrap (30 min)

```bash
# Commands to run:
mkdir goalos && cd goalos
pnpm init
pnpm add -D turbo typescript @types/node

# Create workspace structure
mkdir -p apps/web packages/{ui,database,types,config,analytics,ai}

# Initialize Next.js in apps/web
cd apps/web
pnpm create next-app . --typescript --tailwind --app --src-dir=no --import-alias="@/*"

# Root turbo.json, pnpm-workspace.yaml as per architecture section
```

**Copilot Prompt:**
> "Set up a pnpm + Turborepo monorepo with the structure defined in Section 3. Create root `turbo.json`, `pnpm-workspace.yaml`, and base `tsconfig.json` files. Add Next.js 15 to `apps/web` with TypeScript, Tailwind CSS, and App Router."

---

### Step 2 — Design System + Layout Shell (2 hrs)

1. Install shadcn/ui: `pnpm dlx shadcn@latest init`
2. Add components: `button`, `card`, `badge`, `dialog`, `dropdown-menu`, `input`, `select`, `textarea`, `table`, `tabs`, `tooltip`, `separator`, `skeleton`, `sheet`
3. Set up CSS variables from Section 8 in `globals.css`
4. Install Framer Motion, Lucide React, cmdk, Sonner
5. Build sidebar layout component (`components/layout/sidebar.tsx`)
6. Build top bar component (`components/layout/topbar.tsx`)
7. Build app shell layout (`app/(app)/layout.tsx`)
8. Add Inter Variable font via `next/font`

**Copilot Prompt:**
> "Using the design system in Section 8, create the app shell with a collapsible left sidebar (240px → 64px icon rail), 56px top bar with breadcrumbs and notification bell, and main content area. Use the CSS variables defined in the color palette. Use Framer Motion for sidebar collapse animation."

---

### Step 3 — Database + Auth (1.5 hrs)

1. Create Neon database, get `DATABASE_URL`
2. Create `packages/database/prisma/schema.prisma` from Section 5
3. Run `prisma migrate dev --name init`
4. Create `packages/database/prisma/seed.ts`:
   - 1 admin, 3 managers, 9 employees (3 per manager)
   - 2 departments, 5 thrust areas
   - 1 active goal cycle (current year)
   - Sample goals for each employee in various states
5. Set up Clerk, configure roles via `publicMetadata.role`
6. Add Clerk middleware to `middleware.ts`
7. Create `/api/auth/me` route returning user + role from DB

**Copilot Prompt:**
> "Implement the complete Prisma schema from Section 5. Create a seed file with realistic sample data: 1 admin, 3 managers (L1), 9 employees. Use Clerk for auth. Create a `getCurrentUser()` server utility that fetches the Clerk session and returns the matching DB user with role."

---

### Step 4 — Employee Module (3 hrs)

Build in this order:

**4a. Goal Creation Wizard**
- Multi-step form: Thrust Area → Goal Details → Targets → Weightage
- Zod schema matching all BRD validation rules
- Server Action: `createGoal()`
- Weightage real-time validation (remaining % shown)

**4b. My Goals List Page**
- Cards with status badges, progress bars
- Filter by status/thrust area
- Empty state with call to action

**4c. Goal Detail Page**
- Full goal info
- Timeline intelligence strip (SVG)
- Achievement history by quarter

**4d. Achievement Update Page**
- Quarter selector
- Actual value input
- Progress score computed client-side (shown before save)
- Server Action: `upsertAchievement()`

**Copilot Prompt:**
> "Build the complete employee module as described in Section 6.1 and the routing in Section 9. Use React Hook Form + Zod for all forms. Server Actions for mutations. TanStack Query for data fetching. Animated circular progress rings using Framer Motion on the dashboard. Enforce all BRD validations: max 8 goals, min 10% weightage, total must equal 100%."

---

### Step 5 — Manager Module (3 hrs)

**5a. Batch Approval Queue (D5)**
- Kanban-style queue of submitted goals
- Inline edit for target/weightage
- Approve / Return with reason
- Optimistic updates

**5b. Team Goals Overview**
- All direct reports' goals in one view
- Filter/sort/search

**5c. Check-In Module**
- Pending check-ins sorted by overdue
- Per-employee check-in form
- Planned vs Actual display per goal
- Comment submission

**5d. Manager Dashboard**
- Team completion rate
- At-risk count
- Performance heatmap preview (link to full)

**Copilot Prompt:**
> "Build the manager approval queue as a kanban-style interface where managers can see all submitted goals, inline-edit targets and weightages (contentEditable cells), approve or return with reasons. Use optimistic updates with TanStack Query. Build the check-in module with a Planned vs Actual comparison table for each team member."

---

### Step 6 — Admin Module (2 hrs)

**6a. Cycle Management**
- Create/edit cycles with date pickers
- Phase advancement controls

**6b. User & Org Management**
- User table with role change
- Department hierarchy viewer

**6c. Audit Log Explorer**
- Filterable table
- CSV export

**6d. Reports Page**
- Achievement report (server-rendered table + CSV export)
- Check-in completion matrix

**Copilot Prompt:**
> "Build the admin module from Section 6.3. Cycle management with date range pickers for each phase. Audit log with server-side filtering by action, user, and date range. Achievement report page that queries all employees' planned vs actual data and allows CSV export using `json2csv`."

---

### Step 7 — Differentiator Features (3 hrs)

**7a. Command Palette — 1 hr**
```
Install cmdk. Register ⌘K globally in (app)/layout.tsx.
Populate with: navigate to pages, search goals, search employees.
```

**7b. Animated Dashboard — 30 min**
```
Add Framer Motion count-up to stat numbers.
Add progress rings (react-circular-progressbar or custom SVG).
Add staggered card entrance animations.
```

**7c. Performance Heatmap — 1.5 hrs**
```
Custom SVG grid: rows = employees, cols = quarters.
Color scale: red → amber → green by progress score.
Tooltip on hover showing name + quarter + score.
Data from /api/analytics/heatmap endpoint.
```

**7d. Smart Risk Detection — built into API**
```
In /api/goals and /api/analytics/risk-flags:
Compute riskScore server-side.
Flag in UI: orange "At Risk" badge on GoalCard.
Risk breakdown panel on goal detail.
```

**Copilot Prompt:**
> "Implement the Command Palette using cmdk with keyboard shortcut ⌘K / Ctrl+K. Populate it with navigation actions and fuzzy search over goals and employees from TanStack Query cache. Then build the Performance Heatmap as a custom SVG grid component that visualizes employee achievement scores by quarter with a color scale from red to green."

---

### Step 8 — Impact Map / Dependency Graph (2 hrs — if time allows)

```typescript
// Install: d3
// Seed dependency data: org KPI → dept goals → individual goals

// Component: ImpactMapGraph
// - Fetch /api/graph/nodes + /api/graph/edges
// - D3 force simulation
// - SVG nodes: circles color-coded by status/thrust area
// - SVG edges: curved paths with arrow markers
// - onClick: open goal detail panel slide-in
// - Zoom/pan: d3.zoom()
```

**Copilot Prompt:**
> "Build an interactive force-directed graph using D3.js v7 that visualizes goal dependencies. Nodes represent goals (color = thrust area, size = weightage). Edges show dependency relationships. Implement zoom/pan with d3.zoom(). Clicking a node opens a slide-in panel showing goal details using shadcn Sheet component."

---

### Step 9 — Polish & Deployment (1.5 hrs)

1. Add loading skeletons to all data-heavy pages
2. Add error boundaries (`error.tsx` per route segment)
3. Add empty states with illustrations to all list pages
4. Verify all 3 user journeys end-to-end
5. `vercel deploy --prod`
6. Run `prisma migrate deploy` on production DB
7. Seed production with demo data
8. Set all env vars in Vercel dashboard
9. Test demo login for all 3 roles

**Final Checklist:**
- [ ] Employee can create goals, submit, see them locked after approval
- [ ] Manager can approve/return goals, submit check-ins
- [ ] Admin can manage cycle, view audit logs, export reports
- [ ] Command palette works (⌘K)
- [ ] Dashboard loads with animations
- [ ] Heatmap renders with demo data
- [ ] CSV export downloads successfully
- [ ] No console errors in production

---

## Appendix A — Seed Data Design

The seed should create a demo-ready environment:

```typescript
// packages/database/prisma/seed.ts outline

// Users:
// admin@goalos.demo (ADMIN)
// sarah.manager@goalos.demo (MANAGER, Engineering dept)
// raj.manager@goalos.demo (MANAGER, Sales dept)
// priya.manager@goalos.demo (MANAGER, Operations dept)
// emp1@goalos.demo through emp9@goalos.demo (EMPLOYEE, 3 per manager)

// Thrust Areas:
// "Revenue Growth" (indigo), "Customer Experience" (pink),
// "Operational Excellence" (teal), "Innovation" (purple), "People & Culture" (amber)

// Goal Cycle: FY 2025-26, currently in Q2 Check-in phase

// Goals per employee: 3–5 goals in various states
// Achievements: Q1 and Q2 logged for most employees
// Check-ins: Some done, some pending (to show manager's queue)
// Dependencies: Org-level KPI → dept goal → 2–3 individual goals (for graph)
```

---

## Appendix B — Computed Score Logic

```typescript
// packages/analytics/src/scoring.ts

export function computeProgressScore(
  uomType: UoMType,
  target: number | null,
  actual: number | null,
  targetDate: Date | null,
  completionDate: Date | null,
  deadline: Date | null
): number {
  if (target === null && uomType !== 'ZERO' && uomType !== 'TIMELINE') return 0;

  switch (uomType) {
    case 'NUMERIC_MIN':
    case 'PERCENTAGE_MIN':
      return Math.min(actual! / target!, 1); // cap at 1 (100%)

    case 'NUMERIC_MAX':
    case 'PERCENTAGE_MAX':
      if (actual === 0) return 1;
      return Math.min(target! / actual!, 1);

    case 'ZERO':
      return actual === 0 ? 1 : 0;

    case 'TIMELINE':
      if (!completionDate || !deadline || !targetDate) return 0;
      const totalDays = deadline.getTime() - targetDate.getTime();
      const daysEarly = deadline.getTime() - completionDate.getTime();
      return Math.min(Math.max(daysEarly / totalDays, 0), 1);

    default:
      return 0;
  }
}

export function computeRiskScore(goal: GoalWithAchievements): number {
  let score = 0;
  const achievements = goal.achievements;

  // Flag 1: High weight, zero achievement in any quarter
  if (goal.weightage > 30 && achievements.every(a => !a.actualValue)) score += 30;

  // Flag 2: Two consecutive NOT_STARTED quarters
  const statuses = achievements.map(a => a.progressStatus);
  if (statuses.filter(s => s === 'NOT_STARTED').length >= 2) score += 25;

  // Flag 3: Latest quarter progress score < 0.2
  const latest = achievements[achievements.length - 1];
  if (latest && (latest.progressScore ?? 0) < 0.2) score += 25;

  // Flag 4: Check-in overdue > 14 days
  if (goal.checkIns.length === 0 && isDuringCheckInWindow()) score += 20;

  return Math.min(score, 100);
}
```

---

*PRD Version 1.0 — GoalOS · AtomQuest Hackathon 1.0*
*Ready for GitHub Copilot / Cursor Agent execution.*