*[Leia em Português (PT-BR)](README.pt-BR.md)*

# FestDock — Production AI-Native Engineering Architecture

**Co-Located Business Contracts, Multi-Agent Pipelines, and Deterministic Guardrails Behind a Live EventTech & Pix Payments SaaS**

**FestDock** ([https://festdock.com](https://festdock.com)) is a production B2B2C SaaS platform for event management, WhatsApp-first RSVP confirmation, and virtual gift registries with instant **Pix** and card settlement. Rather than using AI merely as an autocomplete tool, I architected the entire engineering and operational workflow around **AI-Native Governance**: every business capability starts as a co-located Markdown contract before code is written, moves through specialized multi-agent pipelines across Backend and Frontend, and is enforced by deterministic `pre-commit` and CI/CD gates.

| Verified Ecosystem Metric | Count |
| :--- | :---: |
| Backend Use Cases (`.use-case.ts`) | **102** |
| Co-Located Business Contracts (`.use-case.md`) | **102** (100% 1:1 parity) |
| Frontend Contracts (`.screen.md` + `.component.md`) | **73** (`16` screens + `57` components) |
| Total Living Markdown Contracts in Code | **175** |
| Specialized Agents (`.agents/*.md`) | **29** (`7` Backend + `7` Frontend + `15` Ecosystem) |
| Deterministic Skills & Auditors (`SKILL.md` + Scripts) | **18** (`3` Backend + `5` Frontend + `10` Ecosystem) |
| Automated Test Suites | **155** (`144` Jest API + `11` Playwright E2E) |
| Architecture Decision Records (ADRs) | **26** |
| Backend Domain Modules (`Modular Monolith`) | **10** |

---

## 1. The Core Decision: One `.md` Contract per Use Case (ADR-018 & ADR-019)

### The Problem (*Documentation Drift* & Silent LLM Hallucinations)
When LLMs generate code freely in systems handling money, permissions, and compliance rules, two failure modes emerge immediately:
1. **Silent rule hallucination:** models take shortcuts, skip ownership invariants, or soften edge-case exceptions to make code pass quickly.
2. **Documentation drift:** business rules get buried inside service methods or lost in chat transcripts, making audits, security reviews, and long-term maintenance fragile.

### The Decision: The Co-Located Triad
Formalized in **ADR-018** and enforced by **ADR-019**, every backend use case in `API-FESTDOCK` is scaffolded via `use-case-scaffolder` as an inseparable triad inside `src/modules/<module>/application/use-cases/<name>/`:

```text
src/modules/events/application/use-cases/request-event-payout/
├── request-event-payout.use-case.md       # Human-AI Contract (goal, actors, invariants, exceptions, KPIs)
├── request-event-payout.use-case.ts       # Strict TypeScript / NestJS Clean Architecture implementation
└── request-event-payout.use-case.spec.ts  # Unit tests + automated IDOR / authorization security tests
```

**Why co-locate a `.md` file inside each use-case directory instead of a detached `docs/` folder?**
- **Atomic context for humans and agents:** whenever an engineer or LLM touches a use case, the exact business contract lives next to the code — avoiding bloated context windows and stale external docs.
- **Objective veto gate:** a dedicated `business-auditor` agent audits `.use-case.ts` line by line against `.use-case.md` and holds **veto power** to reject invented or omitted business rules before code advances.
- **Single source of truth for QA & security:** every exception path documented in `.use-case.md` maps directly to assertions in `.use-case.spec.ts` (including explicit `403 Forbidden` IDOR checks).

### Real Repository Example: `request-event-payout.use-case.md` (Pix Payouts)
Sanitized excerpt from the live contract governing financial withdrawals in FestDock:

```markdown
# Use Case: Request Event Pix Payout (RequestEventPayoutUseCase)

## Business Objective
Allow the celebration's exclusive financial owner (`financialOwnerId`) to withdraw cleared
virtual gift funds via instant Pix transfer to a matching bank account, with zero withdrawal
fee (R$ 0.00) and strict risk/compliance enforcement.

## Pre-conditions & Invariants
1. Exclusive Ownership: Only `financialOwnerId` can request payouts (`403 Forbidden`).
2. Pre-configured Pix Key: Event must have a registered Pix account (`payout_account_configured_at`).
3. Zero Fee Policy: `feeAmount = 0` and `netTransferredAmount = amount`.
4. Cleared Balance Check: Released gift credits (D+2 business days for Pix) minus pending/paid payouts.
5. Operational Minimum: Amount >= `minPayoutAmountCents` (default R$ 5.00).
6. Compliance & Anti-fraud Hold: Security holding period satisfied or explicit Backoffice unlock.
7. Global Kill Switch: `isPayoutEnabled` in `platform_settings` must be active.

## Exception Flows
- Access Denied (`403`), Pix Key Missing (`400`), Insufficient Balance (`400`),
  Blocked by Compliance (`422`), Global Kill Switch Active (`422`),
  Gateway Failure (Asaas error marks payout as `FAILED` while preserving user balance).
```

### Mirroring the Same Discipline on the Frontend (`.screen.md` & `.component.md`)
In `FRONTEND-FESTDOCK`, the same contract-first model prevents UI/API drift:
- **16 `.screen.md` contracts:** define routing, SSR vs. CSR boundaries (critical for WhatsApp OpenGraph previews), Swagger DTO alignment, and **4 mandatory UI states** (*loading*, empty, error, success).
- **57 `.component.md` contracts:** every stateful/business-rule component (`*.component.tsx`, `src/modules/**/components/`, and `middleware.ts`) pairs with its co-located `.md` spec.

### From Markdown Docs to Deterministic Guardrails (Git Hooks & CI/CD)
Markdown contracts only matter in production when **deterministic scripts block violations automatically**. Both repositories enforce compliance at commit time and in GitHub Actions:

```yaml
# Excerpt from API-FESTDOCK/.github/workflows/ci.yml
- name: TypeScript typecheck
  run: npx tsc -p tsconfig.build.json --noEmit
- name: Unit tests (Jest)
  run: npm test
- name: Business contracts audit (.use-case.md)
  run: node .agents/skills/business-contract-auditor/scripts/audit.js
```

```yaml
# Excerpt from FRONTEND-FESTDOCK/.github/workflows/ci.yml
- name: ClientSec compliance audit
  run: npm run audit:clientsec
- name: Screen contracts audit (.screen.md)
  run: npm run audit:screens
- name: Component contracts audit (.component.md)
  run: npm run audit:components
- name: Design system audit
  run: npm run audit:design
```

Local `.githooks/pre-commit` hooks also run secret scanning (`pre-commit-guard.js`) plus static compliance checkers (`appsec-compliance-checker` blocking raw card data/PCI-DSS violations, SQLi, and `console.log`; `clientsec-compliance-checker` blocking `dangerouslySetInnerHTML` and leaked `NEXT_PUBLIC_*` secrets).

---

## 2. Multi-Agent Engineering Pipelines: Backend & Frontend

Instead of one monolithic prompt writing unchecked code, engineering execution is split into **explicit roles with separation of duties**, backed by role manuals in `.agents/` and deterministic CLI skills.

### Backend Multi-Agent Pipeline (`API-FESTDOCK/.agents/` — 7 Agents + 3 Skills)

| Agent | Spec File | Responsibility & Guardrail |
| :--- | :--- | :--- |
| **Orchestrator** | `orchestrator.md` | Breaks down tasks, coordinates the 6-stage sequence, and gates final delivery. |
| **Software Architect** | `arquiteto.md` | Owns Clean Architecture, SOLID, Bounded Contexts, UUID PKs, REST contracts, and writes `.use-case.md`. Never writes raw implementation code. |
| **Backend Developer** | `developer.md` | Implements NestJS 12, strict TypeScript (zero `any`), TypeORM, `class-validator` (`whitelist: true`), and Swagger decorators. |
| **Business Auditor** | `business-auditor.md` | **Immediate veto power.** Audits `.use-case.ts` vs. `.use-case.md` to eliminate AI rule hallucinations or missing invariants. |
| **Security Engineer** | `security.md` | Audits OWASP Top 10, IDOR ownership checks, parameterized SQL, Mass Assignment, AES-256-GCM, and PCI-DSS tokenization. |
| **QA / Test Engineer** | `tester.md` | Builds and executes Jest suites (unit, integration, and negative IDOR/401/403 security tests). |
| **Features Curator** | `features-curator.md` | Keeps `FEATURES.md` synced in plain product language after every release. |

**Backend Deterministic Skills:** `use-case-scaffolder`, `business-contract-auditor` (validates 100% parity across all 102 use cases), and `appsec-compliance-checker`.

```text
[Task] -> [1. Architect: Contracts & .use-case.md]
       -> [2. Developer: NestJS / TypeORM / Swagger]
       -> [3. Business Auditor: Veto if code != .use-case.md]
       -> [4. Security (AppSec): IDOR, SQLi, PCI-DSS, AES-256-GCM]
       -> [5. Tester: Jest 100% + Features Curator]
       -> [6. Orchestrator: DoD & Release]
```

### Frontend Multi-Agent Pipeline (`FRONTEND-FESTDOCK/.agents/` — 7 Agents + 5 Skills)

| Agent | Spec File | Responsibility & Guardrail |
| :--- | :--- | :--- |
| **Frontend Orchestrator** | `orchestrator.md` | Decomposes screens/flows and enforces the 6-phase audit sequence. |
| **Frontend Architect** | `arquiteto.md` | Defines SSR vs. CSR, state boundaries, API DTO alignment, and `.screen.md` / `.component.md` contracts. |
| **Senior Frontend Dev** | `developer.md` | Implements Next.js (App Router), React 19, strict TypeScript, Zod, Tailwind CSS, and TanStack Query. |
| **UX & Contract Auditor** | `ux-auditor.md` | Audits UI against `.screen.md`/`.component.md`, enforces the 4 UI states, and checks Swagger DTO sync. |
| **ClientSec Engineer** | `client-security.md` | Prevents XSS (`dangerouslySetInnerHTML`), token leaks, and sensitive `NEXT_PUBLIC_*` exposure. |
| **Brand Designer** | `brand-designer.md` | Enforces semantic design tokens (blocks arbitrary raw `#hex` values). |
| **QA / Test Engineer** | `tester.md` | Runs typecheck, build, mobile responsiveness checks, and Playwright E2E specs (`11` suites). |

**Frontend Deterministic Skills:** `component-scaffolder`, `screen-contract-auditor`, `component-contract-auditor`, `clientsec-compliance-checker`, and `festdock-design-system`.

---

## 3. Full `FESTDOCK/` AI-Native Workspace Structure (Company-in-a-Repo)

The same agent + deterministic-script governance extends from engineering into legal compliance, design, growth/video automation, local Docker rebuilds, and production SRE operations:

```text
FESTDOCK/
├── GEMINI.md                        # Root fullstack orchestration & single source of truth
├── PRODUCT.md / DESIGN.md           # Living product scope & design system specs
├── SYSTEM-MANUAL-QA.md              # End-to-end manual QA verification playbook
├── .codex/hooks.json                # Automated PostToolUse & Stop UI quality hooks
│
├── .agents/                         # 15 Ecosystem Agents + 10 Operational Skills
│   ├── sre-azure-monitor.md         # Production health monitoring, log triage & safe hotfixes
│   ├── docker-rebuilder.md          # Token-efficient selective dev container rebuilds
│   ├── legal-contract-drafter.md    # Brazilian legal drafting (LGPD, Marco Civil, CDC, Asaas/Bacen)
│   ├── legal-contract-auditor.md    # Independent legal compliance audit agent
│   ├── brand-designer.md / theme-designer.md
│   ├── investor-pitch-advisor.md
│   ├── social-media-strategist.md / video-content-creator.md
│   ├── agent-{instagram,tiktok,youtube,pinterest,facebook,twitter-x}.md
│   ├── teamwork/                    # Multi-agent collaboration specs (interviewer, sentinel)
│   └── skills/
│       ├── festdock-sre-azure/      # Deterministic production status/logs/restart CLI wrapper
│       ├── festdock-legal-intelligence/
│       ├── festdock-design-system/ / festdock-theme-designer/
│       ├── festdock-docker-rebuilder/
│       ├── festdock-social-media/ / remotion-motion-graphics/
│       ├── festdock-investor-pitch/
│       ├── llm-council/             # Multi-model deliberation for high-stakes decisions
│       └── impeccable/              # Continuous UI polish & audit tooling
│
├── API-FESTDOCK/                    # Backend (NestJS 12, PostgreSQL 16, Redis 7, Clean Arch)
│   ├── .agents/                     # 7 Backend Agents + 3 Deterministic Skills
│   ├── .githooks/pre-commit         # Secret guard + AppSec Compliance Checker
│   ├── .github/workflows/ci.yml     # Typecheck + Lint + Jest + 102-Contract Audit + Build
│   ├── docs/decisions.md            # 26 ADRs (incl. ADR-012, ADR-018, ADR-019)
│   └── src/modules/                 # 10 domain modules | 102 triads (.use-case.md/.ts/.spec.ts) | 144 specs
│
├── FRONTEND-FESTDOCK/               # Frontend (Next.js App Router, React 19, Tailwind, Multi-tenant)
│   ├── .agents/                     # 7 Frontend Agents + 5 Deterministic Skills
│   ├── .githooks/pre-commit         # Secret guard + ClientSec Compliance Checker
│   ├── .github/workflows/ci.yml     # Typecheck + Lint + 4 Automated Audits + Build
│   ├── e2e/                         # 11 Playwright E2E specs (Pix checkout, wallet RBAC, RSVP, multi-tenant)
│   └── src/                         # 16 .screen.md + 57 .component.md contracts
│
├── juridic/                         # Terms/Privacy drafts + regulatory references + audit-legal-terms.js
├── marketing/                       # Curated visual assets audited by Brand Designer
├── SocialMedia/                     # Remotion video studio + Double-Gate human-approved campaigns
└── investor/                        # Pitch & financial modeling artifacts
```

### Production Engineering Highlights
- **Multi-Tenant Routing & Conversion:** dynamic custom subdomains (`*.festdock.com`) and custom domains resolved via Next.js `middleware.ts` + Cloudflare for SaaS, with SSR OpenGraph generation for frictionless WhatsApp sharing and 1-click RSVP.
- **Payments & Financial Security:** Pix and card checkout via Asaas with PCI-DSS tokenization, idempotent webhooks, strict `financialOwnerId` RBAC isolation for payouts, **AES-256-GCM** authenticated encryption at rest for sensitive fields, Cloudflare Turnstile bot protection, PII-redacted structured logging (`nestjs-pino`), and Sentry error tracking.
- **Lean Cloud Operations:** containerized stack (NestJS, Next.js, PostgreSQL 16, Redis 7/BullMQ, WhatsApp integration) paired with Cloudflare R2 S3-compatible storage (zero egress fees) and deterministic SRE wrapper scripts that diagnose production state with minimal token overhead.

---

## 4. Live Product in Production

FestDock is not a toy demo — it is live in production:

- **Live Web Application:** [https://festdock.com](https://festdock.com)

> *Note: The source code repositories are private as FestDock is an active commercial SaaS. This document presents the verified architecture, real filesystem metrics, and sanitized excerpts from live contracts and CI pipelines; I am happy to walk through the codebase and agent workflows live during a technical interview.*
