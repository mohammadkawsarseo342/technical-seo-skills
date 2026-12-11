# 10 Claude Skills for Technical SEO Fixes

Find the problem once. Fix it on every client site.

Save a skill once. Use it again for every client site — MedSpa,
roofing, landscaping, or any local service business.

This repo is the 10 skills from the Facebook post
"10 Claude Skills for Technical SEO Fixes".

## The 10 skills

| # | Skill | What it does |
| --- | --- | --- |
| 1 | `crawl-index-audit` | Finds blocked, noindex and orphan pages in one crawl |
| 2 | `redirect-404-cleanup` | Maps broken links and redirect chains to clean 301 rules |
| 3 | `core-web-vitals-fixes` | Turns PageSpeed data into a fix list, page by page |
| 4 | `schema-markup-builder` | Writes valid JSON-LD for every page type you serve |
| 5 | `internal-link-map` | Suggests anchor text and links between related pages |
| 6 | `duplicate-content-check` | Flags repeated titles, meta and URLs, then sets canonicals |
| 7 | `robots-sitemap-audit` | Checks robots.txt, sitemaps and hreflang rules |
| 8 | `log-file-analysis` | Reads server logs to show what Google really crawls |
| 9 | `speed-bloat-cleanup` | Finds heavy images, scripts and CSS on slow pages |
| 10 | `fix-tracker-report` | Turns audit findings into a ranked client task list |

## How to use

### 1. Copy the business info template

For each client, copy `templates/business.json` to
`work/<client>-business.json` and fill it in from the client's
website — name, address, phone, services, cities served.
Never invent these. Every skill reads that file first.

### 2. Install the skills

**Claude Code / Muse:**
```bash
cp -r skills/* ~/.claude/skills/
# or, for this project only:
cp -r skills/* .claude/skills/
```

**Muse (custom skills):**
Copy a skill folder into your custom-skills folder and use it
the same way as any other skill.

### 3. Use them in order for a new client

1. Crawl & Index Audit (01) — what exists, what is blocked, what is orphaned?
2. Robots & Sitemap Audit (07) — is Google allowed in, and guided right?
3. Redirect & 404 Cleanup (02) — fix broken links and chains
4. Duplicate Content Check (06) — one canonical URL per page
5. Core Web Vitals Fixes (03) + Speed Bloat Cleanup (09) — make it fast
6. Schema Markup Builder (04) — valid JSON-LD on every page type
7. Internal Link Map (05) — connect related pages
8. Log File Analysis (08) — check what Google actually crawls
9. Fix Tracker & Report (10) — rank the fixes, report honestly

## Rules every skill follows

- **Real data only.** No invented prices, rankings, search volume,
  traffic numbers, reviews or tool results. If it is not verified,
  it says "not checked" / "not available".
- **No ranking promises.** A fix is best practice / eligibility, not
  a guarantee of ranking. Track and report honestly.
- **No fake claims.** Never invent a result, a client, a review or a
  before/after number.
- **Only real tools, described honestly.** Screaming Frog, Google
  Search Console, PageSpeed Insights, GTmetrix, WebPageTest and
  similar tools are named only for what they actually do. Never
  invent a tool capability or a price.
- **Owner actions stay with the owner.** Server, DNS, hosting and
  Search Console access are the owner's job unless they explicitly
  ask otherwise. Never ask for a password in chat.

## Repo layout

```text
technical-seo-skills/
  README.md
  LICENSE
  templates/business.json   Fill in once per client
  skills/
    01-crawl-index-audit/SKILL.md
    02-redirect-404-cleanup/SKILL.md
    03-core-web-vitals-fixes/SKILL.md
    04-schema-markup-builder/SKILL.md
    05-internal-link-map/SKILL.md
    06-duplicate-content-check/SKILL.md
    07-robots-sitemap-audit/SKILL.md
    08-log-file-analysis/SKILL.md
    09-speed-bloat-cleanup/SKILL.md
    10-fix-tracker-report/SKILL.md
```

## Licence

MIT — see `LICENSE`. Use it for your clients, share it, improve it.
