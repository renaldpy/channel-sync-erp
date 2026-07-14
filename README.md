# Multi-Channel Inventory & Order Sync Engine

> Preventing overselling for e-commerce sellers running 2+ sales channels at once. A portfolio project built end-to-end like a product engineering effort, not a tutorial.

[![CI](https://img.shields.io/badge/CI-not_yet_configured-lightgrey)]() [![License](https://img.shields.io/badge/license-MIT-blue)]()

## The problem
Sellers on Shopify + Amazon + Etsy (etc.) keep separate stock counts per channel. Without fast, correct syncing, two channels can sell the same last unit: canceled orders, refunds, damaged seller ratings. See [the full project brief](docs/product/00-project-brief.md).

## Architecture
_Diagram added once implementation begins. Placeholder for a stock-sync sequence diagram covering the concurrent-sale scenario._

## Tech stack
- **Frontend:** Next.js / React
- **Backend:** NestJS
- **Database:** PostgreSQL
- **Cache / queue:** Redis, BullMQ

Full reasoning in [ADR-0001: Technology Stack](docs/adr/0001-technology-stack.md).

## Documentation
- [Project brief](docs/product/00-project-brief.md)
- [Requirements](docs/product/01-requirements.md)
- [Architecture Decision Records](docs/adr/)
- [Roadmap & milestones](docs/engineering/milestones-and-issues.md)

## Getting started
_Setup instructions added once the project skeleton exists (Milestone 1)._

## Status
🚧 In active development. Milestone 1: core domain model & stock engine.
