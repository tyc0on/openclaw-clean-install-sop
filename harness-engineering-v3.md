# Harness Engineering

Agent-first engineering doctrine for projects that start small and may grow large.
Inputs: Ryan Lopopolo's harness-engineering article, talk, and interview; field feedback from small and large repos.

## 1. Doctrine

Humans steer. Agents execute.
Code is cheap. Accepted code is expensive.
Scarce resources: human judgment, human time, model attention, context window, acceptance confidence.
A harness is everything around the agent that helps it do the full job: repo shape, docs, validation, local runtime, tools, review loops, proof, cleanup.
Default rule:

> Start brutally small. Escalate only when repeated pain proves the next layer is worth it.

## 2. Non-Negotiables

- `AGENTS.md` is a map, not a manual.
- Durable knowledge lives in the repo, close to code.
- Every repo has one command that proves basic health.
- Every change leaves proof.
- Repeated review feedback becomes a guardrail.
- Do not add docs, personas, skills, or CI jobs without a pain trigger.
- Delete stale harness. Ceremony is slop too.

## 3. Default Scaffold

For a new or small project, start here and stop:

```text
AGENTS.md
ARCHITECTURE.md
README.md
scripts/validate.sh
```

Optional only when immediately useful:

```text
docs/exec-plans/active/<task>.md
docs/quality.md
docs/runbook.md
```

Do not add a full `skills/`, `docs/quality/`, `docs/review-personas/`, observability stack, review-agent fleet, or CI control plane until the repo earns it.
Small projects need clarity, not infrastructure cosplay.

## 4. Maturity Ladder

Pick harness size by repo maturity. Do not jump levels because another repo needed more structure.

### Level 0 — Scratch

Experiments and throwaway scripts.
Required: `README.md` and one validation command.
Forbidden: plans, personas, skills, doc tree.
Escalate when the work will be reused or continued by another agent/human.

### Level 1 — Seed Repo

New products and narrow systems.
Required:

```text
AGENTS.md
ARCHITECTURE.md
README.md
scripts/validate.sh
```

Add an exec plan only for multi-step work that must survive context loss.
Escalate when review comments repeat, validation is ambiguous, or user-facing behavior exists.

### Level 2 — Product Repo

Repos with users, deploys, or recurring change types.
Add only what pays now:

```text
docs/quality.md
docs/runbook.md
docs/exec-plans/active/
PR proof checklist
1-2 review personas
```

Good first personas: reliability, product/user-journey quality, security/privacy if sensitive data exists.
Escalate when there are multiple domains, repeated cross-cutting failures, merge conflicts, or expensive QA.

### Level 3 — Program Repo

Multi-app, multi-service, or multi-repo systems.
Add:

```text
docs/runbooks/
docs/quality/
docs/review-personas/
docs/references/
docs/generated/
tools/harness-checks/
source-code tests
CI proof gates
```

The harness should reduce coordination cost across domains, not standardize for aesthetics.
Escalate when agents need to run UI flows, inspect local runtime state, or reason across logs/metrics/traces.

### Level 4 — Agent Factory

High-throughput systems where agents open many PRs and humans are no longer the main implementers.
Add:

```text
worktree-local app boot
agent-readable UI inspection
agent-readable logs, metrics, traces
review agents in CI
recurring garbage-collection agents
skills for local dev, UI proof, observability, release proof
```

This is the million-line-codebase layer. It is not the default.

## 5. Escalation Triggers

Add harness only when pain repeats. Prefer the smallest durable fix.

| Pain | Smallest useful addition |
| --- | --- |
| Agent misses setup | Fix `README.md`; improve `scripts/validate.sh` |
| Agent edits wrong area | Clarify `ARCHITECTURE.md` boundaries |
| Same review comment twice | Add rule, lint, source test, or reviewer prompt |
| Helper/schema duplicated | Add canonical helper/schema and source-code test |
| User-facing change is hard to trust | Add tiny QA plan |
| Deploy/failure flow is tribal | Add one runbook |
| Merge conflicts repeat | Split by domain; shrink PR scope |
| UI behavior cannot be proven | Add Playwright, screenshot, or DOM proof |
| Runtime behavior is opaque | Add logs first; metrics/traces only if needed |
| Docs rot | Add freshness check or delete docs |
| PRs stall on human review | Add one focused review persona |
| Stale variants multiply | Garbage collect and add canonical-pattern checks |

