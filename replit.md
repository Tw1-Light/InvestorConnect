# StartupMatch Platform

## Overview

StartupMatch is an AI-powered B2B platform that connects verified startups with investors through credibility scoring and document verification. The platform serves three user types (startups, investors, and admins) with role-based access and features. Startups can register, upload documents, and receive AI-generated credibility scores. Investors can discover and connect with verified startups. Admins manage approvals and can override scores.

The application uses a modern full-stack architecture with React on the frontend, Express.js on the backend, and PostgreSQL for data persistence.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework**: React 18 with TypeScript, built using Vite as the build tool.

**UI Component System**: Shadcn UI components (Radix UI primitives) following the "New York" style preset with a Material Design-inspired approach for B2B enterprise applications. Components use Tailwind CSS with custom design tokens for consistency.

**State Management**: TanStack Query (React Query) for server state management with optimistic updates and caching. No global state management library - relies on React Query's cache and URL-based routing state.

**Routing**: Wouter for lightweight client-side routing with role-based route protection based on user type.

**Form Handling**: React Hook Form with Zod schema validation, integrated through `@hookform/resolvers`.

**Design System**: Custom design tokens defined in `client/src/index.css` using CSS variables for theming. Typography uses Inter font family from Google Fonts. Component library includes specialized components like ScoreBadge, StatusBadge, CategoryTag for domain-specific UI patterns.

### Backend Architecture

**Framework**: Express.js with TypeScript running on Node.js.

**API Design**: RESTful API with JSON responses. Routes organized by feature domain (auth, startups, discover, connections, admin).

**Authentication**: Replit Auth using OpenID Connect (OIDC) with Passport.js strategy. Session-based authentication with PostgreSQL session storage via `connect-pg-simple`.

**Authorization**: Role-based access control with middleware functions (`isAuthenticated`, `isStartup`, `isInvestor`, `isAdmin`) protecting routes based on user type.

**File Upload**: Multer middleware configured for memory storage, handling document uploads for startup verification.

**AI Scoring Engine**: Custom algorithmic scoring system that calculates credibility scores based on:
- Document completeness (25 points)
- Company age (10 points)
- Digital presence (15 points)
- Pitch deck quality (20 points)
- Traction metrics (15 points)
- Data consistency checks (10 points)
- Fraud detection (5 points)

Scores are stored and can be overridden by admins with audit trails.

### Data Storage

**Database**: PostgreSQL accessed via Neon serverless with WebSocket support.

**ORM**: Drizzle ORM for type-safe database queries and schema management.

**Schema Design**:
- **users**: Core user table with userType enum (startup, investor, admin)
- **startups**: Company information including registration details, funding stage, metrics
- **founders**: Team member information linked to startups
- **documents**: File metadata with verification status tracking
- **scores**: AI-generated credibility scores with component breakdowns
- **connections**: Investor-startup relationship requests with status tracking
- **sessions**: Session storage for authentication (required by Replit Auth)

**Database Migrations**: Managed through Drizzle Kit with migrations stored in `/migrations` directory.

**Enums**: Postgres enums for type safety (user_type, category, status, verification_status, connection_status, document_type).

### External Dependencies

**Neon Database**: Serverless PostgreSQL database with WebSocket support for real-time connections. Uses `@neondatabase/serverless` driver with connection pooling.

**Replit Authentication**: OAuth/OIDC provider for user authentication. Configured through environment variables (ISSUER_URL, REPL_ID, SESSION_SECRET).

**Google Fonts**: Inter font family loaded via CDN for typography.

**Radix UI**: Headless UI component primitives for accessible component foundation.

**Build Tools**: 
- Vite for frontend bundling with React plugin
- esbuild for backend bundling in production
- TypeScript compiler for type checking

**Development Tools**:
- Replit-specific plugins for development banner and cartographer (code intelligence)
- Runtime error overlay for better DX

**Key Environment Variables**:
- `DATABASE_URL`: PostgreSQL connection string
- `SESSION_SECRET`: Session encryption key
- `ISSUER_URL`: OIDC provider URL
- `REPL_ID`: Replit environment identifier
- `NODE_ENV`: Environment mode (development/production)