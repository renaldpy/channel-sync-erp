# Engineering Roadmap: Milestones & Issue Backlog

## Branch strategy
Trunk-based: short-lived feature branches off `main`, one PR per issue, squash-merge. Even solo, every PR gets a self-review pass before merge. The habit matters more than the audience.

## PR self-review checklist
- [ ] Tests cover the new/changed behavior
- [ ] No secrets or config committed
- [ ] Linked to its issue (references FR-/NFR- ID)
- [ ] Relevant doc updated if behavior changed

## Milestones

### Milestone 1: Core domain model & stock engine
- #1 NestJS + PostgreSQL project skeleton
- #2 SKU/stock domain model (FR-1)
- #3 Atomic stock-decrement with race-condition handling (FR-3, NFR-1)
- #4 Automated test reproducing the concurrent-sale race condition (NFR-7)
- #5 Audit log for stock mutations (FR-9, NFR-4)

### Milestone 2: Order ingestion & routing
- #6 Channel adapter interface + 3 simulated adapters (FR-2, FR-10)
- #7 Order ingestion endpoint with signed-payload validation (FR-5, NFR-5)
- #8 Order-to-stock allocation, transactional (FR-6)
- #9 Idempotent reconciliation job + retry test (FR-7, NFR-3)

### Milestone 3: Dashboard
- #10 Stock + sync status view (FR-8, NFR-2)
- #11 Order queue view
- #12 "Sync delayed" flag (US-3)

### Milestone 4: Testing, CI/CD, deployment
- #13 CI pipeline (lint, test, build) on PR
- #14 Deploy pipeline to a staging environment
- #15 Load test / demo script for the race-condition scenario

### Milestone 5: Docs & polish
- #16 Architecture diagram
- #17 README pass with screenshots/demo GIF
- #18 Retrospective + known limitations doc

## Issue template
Paste into `.github/ISSUE_TEMPLATE/feature.md`:

```
---
name: Feature
about: A scoped piece of work tied to a requirement
---

**Requirement(s):** FR-/NFR- reference
**Description:**
**Acceptance criteria:**
- [ ]
**Notes:**
```
