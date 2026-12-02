# Conventions

What tooling in this repo cannot check by itself. Formatting, obvious errors and the
module boundary are enforced by lint and `tsc`; this covers judgment calls that a rule
cannot express. Adapted from `projects/demo-app/docs/coding-standards.md`, trimmed to what
this stack needs and dropping what was specific to that one.

## Comments

Explain why, not what. "Why" is the part that cannot be recovered by reading the code
later.

```typescript
// Not useful: restates the line below it.
// Read the country header.
const country = headersList.get('x-vercel-ip-country')

// Useful: the constraint that makes this table short.
// Only exceptions to the EUR default need an entry — a new country whose
// currency differs is a one-line addition, not a new branch.
const CURRENCY_BY_COUNTRY: Record<string, CurrencyCode> = { US: 'USD' }
```

JSDoc on exported functions and types where the name alone does not say enough. Describe a
boolean as "Whether...", not "True if...".

## TypeScript

- Avoid `any`. Reach for `unknown` with a type guard, or a generic, instead.
- `const` by default, `let` only when a value must change, never `var`.
- `readonly` on class fields that are set once, page and module objects especially.
- `for...of`, not `Array.prototype.forEach` — `forEach` swallows `await`, so an async
  callback inside one runs unawaited and fails silently.
- `try/catch` only for genuinely unexpected failures. Do not use it to sidestep checking
  for a null value or a missing key you could check for directly.
- A function takes a boolean parameter only when the two branches are one operation, not
  when one branch is "also do this extra thing" — that case is two functions.

## State management

Angular-specific rules live in `docs/angular.md`, which says what enforces each one. This
section stays because the reasoning below is a judgment call rather than a rule, which is
what this file is for.

Signals by default: `signal()` / `computed()` for component and local state. RxJS only at
the boundary that forces it — `Router`, `HttpClient`, `ReactiveFormsModule` are
Observable-based under the hood and there is no avoiding that. Prefer `httpResource()` or
`toSignal()` over a manual `subscribe()`, so cleanup is automatic rather than a
`Subscription` you have to remember to tear down.

The reason is specific to this project, not a general RxJS objection: ADR 0003 already
flags hydration mismatch as a failure class from server and browser disagreeing about
state. A manual subscription left open past the end of a server render is the same shape
of bug one layer down — the one Node process in ADR 0003 serves every request, so a
subscription that outlives its render stays alive longer than it should. Signals and the
resource APIs clean up with the component; a hand-rolled `subscribe()` only does if you
remember the matching `unsubscribe()`.

## Naming

- Full words over abbreviations. Exact over short: `expectFeaturedAboveBasic` over
  `checkOrder`.
- Name a thing after what it is or does, not where it lives or when it runs:
  `goToListing()`, not `handleClick()`; `ListingCard`, not `ListingComponent`.
- `is` / `has` prefixes for booleans.
- Classes: PascalCase, never suffixed `Impl`. Interfaces and types: no `I` prefix.
- Constants: `UPPER_SNAKE_CASE` at module level.
- Files: kebab-case throughout `src/`. In `tests/`, PascalCase for a file whose export is a class
  (`ListingPage.ts`), lowercase for a data module (`routes.ts`) — the casing says which one
  you are looking at before you open it.

## Testing

- A test name describes the scenario so a failure reads as a sentence:
  `test('Featured stays pinned above Basic after Basic buys a longer duration')`, not
  `test('tier order')`.
- Locators by role and text, not CSS or XPath — they survive a restyle. Pass `exact: true`
  wherever one label can be a prefix of another, the way "Product 1" matched "Product 10"
  in `demo-app`; this project's version is company names, where "Cognizant" is a prefix of
  "Cognizant Technology Solutions" and the two must NOT be treated as the same locator
  match even though they are the same employer for deduplication purposes.
- Never a fixed sleep. Web-first assertions retry on their own; wait on a real signal
  otherwise.
- A page object models one page and lives beside its spec. A component used on more than
  one page (nav, the tier badge) lives in a shared helpers location and is composed into
  the page objects that use it. See `docs/architecture.md` for where.
- See `docs/adr/README.md` for the measured-claim and revert-to-red rules, which apply to
  test-writing specifically as much as to ADRs.

## Commits

[Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/). Not re-documented
here; that page is the source. Project-specific is only the scope, which names a module or area as a reader of
`git log` would recognise it:

`listings` · `ingest` · `payments` · `notifications` · `design` (the mockups or product
decisions) · `docs` · `ci`

No scope for a change that does not map to one of these.
