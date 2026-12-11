---
name: redirect-404-cleanup
description: Find broken links, 404 pages and redirect chains on a client site and turn them into a clean 301 redirect map. Use when the user asks to fix broken links, clean up redirects, find 404s, or says "redirect audit", "broken links", "redirect chains" or "301 map".
---

# Redirect & 404 Cleanup

## When to use it

After a redesign, a migration, a domain change, or when Search
Console shows 404 errors and traffic to old pages has dropped.
Also run it any time a crawl (Skill 01) shows 3xx / 4xx URLs.
A broken link that a customer clicks is lost business; a redirect
chain is lost crawl budget and slow pages.

## Inputs needed — do not guess

Read `templates/business.json` for this client first. You need,
verified from the client or their own accounts — never invented:

- Website URL (exact live domain)
- A full crawl export (Screaming Frog, Sitebulb, or similar) with
  status codes and redirect targets
- Google Search Console "Not found (404)" export, if available
- The old URL list, if the site was redesigned or migrated — from
  the client or the old sitemap, never guessed
- The live page list — which current pages exist and what they are
  about, so each old URL maps to the right new one

If there is no old URL list and no Search Console access, work from
the crawl only and say so in the report.

## Exact steps

1. **Crawl and list every 3xx and 4xx.** From the crawl export,
   filter status codes: 301, 302, 307, 308, 404, 410, 500. Save
   each group separately. A 302 (temporary) that has been live for
   months is usually a mistake — flag it.
2. **Map every redirect chain.** For each redirecting URL, follow
   the chain to its final destination. Record: start URL, every hop,
   final URL, final status code. A chain of 2 hops is a fix; 3+
   hops is urgent. A redirect that ends in a 404 is broken — flag
   it first.
3. **Map every redirect loop.** If a URL redirects back to itself
   or in a circle, the page never loads. Flag loops as critical —
   they must be fixed before anything else.
4. **List every 404.** From the crawl and from Search Console.
   Split them into: internal links pointing to 404s (fix the link),
   external sites linking to 404s (redirect the URL), and 404s with
   no links at all (usually safe to leave, or redirect if the URL
   used to rank).
5. **Decide the target for each broken URL.** Rules, in order:
   - Same content moved to a new URL → 301 to the new URL
   - Service renamed or merged → 301 to the closest live service
     page (e.g. an old "lip filler" page to the live fillers page)
   - Location page removed but the service still exists → 301 to
     the nearest live location page or the service page
   - Page genuinely gone with no equivalent → leave the 404, or
     use a 410 if the client wants it gone fast. Never 301
     everything to the homepage — that is a soft 404 and helps
     nobody.
6. **Write the redirect map.** Save as
   `work/<client>-redirect-map.csv` with columns: old URL, new URL,
   redirect type (301), reason, priority. One row per URL. No
   wildcards unless the developer confirms the pattern is safe.
   Review the map with the client before anything is implemented —
   a wrong redirect sends customers to the wrong page.
7. **Fix internal links first.** Every internal link that points to
   a redirecting or 404 URL should be updated to the final URL.
   Redirects are a safety net, not a substitute for correct links.
   List the pages that contain the bad links so the client or
   developer can fix them at the source.
8. **Fix the redirect chains.** Replace each chain with a single
   301 from the original URL straight to the final URL. Remove the
   middle hops.
9. **Re-crawl to verify.** After implementation, crawl again and
   confirm: no chains longer than 1 hop, no loops, no redirect to
   404, and the internal-link 404 count is zero. Record the
   before/after counts with dates.
10. **Hand over.** Give the client the redirect map, the list of
    internal links fixed, and the list of 404s deliberately left
    alone (with reasons). Server / .htaccess / plugin changes are
    the developer's job unless the client explicitly asks otherwise.

## Output

- `work/<client>-redirect-map.csv` — old URL, new URL, type, reason,
  priority
- `work/<client>-redirect-404-audit.md` — counts by status code,
  chains, loops, 404s, before/after verification
- A short list of internal links to fix at the source

## Quality bar

- Every redirect target is a live page (200) — verified by the
  re-crawl, not assumed.
- No redirect to the homepage unless the homepage is genuinely the
  closest equivalent.
- No chains longer than 1 hop after the fix.
- No invented old URLs — every row comes from the crawl, Search
  Console, or a client-supplied list.
- The map was reviewed by the client before implementation.

## Failure fixes

| Symptom | Fix |
| --- | --- |
| Redirect loop after implementation | Stop. Revert the last change and check the .htaccess / plugin rules — two rules are fighting. Do not add more redirects on top. |
| 301 still shows as 404 in Search Console | Search Console lags by days. Re-check in a week; confirm the live URL returns 301 with a header checker first. |
| Too many 404s to map by hand | Prioritise: 404s with traffic or backlinks first (Search Console + backlink tool). The rest can stay 404. |
| Client wants everything 301'd to the homepage | Explain it is a soft 404 and Google treats it as one. Map to the closest real page, or leave the 404. |
| 302 used for a permanent move | Change it to 301. A 302 tells Google the move is temporary, so the old URL keeps ranking. |
