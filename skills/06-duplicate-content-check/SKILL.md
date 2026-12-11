---
name: duplicate-content-check
description: Find duplicate and near-duplicate content on a client site — repeated titles, meta descriptions, thin copies and competing URLs — and fix them with canonicals, merges or rewrites. Use when the user asks to find duplicate content, fix cannibalisation, or says "duplicate pages", "same title", "canonical" or "two pages ranking for the same keyword".
---

# Duplicate Content Check

## When to use it

When two or more pages compete for the same topic, when Search
Console shows "Duplicate, Google chose different canonical than
user", or when the crawl (Skill 01) shows many pages with the same
title or meta description. Duplicate content splits ranking signals
and confuses Google about which page to show. Run after the crawl
so you work from the real page list.

## Inputs needed — do not guess

Read `templates/business.json` for this client first. You need,
verified from the client or their own tools — never invented:

- A full crawl export with titles, meta descriptions, H1s, word
  counts and canonical tags (Screaming Frog or similar)
- Google Search Console coverage data, especially "Duplicate"
  reasons, if available
- The client's own list of which page should rank for each main
  service and city — from the client, not from a guess
- The live URLs of the pages in question — check them in a
  browser, do not trust a list alone

If Search Console is not available, work from the crawl only and
say so in the report.

## Exact steps

1. **Find exact title duplicates.** From the crawl export, group
   URLs by title. Any title used on 2+ indexable pages is a
   duplicate — flag it. Titles like "Home", "Services" or "Blog"
   on multiple pages are common and must be fixed first.
2. **Find exact meta description duplicates.** Group URLs by meta
   description. A description reused across service or location
   pages is a duplicate — flag it. Empty meta descriptions on
   important pages are also a flag (Google will write its own).
3. **Find near-duplicate pages.** Sort by word count and compare
   pages with similar titles or URLs (e.g. `/botox/` and
   `/botox-peoria/` with almost the same text, or a location page
   copied city-to-city with only the city name changed). Read both
   pages in a browser — a crawler cannot judge meaning. If two
   pages say the same thing, they are duplicates even if a few
   words differ.
4. **Find duplicate URLs for the same content.** Look for: trailing
   slash vs no slash, `http` vs `https`, `www` vs non-www, `?`
   parameters, `/page/` vs `/page/index.html`, and printer-friendly
   copies. These are the same page served at multiple URLs — flag
   them for canonicals (step 6) and redirects (Skill 02).
5. **Find keyword cannibalisation.** For each main service and
   city, list every indexable page that targets it. If two or more
   pages target the same service + city (e.g. two Botox pages for
   Peoria), they are cannibalising each other. Decide which one
   should rank — usually the one with more traffic, more links,
   or the better content — and note it.
6. **Decide the fix for each duplicate.** One fix per case, in
   this order of preference:
   - Same content, one real page → 301 redirect the duplicate to
     the real page (Skill 02)
   - Same topic, both pages have value → merge them into one
     stronger page, then 301 the weaker one
   - Same content must stay live (e.g. a print version) → put a
     canonical tag on the duplicate pointing to the main page
   - Location pages that differ only by city name → rewrite each
     one with real local content (real services offered there, real
     landmarks, real staff) or noindex the weak copies — do not
     leave thin copies live
   - True duplicates with no value → noindex, or delete and 301
7. **Set canonicals correctly.** A canonical tag must point to
   the live, indexable, 200-status version of the page. It must
   match the URL Google actually shows. A canonical pointing to
   a 404, a redirect, or a noindex page is worse than none.
   Every page should have a self-referencing canonical unless
   there is a real reason not to.
8. **Rewrite what must stay.** For pages that stay live but were
   near-duplicates, rewrite the title, meta description and H1 so
   each page is clearly different, and rewrite the body so each
   page says something the other does not. A changed city name
   alone is not a rewrite.
9. **Write the findings file.** Save as
   `work/<client>-duplicate-content.md`: the duplicate groups
   (title, meta, content, URL), the cannibalisation list, and the
   fix per group (redirect / merge / canonical / rewrite /
   noindex) with the owner. Every group must cite the actual
   URLs — no invented examples.
10. **Verify after the fix.** Re-crawl in 2–4 weeks and check:
    duplicate title count, duplicate meta count, and Search
    Console "Duplicate" reasons. Record before/after with dates.
    If Google still picks a different canonical, check the
    internal links — Google follows the page with more links.

## Output

- `work/<client>-duplicate-content.md` — duplicate groups,
  cannibalisation list, fix per group, owner
- `work/<client>-canonical-map.csv` — URL, canonical target,
  reason
- A short summary: how many duplicate groups were found, how
  many were fixed, and what is still open

## Quality bar

- Every duplicate group cites real URLs from the crawl.
- The "should rank" page for each topic is chosen by the client
  or by evidence (traffic, links, content) — never by a guess.
- Every canonical points to a live 200 page.
- No thin location page is left live with only the city name
  changed.
- No ranking promise — fixing duplicates is eligibility, not a
  guarantee of ranking.

## Failure fixes

| Symptom | Fix |
| --- | --- |
| Google still shows the wrong page | Check internal links and the sitemap — the wrong page probably has more links. Point links and the sitemap at the right page. |
| Canonical is ignored by Google | The canonical points to a redirect, a 404, or a page Google considers different. Fix the target first, then re-check. |
| Duplicates keep coming back | The CMS is generating them (tags, filters, print pages). Fix the template or the robots rules (Skill 07) — do not keep deleting pages one by one. |
| Two pages both rank for the same keyword | That is cannibalisation. Merge them or pick one and 301 the other — do not optimise both for the same keyword. |
| Client wants to keep all the copies live | Explain that the copies split the ranking signal. Offer the rewrite option — each page must say something different and useful. |
