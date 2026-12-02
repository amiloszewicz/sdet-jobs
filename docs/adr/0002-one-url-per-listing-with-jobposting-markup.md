# 0002. Give every listing its own URL and JobPosting structured data

**Status:** accepted
**Date:** 2026-09-07

## Context

Google discontinued the Jobs API. The only route into the jobs experience in search is
Google crawling `JobPosting` structured data from individual listing pages, referenced by
a sitemap. There is no paid tier and no way to bid for placement, so the channel is open
to a new site on the same terms as an established one.

Checked on 2026-09-07, the incumbent this project was modelled on, `angular.work`,
declares two URLs in its sitemap: the home page and one employer-facing landing page.
Zero listing pages. Its listings are rendered client side inside a single view and are
therefore not individually indexable, which also makes them ineligible for the jobs
experience.

That is the whole of the incumbent's discoverable surface. The moat assumed at the start
of this project, years of accumulated search presence, does not exist.

## Decision

Every listing gets a stable canonical URL, server-rendered, carrying `JobPosting` JSON-LD
with an accurate `validThrough`. The sitemap lists all live listings. Structured data
validity is asserted in CI, not checked by hand.

## Alternatives considered

### Option A: a single client-rendered list, as the incumbent does

Simplest to build and the path of least resistance for an Angular application. It loses
because it discards the only structural advantage available at zero cost, on a project
whose stated purpose is to be worth discussing at interview. "I did what the incumbent did"
is not an answer to "why".

### Option B: individual pages, no structured data

Half the work for a fraction of the return. Pages compete on general search on their own
merits, which against established boards is a losing position. The markup is what makes a
listing eligible for a surface where the competition is thin.

## Consequences

**Easier:**
- A distribution channel that scales without spending Adam's time, which is the binding
  constraint on this project.
- Structured data validation becomes a CI gate, which is portfolio material in itself:
  a schema contract asserted on every build.
- A per-listing URL is a natural test seam. Each listing is independently addressable,
  so tests do not have to drive a list view to reach one.

**Harder:**
- Expiry has to be honest. A stale posting left live is penalised, so the 30-day clock
  becomes a correctness requirement rather than a product nicety. This raises the value of
  the controllable-clock work and raises the cost of getting it wrong.
- `validThrough` has to be right on every listing, including aggregated ones whose source
  may not state an end date.
- Aggregated listings raise a question that has to be answered explicitly: whether they
  are marked as such and whether they canonicalise to the original posting. Publishing
  someone else's posting under your own canonical URL is the part of aggregation that
  invites a complaint.

## Revisit when

- Google changes eligibility rules for the jobs experience.
- Aggregated content triggers a manual action or a takedown request.
- Paid listings outnumber aggregated ones, at which point the aggregated layer can be
  retired and the canonicalisation question disappears with it.

## Source

- Google, job posting structured data, the authoritative field list:
  https://developers.google.com/search/docs/appearance/structured-data/job-posting
- schema.org `JobPosting`, including `employmentType` values:
  https://schema.org/JobPosting
- Google, sitemaps: https://developers.google.com/search/docs/crawling-indexing/sitemaps/overview
- Rich Results Test, for checking one page by hand before automating it:
  https://search.google.com/test/rich-results
- Verified directly on 2026-09-07: `curl -s https://angular.work/ | grep -c JobPosting`
  returns 0, and the sitemap declares two URLs.
