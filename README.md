# ClaimShield DV v2.0

A nationwide AI-powered SaaS platform that helps vehicle owners and industry professionals document, calculate, and pursue diminished value (DV) claims after an accident.

## Quick Start

This repository follows a **phased build program** with 10 phases (Phase 0 through Phase 9), each with explicit checkpoints and acceptance criteria. **Do not skip phases or combine them** — each checkpoint is designed to prevent compounding architecture mistakes.

### Before You Begin

Ensure the following are in place:
- Local repo `claimshield-v2` exists and is a working Next.js app
- InsForge cloud project for ClaimShield v2.0 exists
- InsForge CLI is logged in and the repo is linked (`.insforge/project.json` exists)
- `@insforge/sdk` is installed
- `.env.local` contains `NEXT_PUBLIC_INSFORGE_URL` and `NEXT_PUBLIC_INSFORGE_ANON_KEY`
- `docs/PRD.md` contains the full PRD (use the attached PRD file, unedited)

### Phase Structure

| Phase | File | Scope |
|-------|------|-------|
| 0 | [01-PHASE0-SCAFFOLDING.md](docs/phases/01-PHASE0-SCAFFOLDING.md) | Repo, InsForge link, AGENTS.md, plan structure |
| 1 | [02-PHASE1-AUTH-ONBOARDING.md](docs/phases/02-PHASE1-AUTH-ONBOARDING.md) | Roles, auth, org/team accounts, onboarding |
| 2 | [03-PHASE2-DATA-MODEL.md](docs/phases/03-PHASE2-DATA-MODEL.md) | Core schema: users, vehicles, accidents, claims, states |
| 3 | [04-PHASE3-LEGAL-LIBRARY.md](docs/phases/04-PHASE3-LEGAL-LIBRARY.md) | 50-state legal content + admin CMS |
| 4 | [05-PHASE4-INTAKE-WIZARD.md](docs/phases/05-PHASE4-INTAKE-WIZARD.md) | Guided intake flow + document/photo AI extraction |
| 5 | [06-PHASE5-VALUATION-ENGINE.md](docs/phases/06-PHASE5-VALUATION-ENGINE.md) | Market comps + valuation/severity calculation |
| 6 | [07-PHASE6-REPORT-GENERATION.md](docs/phases/07-PHASE6-REPORT-GENERATION.md) | AI narrative + PDF report + demand letter |
| 7 | [08-PHASE7-PAYMENTS.md](docs/phases/08-PHASE7-PAYMENTS.md) | Pay-per-report + subscriptions + billing |
| 8 | [09-PHASE8-CASE-MGMT-REFERRALS.md](docs/phases/09-PHASE8-CASE-MGMT-REFERRALS.md) | Case tracking, referrals, notifications |
| 9 | [10-PHASE9-EDUCATION-ADMIN.md](docs/phases/10-PHASE9-EDUCATION-ADMIN.md) | Education hub + admin/ops tooling |

## How to Use This Repository

1. **Start with Phase 0**: Open `docs/phases/01-PHASE0-SCAFFOLDING.md` and follow the Phase Kickoff Prompt with Codex.
2. **Run phases in strict order**: Do not skip or combine phases. Each phase has:
   - A kickoff prompt (paste into Codex)
   - An acceptance checklist (verify before proceeding)
   - An explicit stopping point
3. **Review between phases**: Always walk through the acceptance checklist before starting the next phase.
4. **Pause for blockers**: If Codex hits a real blocker (missing credential, ambiguous decision), resolve it and resume — this is expected and correct.

## Repository Structure

```
docs/
  PRD.md                    # Full product requirements (reference only)
  DECISIONS.md              # Architecture decisions log
  PROJECT-BRIEF.md          # High-level project context
  phases/
    01-PHASE0-SCAFFOLDING.md
    02-PHASE1-AUTH-ONBOARDING.md
    03-PHASE2-DATA-MODEL.md
    04-PHASE3-LEGAL-LIBRARY.md
    05-PHASE4-INTAKE-WIZARD.md
    06-PHASE5-VALUATION-ENGINE.md
    07-PHASE6-REPORT-GENERATION.md
    08-PHASE7-PAYMENTS.md
    09-PHASE8-CASE-MGMT-REFERRALS.md
    10-PHASE9-EDUCATION-ADMIN.md
    
app/                       # Next.js App Router
lib/                       # Shared utilities, types, services
components/                # Reusable React components
public/                    # Static assets
plans/                     # Phase plans and summaries (auto-generated)
AGENTS.md                  # Instructions for future Codex agents
```

## Key Principles

- **Plan first, build second**: Every phase requires an explicit written plan before implementation.
- **Stop at checkpoints**: Do not proceed to the next phase until the acceptance checklist passes.
- **No fabricated content**: Never generate legal, medical, or financial claims without flagging for human review.
- **Single backend**: Always use the linked InsForge project — do not provision alternate backends.
- **State accuracy matters**: The legal content carries real liability exposure; treat Codex output as a reviewed DRAFT, not ground truth.

## Stack

- **Runtime**: Next.js (App Router)
- **Language**: TypeScript
- **Backend**: InsForge (database, auth, storage)
- **Testing**: (to be defined per phase)

---

**Start here:** [Phase 0 — Environment, Repo, and InsForge Scaffolding](docs/phases/01-PHASE0-SCAFFOLDING.md)
