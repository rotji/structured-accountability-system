Perfect. Below is **pure project structure only**, grouped into **Basic → Medium → Complex**, with `// comments` explaining important or non-obvious files.

No code. No theory. This is **real scaffolding** you can create on disk.

---

# 📁 FRONTEND REPO

**Stack:** Vite + React + TypeScript
**Path:** `/frontend`

---

## 🔹 BASIC STRUCTURE (MVP v0.1)

```
frontend/
├─ public/
│  └─ index.html                 // Vite entry HTML
│
├─ src/
│  ├─ main.tsx                   // App bootstrap
│  ├─ App.tsx                    // Root component
│
│  ├─ pages/
│  │  ├─ Login.tsx               // Auth entry
│  │  ├─ Dashboard.tsx           // List of decisions
│  │  └─ NewDecision.tsx         // Create decision case
│
│  ├─ components/
│  │  ├─ DecisionForm.tsx        // Core structured decision input
│  │  ├─ CriteriaList.tsx        // Criteria input section
│  │  └─ EvidenceUpload.tsx      // File upload UI
│
│  ├─ services/
│  │  └─ api.ts                  // Axios / fetch wrapper
│
│  ├─ types/
│  │  └─ decision.ts             // Decision schema types (mirrors backend)
│
│  └─ styles/
│     └─ global.css              // Minimal global styles
│
├─ tsconfig.json
├─ vite.config.ts
└─ package.json
```

👉 At this stage, frontend only **creates and views decisions**.

---

## 🔹 MEDIUM STRUCTURE (Audit-ready UI)

```
frontend/
├─ src/
│  ├─ pages/
│  │  ├─ DecisionDetail.tsx      // View full decision + justification
│  │  ├─ ReviewDecision.tsx      // Reviewer / auditor view
│
│  ├─ components/
│  │  ├─ DecisionSummary.tsx     // Auto-generated explanation UI
│  │  ├─ EvidenceViewer.tsx      // Read-only evidence display
│  │  ├─ ComparisonPanel.tsx     // Shows similar past decisions
│
│  ├─ hooks/
│  │  └─ useDecision.ts          // Decision fetch / submit logic
│
│  ├─ context/
│  │  └─ AuthContext.tsx         // Role-based UI control
│
│  └─ utils/
│     └─ formatters.ts           // Dates, labels, report formatting
```

👉 Now the UI **supports review and accountability**, not just input.

---

## 🔹 COMPLEX STRUCTURE (Enterprise-ready)

```
frontend/
├─ src/
│  ├─ pages/
│  │  ├─ AuditLog.tsx            // Immutable decision history
│  │  ├─ Templates.tsx           // Criteria templates management
│
│  ├─ components/
│  │  ├─ RoleGuard.tsx           // UI access control by role
│  │  ├─ ExportReport.tsx        // PDF / JSON export trigger
│
│  ├─ types/
│  │  └─ audit.ts                // Audit & log types
│
│  └─ config/
│     └─ env.ts                  // Environment variables
```

---

# 📁 BACKEND REPO

**Stack:** Node.js + Express + TypeScript
**Path:** `/backend`

---

## 🔹 BASIC STRUCTURE (System of Record)

```
backend/
├─ src/
│  ├─ server.ts                 // App entry point
│  ├─ app.ts                    // Express app setup
│
│  ├─ routes/
│  │  ├─ auth.routes.ts         // Login / JWT
│  │  └─ decision.routes.ts     // Create & list decisions
│
│  ├─ controllers/
│  │  ├─ auth.controller.ts
│  │  └─ decision.controller.ts
│
│  ├─ models/
│  │  ├─ User.ts                // Users & roles
│  │  └─ Decision.ts            // Core decision document
│
│  ├─ services/
│  │  └─ decision.service.ts    // Business logic (no HTTP here)
│
│  ├─ middlewares/
│  │  └─ auth.middleware.ts     // JWT verification
│
│  ├─ config/
│  │  └─ db.ts                  // MongoDB connection
│
│  └─ utils/
│     └─ logger.ts              // Central logging
│
├─ tsconfig.json
├─ package.json
└─ .env
```

