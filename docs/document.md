# BenchCraft Documentation

BenchCraft is an evaluation tool that tells technical founders which AI model to choose for their business problem. The founder describes the business and uploads documents. BenchCraft analyzes them, compares the top 3 fitting models, and recommends one.

## Product documents

| Folder | File | Status |
|---|---|---|
| `product/business-cases` | `BenchCraft-Business-Case.docx` | Current. ROI, Problem, Solution, Risk, Budget, Timeline. |
| `product/project-chapter` | `BenchCraft-Project-Charter.docx` | Current. Vision, Success Criteria, Guardrails, Working Agreements, Roles, Constraints. |
| `product/pitch-desk` | `BenchCraft-Pitch-Deck-v2.pptx` | Current. 10 clean slides, one message each: title, problem, solution, 3 demo screens, how we make money, market, team, what we need ($365 and milestones). Speaker notes with timing. Team names and the one-line "why us" on slide 9 are still to fill in. |
| `product/pitch-desk` | `BenchCraft-Pitch-Script-v2.docx` | Printable script for the v2 deck (planned 3:10 of 5:00), checklist and likely investor questions. Same words as the speaker notes. |
| `product/pitch-desk` | `BenchCraft-Pitch-Script.docx` | Superseded. Script for the older 12-slide deck. Safe to delete. |
| `product/pitch-desk` | `BenchCraft-Seed-Pitch-Deck-Ledger.pptx` | Superseded. Same deck before the demo screens were added. Safe to delete. |
| `product/pitch-desk` | `BenchCraft-Seed-Pitch-Deck.pptx` | Superseded. Earlier teal theme. Safe to delete. |
| `product/pitch-desk` | `BenchCraft-Pitch-Deck.pptx` | OUTDATED. Describes the old dataset-benchmarking idea. Do not submit. Safe to delete. |
| `brand` | `BenchCraft-Brand-Directions.html` and `logo/` | Brand board and logo files. Direction chosen: Ledger (pine `#0A2E2B`, brass `#B87A14`). |
| `prototype` | `screen-1-describe.html`, `screen-2-compare.html`, `screen-3-decide.html`, and `png/` | Storyboard for the demo: describe the business, compare the top 3, decide and buy. PNGs are sized for the pitch slides. All figures are sample data. |

## Decisions so far

- Revenue model: monthly subscription (Pro plan $29 per month, planning assumption).
- Cash budget: $365, ceiling $500.
- Delivery: 5 sprints, one epic per sprint, assumed two-week sprints.
- Team: 5 members. Member 1 is Team Lead, Product Owner and Scrum Master.
- Pitch: 5 minutes, presented as a start-up, with static screens to demo the problem and solution.

## Resolved decisions (Sprint 5)

- Technology stack: Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, Clerk, PostgreSQL + Drizzle ORM, OpenRouter via Vercel AI SDK, Vitest.
- Team DSG2-Team01: Ly Yeakkhai (PO/SM & Lead), Soeurn Tola, Mak Khemara, Seat Sreylenn, Tho Vicheka.
- Catalog data sources: Curated multi-tier catalog in `lib/catalog.ts` with OpenRouter pricing & routing.


## Sprint 5 QA & Release Checklist (`BEN-48`)

- [x] `dev` integration branch separated from `main` (Vercel production preserved)
- [ ] Merge Sprint 5 PRs (`BEN-39` – `BEN-48`) into `dev`
- [ ] Run `npm test` (Vitest) and `npm run build` on `dev` after final PR merge
- [ ] Complete `BEN Sprint 5` in Jira and verify all ticket links
