# ADR-0001: Technology Stack

**Status:** Accepted
**Date:** July 2026
**Context:** Multi-Channel Inventory & Order Sync Engine (see `docs/product/00-project-brief.md`)

## Problem
Need a stack for a solo, 2-month build of a webhook/event-heavy backend (channel sync, order ingestion) with a relational core (stock counts, orders) and a lightweight seller-facing dashboard, optimized for both technical fit and internship-application relevance.

## Options considered

### Option A: TypeScript end-to-end (Next.js/React + NestJS + PostgreSQL)
- **Pros:** One language across the stack, which matters for solo velocity; Node's event loop is a strong technical fit for I/O-heavy webhook/API workloads; NestJS's module/DI structure demonstrates layered, testable architecture, the same shape interviewers expect from Spring; TypeScript's static typing catches integration bugs early; React/Next.js is the single most requested frontend skill in internship listings.
- **Cons:** Not the traditional "enterprise ERP" language; CPU-bound work (heavy reconciliation math) isn't Node's strength, though this project isn't expected to hit that ceiling.

### Option B: Python (FastAPI + PostgreSQL + Celery)
- **Pros:** FastAPI's async support and Pydantic validation are excellent for webhook ingestion; Python is broadly required in internship JDs; lower ramp-up cost given existing Python project experience.
- **Cons:** Two languages in play if the frontend stays React/JS; Celery adds operational complexity for background jobs relative to Node's ecosystem for this specific workload shape.

### Option C: Java/Spring Boot or C#/.NET
- **Pros:** Closest to how real enterprise ERPs are actually built; strong OOP/DI discipline; well-regarded by traditional enterprise recruiters.
- **Cons:** More boilerplate and slower solo iteration; steeper ramp-up if not already fluent; highest risk of the 2-month clock running out before the interesting distributed-systems part gets built.

## Decision
**Option A: TypeScript end-to-end.** Next.js (frontend) + NestJS (backend) + PostgreSQL, with Redis for idempotency/caching and BullMQ for background reconciliation jobs.

## Reasoning
The core technical problem here is I/O-bound: webhooks, concurrent stock decrements, background reconciliation. Node's model fits that shape, and it isn't just a resume-convenience pick. NestJS's DI/module system makes the ADR-and-testing story look like a layered backend rather than a script. One language end-to-end maximizes solo velocity, which matters more than usual given the parallel documentation/testing/CI-CD workload already planned.

PostgreSQL (not a NoSQL store) is a deliberate choice, not a default: stock counts and orders are exactly the kind of data where ACID transactions and row-level locking are wanted, not eventual consistency. That distinction is itself a good interview story about knowing when *not* to reach for eventual consistency.

## Trade-offs accepted
- Passing on the "closer to enterprise ERP" signal that Java/Spring would give.
- Node is not the obvious choice for future CPU-heavy analytics; if that need shows up, it's an explicit re-evaluation point, not a silent workaround.

## Future considerations
- Revisit if a stretch goal requires heavy computation (e.g. demand forecasting): a small Python service for that specific piece would be a defensible addition, not a full rewrite.
- If channel integrations go live later, reassess whether NestJS's built-in queue/module patterns are sufficient or a dedicated event bus is warranted.