👉 This is a **minimal but real backend**.

---

## 🔹 MEDIUM STRUCTURE (Accountability enforced)

```
backend/
├─ src/
│  ├─ routes/
│  │  ├─ review.routes.ts       // Review / approve decisions
│  │  └─ audit.routes.ts        // Read-only audit access
│
│  ├─ models/
│  │  ├─ Evidence.ts            // Evidence metadata only
│  │  ├─ Criteria.ts            // Structured criteria
│  │  └─ AuditLog.ts            // Append-only log
│
│  ├─ services/
│  │  ├─ audit.service.ts       // Immutable logging logic
│  │  ├─ comparison.service.ts // Compare similar decisions
│
│  ├─ middlewares/
│  │  └─ role.middleware.ts     // Enforces who can do what
│
│  └─ utils/
│     └─ hash.ts                // Hash decisions for integrity
```

👉 This is where **bias becomes visible** through structure.

---

## 🔹 COMPLEX STRUCTURE (Governance-grade)

```
backend/
├─ src/
│  ├─ routes/
│  │  ├─ template.routes.ts     // Criteria templates
│  │  └─ export.routes.ts       // PDF / JSON exports
│
│  ├─ models/
│  │  └─ DecisionVersion.ts     // Versioned decisions
│
│  ├─ services/
│  │  ├─ report.service.ts      // Justification generation
│  │  ├─ policy.service.ts      // Policy enforcement rules
│
│  ├─ jobs/
│  │  └─ integrityCheck.job.ts  // Background consistency checks
│
│  └─ integrations/
│     └─ webhooks.ts            // External system hooks
```

---

# 🗄 DATABASE (MongoDB – Logical Collections)

```
users
decisions
decision_versions
criteria
evidence
audit_logs
templates
```

// `audit_logs` is **append-only**
// `decision_versions` prevents silent edits
// `templates` enables reuse across institutions

---

# 🔁 FRONTEND ↔ BACKEND CONTRACT

* REST API (JSON)
* Shared schema enforced via TypeScript types
* Backend is **source of truth**
* Frontend is **input + visualization**

---

## WHAT THIS GIVES YOU

* You can start **basic** and ship fast
* You can grow without refactoring
* You can plug in Python later (analytics only)
* You can serve small → medium → large institutions

---

## NEXT STEP (ONLY ONE)

If you want, next we can **zoom into BASIC ONLY** and do one of:

1️⃣ Define **Decision Schema v1** (fields only)
2️⃣ Define **API endpoints v1**
3️⃣ Define **database models v1**

Say the number — we move immediately.

Perfect. Below is **all three**, done **cleanly, concretely, and software-ready** — **no code**, only **fields, shapes, and responsibilities**.

Think of this as the **constitution of the platform**.
Everything you build later must obey this.

---

# 1️⃣ DECISION SCHEMA v1 (FIELDS ONLY)

This is the **core object** of the entire system.
Every UI form, API, database model revolves around this.

---

## 🔹 `DecisionCase` (Core)

```
DecisionCase
├─ id                          // Unique identifier
├─ title                       // Short human-readable title
├─ description                 // What decision is being made
├─ decisionType                // "approve_reject" (v1 only)
├─ status                      // draft | submitted | decided | locked
├─ outcome                     // approve | reject | null (until decided)

├─ createdBy                   // User ID (decision owner)
├─ createdAt                   // Timestamp
├─ decidedAt                   // Timestamp (nullable)

├─ authorityLevel              // Who has the right to decide
├─ organizationId              // Institution owning the decision

├─ criteria[]                  // Array of DecisionCriteria
├─ evidence[]                  // Array of Evidence references

├─ justification               // Structured justification output
├─ comparisonSummary           // Summary of deviations from past cases

├─ version                     // Integer (starts at 1)
├─ locked                      // Boolean (true = immutable)
```

