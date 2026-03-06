# Codebase Quality Evaluation: Temple Stuart Accounting

**Date:** 2026-03-06
**Scope:** 305 source files, ~62,500 lines of TypeScript/TSX

---

## Overall Assessment: C+

This is an ambitious full-stack Next.js application covering accounting, banking (Plaid), trading (TastyTrade), investments, trip planning, and AI-powered market intelligence. The domain complexity is impressive, and several subsystems (convergence pipeline, double-entry bookkeeping) show strong engineering. However, critical security flaws, zero test coverage, and significant technical debt undermine production readiness for a financial application.

---

## 1. Security — Grade: D

### Critical Issues

**Forgeable authentication cookie.** The primary auth mechanism stores a raw `userEmail` plaintext cookie. Any user can set `userEmail=admin@example.com` in browser DevTools and impersonate any account. This is the single most urgent issue.

**Three competing auth systems.** The codebase has:
1. A plaintext `userEmail` cookie (used by most routes)
2. A custom JWT `auth-token` cookie (`src/lib/auth.ts`)
3. NextAuth JWT sessions (`src/app/api/auth/[...nextauth]/route.ts`)

These overlap and conflict, creating confusion about which system is actually securing the app.

**Hardcoded fallback JWT secret.** `src/lib/auth.ts` falls back to `'your-secret-key-change-in-production'` when `JWT_SECRET` is missing. If the env var is ever unset, the app runs with a publicly known secret.

**Unauthenticated routes.** `/api/trading/convergence` and `/api/test/convergence-pipeline` have zero authentication — anyone on the internet can trigger the pipeline.

**Raw error messages leaked to clients.** Several routes return `error.message` directly, potentially exposing internal details, stack traces, or API keys.

### Positive Notes
- Prisma ORM eliminates SQL injection risk
- Stripe webhook properly validates signatures
- Cookies use `HttpOnly` and `SameSite` flags

---

## 2. Architecture & Code Organization — Grade: B-

### Strengths
- Clean Next.js App Router conventions followed throughout
- Well-structured convergence pipeline (`src/lib/convergence/`) with clear step labeling (A-H), error accumulation, and modular scoring
- Good component decomposition in some areas (`InvestmentsTab` at 57 lines, `AppFrame` at 33 lines)
- Prisma singleton pattern properly prevents connection pool exhaustion
- IRS-compliant double-entry bookkeeping implemented correctly in `InvestmentLedgerService`

### Weaknesses
- **Oversized components:** `TradeCommitWorkflow.tsx` (1,053 lines), `ConvergenceIntelligence.tsx` (668 lines), `TripBookingFlow.tsx` (529 lines)
- **Auth helpers exist but are unused.** `getCurrentUser()` and `requireUser()` are defined in `auth-helpers.ts` but most API routes manually duplicate the cookie-read + user-lookup pattern (6-8 lines each time), causing inconsistency (`findUnique` vs `findFirst` across routes)
- **Self-fetch anti-pattern.** `auto-categorization-service.ts` calls `fetch('/api/transactions/commit-to-ledger')` — a server-side service making an HTTP call to its own API instead of calling the service function directly
- **Three separate `new PrismaClient()` instantiations** in service files instead of using the shared singleton from `src/lib/prisma.ts`

---

## 3. Data Modeling — Grade: B-

### Strengths
- Proper indexes on frequently queried columns
- Composite unique constraints where appropriate
- `BigInt` for monetary amounts in `ledger_entries` (avoids floating-point errors)
- Comprehensive domain model covering accounting, banking, trading, trips, and contacts

### Weaknesses
- **Float for money** in `accounts` (`availableBalance`, `currentBalance`) and `investment_transactions` (`amount`, `fees`, `price`). Float is inappropriate for financial data due to precision loss. The `ledger_entries` table correctly uses BigInt, but the inconsistency means different parts of the system handle money differently.
- **Inconsistent naming:** Mix of `camelCase` and `snake_case` across models and fields. Some models are lowercase plural (`accounts`, `users`) while Prisma convention is PascalCase singular.
- **Missing multi-tenant isolation:** Several models lack a `userId` field (`closing_periods`, `journal_transactions`), and the chart of accounts has its `userId` filter commented out.

---

## 4. Testing — Grade: F

**Zero test infrastructure.** No test framework in dependencies, no test config, no test files anywhere. For a financial/accounting application handling real money, banking integrations, and payment processing, this is a serious risk.

Missing tests for:
- Authentication and authorization
- Financial calculations (P/L, lot matching, balance reconciliation)
- Journal entry debit/credit validation
- API route behavior
- Component rendering

---

## 5. TypeScript Usage — Grade: C+

### Strengths
- `strict: true` enabled in `tsconfig.json`
- Convergence pipeline has thorough interface definitions
- `ConvergenceIntelligence.tsx` defines detailed data shape interfaces

