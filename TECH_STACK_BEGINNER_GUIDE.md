# Tech Stack Beginner Handbook for GitHub Profile Analyzer

This file is intentionally long and detailed.

Goal:

- Explain every major technology and concept used in this project.
- Explain it in simple words for people new to web development.
- Connect each concept to real parts of this codebase.

How to use this handbook with the main documentation:

1. Read this file to build fundamentals.
2. Read the main technical documentation for architecture-level details.
3. Open the referenced files and trace request flow in code.

---

## 1) Before the Stack: Core Web Concepts

If you are new, these concepts matter before specific tools.

### 1.1 Client and Server

- Client: browser app running on the user's machine.
- Server: backend code running remotely (or edge locations).

In this project:

- Client renders pages and sends API requests.
- Server fetches GitHub data, calls AI, checks auth, talks to DB/cache.

### 1.2 Request and Response

When you click "Scan":

1. Browser sends an HTTP request (for example GET /api/analyze).
2. Server processes logic.
3. Server sends an HTTP response (JSON, HTML, status code).

### 1.3 HTTP Methods (GET, POST)

- GET: read data (should not mutate server state).
- POST: create or trigger state-changing action.

In this app:

- GET /api/analyze reads or generates analysis.
- POST /api/auth/verify-guest verifies a user and sets session cookie.

### 1.4 Status Codes

Common status codes you will see here:

- 200: success.
- 400: bad request (input invalid).
- 401: unauthenticated.
- 403: authenticated or known but forbidden.
- 404: not found.
- 429: rate limited.
- 500: internal server error.
- 504: timeout.

---

## 2) What Kind of App Is This?

This is a full-stack TypeScript web app with AI features.

What full-stack means here:

- Frontend: React components (pages, cards, buttons, charts).
- Backend: Next.js API routes in the same repo.
- Data: PostgreSQL for persistent records, Redis for fast temporary cache.

High-level feature flow:

1. User enters GitHub username.
2. Backend checks auth/rate/caching rules.
3. Backend fetches profile data from GitHub APIs.
4. Backend sends compact profile data to AI model.
5. AI output is validated and returned.
6. Result is cached and optionally stored in DB as snapshot.

---

## 3) Runtime and Build Tools

## 3.1 Bun

What it is:

- JavaScript/TypeScript runtime and package manager.

Think of it like:

- "Engine + toolbox" for running scripts and managing dependencies.

Why teams use it:

- Fast install times.
- Fast script execution for dev workflows.

How it fits this project:

- Used to run dev/build scripts from package.json.
- Lockfile may be bun.lock when Bun manages dependencies.

Beginner note:

- Bun and Node.js can run similar JavaScript projects, but ecosystem compatibility can differ.

## 3.2 package.json

What it is:

- Project manifest describing scripts and dependencies.

Why it matters:

- Tells you what tools and libraries are used.
- Tells you how to run the project.

Key scripts in this repo:

- dev: starts development server.
- build: creates production bundle.
- start: serves production build.
- lint: static code quality checks.

## 3.3 TypeScript Compiler and Config

Key file:

- tsconfig.json

What it controls:

- Strictness of type checking.
- Module resolution behavior.
- Path aliases and compile settings.

Why beginners should care:

- Strong typing catches bugs before runtime.

---

## 4) Framework Layer

## 4.1 Next.js

What it is:

- A React framework that adds routing, server rendering, API routes, and build tooling.

Why this project uses it:

- One codebase for both frontend and backend.
- Strong defaults for performance and deployment.

### App Router concept

In Next.js App Router:

- Folders under src/app represent routes.
- page.tsx renders route UI.
- layout.tsx wraps pages with shared layout.
- route.ts defines API endpoint handlers.

Examples in this repo:

- src/app/page.tsx: home page.
- src/app/[username]/page.tsx: dynamic profile route.
- src/app/api/analyze/route.ts: analysis backend endpoint.

## 4.2 React

What it is:

- Component-based UI library.

Core beginner ideas:

- Component: reusable UI unit (like Header).
- Props: inputs passed to components.
- State: data inside a component that can change and trigger re-render.
- Effects: logic that runs based on lifecycle or dependencies.

How it appears here:

- Header component reads auth identity and displays controls.
- ProfileClient fetches analysis data and toggles loading/error states.

## 4.3 Server Components vs Client Components

Important Next.js concept:

- Server Component: rendered on server by default.
- Client Component: runs in browser, must include "use client".

When client components are needed:

- Using useState/useEffect.
- Browser-only APIs.
- Interactive event handlers.

---

## 5) Styling and Visual System

## 5.1 Tailwind CSS

What it is:

- Utility-first CSS framework.

How it works:

- You compose classes directly in JSX.
- Example idea: border width, colors, spacing, display settings all from class names.

Why this project uses it:

- Fast styling iteration.
- Consistent spacing and design tokens.

## 5.2 Neo-brutalist UI style

Visual characteristics:

- Thick black borders.
- Hard shadows and flat color blocks.
- High contrast, strong typography.
- Intentional "raw" look.

Why this matters for learners:

- Styling is not only about making things pretty.
- It creates product personality and visual identity.

## 5.3 Responsive classes

Example pattern:

- hidden md:block means hidden on small screens, visible on medium and up.

Beginner tip:

- Tailwind responsive prefixes (sm, md, lg, xl) are mobile-first.

---

## 6) Backend Runtime Model

## 6.1 Edge Runtime

What it is:

- A lightweight server runtime designed to run close to users globally.

Why this project uses it:

- Fast response for API endpoints.
- Better latency profile for globally distributed traffic.

Tradeoffs:

- Some Node-specific APIs and libraries are unavailable.
- You must use edge-compatible packages.

Code-level effect in this repo:

- API routes export runtime = "edge".
- Libraries like jose are chosen for compatibility.

## 6.2 API Routes

What they are:

- Backend handlers inside the Next.js routing tree.

Major routes in this project:

- /api/analyze
- /api/auth/github
- /api/auth/github/callback
- /api/auth/me
- /api/auth/logout
- /api/auth/verify-guest
- /api/contributions
- /api/scans/[id]
- /api/star-status
- /api/users/settings

Beginner mental model:

- Think of each route as a function that accepts request and returns response.

---

## 7) Authentication and Identity

This app has two access modes:

- Authenticated user via GitHub OAuth.
- Guest session (limited and policy controlled).

## 7.1 OAuth (Login with GitHub)

What OAuth solves:

- You do not store user passwords.
- GitHub authenticates user and grants token to your app.

Typical flow:

1. App redirects user to GitHub authorization page.
2. User approves scopes.
3. GitHub sends back code and state.
4. Server exchanges code for access token.
5. Server fetches user profile and creates app session.

Why state parameter exists:

- CSRF protection during OAuth callback.

## 7.2 JWT Sessions

What JWT is:

- Compact token format with header.payload.signature.

Key beginner distinction:

- Signed JWT: verifies data integrity.
- Encrypted data: hides content.

In this app:

- JWT is used for session cookies.
- Middleware verifies session token on protected flows.

## 7.3 Cookies

Why cookies are used:

- Browser automatically sends them per domain/path rules.

Important security flags:

- httpOnly: JavaScript cannot read cookie in browser.
- secure: cookie only over HTTPS.
- sameSite: mitigates CSRF scenarios.

## 7.4 Guest Session Pattern

Why guest mode exists:

- Allow non-OAuth users to access some features with restrictions.

How it works here:

- Guest verification endpoint can create a guest session cookie.
- Middleware and routes apply limits and checks for guest traffic.

---

## 8) Authorization, Policies, and Security Controls

Authentication answers "who are you?"
Authorization answers "what can you do?"

This project applies policy checks such as:

- Force refresh allowed only for owner profile.
- Private scans restricted to owner.
- Rate limiting for guest/unauthenticated API usage.