// This object **must be defensible in court or audit**

---

## 🔹 `DecisionCriteria`

```
DecisionCriteria
├─ id
├─ label                       // e.g. "Eligibility", "Risk", "Compliance"
├─ description                 // What this criterion evaluates
├─ required                    // true | false
├─ weight                      // Optional (v1 can be null)
├─ assessment                  // Human input (text / select)
├─ satisfied                   // true | false | null
```

// Criteria force **explicit reasoning**, not gut feeling

---

## 🔹 `Evidence`

```
Evidence
├─ id
├─ type                        // document | image | link | note
├─ title
├─ description
├─ fileUrl                     // Or reference ID
├─ uploadedBy                  // User ID
├─ uploadedAt
```

// Evidence supports decisions — **no evidence, weak defense**

---

## 🔹 `Justification` (Generated, not free text)

```
Justification
├─ summary                     // Human-readable explanation
├─ criteriaBreakdown[]         // How each criterion affected outcome
├─ evidenceReferenced[]        // Evidence IDs used
├─ deviationsExplained         // Why outcome differs from similar cases
├─ generatedAt
```

// This is the **output institutions care about**

---

# 2️⃣ API ENDPOINTS v1 (NO CODE, CONTRACT ONLY)

REST, JSON, stateless.

---

## 🔐 AUTH

```
POST   /auth/login
POST   /auth/logout
GET    /auth/me
```

---

## 🧾 DECISIONS

```
POST   /decisions
// Create new decision (status = draft)

GET    /decisions
// List decisions user has access to

GET    /decisions/:id
// Full decision detail (read-only if locked)

PUT    /decisions/:id
// Update draft decision only

POST   /decisions/:id/submit
// Locks criteria & evidence, ready for decision

POST   /decisions/:id/decide
// Sets outcome (approve/reject) + generates justification

POST   /decisions/:id/lock
// Permanently locks decision (immutable)
```

---

## 📎 EVIDENCE

```
POST   /decisions/:id/evidence
GET    /decisions/:id/evidence
```

---

## 🔍 COMPARISON & AUDIT (READ-ONLY)

```
GET    /decisions/:id/compare
// Returns similar past decisions + differences

GET    /decisions/:id/audit
// Returns full audit log
```

---

## 📤 EXPORT

```
GET    /decisions/:id/export/pdf
GET    /decisions/:id/export/json
```

---

# 3️⃣ DATABASE MODELS v1 (LOGICAL, NOT CODE)

MongoDB collections (document-based fits evolving schemas).

---

## 🗄 `users`

```
User
├─ _id
├─ name
├─ email
├─ role                    // decision_maker | reviewer | auditor | admin
├─ organizationId
├─ createdAt
```

---

## 🗄 `decisions`

```
Decision
├─ _id
├─ title
├─ description
├─ decisionType
├─ status
├─ outcome

├─ createdBy
├─ organizationId
├─ authorityLevel

├─ criteria[]              // Embedded or referenced
├─ evidence[]              // References to evidence collection

├─ justification
├─ comparisonSummary

├─ version
├─ locked

├─ createdAt
├─ decidedAt
```

---

## 🗄 `evidence`

```
Evidence
├─ _id
├─ decisionId
├─ type
├─ title
├─ description
├─ fileUrl
├─ uploadedBy
├─ uploadedAt
```

---

## 🗄 `audit_logs` (APPEND-ONLY — VERY IMPORTANT)

```
AuditLog
├─ _id
├─ decisionId
├─ action                  // created | updated | submitted | decided | locked
├─ performedBy             // User ID
├─ timestamp
├─ previousHash
├─ currentHash
```

// This is what makes the system **credible**

---

## 🗄 `decision_versions` (OPTIONAL v1, REQUIRED v2)

```
DecisionVersion
├─ _id
├─ decisionId
├─ versionNumber
├─ snapshot                // Full decision snapshot
├─ createdAt
```

---

