# 🚀 InvestorConnect (StartupMatch) — Enterprise AI Startup-Investor Matching Platform

[![React Version](https://img.shields.io/badge/React-18.3.1-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.6.3-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Express.js](https://img.shields.io/badge/Express.js-4.21.2-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![PostgreSQL / Neon](https://img.shields.io/badge/PostgreSQL-Neon_Serverless-336791?style=for-the-badge&logo=postgresql&logoColor=white)](https://neon.tech/)
[![Drizzle ORM](https://img.shields.io/badge/ORM-Drizzle_0.39-C5F74F?style=for-the-badge&logo=drizzle&logoColor=black)](https://orm.drizzle.team/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4.17-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Radix UI](https://img.shields.io/badge/UI_Primitives-Radix_UI-161618?style=for-the-badge&logo=radix-ui&logoColor=white)](https://www.radix-ui.com/)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

> An enterprise-grade B2B matchmaking platform connecting high-growth startups with accredited venture capital firms and angel investors. Features **Algorithmic 100-Point Credibility Scoring**, **Secure Multi-Document Verification**, and **Role-Based Access Control (RBAC)** built on a modern TypeScript, React, Express, and Neon Serverless PostgreSQL stack.

---

## 📋 Table of Contents

- [1. Executive Summary & Market Problem](#1-executive-summary--market-problem)
- [2. System Architecture Blueprint](#2-system-architecture-blueprint)
- [3. Algorithmic 100-Point Credibility Scoring Engine](#3-algorithmic-100-point-credibility-scoring-engine)
  - [3.1 Scoring Dimension Weights](#31-scoring-dimension-weights)
  - [3.2 Administrative Overrides & Audit Logging](#32-administrative-overrides--audit-logging)
- [4. Role-Based Access Control (RBAC) & User Workflows](#4-role-based-access-control-rbac--user-workflows)
  - [4.1 Startup Founders](#41-startup-founders)
  - [4.2 Accredited Investors](#42-accredited-investors)
  - [4.3 Platform Administrators](#43-platform-administrators)
- [5. Database Schema & Data Models (Drizzle ORM)](#5-database-schema--data-models-drizzle-orm)
- [6. Full REST API Specification & JSON Payloads](#6-full-rest-api-specification--json-payloads)
- [7. Enterprise Design System & UI Architecture](#7-enterprise-design-system--ui-architecture)
- [8. Directory & Codebase Structure](#8-directory--codebase-structure)
- [9. Installation, Configuration & Deployment](#9-installation-configuration--deployment)
  - [9.1 Environment Variables](#91-environment-variables)
  - [9.2 Step-by-Step Setup](#92-step-by-step-setup)
- [10. Author & License](#10-author--license)

---

## 1. Executive Summary & Market Problem

Early-stage venture capital deal-flow suffers from acute informational friction:
- **High Due-Diligence Overhead**: Investors spend dozens of hours manually verifying incorporation status, cap tables, MRR claims, and pitch deck metrics.
- **Unstructured Pitch Submissions**: Founders struggle to stand out in crowded email inboxes without standard due diligence packaging.
- **Fraud & Misrepresentation**: Unverified metrics and inflated vanity numbers degrade investor trust.

**InvestorConnect (StartupMatch)** solves this by introducing a structured verification and matchmaking protocol:
1. Founders upload core diligence assets (pitch decks, cap tables, incorporation certificates, financial models).
2. The platform's **Algorithmic Credibility Engine** cross-checks data completeness, maturity, traction, and consistency to assign a transparent score (0–100).
3. Investors filter vetted companies by sector, stage, and credibility rating, issuing high-intent connection requests directly to founders.
4. Admins audit uploaded documents in real-time, verifying authenticity and logging score overrides.

---

## 2. System Architecture Blueprint

```mermaid
flowchart TD
    subgraph Client["Frontend Client (React 18 + Vite)"]
        UI["Radix UI & Shadcn Components<br/>(New York Style Preset)"]
        Router["Wouter Client Router<br/>(Role-Based Route Guards)"]
        Query["TanStack React Query v5<br/>(Optimistic Updates & Server Cache)"]
        Forms["React Hook Form + Zod<br/>(Strict Client-Side Validation)"]
    end

    subgraph Server["Backend Server (Express.js + TypeScript)"]
        Auth["Passport.js / OIDC Auth Strategy<br/>(connect-pg-simple Sessions)"]
        RBAC["Role Middleware Guards<br/>(isAuthenticated, isStartup, isInvestor, isAdmin)"]
        Multer["Multer File Upload Middleware<br/>(Secure In-Memory Diligence Ingestion)"]
        Scorer["Algorithmic Credibility Engine<br/>(server/scoring.ts)"]
    end

    subgraph Persistence["Persistence & Database Layer"]
        Drizzle["Drizzle ORM Engine<br/>(drizzle-orm & drizzle-zod)"]
        Neon[("Neon Serverless PostgreSQL<br/>(Connection Pooling + WebSockets)")]
    end

    Client -->|REST API Calls & Session Cookies| Server
    Server --> Drizzle
    Drizzle --> Neon
```

---

## 3. Algorithmic 100-Point Credibility Scoring Engine

The engine (`server/scoring.ts`) produces an objective credibility score across **7 distinct dimensions** to evaluate startup legitimacy:

```text
┌──────────────────────────────────────────────────────────────────────────┐
│              CREDIBILITY SCORE COMPONENT ALLOCATION (100 PTS)            │
├────────────────────────────────┬──────────┬──────────────────────────────┤
│ Evaluation Dimension           │ Max Pts  │ Verification Criteria        │
├────────────────────────────────┼──────────┼──────────────────────────────┤
│ 1. Document Completeness       │ 25 Pts   │ Pitch deck, Cap table, Cert, │
│                                │          │ Financial projection model   │
│ 2. Pitch Deck Narrative        │ 20 Pts   │ TAM/SAM/SOM, Unit economics, │
│                                │          │ Go-to-market, Team pedigree  │
│ 3. Digital Presence & Web      │ 15 Pts   │ SSL Domain, Active LinkedIn, │
│                                │          │ Live product demo / SaaS URL │
│ 4. Verified Traction & Growth  │ 15 Pts   │ Reported ARR/MRR, MoM churn, │
│                                │          │ Active paying customer count │
│ 5. Operational Maturity        │ 10 Pts   │ Company incorporation age    │
│                                │          │ (0-1 yr: 4, 1-3: 7, 3+: 10)  │
│ 6. Cross-Data Consistency      │ 10 Pts   │ Matching financial claims    │
│                                │          │ against uploaded statements  │
│ 7. Entity & Identity Risk      │ 05 Pts   │ Corporate registry matching  │
│                                │          │ and founder identity KYC     │
└────────────────────────────────┴──────────┴──────────────────────────────┘
```

$$\text{Total Score} = \sum_{i=1}^{7} \text{Pillar}_i \quad \in [0, 100]$$

### 3.1 Scoring Dimension Weights
- **Tier 1 (Elite / Verified Vetting: $85 - 100$)**: Highlighted on Investor Discovery front-page with a gold verification badge.
- **Tier 2 (Qualified / Active Diligence: $65 - 84$)**: Standard listing in search results.
- **Tier 3 (Emerging / Incomplete Diligence: $< 65$)**: Founder prompted with a completion checklist to upload missing diligence files.

### 3.2 Administrative Overrides & Audit Logging
If an exceptional founder has proprietary IP not captured in standard forms, platform administrators can adjust scores via the admin console:
- Adjustments require mandatory explanation text (`override_reason`).
- All changes log the admin's identity and previous score, ensuring full governance auditability.

---

## 4. Role-Based Access Control (RBAC) & User Workflows

```mermaid
stateDiagram-v2
    [*] --> Unauthenticated

    Unauthenticated --> Startup : Register as Founder
    Unauthenticated --> Investor : Register as Investor
    Unauthenticated --> Admin : Admin Invite / Role

    state Startup {
        [*] --> CompleteProfile
        CompleteProfile --> UploadDocuments
        UploadDocuments --> AwaitScoring
        AwaitScoring --> ReviewIncomingPitches
    }

    state Investor {
        [*] --> BrowsePipeline
        BrowsePipeline --> FilterByStageAndScore
        FilterByStageAndScore --> InspectDiligence
        InspectDiligence --> SendConnectionRequest
    }

    state Admin {
        [*] --> AuditQueue
        AuditQueue --> ReviewUploadedDocuments
        ReviewUploadedDocuments --> ApproveOrFlag
        ApproveOrFlag --> OverrideScoreWithAuditLog
    }
```

### 4.1 Startup Founders
- **Profile Setup**: Company name, sector (FinTech, HealthTech, AI/ML, SaaS, Cleantech), stage (Pre-Seed, Seed, Series A), funding goal, and team size.
- **Diligence Room**: Upload pitch decks, cap tables, and balance sheets.
- **Score Analytics**: Interactive score card breaking down point deductions and recommendations to boost credibility.

### 4.2 Accredited Investors
- **Deal Discovery**: Filter startups by sector, minimum credibility tier, funding target, and location.
- **Diligence Inspection**: Review verified metrics, founder bios, and public pitch summaries.
- **Connection Pipeline**: Send private pitch requests with one-click status tracking (`pending`, `accepted`, `declined`).

### 4.3 Platform Administrators
- **Verification Queue**: Document review queue with preview and status toggles (`verified`, `rejected`, `pending`).
- **Audit Console**: Complete event log of all administrative actions and manual score adjustments.

---

## 5. Database Schema & Data Models (Drizzle ORM)

Configured with type safety via Drizzle ORM in `shared/schema.ts`:

```mermaid
erDiagram
    USERS ||--o{ STARTUPS : owns
    USERS ||--o{ CONNECTIONS : initiates
    STARTUPS ||--o{ FOUNDERS : employs
    STARTUPS ||--o{ DOCUMENTS : possesses
    STARTUPS ||--o{ SCORES : evaluated_by
    STARTUPS ||--o{ CONNECTIONS : targeted_by

    USERS {
        serial id PK
        string email UK
        string name
        enum user_type "startup | investor | admin"
        datetime created_at
    }

    STARTUPS {
        serial id PK
        integer user_id FK
        string company_name
        string industry
        string funding_stage
        integer funding_goal
        integer current_mrr
        integer team_size
        text description
        string website_url
        string location
    }

    DOCUMENTS {
        serial id PK
        integer startup_id FK
        string document_type "pitch_deck | cap_table | financials | cert"
        string file_name
        string file_url
        enum verification_status "pending | verified | rejected"
        datetime uploaded_at
    }

    SCORES {
        serial id PK
        integer startup_id FK
        integer total_score "0 to 100"
        jsonb breakdown "Detailed 7-pillar points"
        integer admin_override_score
        text override_reason
        datetime updated_at
    }

    CONNECTIONS {
        serial id PK
        integer investor_id FK
        integer startup_id FK
        enum status "pending | accepted | declined"
        text message
        datetime created_at
    }
```

---

## 6. Full REST API Specification & JSON Payloads

### 6.1 Authentication & User State
- **`GET /api/user`**: Retrieves authenticated user profile, session claims, and role.
- **`POST /api/logout`**: Terminates active session.

### 6.2 Startup Registration & Updates
- **`POST /api/startups`**
```json
// Request Body
{
  "company_name": "Nexus AI",
  "industry": "Enterprise SaaS",
  "funding_stage": "Seed",
  "funding_goal": 1500000,
  "current_mrr": 45000,
  "team_size": 8,
  "description": "Autonomous AI agent workflows for enterprise compliance.",
  "website_url": "https://nexusai.example.com",
  "location": "Bengaluru, India"
}

// Response (201 Created)
{
  "id": 42,
  "company_name": "Nexus AI",
  "credibility_score": 78,
  "status": "active"
}
```

### 6.3 Document Upload & Diligence
- **`POST /api/startups/:id/documents`** (Multipart Form Data)
  - Accepts: `.pdf`, `.xlsx`, `.docx` up to 25MB.
  - Automatically triggers re-scoring of the **Document Completeness** dimension.

### 6.4 Investor Discovery & Filtering
- **`GET /api/discover?industry=SaaS&min_score=75&stage=Seed`**
```json
// Response (200 OK)
[
  {
    "id": 42,
    "company_name": "Nexus AI",
    "industry": "Enterprise SaaS",
    "funding_stage": "Seed",
    "funding_goal": 1500000,
    "credibility_score": 78,
    "score_badge": "Verified",
    "verified_documents_count": 4
  }
]
```

### 6.5 Connection Management
- **`POST /api/connections`**
```json
// Request Body
{
  "startup_id": 42,
  "message": "We lead seed rounds in enterprise workflow automation. Would love to review your cap table."
}

// Response (201 Created)
{
  "connection_id": 108,
  "status": "pending",
  "timestamp": "2026-09-11T15:40:00Z"
}
```

---

## 7. Enterprise Design System & UI Architecture

The frontend follows a **Material Design-inspired enterprise aesthetic** tuned for information density and decision-making:
- **Design Tokens**: Standardized CSS variables defined in `client/src/index.css` supporting dynamic theme switching.
- **Typography**: Google Font **Inter** utilized across headings, metrics, and tabular displays.
- **Semantic Badging**:
  - `ScoreBadge`: Color-coded pill with numeric score and tier classification (Emerald $\ge 85$, Amber $65-84$, Slate $< 65$).
  - `StatusBadge`: Visual indicator for document verification status (`verified`, `pending`, `rejected`).
  - `CategoryTag`: Subtle tinted badges for industry verticals and funding stages.

---

## 8. Directory & Codebase Structure

```text
InvestorConnect/
├── client/
│   ├── src/
│   │   ├── components/              # Specialized enterprise UI components
│   │   │   ├── ui/                  # Radix UI / Shadcn base primitives
│   │   │   ├── ScoreBadge.tsx       # Credibility score pill component
│   │   │   ├── StatusBadge.tsx      # Document verification badge
│   │   │   └── Navbar.tsx           # Role-aware global navigation bar
│   │   ├── hooks/                   # Custom React Query wrappers & auth hooks
│   │   ├── pages/                   # Application route pages
│   │   │   ├── AuthPage.tsx         # Unified login / onboarding
│   │   │   ├── DiscoverPage.tsx     # Investor deal-flow pipeline & filters
│   │   │   ├── StartupDashboard.tsx # Founder metrics, diligence room & checklist
│   │   │   └── AdminConsole.tsx     # Admin audit queue & score override panel
│   │   ├── App.tsx                  # Wouter routing, query provider & theme provider
│   │   └── index.css                # Tailwind base, components, and CSS design tokens
│   └── index.html                   # HTML5 document template
├── server/
│   ├── auth.ts                      # Passport.js OIDC strategy & session configuration
│   ├── index.ts                     # Express server entry point & HTTP listener
│   ├── routes.ts                    # REST API route controllers & RBAC guards
│   ├── scoring.ts                   # 7-pillar 100-point credibility scoring algorithm
│   └── storage.ts                   # Type-safe database queries via Drizzle ORM
├── shared/
│   └── schema.ts                    # Relational schema, Drizzle tables, and Zod types
├── design_guidelines.md             # Enterprise design system specification
├── drizzle.config.ts                # Drizzle Kit migration & connection configuration
├── package.json                     # NPM dependencies, scripts, and runtime engines
├── postcss.config.js                # PostCSS toolchain configuration
├── tailwind.config.ts               # Tailwind CSS theme extension & color variables
├── tsconfig.json                    # Strict TypeScript compiler options
└── vite.config.ts                   # Vite client bundling and path aliases
```

---

## 9. Installation, Configuration & Deployment

### Prerequisites
- Node.js version 20.x or higher
- `npm` or `yarn`
- PostgreSQL instance (or free serverless database from [Neon.tech](https://neon.tech/))

### 9.1 Environment Variables

Create a `.env` file in the project root:

```ini
# PostgreSQL Database Connection String (Neon Serverless recommended)
DATABASE_URL=postgresql://user:password@ep-sample-123.neon.tech/neondb?sslmode=require

# Session Security Key
SESSION_SECRET=your_super_secret_session_encryption_key_here

# Server Configuration
PORT=5000
NODE_ENV=development

# (Optional) OpenID Connect Provider Details
ISSUER_URL=https://auth.example.com
REPL_ID=investor-connect-local
```

### 9.2 Step-by-Step Setup

```bash
# 1. Clone repository
git clone https://github.com/HarshM-Workspace/InvestorConnect.git
cd InvestorConnect

# 2. Install dependencies
npm install

# 3. Push schema to database
npm run db:push

# 4. Launch development server (Frontend + Backend concurrently)
npm run dev
```

The application will launch at **`http://localhost:5000`**.

### 9.3 Production Build

```bash
# Build Vite client and bundle server with esbuild
npm run build

# Start production server
npm start
```

---

## 10. Author & License

- **Author**: Harsh Mishra ([@HarshM-Workspace](https://github.com/HarshM-Workspace))
- **License**: MIT License — see [LICENSE](LICENSE) for details.
