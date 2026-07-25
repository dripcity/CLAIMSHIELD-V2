# Phase 1 — Authentication, Roles, and Onboarding

## Preconditions
- Phase 0 acceptance checklist fully passed.

## When to use this file
Immediately after Phase 0 is approved. This is the first feature-building phase.

## Phase Kickoff Prompt (paste into Codex)

```
Continue work on ClaimShield DV v2.0 per docs/PRD.md section 6.1 (Multi-Audience Authentication
and Onboarding) and the Codex Build Prompt section "1. Authentication and account registration."

Scope for THIS phase only — do not build anything outside this list:
1. Role-based account types: individual consumer, body shop, attorney, appraiser, internal admin.
2. Distinct sign-up/sign-in flows and onboarding sequences per account type, using InsForge auth
   as the identity provider.
3. Organization/team support for professional accounts (multiple staff under one business).
4. Capture of the user's state early in onboarding, stored on the user/organization record.
5. Secure, modern auth practices (session handling, password policies, protected routes).

Process:
1. First, produce a written plan: data model for users/roles/organizations, the auth flow per
   account type, and how state-capture integrates into onboarding. Stop and wait for my approval.
2. After I approve, implement it.
3. Before declaring this phase done, run lint/typecheck and any tests you've written, and give me
   a summary of what was built, what was tested, and any assumptions you made.
4. Do NOT start on data model for vehicles/accidents/claims, legal library, or any other phase —
   that comes later.
```

## Acceptance Checklist
- [ ] All 5 account types can sign up and sign in through distinct flows.
- [ ] Organization/team accounts work for at least one professional type.
- [ ] User's state is captured and stored during onboarding.
- [ ] Role-based access control gates navigation/pages appropriately.
- [ ] Lint/typecheck pass; Codex reported test coverage for auth logic.