# WHAT YOU HAVE NOW (IMPORTANT)

You now have:

* A **clear problem-solution mapping**
* A **platform-level schema**
* A **stable API contract**
* A **database that enforces accountability**
* A system that **does not depend on ideology**

This is **not common knowledge**.
This is **infrastructure**.

---

# NEXT STEP (CHOOSE ONE — REAL BUILD)

We are now officially out of theory.

Choose what you want next:

1️⃣ Generate **frontend screen map** (page → component → schema mapping)
2️⃣ Generate **backend request/response contracts** (example JSONs)
3️⃣ Generate **basic project TODO list** (week-by-week build plan)

Say the number.

Good. Below is **purely concrete**, implementation-ready material.
No theory, no fluff.

---

# 1️⃣ FRONTEND SCREEN MAP

**(Page → Components → Schema mapping)**

This shows **exactly** how UI maps to the decision schema you already approved.

---

## 🔹 AUTH FLOW

### 📄 `Login.tsx`

**Purpose:** Authenticate user

**Components**

* `LoginForm`

**Schema used**

* `User` (email, password only)

---

## 🔹 CORE DECISION FLOW

---

### 📄 `Dashboard.tsx`

**Purpose:** List decisions user can access

**Components**

* `DecisionList`
* `DecisionCard`

**Schema fields displayed**

* `DecisionCase.id`
* `DecisionCase.title`
* `DecisionCase.status`
* `DecisionCase.outcome`
* `DecisionCase.createdAt`
* `DecisionCase.createdBy`

---

### 📄 `NewDecision.tsx`

**Purpose:** Create a new decision (draft)

**Components**

* `DecisionForm`
* `CriteriaList`
* `EvidenceUpload`

**Schema fields written**

* `DecisionCase.title`
* `DecisionCase.description`
* `DecisionCase.decisionType`
* `DecisionCase.criteria[]`
* `DecisionCase.evidence[]`

**Schema state**

* `status = draft`
* `outcome = null`

---

### 📄 `DecisionDetail.tsx`

**Purpose:** View full decision (read-only or editable if draft)

**Components**

* `DecisionSummary`
* `CriteriaList` (read-only if locked)
* `EvidenceViewer`
* `DecisionMeta`

**Schema fields read**

* Entire `DecisionCase`
* `criteria[]`
* `evidence[]`
* `justification`
* `comparisonSummary`

---

### 📄 `ReviewDecision.tsx`

**Purpose:** Reviewer / decision-maker decides outcome

**Components**

* `DecisionSummary`
* `CriteriaAssessment`
* `ComparisonPanel`
* `DecisionOutcomeSelector`

**Schema fields written**

* `DecisionCase.outcome`
* `DecisionCase.decidedAt`
* `Justification`

---

### 📄 `AuditLog.tsx`

**Purpose:** Immutable history

**Components**

* `AuditTimeline`

**Schema fields read**

* `AuditLog.action`
* `AuditLog.timestamp`
* `AuditLog.performedBy`
* `AuditLog.currentHash`

---

### 📄 `Templates.tsx` (medium+)

**Purpose:** Manage reusable criteria templates

**Components**

* `TemplateList`
* `TemplateEditor`

**Schema fields**

* `DecisionCriteria` (template form)

---

## 🔁 FRONTEND → BACKEND MAPPING (SUMMARY)

| UI Action       | API Call                       | Schema                  |
| --------------- | ------------------------------ | ----------------------- |
| Create decision | `POST /decisions`              | `DecisionCase`          |
| Add evidence    | `POST /decisions/:id/evidence` | `Evidence`              |
| Submit decision | `POST /decisions/:id/submit`   | status change           |
| Decide outcome  | `POST /decisions/:id/decide`   | outcome + justification |
| View audit      | `GET /decisions/:id/audit`     | `AuditLog[]`            |

---

# 2️⃣ BACKEND REQUEST / RESPONSE CONTRACTS

**(Example JSONs – exactly what frontend sends & receives)**