### Weaknesses
- Frequent `any` usage at critical boundaries:
  - `InvestmentsTab` props: `investmentTransactions: any[]`, `committedInvestments: any[]`
  - `TripBookingFlow`: `Record<string, any>` for selections
  - `auto-categorization-service.ts`: `catch (error: any)`
  - `grokAgent.ts`: `rankings: any[]`
- `error: any` in catch blocks instead of `error: unknown` with type guards

---

## 6. Frontend Patterns — Grade: C

### Weaknesses
- **No data-fetching library** (React Query/SWR). Every component manually manages `loading`/`error`/`data` triples with no request deduplication or caching.
- **Excessive `useState` proliferation.** `TradeCommitWorkflow` has ~15 useState calls; would benefit from `useReducer`.
- **Missing `useMemo`** on expensive computations. `SpendingDashboard` recomputes category totals, merchant totals, and monthly trends on every render.
- **`alert()` for errors** in `InvestmentsTab` instead of toast notifications or inline error states.
- **No pagination** on list endpoints (`transactions`, `journal-entries`, `chart-of-accounts`). Will cause performance problems at scale.

### Strengths
- Good use of Tailwind CSS for styling
- Responsive design patterns with proper mobile considerations
- ConvergenceIntelligence extracts helper components and pure formatting functions at module scope

---

## 7. Input Validation — Grade: D+

- **No schema validation library** (Zod, Yup, etc.) used anywhere
- All validation is ad-hoc and inconsistent
- Missing validations: email format on registration, array type on journal entry lines, date format validation, Plaid item ID presence
- Race condition on journal entry number generation (two concurrent requests can get the same number)

---

## 8. Repository Hygiene — Grade: D

### Junk files in root directory
~30 files that don't belong in version control:
- **Empty command-name files** (created by accidental shell typos): `cat`, `curl`, `find`, `git`, `grep`, `head`, `ls`, `mkdir`, `node`, `npm`, `npx`, `sed`
- **One-off scripts:** `fix-duplicates.js`, `fix-schema.js`, `cleanup-investment-duplicates.js`, `remove-duplicates.js`, `tag-accounts.js`, `query-plaid.ts`, `test-xai.mjs`, etc.
- **Data files with financial data:** `robinhood_history.txt` (85KB of trading history), `trade_review.csv`, `trade_review_irs_compliant.csv`
- **Artifacts:** `7.2.0`, `temple-stuart-accounting@0.1.0`, `....`

### Backup files committed
10 `.bak`/`.backup` files committed to the repo (e.g., `SpendingDashboard.tsx.bak`, `robinhood-parser.ts.backup`). The `.gitignore` does not exclude these patterns.

### Build configuration
- **ESLint is ignored during builds** (`ignoreDuringBuilds: true` in `next.config.ts`) — lint errors are silently swallowed
- **CSP allows `unsafe-eval`** — largely defeats the purpose of having a Content Security Policy
- React 18 paired with Next.js 15 (designed for React 19) — version mismatch

---

## 9. Code Duplication — Grade: C

Key duplications found:
1. **Journal entry creation** implemented twice — in `InvestmentLedgerService` and `JournalEntryService` with nearly identical logic
2. **`round()` helper** defined identically in both `pipeline.ts` and `composite.ts`
3. **Auth cookie checking** duplicated in every API route instead of using the existing helpers
4. **Entity filter buttons** in `SpendingDashboard` — four identical `<button>` blocks instead of a `.map()`
5. **Budget comparison rows** in `TripBookingFlow` — nine nearly identical `<tr>` blocks

---

## Priority Recommendations

### P0 — Fix Immediately
1. **Eliminate the plaintext `userEmail` cookie.** Consolidate to a single auth system with signed session tokens (NextAuth or the custom JWT — pick one).
2. **Add authentication to `/api/trading/convergence` and `/api/test/convergence-pipeline`.**
3. **Remove the hardcoded JWT fallback secret.** Crash on startup if `JWT_SECRET` is missing.
4. **Stop leaking `error.message` to API clients.**

### P1 — Address Soon
5. **Add a test framework** (Vitest recommended for Next.js). Write tests for auth, financial calculations, and API routes.
6. **Adopt Zod** for request body validation on all POST/PUT routes.
7. **Clean the repository.** Delete junk files, `.bak`/`.backup` files, and data files. Add exclusion patterns to `.gitignore`.
8. **Use the existing auth helpers** (`getCurrentUser`, `requireUser`) in all API routes. Delete the duplicated inline code.
9. **Fix Float for money.** Migrate `accounts` and `investment_transactions` to use integer cents or BigInt.

### P2 — Improve Over Time
10. **Split oversized components** (`TradeCommitWorkflow`, `ConvergenceIntelligence`).
11. **Adopt React Query/SWR** for data fetching.
12. **Add pagination** to list endpoints.
13. **Replace `any` types** with proper interfaces at component boundaries.
14. **Deduplicate journal entry logic** — have `InvestmentLedgerService` delegate to `JournalEntryService`.
15. **Re-enable ESLint during builds** and fix the underlying lint errors.
