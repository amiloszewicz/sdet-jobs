# 0003. Angular with server-side rendering, one Node process, Postgres

**Status:** accepted
**Date:** 2026-09-08
**Amended:** 2026-12-02. Context and Option A overstated what client rendering costs in
search. Corrected against Google's documentation. The decision did not change.

## Context

`docs/adr/0002` requires every paid listing to exist at a stable URL, server rendered,
carrying `JobPosting` JSON-LD and listed in the sitemap. That is the project's one
structural advantage over the incumbent, and it costs about a day.

A client-rendered single-page application would not be invisible to search. Google renders
JavaScript with an evergreen Chromium and reads JSON-LD that JavaScript adds to the DOM.
But a page waits in a rendering queue, "a few seconds, but it can take longer than that",
and "not all bots can run JavaScript". Google's own advice is that server-side or
pre-rendering "is still a great idea". Server rendering puts the markup in the first
response, so every crawler reads it on the first fetch. This comes from Google's
documentation, not from a measurement made here.

For this project the stronger reason is the tests. With the markup in the server response,
the CI check `0002` asks for is an HTTP request and an HTML parse, with no browser. With
client rendering, every such check needs a browser to run the page first. The test system
is the product here, so the cheaper test layer decides. This is reasoning, not a
measurement.

`docs/adr/0001` requires one deployable with enforced internal module boundaries.

`docs/design/DECISIONS.md` specifies a custom visual identity: Space Grotesk and IBM Plex,
a violet in `oklch`, tinted cards, badges, muting done with grey ink rather than opacity.
That is a designed surface, not a component-library surface.

Adam knows Angular and Angular Material. The project runs on evenings against an external
deadline, so familiarity is worth real money, but only where it does not fight the design.

Some work is not request-response: ingest on a schedule, expiry on a schedule, email.

Adam is applying primarily for QA and test automation roles, but Angular is a `direct`
skill on his CV (Votum, an MVP built solo) and TypeScript end to end is also `direct`
(Raynet, Votum). A stack choice that happens to demonstrate both, at no extra cost over
what the project needed anyway, widens which postings this project is honest evidence for,
without becoming a second learning project competing with the first.

## Decision

Angular with SSR (`@angular/ssr`). The same Node process that renders the application also
serves the API routes. One process, one deploy, modules separated inside it.

Postgres for storage.

Tailwind for styling. Angular CDK for behaviour only: overlay, focus trap, live announcer.
No Angular Material.

Scheduled work is triggered by GitHub Actions cron calling an authenticated endpoint, not
by a scheduler living inside the web process.

**Rendering mode is set per route, not once for the application.** Server rendering costs
something on every request, and only the pages a crawler must read are worth paying it for:

| Route | Who must see it | Mode |
|---|---|---|
| listing index | crawler and human | server |
| `/j/<id>/<slug>` | crawler and human | server |
| tier choice and buy form | human only | client |
| `/j/<id>/manage?t=` | only the holder of the link | client, `noindex` |

The management page is client rendered for a reason beyond cost: it is reached by a
capability token, so a server-rendered response is a response that could be cached
somewhere it should not be.

**Hydration stays on**, which is the default. It is what lets the browser adopt the HTML
the server produced instead of discarding and redrawing it. The failure mode to know is a
hydration mismatch: when the markup the browser computes differs from what the server
sent, Angular gives up and re-renders, silently throwing away the benefit that justified
this whole ADR. The usual causes are time, randomness, direct `window` access and invalid
HTML nesting. Time is handled by `clock.ts`, which was introduced in
`docs/architecture.md` for testability and turns out to serve this too.

**Incremental hydration is rejected.** It solves the cost of hydrating a large page, and
these pages are a list and a form. Adopting it would be the mistake in `0001` repeated one
layer down: reaching for a mechanism because it exists rather than because a requirement
forced it.

## Alternatives considered

### Option A: Angular SPA with no SSR

The default and the fastest first week. It does not save a server: the API, the Stripe
webhooks and the cron endpoint need a Node process regardless, so SSR adds only the
rendering, not a deployable.

