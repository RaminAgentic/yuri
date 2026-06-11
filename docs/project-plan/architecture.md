# Architecture

3 options evaluated, selected: Full Firebase Stack

## Full Firebase Stack (SELECTED)
A fully serverless, Firebase-native architecture where React (Vite) serves as the SPA frontend, Firebase Cloud Functions handle all backend logic including AI API orchestration and document export generation, Firestore persists plan data with real-time sync, and Firebase Hosting delivers the app globally via CDN. Firebase Auth covers email/password and Google OAuth out of the box. The entire stack lives within a single GCP project, making deployment, monitoring, and access control unified. Firestore's real-time listeners power the 30-second auto-save requirement natively, and Firebase Security Rules enforce per-user data isolation server-side. Cloud Functions stream AI responses from the Anthropic API and handle PDF/DOCX generation via libraries like pdfmake and docx. This is the fastest path from zero to a fully deployed, secure, scalable POC.

**Pros:**
- Zero infrastructure management — no servers, no DevOps, scales automatically to any POC load
- Firebase Auth provides email/password + Google OAuth with per-user Firestore Security Rules in under an hour
- Firestore real-time listeners make 30-second auto-save trivial with onSnapshot subscriptions
- Single vendor, single billing account, unified Firebase Console for logs, auth, DB, and hosting
- Firebase Hosting CDN delivers sub-100ms first load globally with zero config
- Generous free tier (Spark plan) covers the entire POC phase at no cost
- Cloud Functions cold starts are acceptable for AI calls (latency already dominated by Anthropic API response time)
- Firestore offline persistence adds resilience for flaky connections during plan editing

**Cons:**
- Firestore is NoSQL — complex relational queries (e.g., filtering fit-gap across multiple dimensions) require careful data modeling or client-side filtering
- Cloud Functions have a 9-minute timeout ceiling; very long AI generation chains must be broken into smaller callable functions
- Vendor lock-in to Google Cloud makes future migration to a self-hosted stack non-trivial
- Firestore pricing is per read/write/delete — a poorly optimized real-time listener can generate unexpected costs at scale beyond POC
- No built-in full-text search; plan search and filtering must be implemented client-side or via a third-party index

## Next.js + Supabase (Full-Stack SQL)
A modern full-stack architecture using Next.js 14 (App Router) for both the frontend React UI and backend API routes, backed by Supabase for a managed PostgreSQL database, built-in Auth (email/password + OAuth), real-time subscriptions via Supabase Realtime, and file storage for exported documents. Deployed on Vercel, which natively supports Next.js with edge functions, ISR, and streaming responses — enabling real-time AI generation progress via Server-Sent Events directly from API routes. The Anthropic API is called from Next.js Route Handlers with streaming support. Supabase Row Level Security (RLS) enforces per-user data isolation at the database layer. PostgreSQL's relational model is ideal for the structured, multi-section plan schema including risk registers, RACI matrices, and fit-gap tables with filtering and aggregate statistics.

**Pros:**
- PostgreSQL relational schema perfectly models the structured plan data (risks, RACI rows, fit-gap entries) with proper foreign keys, joins, and aggregate queries
- Next.js streaming API routes enable real-time generation progress display — each deliverable streams to the UI as it completes, satisfying the 3-minute UX requirement elegantly
- Supabase Auth + Row Level Security provides robust per-user data isolation enforced at the DB layer
- Supabase Realtime subscriptions handle auto-save sync across devices natively
- Vercel's edge network delivers excellent global performance with zero-config CI/CD from GitHub
- Full-stack TypeScript across the entire codebase — shared types between API and UI reduce bugs
- Supabase is open-source and self-hostable, reducing long-term vendor lock-in risk vs. Firebase
- Next.js Server Components reduce client bundle size for the plan rendering layer

**Cons:**
- Higher initial setup complexity than Firebase — requires schema design, migrations, and RLS policy authoring
- Vercel serverless function execution limits (10s on Hobby, 60s on Pro) may require chunked AI calls or upgrading to Pro for long generation chains
- Two separate vendor dashboards (Vercel + Supabase) to manage compared to Firebase's unified console
- Supabase Realtime adds connection overhead compared to Firestore's optimized real-time sync
- Next.js App Router has a steeper learning curve compared to a simple Vite SPA for teams less familiar with React Server Components

## React SPA + Node.js API + PostgreSQL (Self-Hosted)
A traditional decoupled architecture: a React (Vite) single-page application communicates with a standalone Node.js/Express REST API server that orchestrates all backend logic — AI plan generation via the Anthropic API with SSE streaming, PDF/DOCX export, and CRUD operations on plan data. PostgreSQL (hosted on Railway or Render) stores the relational plan schema. Authentication is handled via JWT tokens with Passport.js supporting email/password and Google OAuth strategies. The frontend and API are deployed as separate services on Railway or Render, both of which support auto-deploys from GitHub and provide managed PostgreSQL instances. This architecture gives maximum control and portability but requires the most infrastructure decision-making for a POC context.

**Pros:**
- Maximum architectural control — no vendor-specific abstractions, standard HTTP REST API is portable to any cloud or on-prem environment
- PostgreSQL provides the most powerful relational model for the structured plan data with full SQL query capabilities
- No vendor lock-in — the entire stack can be migrated to any cloud provider or containerized with Docker
- Express API can be extended with WebSockets (via socket.io) for real-time generation progress at any point
- Familiar, battle-tested stack with the largest ecosystem of libraries and community support
- Railway/Render offer very affordable pricing with predictable monthly costs based on resource consumption rather than per-operation billing

**Cons:**
- Highest setup complexity for a POC — requires configuring auth middleware, CORS, rate limiting, error handling, and DB connection pooling from scratch
- No built-in real-time sync — implementing 30-second auto-save requires a custom polling or WebSocket solution
- Two separate deployment pipelines and services to manage (SPA + API) increases operational overhead
- JWT session management and refresh token rotation must be carefully implemented to meet the security requirements
- Cold start latency on Render's free tier (spins down after inactivity) degrades the first-load experience in a demo/POC context
- Slowest time-to-working-demo of the three options — not optimized for POC velocity
