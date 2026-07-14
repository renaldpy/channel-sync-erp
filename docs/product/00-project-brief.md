# Project Brief: Multi-Channel Inventory & Order Sync Engine

**Status:** Draft v1
**Date:** July 2026

## Problem
Small and mid-sized e-commerce sellers increasingly sell across multiple channels at once: their own Shopify store, Amazon, Etsy, TikTok Shop, and others. Each channel keeps its own copy of stock counts. Without fast enough syncing, the same item can sell out on two channels at once, leading to canceled orders, refunds, and damaged seller ratings. Full ERPs (NetSuite, Odoo) solve this but are heavyweight, expensive, and overkill for a 5–20 SKU seller.

## Target user
A seller running 2+ sales channels simultaneously, holding physical or dropship inventory, who currently reconciles stock manually or via spreadsheets.

## Scope (v1, next 8 weeks)
- **Inventory & multi-channel stock sync engine.** Single source of truth for stock, propagated to connected channels, with explicit conflict handling when two sales land on the same SKU near-simultaneously.
- **Order management & fulfillment routing.** Orders ingested from channels (via webhook or simulated feed), routed to the correct stock location, tracked through fulfillment status.
- **Minimal seller dashboard.** Visibility into current stock, sync status, order queue. Enough UI to demo the engine, not a full storefront.

## Explicitly out of scope (v1)
Accounting/bookkeeping, HR, CRM/marketing automation, tax/compliance, real payment processing (stubbed), true multi-warehouse routing (stretch only, see below).

## Why this niche (alternatives considered)
| Option | Pros | Cons | Verdict |
|---|---|---|---|
| Subscription box / recurring billing | Interesting billing-cycle state machine | Billing correctness is a rabbit hole with a low interview-story ceiling | Passed |
| Dropshipping / supplier routing | Third-party API integration challenge | Hard to demo credibly without live supplier accounts | Passed |
| **Multi-channel inventory sync** | Forces a hard, well-known CS problem (race conditions / consistency on stock decrements) that maps directly to system-design interview questions; demo-able with simulated channels | Needs a believable channel simulation since we won't have live Shopify/Amazon seller accounts | **Selected** |

## Success criteria for the portfolio
A reviewer should be able to watch two simulated "channels" try to sell the last unit of the same SKU at nearly the same time, see the engine correctly allow exactly one sale and reject/queue the other, and read an ADR explaining why the system behaves that way.

## Stretch goals (optional, won't jeopardize the timeline)
- True multi-warehouse stock routing
- Real webhook integration with one live channel (e.g. a Shopify dev store)
- Full event log / audit trail for every stock mutation

## Open questions
- Exact simulated-channel design (how many "channels," how realistic the webhook shapes need to be)
- Whether a demand-forecasting stretch feature is worth a small Python service later (see ADR-0001, Future considerations)