## 8.1 Middleware Security Headers

Why security headers matter:

- Reduce browser attack surface.

Examples set by middleware:

- X-Frame-Options
- X-Content-Type-Options
- Referrer-Policy
- Content-Security-Policy

## 8.2 Rate Limiting

What it is:

- Limiting requests per time window.

Why needed:

- Protect backend and third-party API quota.
- Prevent abuse.

How it works here:

- IP-based checks via Upstash Ratelimit in middleware.

---

## 9) Data Storage Layer

## 9.1 PostgreSQL (Neon)

What PostgreSQL is:

- Relational database with tables, rows, indexes, SQL queries.

Why it is used:

- Durable persistent storage.
- Strong query capabilities for user and snapshot records.

What this app stores:

- users table: identity and settings.
- scans table: saved analysis snapshots.

Important concept:

- Persistence means data survives server restarts and cache expiration.

## 9.2 Read vs Write Paths

Why split can exist:

- Writes go to primary DB.
- Reads can go to replicas for scale.

This project supports:

- DATABASE_WRITE for writes.
- Optional DATABASE_READ pool for read operations.

## 9.3 Redis (Upstash)

What Redis is:

- In-memory key-value data store.

Why it is fast:

- In-memory operations are much faster than database joins/remote API calls.

How this project uses it:

- Cache expensive analysis results.
- Cache star-check helper data.
- Support rate limiting mechanisms.

Important concept: TTL

- Time To Live means cached value auto-expires.

---

## 10) Data Fetching from GitHub

## 10.1 GitHub GraphQL API

What GraphQL gives you:

- Ask exactly for fields you need.
- Reduce over-fetching and number of requests.

How this app uses it:

- Pulls profile identity, contribution calendar, repositories, language signals.

## 10.2 GitHub REST API

Why still needed:

- Some operations are easier or more practical via REST endpoint design.

How this app uses it:

- Additional verification and repo metadata operations.

## 10.3 API Tokens and Rotation

Why multiple tokens can be configured:

- Distribute request load.
- Improve resilience against per-token limits.

Beginner takeaway:

- External API reliability often needs fallback and retry strategies.

---

## 11) AI Layer Explained for New Developers

## 11.1 What the model does

The model does not replace GitHub metrics.
It transforms metrics into:

- narrative feedback,
- structured insights,
- recommended project ideas.

## 11.2 Prompting strategy

Typical approach:

1. System instruction defines output style and schema.
2. User content sends compact profile data.
3. Model returns structured JSON.

## 11.3 Why output validation is mandatory

LLM output can be malformed.

Without validation:

- frontend may crash,
- fields may be missing,
- types may not match expected schema.

This project uses Zod to guard output shape.

## 11.4 Retry and timeout logic

Why needed:

- Network issues happen.
- AI endpoints can timeout.

Common resilient pattern used here:

- per-attempt timeout,
- retry with exponential backoff,
- alert on persistent failure.

---

## 12) Validation, Parsing, and Type Safety

## 12.1 TypeScript vs Zod (different jobs)

TypeScript:

- compile-time safety (developer time).
- does not validate runtime JSON from network.

Zod:

- runtime validation (actual incoming/outgoing data).

You need both in modern apps.

## 12.2 Input validation

Example:

- Username schema prevents invalid requests before expensive work starts.

Benefits:

- Clear user-facing errors.
- Less backend load.
- Smaller attack surface.

---

## 13) Encryption and Secret Management

## 13.1 Why encryption is separate from JWT

JWT signatures protect integrity.
They do not automatically protect confidentiality.

Sensitive values like OAuth access tokens should be encrypted at rest.

## 13.2 AES-GCM basics

What AES-GCM provides:

- Encryption (confidentiality).
- Authentication tag (integrity).

Typical components stored:

- IV/nonce,
- auth tag,
- ciphertext.

## 13.3 Environment secrets

Never hardcode secrets in source.

Use .env.local (dev) and secure platform env settings (prod).

Secrets in this app include:

