---
name: crawl-index-audit
description: Crawl a client website and audit what Google can find, index and rank — blocked pages, noindex tags, orphan pages, thin pages and crawl waste — in one pass. Use when the user asks to crawl a site, audit indexation, find blocked or orphan pages, or says "crawl audit", "index audit", "why is this page not indexed" or "orphan pages".
---

# Crawl & Index Audit

## When to use it

When a client site is not getting indexed, traffic is flat, or nobody
knows which pages actually exist. Run this first on any new client —
every other Technical SEO skill depends on knowing the real page list.
Re-run after a redesign, a migration, or a big content cleanup.

## Inputs needed — do not guess

Read `templates/business.json` for this client first. You need,
verified from the client or their own accounts — never invented:

- Website URL (exact domain, with or without www — check which one
  is live)
- Google Search Console access (read-only is enough) or the client
  exports the Indexing report themselves
- Sitemap URL(s) — usually `https://example.com/sitemap.xml`
- A crawler: Screaming Frog (free version crawls up to 500 URLs) or
  Sitebulb, or the client's own crawl export
- The list of pages that SHOULD rank: service pages, location pages,
  main blog posts — from the client, not from a guess

If Search Console access is not available, say so in the report and
work from the crawl + sitemap only. Do not invent indexation numbers.

## Exact steps

1. **Confirm the live domain.** Open the site in a browser. Note
   whether it redirects `http` to `https` and `www` to non-www (or
   the reverse). Record the final live URL — that is the canonical
   domain for the whole audit.
2. **Crawl the site.** Start the crawl from the homepage. Let it
   finish fully — do not stop it early. Export: all URLs, status
   codes, indexability (indexable / noindex / blocked by robots),
   canonical tags, titles, meta descriptions, word count, inlinks
   (how many internal links point to each page).
3. **Pull Search Console.** Open the Pages report (Indexing). Record:
   indexed count, "not indexed" reasons (crawled — currently not
   indexed, discovered — currently not indexed, blocked by robots,
   noindex, duplicate, 404, redirect error). Export the lists.
   Note the date of the export — Search Console data is always a few
   days behind.
4. **Compare crawl vs. sitemap vs. Search Console.** Build one table
   with four columns per URL: in crawl? in sitemap? in Search
   Console indexed? indexable? Flag every mismatch:
   - In sitemap but not crawled — sitemap is stale or the page is
     orphaned from internal links
   - Crawled but not in sitemap — add it, or noindex it if it should
     not rank
   - Indexed but noindex — a tag is wrong somewhere, fix it
   - In Search Console "crawled — currently not indexed" — usually
     thin, duplicate or low-value content; decide keep, improve or
     noindex
5. **Find orphan pages.** Filter the crawl for pages with 0 inlinks.
   Cross-check against the sitemap and the client's "should rank"
   list. An orphan service or location page is a real bug — it can
   only be found by direct URL. Every page that should rank needs at
   least one internal link from a real page.
6. **Find blocked pages.** Filter for URLs blocked by robots.txt and
   URLs with a noindex tag. For each one, decide: should it be
   indexed? If yes, it is a fix. If no (admin pages, thank-you
   pages, internal search, staging), leave it and note it as
   intentional.
7. **Find thin pages.** Sort by word count. Pages under ~150 words of
   real content that are meant to rank (service pages, location
   pages) are thin — flag them for content work. Do not count nav,
   footer or boilerplate as content.
8. **Find crawl waste.** Count URLs that should never be crawled:
   tag pages, filter/parameter URLs (`?sort=`, `?filter=`), search
   results pages, print pages, old staging URLs. If they are more
   than ~10% of the crawl, they are wasting crawl budget — flag for
   robots rules or noindex (Skill 07).
9. **Write the findings file.** Save as
   `work/<client>-crawl-index-audit.md`: totals (URLs crawled,
   indexable, blocked, noindex, orphan, thin), the mismatch table,
   and a fix list ordered by impact. Every number must come from
   the crawl or Search Console export — no invented counts.
10. **Hand over.** List what the client/developer must change
    (robots, noindex, internal links, sitemap) and what is owner
    only (Search Console access, server changes). Do not change
    robots.txt or tags yourself unless the client explicitly asks.

## Output

- `work/<client>-crawl-index-audit.md` — totals, mismatch table,
  orphan list, blocked list, thin list, ordered fix list
- `work/<client>-crawl-export.csv` — the raw crawl export, dated
- A one-paragraph summary: how many pages exist, how many are
  indexable, and the top 3 fixes

## Quality bar

- Every count traces to the crawl export or a Search Console export
  with a date on it.
- Orphan pages are proven by 0 inlinks, not by a feeling.
- No page is called "blocked" unless the crawl or robots.txt
  actually shows it.
- The fix list says who does each fix (client, developer, SEO).
- No ranking promise — fixing indexation is eligibility, not a
  guarantee of ranking.

## Failure fixes

| Symptom | Fix |
| --- | --- |
| Crawl stops early / times out | Crawl in smaller sections (one folder at a time) or raise the crawl limit. Check the site is not blocking the crawler IP. |
| Search Console shows 0 indexed pages | Check the property is the right domain (www vs non-www, http vs https). Check robots.txt is not blocking everything. |
| Sitemap URL returns 404 | The sitemap moved or was never generated. Ask the developer where it lives; do not invent a sitemap URL. |
| Crawl and Search Console disagree wildly | Normal — Search Console lags by days and counts URLs the crawl never saw. Note the export dates and re-check in a week. |
| Hundreds of parameter URLs in the crawl | Do not delete them by hand. Flag for Skill 07 (robots / parameter handling) and let the developer fix the source. |
