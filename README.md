# BenchCraft

BenchCraft is an AI model evaluation and right-sizing platform for technical founders. Describe your business problem, upload reference documents (PDF, DOCX, CSV/Excel, Markdown, TXT), and BenchCraft runs an automated multi-model arena via OpenRouter to recommend the most cost-effective model with measured quality scores and monthly cost savings.

## Architecture & Pipeline

1. **Business Intake (`/dashboard/evaluations/new`):** Captures business context, constraints, and reference documents.
2. **Domain Analysis & Scenario Generation (`lib/engine/intake.ts`):** Profiles the industry/task category and creates business-specific grading scenarios.
3. **Candidate Selection & Parallel Arena (`lib/engine/selection.ts`, `lib/engine/arena.ts`):** Benchmarks candidate models from the curated catalog (`lib/catalog.ts`) across tiers.
4. **LLM Judge & Deterministic Recommender (`lib/engine/judge.ts`, `lib/engine/recommender.ts`):** *"The LLM proposes, code decides"* — pure functions compute monthly cost, savings, and the final recommendation.
5. **Executive Decision Report (`/dashboard/evaluations/[id]/report`):** Printable summary with top-3 comparison, rationale, and provider deployment links.

## Tech Stack

- **Framework:** Next.js 16 (App Router), React 19, TypeScript
- **Styling:** Tailwind CSS 4, shadcn/ui, Recharts
- **Auth:** Clerk (`@clerk/nextjs`)
- **Database:** PostgreSQL with Drizzle ORM (`drizzle/schema.ts`)
- **LLM Gateway:** OpenRouter via Vercel AI SDK (`ai`, `@openrouter/ai-sdk-provider`)
- **Testing:** Vitest

## Local Setup

```bash
npm install
npm run dev
```

Required environment variables (`.env`):
- `DATABASE_URL` — PostgreSQL connection string
- `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` / `CLERK_SECRET_KEY` — Clerk auth keys
- `OPENROUTER_API_KEY` — OpenRouter gateway key

## Verification & Release Notes (Sprint 5)

- **Unit Tests:** `npm test` (Vitest suites for intake, recommender, and LLM gateway)
- **Production Build:** `npm run build`
- **Team DSG2-Team01:** Ly Yeakkhai (PO/SM), Soeurn Tola, Mak Khemara, Seat Sreylenn, Tho Vicheka
