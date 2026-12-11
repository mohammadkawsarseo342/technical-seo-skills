---
name: robots-sitemap-audit
description: Audit a client site's robots.txt, XML sitemaps and hreflang rules — what is blocked, what is missing, what is wrong — and fix them so Google crawls the right pages. Use when the user asks to check robots.txt, fix a sitemap, or says "robots", "sitemap", "hreflang" or "Google is not crawling my site".
---

# Robots & Sitemap Audit

## When to use it

When Google is not crawling the site, when important pages are
missing from the index, after a migration, or when the crawl
(Skill 01) shows blocked pages that should be indexed. Robots.txt
and sitemaps are the instructions Google follows first — a wrong
line here can hide a whole site. Run this early on any new client.

## Inputs needed — do not guess

Read `templates/business.json` for this client first. You need,
verified from the client or the live site — never invented:

- Website URL (exact live domain)
- The live robots.txt — open `https://example.com/robots.txt`
  in a browser and read it, do not trust a copy someone sent
- The live sitemap URL(s) — usually `/sitemap.xml`, plus any
  sitemap index
- Google Search Console sitemap status, if available (submitted?
  read? errors?)
- The list of pages that should rank, from the client or the
  website — so you can check whether the sitemap covers them
- Whether the site serves more than one language or region — from
  the client, not from a guess

If Search Console is not available, work from the live files only
and say so in the report.

## Exact steps

1. **Read the live robots.txt.** Open it in a browser and copy
   the exact text into `work/<client>-robots-sitemap.md`. Note
   every `User-agent`, `Disallow`, `Allow` and `Sitemap` line.
   Check for the classic mistakes: `Disallow: /` (blocks the
   whole site), a `Disallow` on a folder that holds service pages,
   a rule blocking CSS or JavaScript files (Google needs those to
   render the page), and a `Sitemap:` line pointing to a dead URL.
2. **Test the rules against real URLs.** For each important page
   (homepage, service pages, location pages), check whether any
   robots rule blocks it. Use Google Search Console's robots.txt
   tester if available, or test by reasoning through the rules
   line by line and recording the result. A page that is blocked
   and should rank is a critical fix.
3. **Check the sitemap index.** Open the sitemap URL. If it is an
   index, list every child sitemap and open each one. Record: how
   many URLs each sitemap lists, whether the URLs return 200,
   and whether any URL is a 404, a redirect, or a noindex page.
   A sitemap must contain only live, indexable, canonical URLs.
4. **Compare the sitemap to the crawl.** Cross-check the sitemap
   URLs against the crawl export (Skill 01). Flag: URLs in the
   sitemap that are not crawled (orphan or blocked), URLs crawled
   that should rank but are not in the sitemap, and sitemap URLs
   that 404 or redirect. A sitemap that lists dead URLs teaches
   Google to ignore it.
5. **Check sitemap freshness.** Look at the `<lastmod>` dates.
   If every date is the same day or years old, the dates are
   probably fake or stale — note it. `<lastmod>` should change
   only when the page actually changes. Do not invent dates.
6. **Check hreflang, if the site has it.** Only if the site serves
   more than one language or region. For each page with hreflang,
   verify: every language version links to every other version
   (including itself), every `hreflang` URL returns 200, and
   there is an `x-default` for the fallback page. A missing
   return link is the most common hreflang error. If the site is
   one language only, say so and skip hreflang — do not add it.
7. **Check the sitemap in Search Console.** If available, record:
   submitted URL, status (Success / Couldn't fetch / Has errors),
   discovered URLs, and any errors. A sitemap that Search Console
   cannot fetch is usually a robots block, a server error, or a
   wrong URL — fix the cause, not the report.
8. **Write the fix list.** Save as
   `work/<client>-robots-sitemap.md`: the live robots.txt text,
   the blocking rules found, the sitemap inventory, the mismatch
   table, and the exact fixes (which lines to change, which URLs
   to add or remove from the sitemap, who does it). Order by
   impact — a rule blocking the whole site comes first.
9. **Hand over for implementation.** Robots.txt and sitemap
   changes are the developer's or host's job unless the client
   explicitly asks otherwise. Give them the exact lines to change
   — do not describe the fix vaguely ("fix robots.txt").
10. **Verify after the change.** Re-open the live robots.txt and
    sitemap, re-run the checks in steps 2–4, and confirm the
    blocks are gone and the sitemap is clean. Record before/after
    with dates. In Search Console, resubmit the sitemap and note
    the date — then wait; crawling takes days, not minutes.

## Output

- `work/<client>-robots-sitemap.md` — live robots.txt text, rule
  tests, sitemap inventory, mismatch table, ordered fix list
- A short summary: what is blocked that should not be, what is
  missing from the sitemap, and the top fix
- The exact replacement lines for robots.txt, ready to paste

## Quality bar

- Every claim cites the live robots.txt or sitemap, read on a
  dated check.
- No page is called "blocked" unless a rule actually blocks it.
- The sitemap contains only live, indexable, canonical URLs.
- Hreflang is checked only when the site actually has multiple
  languages or regions.
- No invented sitemap URLs or robots lines.

## Failure fixes

| Symptom | Fix |
| --- | --- |
| `Disallow: /` in robots.txt | Critical. Remove it immediately — the whole site is blocked. Check whether it was left over from staging. |
| Search Console says "Couldn't fetch" sitemap | Check the sitemap URL in a browser first. Usually a 404, a redirect, or a robots block on the sitemap itself. |
| Sitemap lists 404s and redirects | Regenerate the sitemap from the live crawl, or remove the dead URLs by hand. Do not submit a dirty sitemap. |
| Hreflang errors in Search Console | Check the return links first — every version must link back. Then check each URL returns 200. |
| Robots change made but Google still blocked | Google caches robots.txt. Wait 24 hours, then use Search Console to request a re-crawl. Confirm the live file actually changed. |
