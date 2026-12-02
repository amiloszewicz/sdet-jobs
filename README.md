# sdet-jobs

A job board for test automation and SDET roles. Domain not yet bought. Listings are collected
from public feeds, deduplicated, and shown for free with an outbound link. Paid listings
sit above that layer with a page of their own.

## Read in this order

1. **`docs/adr/`** decides the architecture, and only the architecture. Each ADR ends
   with a `Source` section, so a decision can be checked against what it was based on
   rather than taken on trust. `docs/adr/README.md` says how one gets written.
2. **`docs/architecture.md`** says which folder holds what, and the three rules that keep
   it from rotting.
3. **`docs/conventions.md`** covers naming, comments, testing style and commit scope,
   the judgment calls lint and `tsc` cannot make for you.

## Why this exists

Two goals, in this order.

**A portfolio project that generates interview answers.** Most portfolio projects are a
login form and a CRUD list, which is why they are indistinguishable from each other. This
one has three properties that are rare and that an interviewer can dig into:

- **money**: webhook idempotency, replay, out-of-order delivery, and entitlement derived
  from a settled payment rather than from client input
- **time**: a listing expires on a date, so the clock has to be controllable in tests
- **dirty data**: deduplication across sources, which is the actual hard part of aggregation

**A tool for the job search that produced it.** The collector gathers SDET postings from
several sources into one deduplicated list. That is work that has to happen anyway.

Revenue is a third-order concern and is not a premise of this project.

## Stack

Angular with SSR, one Node process serving both the rendered application and the API,
Postgres, Tailwind, GitHub Actions for CI and for scheduled work. Reasoning and rejected
alternatives in `docs/adr/0003`. No microservices, `docs/adr/0001`.

## State

Nothing built. The next move is to get an ugly public URL up before any feature exists.
