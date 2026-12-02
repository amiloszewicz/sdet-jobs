# Where things live

One Node process. Angular renders the pages on the server, the same process answers the
API calls, and four server modules hold the domain logic. This file says which folder
holds what, and why the split falls where it does.

If you cannot decide where a new file goes, that usually means it belongs to a module that
does not exist yet, or it belongs in two places and needs splitting.

```
src/
  app/                     Angular. Runs twice: on the server to produce HTML, then in
                           the browser to take over interactivity.
    core/                  app-wide singletons: HTTP interceptors, config tokens.
                           Imported once, never twice.
    shared/                dumb reusable UI with no knowledge of the domain:
                           badge, tag chip, card shell, money and date formatting.
    features/              one folder per screen group, matching the mockups
      listings/            list page (6a/8a), listing page (5b)
      buy/                 pricing (15g/15a/9a), form (3a/3d/9b), preview (5b1/5b2/8b1),
                           confirmation (5c/5d/9c, 15b monthly)
      manage/              token-gated management page (10b/10c)

  server/                  the Node side. Never imported by anything under app/.
    modules/               the four modules from ADR 0001. The lint rule lives here.
      listings/            publish, expire, query. Owns the listing table.
                           schema-org.ts maps a listing row to JobPosting JSON-LD (T1.5).
                           One file, because it has one owner and one authoritative source
                           to stay in sync with: schema.org/JobPosting.
      ingest/              fetch from sources, normalise, deduplicate.
                           sources/one-file-per-source.ts, each exposing the same
                           `fetch(): RawListing[]` shape. Adding a fifth source is a new
                           file here, not a change to dedup or to any existing source.
      payments/            Stripe, webhook handling, entitlement from settled payment.
      notifications/       email out.
    shared/                things every module may use:
      db.ts                the database client
      clock.ts             see below. The most important file in the project.
      config.ts            environment variables, validated once at boot
      logger.ts

  db/
    migrations/            numbered, forward-only, run in CI and on deploy

tests/
  unit/                    pure functions. No database, no network, no browser.
  api/                     Playwright request fixture. HTTP in, JSON out, no browser.
  e2e/                     Playwright with a browser. Whole journeys only.
  perf/                    k6 scripts. Two only. In R3, concurrent webhook delivery
                           against the payments endpoint: idempotency under concurrency,
                           not just in sequence. In R6, a short VU ramp against the list
                           page: a realistic traffic spike, not sustained load this board
                           does not have.
  pages/                   Page Objects, one per screen group, mirroring
                           app/features/. Locators and actions only — a Page Object
                           has no assertions, the test judges (T1.9).
  clients/                 API Facades, one per endpoint tested as an API rather than
                           through the browser — e.g. the client wrapping `/out/<id>`
                           (T1.11b). Same shape as a Page Object, for HTTP instead of UI.
  data/
    builders/              Test Data Builders — `ListingBuilder` and later ones, so a
                           test states only the field it cares about (T1.11).
  fixtures/
    test.ts                the composition root: every Page Object and API client
                           arrives in a test as a typed argument, constructed once. No
                           `new` in a spec file (T1.10). This is what the test-side
                           Dependency Rule in T0.10 enforces the use of.
    dedup/                 the labelled pairs. The scoreboard for R2.

docs/
  adr/                   architecture decisions, each with its Source links
    README.md            how one gets written: measured claims, revert-to-red
  design/                the mockups and the product decisions. Primary document.
  architecture.md        this file
  angular.md             Angular house rules, and what enforces each one. §1 is the
                         server-rendering rule the generic advice does not carry
  conventions.md         naming, comments, testing style, commit scope
  features.md            every feature, filed under the release it ships in, with what
                         each one contains and what must exist before it
  releases.md            the six releases, each a deployable product state. The compass:
                         it decides sequencing, features.md decides what a feature holds
  learning.md            what to learn for each part, and where to read it

.github/workflows/       CI, and the cron that triggers ingest and expiry
```

## The rules that make this hold together

**`app/` never imports from `server/`.** They share types and nothing else. When you need
a shared shape, it goes in a `shared/types` file that neither side owns.

**A module never reaches into another module's tables.** `payments` does not write to the
listing table. It tells `listings` to publish something, through a function that
`listings` exposes. This is the rule the lint config enforces, and it is the whole content
of ADR 0001. Break it and you have a monolith with none of the benefits.

**Nothing calls `new Date()` except `clock.ts`.** Every question about the current time
goes through that one file. In production it returns the real time. In tests you set it.
Without this, the 30-day expiry can only be tested by waiting 30 days, and the whole
lifecycle becomes untestable. This is a design decision that exists purely to make testing
possible, which is exactly the kind of thing an SDET is hired to insist on early, and it
costs nothing if you do it on day one and a rewrite if you do not.

**State lives beside the component that owns it, not in a shared store.** A `signal()`
sits next to the component using it, per `docs/conventions.md`. There is no
`app/shared/state/` folder, because nothing today needs state shared across features — no
accounts means no screen needs what another screen holds. Add that folder only once a
second feature genuinely needs the same signal, not in anticipation of it.

**A spec file reaches a Page Object or an API client only through `fixtures/test.ts`,
never by importing it directly.** Enforced by the same kind of lint rule as the module
boundary above, added in T0.10 before the first real Page Object exists in T1.9. This is
the Dependency Rule applied to the test side: `tests/*.spec.ts` → `fixtures/` →
`pages/` | `clients/` | `data/builders/`, one direction only.

**Tests are split by what drives them, not by what they cover.** A dedup rule is a pure
function, so it is tested as one, in milliseconds, hundreds of cases. A checkout journey
needs a browser, so it is an e2e test and there are few of them. If a test needs a browser
to check something a function could answer, it is in the wrong folder.

## Why `server/` is not a separate application

ADR 0003. Angular SSR already requires a Node process, so the API lives in the process
that exists rather than in a second one that would have to be deployed, configured and
kept in sync. `server/modules/ingest` is reached over HTTP from a scheduled workflow
rather than called in-process, so if it ever needs to become its own service, that is a
deployment change and not a rewrite.

## One repository, not one per module

The same reasoning as ADR 0001, applied a level up. Separate repositories buy independent
release cycles, independent ownership and independent access control. You have one
developer, one release and one owner, so they buy nothing and cost the thing that matters
most while learning: today a change to `ingest` and the tests that cover it is a single
commit that either lands or does not.

One git repository per **project**, never per module, and never a monorepo of unrelated
projects.

