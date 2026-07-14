# Requirements: Multi-Channel Inventory & Order Sync Engine

**Status:** Draft v1
**Traces to:** `docs/product/00-project-brief.md`

## Functional Requirements

| ID | Requirement |
|---|---|
| FR-1 | System shall maintain a single authoritative stock count per SKU. |
| FR-2 | System shall accept stock-decrement events from multiple simulated channel adapters. |
| FR-3 | System shall guarantee at most one channel can successfully sell the last unit of a SKU when two decrement events race. |
| FR-4 | System shall propagate updated stock levels to all connected channel adapters after any change. |
| FR-5 | System shall ingest orders from channel adapters and persist them with a status lifecycle: received → allocated → fulfilled → shipped, plus canceled/failed. |
| FR-6 | System shall route each order to the correct stock allocation, decrementing inventory transactionally with order creation. |
| FR-7 | System shall detect and flag an oversell event if one occurs, for observability/testing of the FR-3 guarantee. |
| FR-8 | System shall expose a seller dashboard showing current stock, per-channel sync status, and the live order queue. |
| FR-9 | System shall log every stock mutation with source, timestamp, and resulting quantity (audit trail). |
| FR-10 | System shall support at least 3 simulated channel adapters running concurrently. |

## Non-Functional Requirements

| ID | Requirement |
|---|---|
| NFR-1 (Consistency) | Stock decrements must be atomic and serializable per SKU. Correctness over latency for this operation. |
| NFR-2 (Performance) | Dashboard reflects a stock change within 2s of the underlying event under normal load. |
| NFR-3 (Reliability) | A crashed reconciliation job must be safely retryable without double-decrementing stock (idempotency). |
| NFR-4 (Observability) | Every stock mutation and order state transition must be traceable via logs/audit trail. |
| NFR-5 (Security) | All webhook/channel-adapter endpoints must validate a signed payload or shared secret before accepting events. |
| NFR-6 (Maintainability) | Core domain logic (stock engine, order routing) must be unit-testable independent of the HTTP/webhook layer. |
| NFR-7 (Testability) | The FR-3 race condition must be reproducible in an automated test, not just demoed manually. |

## Prioritization (MoSCoW)

- **Must:** FR-1, FR-2, FR-3, FR-5, FR-6, FR-9, NFR-1, NFR-3, NFR-6, NFR-7
- **Should:** FR-4, FR-7, FR-8, NFR-2, NFR-4, NFR-5
- **Could:** FR-10, multi-warehouse routing (stretch), demand forecasting (stretch)
- **Won't (v1):** accounting, HR, CRM/marketing, real payment processing

## Key user stories (acceptance criteria in Given/When/Then)

**US-1: Prevent overselling on concurrent sales**
As a seller, I want the system to prevent two channels from selling the same last unit at once, so I never have to cancel an order due to a stock conflict.
- Given a SKU has exactly 1 unit in stock
- When two channel adapters submit a sell event for that SKU within the same 100ms window
- Then exactly one sale is accepted and persisted, the other is rejected with a clear "out of stock" response
- And the audit log records both attempts and the resolution

**US-2: Idempotent reconciliation retry**
As the system, I want a crashed reconciliation job to be safely retried, so stock counts never get double-decremented.
- Given a reconciliation job partially completes and then crashes
- When the job is retried
- Then the final stock count is identical to what a single successful run would have produced

**US-3: Seller visibility into sync status**
As a seller, I want to see the sync status per channel, so I know if a channel's stock data is stale.
- Given a channel adapter hasn't confirmed a sync in over 5 minutes
- When I view the dashboard
- Then that channel is visibly flagged as "sync delayed"

More stories get added issue-by-issue as each milestone starts. A requirements doc that's "finished" on day one is usually a sign nobody's actually building yet.

## Traceability
FR-1/2/3/9 directly implement the demo scenario defined in the project brief's Success Criteria. Every GitHub issue in the milestone backlog references the FR/NFR ID it satisfies.