Never add the max-scale solution first.

## 6. De-Escalation Triggers

Remove harness when it stops paying rent.
Delete or collapse anything that has not been used in a month, duplicates another source of truth, gives generic advice, cannot be validated, makes small changes feel large, or exists only because another repo needed it.
A stale harness is worse than no harness because it misdirects agents with confidence.

## 7. Core Files

### `AGENTS.md`

Keep it under one screen if possible.

~~~md
# AGENTS.md

## Read First
- `ARCHITECTURE.md` for system shape.
- `README.md` for setup.
- `docs/quality.md` only for user-facing or risky changes.
- `docs/runbook.md` only for deploy/ops/failure work.

## Validate
Run `./scripts/validate.sh`.

## Rules
- Prefer existing patterns over new abstractions.
- Keep changes narrow.
- Do not invent hidden dependencies.
- Add proof in the PR: commands run, outputs observed, risks remaining.
- If the same problem appears twice, propose a guardrail instead of another patch.
~~~

If `AGENTS.md` becomes an encyclopedia, split it. If the split docs are not used, delete them.

### `ARCHITECTURE.md`

Short enough that an agent always reads it.

~~~md
# Architecture

## Purpose
What this repo does.

## Shape
Main directories and ownership.

## Flow
Important path from input to output.

## Boundaries
What must not import, call, mutate, or know about what.

## Canonical Patterns
The blessed way to do common things.

## Hazards
Where mistakes create user pain, data loss, noise, cost, or security risk.
~~~

### `scripts/validate.sh`

One health command. It should fail loudly and explain next steps.
Small repos: format, lint, test, smoke check.
Large repos may add schema drift, architecture boundaries, source-code tests, Playwright journeys, security checks, and doc freshness.
If a required binary is missing, validation must fail hard. A guardrail that silently skips is theater.

## 8. Just-in-Time Context

Do not front-load every instruction.
Agents need the right text at the right time:

- `AGENTS.md` at task start,
- `ARCHITECTURE.md` when choosing where to change code,
- lints/tests when code violates a rule,
- QA plans when user behavior changes,
- runbooks when deployment or incidents are involved,
- review personas after a patch exists,
- generated docs when schemas or APIs matter.

Good harnesses prompt-inject through tools, errors, tests, review comments, and PR templates.
Bad harnesses dump everything into the first prompt.

## 9. Proof Templates

Use these only when the change earns them.

### Exec Plan

Use when the task spans sessions, ordering matters, acceptance is subtle, or multiple agents will execute it.

~~~md
# Plan: <name>
## Goal
## Constraints
## Steps
1.
2.
3.
## Acceptance
- command/proof:
- user-visible result:
- risks:
~~~

Do not ask for a giant plan you will not read. For large work, merge the plan first, then execute from it.

### QA Plan

Use when a change affects user trust, money, auth, data, notifications, founder output, or critical journeys.

~~~md
# QA Plan
## User Journey
## What Could Break
## Proof Required
- commands:
- screenshot/video/log/output:
- before/after diff:
## Release Risk
## Rollback / Mitigation
~~~

### PR Proof

A PR should answer acceptance, not narrate effort.

~~~md
## Changed
## Why
## Proof
- command:
- result:
- artifact/log/screenshot:
## Risks
## Follow-up
~~~

### Review Persona

Start with one. Add another only when human review keeps repeating that lens.

~~~md
# Review Persona: <name>
## Blockers
Things that stop merge.
## P2 Findings
Things worth fixing before merge.
## Ignore
Things this persona must not bikeshed.
## Evidence
Docs, tests, runbooks, or examples this persona should use.
~~~