---

## 🔐 AUTH

### `POST /auth/login`

**Request**

```json
{
  "email": "user@org.com",
  "password": "********"
}
```

**Response**

```json
{
  "token": "jwt_token_here",
  "user": {
    "id": "u123",
    "name": "Decision Officer",
    "role": "decision_maker",
    "organizationId": "org001"
  }
}
```

---

## 🧾 CREATE DECISION

### `POST /decisions`

**Request**

```json
{
  "title": "Grant Application #2024-17",
  "description": "Approval decision for NGO funding request",
  "decisionType": "approve_reject"
}
```

**Response**

```json
{
  "id": "dec_001",
  "status": "draft",
  "createdAt": "2025-01-10T12:00:00Z"
}
```

---

## 🧠 ADD CRITERIA (via update)

### `PUT /decisions/:id`

**Request**

```json
{
  "criteria": [
    {
      "label": "Eligibility",
      "description": "Meets minimum requirements",
      "required": true,
      "assessment": "Applicant meets all listed requirements",
      "satisfied": true
    },
    {
      "label": "Risk",
      "required": false,
      "assessment": "Moderate operational risk",
      "satisfied": true
    }
  ]
}
```

**Response**

```json
{
  "status": "draft",
  "version": 2
}
```

---

## 📎 ADD EVIDENCE

### `POST /decisions/:id/evidence`

**Request**

```json
{
  "type": "document",
  "title": "Financial Statement",
  "description": "Audited 2023 accounts",
  "fileUrl": "https://storage/documents/fin_2023.pdf"
}
```

**Response**

```json
{
  "evidenceId": "ev_009",
  "uploadedAt": "2025-01-10T12:20:00Z"
}
```

---

## 📤 SUBMIT FOR DECISION

### `POST /decisions/:id/submit`

**Response**

```json
{
  "status": "submitted",
  "submittedAt": "2025-01-10T12:30:00Z"
}
```

---

## ✅ DECIDE OUTCOME

### `POST /decisions/:id/decide`

**Request**

```json
{
  "outcome": "approve"
}
```

**Response**

```json
{
  "outcome": "approve",
  "decidedAt": "2025-01-10T13:00:00Z",
  "justification": {
    "summary": "The application met all mandatory criteria and demonstrated acceptable risk.",
    "criteriaBreakdown": [
      {
        "criterion": "Eligibility",
        "impact": "Satisfied"
      },
      {
        "criterion": "Risk",
        "impact": "Acceptable"
      }
    ],
    "evidenceReferenced": ["ev_009"],
    "deviationsExplained": "No deviations from similar past approvals",
    "generatedAt": "2025-01-10T13:00:01Z"
  }
}
```

---

## 🔍 COMPARE DECISIONS

### `GET /decisions/:id/compare`

**Response**

```json
{
  "similarDecisions": [
    {
      "decisionId": "dec_881",
      "outcome": "approve",
      "difference": "Lower risk score"
    }
  ]
}
```

---

## 🧾 AUDIT LOG

### `GET /decisions/:id/audit`

**Response**

```json
[
  {
    "action": "created",
    "performedBy": "u123",
    "timestamp": "2025-01-10T12:00:00Z",
    "currentHash": "a8f3..."
  },
  {
    "action": "decided",
    "performedBy": "u123",
    "timestamp": "2025-01-10T13:00:00Z",
    "currentHash": "f91c..."
  }
]
```

---

# WHAT THIS GIVES YOU (IMPORTANT)

You now have:

* Clear UI → schema mapping
* Clear API contracts
* Zero ambiguity between frontend & backend
* A platform that **cannot silently hide bias**

This is **build-ready**.

---

## NEXT STEP (EXECUTION MODE)

Choose **one**:

1️⃣ Generate **basic frontend TODO (component by component)**
2️⃣ Generate **basic backend TODO (route by route)**
3️⃣ Generate **first MVP milestone plan (week 1–4)**

Say the number — we move immediately.
