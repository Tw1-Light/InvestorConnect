# InvestorConnect (StartupMatch)

Built during **Vibeathon** — a 36-hour hackathon run by Polaris School of Technology and Replit — as a last-minute pivot after our original project was scrapped 24 hours in on judge feedback.

## What it is

A startup–investor matchmaking concept: founders submit diligence documents and get a credibility score, investors discover and filter startups by sector, stage, and score.

## How it was built

With roughly 12 hours left on the clock, an AI coding agent (via Replit) wrote the implementation while I directed — architecture decisions, the call to abandon the previous 24 hours of work, and real-time debugging as errors came up. I wasn't hand-writing the code; I was steering it.

## Honest status

This was **not finished or fully tested by demo time.** The codebase includes a scoring module, a Drizzle/Postgres schema, role-guarded routes for founders, investors, and admins, and a React frontend — but there's no test suite, and given the time constraint, no part of this should be assumed to work end-to-end without verifying it yourself. Auth is wired through Replit's own OIDC setup (`REPL_ID`, `ISSUER_URL`), so it may not run outside a live Replit environment without reconfiguration.

## Stack

React 18, TypeScript, Express, Drizzle ORM, PostgreSQL (Neon), Tailwind CSS, Radix UI / shadcn.

## Context

This project exists because our original idea — a blockchain-based welfare distribution system — got cut with 12 hours left after judges said it had no business model. That project, which is more complete and tested than this one, is here: [autonomous_beneficiary_scheme_distribution_system](https://github.com/HarshM-Workspace/autonomous_beneficiary_scheme_distribution_system).

## Setup

```bash
git clone https://github.com/HarshM-Workspace/InvestorConnect.git
cd InvestorConnect
npm install
npm run db:push
npm run dev
```

Requires a PostgreSQL connection string (`DATABASE_URL`) and a `SESSION_SECRET`. Local auth outside Replit is not verified to work — expect to troubleshoot it.