Good personas are narrow: reliability, product quality, security/privacy, frontend architecture, worker/runtime safety.
Bad personas are generic: senior engineer, best practices, code quality.

## 10. Guardrails

Source-code tests assert code shape, not just behavior.
Use them when agents produce locally coherent but globally bad patches.
Examples: oversized files, forbidden imports, duplicate schemas/helpers, direct network calls without timeout/retry, raw access to unvalidated external data, stale generated docs, migrations without schema docs, public APIs imported through private paths.
Error messages should be instructions:

```text
Do not call fetch directly here.
Use src/net/request.ts so timeouts, retries, telemetry, and auth headers stay consistent.
```

A failing test is a prompt at the exact moment the agent needs it.

## 11. Skills

A skill is an agent-facing procedure for a recurring job.
Prefer 5-10 strong skills over brittle micro-skills.
Good skills hide changing implementation details: start local app, run validation, inspect UI, inspect logs, prepare release proof, update generated docs.
Do not create a skill for something a short command already explains.

## 12. Observability

Make the thing being changed visible to the agent.
Escalate gradually:

1. command output,
2. structured logs,
3. screenshots or DOM snapshots,
4. local smoke tests,
5. metrics,
6. traces,
7. isolated per-worktree observability.

Do not build a telemetry stack for a repo that only needs a heartbeat script.
For large systems, agent-readable observability lets the agent reproduce, inspect, fix, and re-run without human dashboard babysitting.

## 13. Garbage Collection

Agents copy what exists. Bad patterns replicate.
When slop repeats: collect repeated review comments/failures, name the mistake class, add the smallest durable guardrail, migrate existing code, add a check, delete stale variants and docs.
Friday cleanup is useful. Automated cleanup is better. No cleanup is fatal.

## 14. Locality and Sameness

Agents perform better when the repo is predictable.
Prefer one way to validate, call external services, define schemas, write migrations, structure packages, add checks, and locate each domain.
Large refactors are cheaper now. Use agents to finish migrations instead of leaving half-patterns forever.
But sameness is not ceremony. A tiny repo can be simple without being over-abstracted.

## 15. Bootstrap Prompt

```text
Create a minimal agent-first scaffold:
- README.md with setup and one validation command
- AGENTS.md as a short map
- ARCHITECTURE.md with purpose, shape, flow, boundaries, hazards
- scripts/validate.sh that fails loudly
- minimal app/test structure for the chosen stack
Do not add extra docs, personas, skills, or CI unless needed for the first working slice.
```

After the first slice works, add harness only when a trigger fires.

## 16. Retrofit Order

For an existing project, do not paste this doctrine in and call it done.

1. Find the current validation command.
2. Make it one obvious script.
3. Write or shrink `AGENTS.md`.
4. Write or shrink `ARCHITECTURE.md`.
5. Identify the top three repeated failures.
6. Add the smallest guardrail for one failure.
7. Repeat only if it saves attention.

Small repo goal: fewer decisions.
Large repo goal: less coordination cost.

## 17. Adoption Test

Before adding any harness piece, answer:

```text
What repeated pain does this remove?
Who or what will read/run it?
How will we know it worked?
What existing thing can be deleted or simplified?
What is the smallest version that helps today?
```

If the answers are weak, do not add it.

## 18. Operating Modes

**Build mode:** greenfield work. Minimal scaffold, fast validation, clear architecture.
**Product mode:** real users. Add QA, runbooks, PR proof, and review lenses around trust boundaries.
**Scale mode:** throughput and entropy are the bottlenecks. Add source-code tests, review agents, skills, generated docs, observability, and recurring garbage collection.
A repo may move between modes. The harness should move with it.

## 19. Compact Takeaway

The harness exists to make agents more independent without making humans less in control.
Winning pattern:

```text
small map
+ repo-local truth
+ one validation command
+ just-in-time guardrails
+ proof in PRs
+ repeated-pain escalation
+ regular deletion
```

Do not worship the million-line version. Earn it.