It loses on two counts, neither fatal alone. Listings would still be indexed, but later,
and only by crawlers that run JavaScript, which weakens the one advantage `0002` relies on.
And every check of what a crawler sees would need a browser, which turns the
structured-data gate from a fast HTTP test into a slow browser test.

It is also the harder choice to reverse. Dropping SSR later is a configuration change.
Adding it later means auditing every component for code that assumes a browser during
initialization.

### Option B: separate API service plus an Angular front end

The conventional shape, and NestJS would be pleasant. It loses against `0001`: two
deployables, a network hop, CORS, and two sets of environment configuration, for a system
with tens of writes a month. Nothing about the workload asks for it.

### Option C: Angular Material

Genuinely attractive, because Adam already knows it and that buys speed. It loses because
the design is custom. Reaching this look through Material theming is more work than not
using Material, and the result is a fight with a design system rather than use of one.
The CDK is kept, because it provides accessibility primitives with no visual opinion,
which is exactly the part worth taking.

### Option D: SQLite

Sufficient for the volume, and simpler to run. It loses on the ingest side: raw payloads
from different sources have different shapes and belong in a JSON column, and text search
over listings arrives later. It is also the weaker answer to "what did you store it in and
why", which matters for a project whose purpose is to be discussed.

### Option E: an in-process scheduler

One dependency and no external moving parts. It loses because it ties scheduled work to
the lifetime of the web process, fails invisibly, and cannot be re-run by hand. A cron
workflow gives a log, a manual re-run and a failure notification for nothing, and is CI
practice Adam wants to build anyway.

## Consequences

**Easier:**
- The `0002` requirement is satisfied by construction rather than by remembering to.
- One deploy, one log stream, one configuration.
- The finished project is honest evidence for Angular and Node roles as well as SDET
  roles, at zero extra cost, because it is the same code either way. A .NET backend was
  considered for this reason and rejected: Adam has no .NET or C# on his CV, so it would
  have been a second skill started from zero rather than a wider frame on skills he
  already has evidence for, under the same 2026-11-06 constraint.
- A failed ingest is visible in the Actions tab with its output, and re-runnable in one
  click.
- The extraction path in `0001` still holds: `ingest` is already reached through an
  interface and over HTTP, so promoting it to its own process is a deployment change
  rather than a rewrite.

**Harder:**
- Every component must be safe to render on the server. `window` and `document` are not
  available during SSR, and hydration mismatches are a real and confusing class of bug.
- Tailwind is new, so the first week is slower than it would be with Material.
- The scheduled-work endpoint is an attack surface. It needs a real secret, rate limiting,
  and a test that it rejects an unauthenticated call.
- SSR raises the cost of a slow page: rendering happens on every request, so the list page
  with 65 listings has a server cost that a SPA would not have.

## Revisit when

- An ingest run approaches the GitHub Actions job time limit.
- SSR cold start becomes the dominant term in time to first byte.
- Ingest scheduling contends with request serving, which is the trigger already named in
  `0001` for extracting it.

## Source

- Angular, server-side and hybrid rendering:
  https://angular.dev/guide/performance
- Angular, SSR guide: https://angular.dev/guide/ssr
- Angular, hydration and the mismatch failure modes: https://angular.dev/guide/hydration
- Google, JavaScript SEO basics, the rendering queue and "not all bots can run JavaScript"
  (documentation, read 2026-12-02, not measured):
  https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics
- Google, structured data generated with JavaScript (documentation, read 2026-12-02, not
  measured):
  https://developers.google.com/search/docs/appearance/structured-data/generate-structured-data-with-javascript
- Angular CDK, behaviour without styling: https://material.angular.io/cdk/categories
- Postgres `jsonb`: https://www.postgresql.org/docs/current/datatype-json.html
- Tailwind: https://tailwindcss.com/docs/installation
- GitHub Actions, scheduled workflows:
  https://docs.github.com/en/actions/using-workflows/events-that-trigger-workflows#schedule
