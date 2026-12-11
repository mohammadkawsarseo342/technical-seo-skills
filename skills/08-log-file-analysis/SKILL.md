---
name: log-file-analysis
description: Read a client site's server logs to see what Googlebot actually crawls — which pages, how often, what is wasted, what is never visited — and act on it. Use when the user asks what Google crawls, why a page is not crawled, or says "log file", "crawl budget", "Googlebot" or "server logs".
---

# Log File Analysis

## When to use it

When important pages are not getting crawled, when the crawl
(Skill 01) shows hundreds of junk URLs, or when a big site's
crawl budget is clearly being wasted. Log files are the only place
that shows what Googlebot actually did — Search Console and
crawlers only show what should happen. Run this on larger sites,
or when indexation problems have no other explanation.

## Inputs needed — do not guess

Read `templates/business.json` for this client first. You need,
verified from the client or their host — never invented:

- Server log files (access logs) covering at least 2–4 weeks, in
  a standard format (Apache combined or Nginx combined) — from
  the host or the developer, never guessed
- The list of pages that should rank, from the client or the
  website
- The crawl export (Skill 01) to compare against — what exists
  vs. what Googlebot visits
- A log analyser: Screaming Frog Log File Analyser, Splunk, or a
  spreadsheet for small logs. Do not analyse raw logs by eye
  beyond a few hundred lines
- Confirmation of which bots to include: Googlebot (desktop +
  smartphone) at minimum; Bingbot optional

If the host cannot provide logs, say so plainly — many shared
hosts do not keep them, and that is "not available", not a failure
of the audit. Do not invent log data.

## Exact steps

1. **Get the logs and check the range.** Confirm the files cover
   at least 2 weeks, ideally 4. Record the date range, the total
   lines, and the log format. If the range is shorter, say so —
   a 2-day log cannot show crawl patterns.
2. **Filter to Googlebot only.** Keep requests where the user
   agent contains `Googlebot` (and `Googlebot-Image` /
   `Googlebot-Video` separately if you need them). Drop all other
   bots and all human traffic for this analysis. Record how many
   Googlebot hits remain.
3. **Count hits per URL.** Group by URL and sort by hit count.
   Record the top 20 most-crawled URLs. The homepage and main
   service pages should be near the top. If tag pages, search
   pages or parameter URLs dominate the top 20, crawl budget is
   being wasted.
4. **Find pages Googlebot never visits.** Compare the log URLs
   against the crawl export. List indexable pages with zero
   Googlebot hits in the whole period — especially service and
   location pages. A page Googlebot never visits cannot rank.
   Check why: orphan (Skill 05), blocked (Skill 07), or buried
   deep in the site.
5. **Find crawl waste.** Sum the hits on URLs that should never
   be crawled: parameter/filter URLs, internal search, tag pages,
   old staging URLs, image/CSS/JS files if they dominate. Express
   it as a share of total Googlebot hits (e.g. "38% of Googlebot
   hits went to parameter URLs"). That number is the argument for
   fixing robots rules (Skill 07).
6. **Check crawl frequency by page type.** Compare average hits
   per week for: homepage, service pages, location pages, blog
   posts, and junk URLs. A service page crawled once a month while
   a tag page is crawled daily is a real problem — note it with
   the numbers.
7. **Check status codes Googlebot receives.** Group Googlebot hits
   by status code. A high share of 404s, 301s or 500s means
   Googlebot is wasting visits on broken pages — hand the list to
   Skill 02. A 500 (server error) on an important page is
   critical and must go to the developer immediately.
8. **Check response times.** If the log records response time,
   find the slowest URLs Googlebot hits. Slow responses make
   Googlebot crawl less. If the log has no timing data, say
   "not available" — do not invent it.
9. **Write the findings file.** Save as
   `work/<client>-log-file-analysis.md`: date range, total
   Googlebot hits, top crawled URLs, never-crawled important
   pages, waste share with the URL groups behind it, status code
   split, and the fix list (robots rules, internal links,
   redirects) with the owner. Every number must come from the
   log — no invented percentages.
10. **Hand over and re-check.** Give the client the fix list.
    After the fixes (robots, links, redirects), get a fresh log
    covering 2–4 weeks and compare: waste share down, important
    pages crawled more often. Record before/after with dates.

## Output

- `work/<client>-log-file-analysis.md` — date range, hit counts,
  top crawled URLs, never-crawled pages, waste share, status
  codes, ordered fix list
- A short summary: what share of Googlebot's visits is wasted,
  and which important pages are never crawled
- The list of junk URL groups to block or fix, with hit counts

## Quality bar

- Every number comes from the actual log files, with the date
  range stated.
- Waste is expressed as a share of Googlebot hits with the URLs
  behind it — not as a feeling.
- Never-crawled pages are proven by zero hits in the period, not
  by a guess.
- If logs are not available, the report says "not available" and
  stops — it never invents log data.
- No ranking promise — better crawling is eligibility, not a
  guarantee of ranking.

## Failure fixes

| Symptom | Fix |
| --- | --- |
| Host cannot provide logs | Ask for raw access logs or a log download in the hosting panel. If the host does not keep them, record "not available" and rely on Search Console's crawl stats instead. |
| Log file is too big to open | Analyse it with a log tool (Screaming Frog Log File Analyser) instead of a spreadsheet. Split by week if needed. |
| Googlebot hits look impossibly low | Check the date range and the user-agent filter — you may have filtered out Googlebot-Smartphone, which does most of the crawling now. |
| Everything is "crawled" but pages still do not rank | Crawling is not ranking. Log analysis proves Googlebot visits — ranking needs content, links and relevance too. Say so plainly. |
| 500 errors in the log | Critical. Send the URLs and timestamps to the developer immediately — a server error on a live page blocks crawling and customers. |