- JWT secret,
- GitHub OAuth client secret,
- encryption secret,
- Redis token,
- DB connection URLs,
- AI/GitHub tokens.

---

## 14) Observability and Error Monitoring

## 14.1 Why alerting exists

If production failures are silent, users fail before developers notice.

This app sends structured error alerts to Telegram.

## 14.2 Collector pattern

Instead of sending one alert per small issue:

- collect errors during request,
- flush once with context,
- reduce alert noise and improve readability.

## 14.3 Logging best practices seen here

- Include source labels.
- Log error message and relevant context.
- Avoid leaking secrets in logs.

---

## 15) Frontend Libraries in This Project

## 15.1 Recharts

Purpose:

- Render contribution/activity/language charts.

Why chosen:

- React-friendly chart components.
- Good balance of flexibility and speed.

## 15.2 Lucide React

Purpose:

- Consistent SVG icon set.

Why chosen:

- Lightweight and modern.

## 15.3 @react-pdf/renderer

Purpose:

- Generate downloadable analysis PDFs.

Why this matters:

- Turns on-screen analysis into portable report artifact.

---

## 16) Caching Strategy for Beginners

Caching avoids repeating expensive work.

Without cache:

- every request triggers GitHub calls and AI call.

With cache:

- repeated requests for same user can return quickly.

Typical path in this app:

1. Receive analyze request.
2. Check Redis key for username.
3. If hit, return cached payload.
4. If miss, do fresh compute, then set cache with TTL.

Tradeoff:

- Data may be slightly stale for TTL duration.
- Greatly reduces latency and cost.

---

## 17) Snapshot and History Concepts

Difference between cache and snapshot:

- Cache: temporary and auto-expiring.
- Snapshot: persisted record in DB.

Why snapshots are useful:

- Historical comparison.
- Shareable stable references.
- User-controlled profile presentation.

Related user settings:

- keep_history,
- profile_locked,
- public_scans,
- primary_scan_id.

---

## 18) File-by-File Map (Beginner Orientation)

Use this to navigate code confidently.

Frontend entry and routing:

- src/app/page.tsx: landing page.
- src/app/[username]/page.tsx: profile route shell.
- src/app/[username]/[id]/page.tsx: snapshot route shell.

Core client logic:

- src/app/[username]/ProfileClient.tsx: fetches and displays profile analysis.
- src/app/[username]/[id]/SnapshotClient.tsx: fetches snapshot details.

Shared UI:

- src/components/Header.tsx
- src/components/StatsDashboard.tsx
- src/components/ScanningInterface.tsx

Backend routes:

- src/app/api/analyze/route.ts: main analysis orchestration.
- src/app/api/auth/...: auth/session lifecycle.
- src/app/api/scans/[id]/route.ts: snapshot access route.
- src/app/api/contributions/route.ts: contribution rendering endpoint.

Libraries:

- src/lib/github.ts: GitHub fetch and star-check logic.
- src/lib/ai.ts: AI request orchestration and validation.
- src/lib/db.ts: DB access layer.
- src/lib/auth.ts: session and token helpers.
- src/lib/redis.ts: cache helpers.
- src/lib/encryption.ts: encrypt/decrypt helpers.
- src/lib/validation.ts: Zod schemas.

Cross-cutting control:

- src/middleware.ts: security headers, auth checks, and rate limiting.

---

## 19) End-to-End Lifecycle (Detailed Beginner Version)

Scenario: user opens profile analysis page.

1. Browser requests page route.
2. Page/client component triggers fetch to /api/analyze.
3. Middleware runs first:
   - checks origin and route policy,
   - verifies session or applies guest policy,
   - applies security headers.
4. /api/analyze validates username input.
5. Backend resolves session and user context.
6. Backend checks access policy and ownership rules.
7. Backend checks cache key for analyzed username.
8. Cache miss path:
   - fetch profile data from GitHub APIs,
   - compute derived metrics,
   - send compact payload to AI model,
   - validate AI output with schema.
