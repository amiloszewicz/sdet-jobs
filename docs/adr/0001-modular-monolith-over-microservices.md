# 0001. Build a modular monolith and enforce the boundaries mechanically

**Status:** accepted
**Date:** 2026-09-07

## Context

One developer, working evenings, against a hard external deadline (employment by
2026-11-06). The system aggregates job listings, sells placement on top of them, and
expires a listing 30 days after purchase. Expected write volume is on the order of tens
per month.

None of the properties that justify splitting a system into separately deployed services
are present: no component needs to scale independently of another, there is no second team
whose deploy cadence has to be decoupled, and there are no differing availability or
consistency requirements between listings, payments and ingest.

One genuinely distributed boundary exists and is not optional: the payment provider.
Its webhooks are asynchronous, at-least-once, and can arrive duplicated or out of order.
That boundary exists whether or not this codebase is split, and it is where the
interesting failure modes live.

## Decision

We build one deployable, structured as modules with explicit interfaces: `listings`,
`ingest`, `payments`, `notifications`. A module reaches another only through its public
interface, never into its tables.

The boundary is enforced by lint as an error, not by discipline, following the rule that
a standard no machine enforces does not exist. The Dependency Rule work already done in
`sdet-framework` transfers directly.

## Alternatives considered

### Option A: microservices from the start

Attractive for one honest reason: distributed systems are the thing Adam wants to learn
and to discuss at interview, and waiting for a project that genuinely requires them means
waiting for a job that hands him one.

It lost on cost, not on principle. Splitting this system introduces a distributed
transaction between payment confirmation and listing state, replaces function calls with
network calls that can fail, and multiplies the operational surface, all for a system with
tens of writes a month. Those weeks come directly out of the test system, which is the
part that gets read in an interview.

There is also a narration cost. An interviewer asks "why microservices", then asks "what
would have broken without them". With no answer to the second question, the choice reads
as fashion rather than judgment. The self-aware version, "I know a monolith was correct
here, I split it anyway as an exercise, and here is what it cost me", is a stronger answer
and does not require actually paying the cost.

### Option B: a monolith with no enforced boundaries

Fastest to write and the default outcome of not deciding. It loses because the extraction
exercise later becomes a rewrite rather than an afternoon, and because the layering work
already done in `sdet-framework` would not carry over.

## Consequences

**Easier:**
- One deploy, one log stream, one place to reproduce a bug.
- Cross-module calls are function calls, so they cannot half-fail.
- Extracting one module later is cheap, because the seam is already enforced.
- The distributed-systems learning still happens, at the payment boundary, where the hard
  parts are real rather than manufactured.

**Harder:**
- "I built microservices" is not available as a talking point. It is replaced by a better
  one, but only if the reasoning above can be delivered out loud.
- The lint rule has to be written and maintained, and it will occasionally be annoying,
  which is the point.
- Nothing forces the interfaces to stay honest except the lint rule, so a weak rule
  produces a distributed monolith with none of the benefits.

## Revisit when

- `ingest` scheduling starts contending with request serving for the same process.
- A module needs a deploy cadence the others cannot tolerate.
- A second person joins and the modules become team boundaries.

The first of these is the likely one, and `ingest` is the module to extract when it
arrives. That extraction is itself the interview story.

## Source

Where the reasoning came from, so future-you can check it rather than trust this file.

- Martin Fowler, *MonolithFirst*: https://martinfowler.com/bliki/MonolithFirst.html
- Martin Fowler, *Microservice Prerequisites*: https://martinfowler.com/bliki/MicroservicePrerequisites.html
- Sam Newman, *Building Microservices*, 2nd ed., chapter 3 on when to split
- Simon Brown on the modular monolith: https://www.codingthearchitecture.com/