9. Backend stores result in cache (TTL).
10. Depending on settings, backend saves snapshot to DB.
11. Backend returns JSON payload.
12. Frontend renders score, charts, sections, badges, and export controls.

---

## 20) Common Beginner Questions

### Q1: Why not only use frontend?

Because:

- secrets cannot be exposed to browser,
- heavy API orchestration and AI calls are backend work,
- rate limiting/security need trusted server enforcement.

### Q2: Why not only use database, no Redis?

You can, but:

- DB is slower than in-memory cache for repeated hot reads,
- repeated AI and external API calls become expensive and slow.

### Q3: Why use both GraphQL and REST?

Because different tasks are better served by different API styles.

### Q4: If TypeScript exists, why runtime validation?

TypeScript cannot guarantee network payload correctness at runtime.

### Q5: Why Edge runtime if it has constraints?

Latency and scaling benefits can outweigh constraints for this style of app.

---

## 21) Security Checklist Mindset for New Engineers

When you build or modify features, check:

1. Input validation present?
2. Auth required where needed?
3. Authorization rule correct (owner vs visitor)?
4. Secrets excluded from logs and responses?
5. Rate limiting and abuse controls considered?
6. Sensitive tokens encrypted at rest?
7. Error responses do not expose internals?

---

## 22) Reliability Checklist Mindset

For API-heavy and AI-heavy flows:

1. Timeout configured?
2. Retry logic bounded?
3. Backoff strategy present?
4. Fallback behavior defined?
5. Cache strategy in place?
6. Alerting for failures enabled?

---

## 23) Practical Learning Path (Step by Step)

If you are new, follow this sequence:

Step 1:

- Read this handbook fully.

Step 2:

- Read main technical documentation for architecture map.

Step 3:

- Trace one route end-to-end in code:
  - src/app/[username]/ProfileClient.tsx
  - src/app/api/analyze/route.ts
  - src/lib/github.ts
  - src/lib/ai.ts
  - src/lib/validation.ts

Step 4:

- Trace auth flow:
  - src/app/api/auth/github/route.ts
  - src/app/api/auth/github/callback/route.ts
  - src/lib/auth.ts
  - src/middleware.ts

Step 5:

- Trace data persistence:
  - src/lib/db.ts
  - src/app/api/scans/[id]/route.ts

Step 6:

- Trace cache/rate controls:
  - src/lib/redis.ts
  - src/middleware.ts

Step 7:

- Inspect UI rendering paths:
  - src/components/StatsDashboard.tsx
  - src/components/retroui/charts/\*

---

## 24) Extended Glossary

- Runtime: software that executes your JavaScript (Bun, Node).
- Framework: opinionated set of tools and structure (Next.js).
- Library: focused reusable functionality (React, Zod, Recharts).
- SSR: server-side rendering of UI before sending to browser.
- API route: backend endpoint inside app codebase.
- Middleware: pre-processing layer before route handling.
- OAuth: delegated authentication/authorization protocol.
- Access token: credential to call external API on behalf of user.
- JWT: signed token carrying identity/session claims.
- Claim: key-value data inside JWT payload.
- CSRF: cross-site request forgery attack class.
- CORS/Origin checks: browser/server protections for cross-origin requests.
- TTL: expiration timer for cache keys.
- Cache invalidation: replacing/removing stale cached data.
- Schema: formal shape of expected data.
- Validation: checking data matches schema.
- Edge runtime: lightweight globally distributed execution environment.
- Persistence: durable storage that survives restart.
- Idempotent request: repeated request has same net effect.
- Observability: ability to inspect system health via logs/metrics/alerts.

---

## 25) Final Notes for New Team Members

This project is a strong real-world example of modern web engineering because it combines:

- frontend UX,
- backend orchestration,
- auth and policy enforcement,
- third-party API integration,
- AI integration with strict validation,
- caching and persistence,
- reliability and monitoring.

If you understand the concepts in this handbook, you can navigate and contribute to this codebase with confidence.
