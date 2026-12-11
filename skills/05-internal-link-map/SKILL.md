---
name: internal-link-map
description: Build an internal link map for a client site — which pages should link to which, with what anchor text — so customers and Google can reach every important page. Use when the user asks to improve internal linking, plan links between pages, or says "internal links", "anchor text", "link map" or "orphan pages".
---

# Internal Link Map

## When to use it

When important pages are hard to reach, when the crawl (Skill 01)
shows orphan pages or pages with very few inlinks, or when a new
service or location page is launched and needs links. Internal links
are how customers find related services and how Google discovers
and understands pages. Run after the crawl so you work from the
real page list.

## Inputs needed — do not guess

Read `templates/business.json` for this client first. You need,
verified from the client or the website — never invented:

- A full crawl export with inlinks per URL (Screaming Frog or
  similar)
- The service list and location list from the website — which
  services exist, which cities are served
- The pages that matter most: homepage, top service pages, top
  location pages, booking/contact page — from the client or from
  Search Console traffic, not from a guess
- The site's navigation: what is already in the menu and footer

If there is no crawl export, do the audit from the sitemap plus a
manual check of the main pages, and say so in the report.

## Exact steps

1. **Get the inlink counts.** From the crawl export, sort every
   URL by inlinks (internal links pointing to it). Flag: 0 inlinks
   (orphan), 1–2 inlinks (weak), and the top 10 most-linked pages.
   The homepage and main service pages should be among the most
   linked — if a blog post has more inlinks than a service page,
   the structure is upside down.
2. **Draw the real structure.** Map the site as it is: homepage →
   service pages → location pages → blog posts. Note which pages
   are 3+ clicks from the homepage. Any page that should rank and
   is 3+ clicks deep is a problem — it needs a link from a
   higher page.
3. **List the pages that need links.** For each service and
   location page, record its current inlink count and whether it is
   linked from: the homepage, the relevant service page, the
   relevant location page, and the footer or nav. A service page
   with no link from the homepage or the services hub is weak.
4. **Write the anchor text rules.** Anchor text must describe the
   destination page in the site's own words:
   - Link to a service page with the service name ("Botox",
     "Roof Repair", "Landscape Design") — not "click here"
   - Link to a location page with the service + city ("Botox in
     Peoria, AZ", "Roofing in Glendale")
   - Never stuff keywords into anchor text, and never use the
     exact same anchor for two different pages
   - Use the page's own title words where possible
5. **Plan links page by page.** For each important page, list 3–5
   new internal links it should receive and where they go:
   - Homepage → each main service page
   - Service hub / services page → each individual service page
   - Service page → related service pages (e.g. Botox → fillers,
     facials; roof repair → roof replacement)
   - Service page → location pages for that service
   - Location page → the service pages offered there
   - Blog post → the service page it is about (one or two links,
     in the body, where it reads naturally)
6. **Fix the orphans first.** Every orphan page that should rank
   gets at least one link from a real, indexed page — not from the
   sitemap alone (a sitemap is not an internal link). If the page
   should not rank, noindex it instead of linking to it.
7. **Fix the footer and nav.** The footer should link to the main
   service pages and the main location pages — not to every page
   on the site. A footer with 100 links dilutes everything. Keep
   it to the pages that earn business.
8. **Write the link map.** Save as
   `work/<client>-internal-link-map.md`: a table with columns —
   source page, target page, anchor text, where on the page
   (nav / body / footer), priority. One row per new link. Only
   links that make sense for a real customer reading the page.
9. **Check for problems in the existing links.** From the crawl,
   flag: links to 404s (fix the target, Skill 02), links to
   redirecting URLs (point them at the final URL), links with
   "click here" anchors on important pages, and pages that link
   to themselves.
10. **Hand over and re-crawl.** Give the client the map and the
    list of pages to edit. After implementation, re-crawl and
    confirm the orphan count dropped and the important pages
    gained inlinks. Record before/after counts with dates.

## Output

- `work/<client>-internal-link-map.md` — source, target, anchor
  text, placement, priority for every new link
- `work/<client>-internal-link-audit.md` — inlink counts, orphans,
  weak pages, existing link problems
- A short summary: how many orphans were fixed, which pages
  gained the most links

## Quality bar

- Every proposed link helps a real customer reading the source
  page — no links added just for SEO.
- No orphan page that should rank is left with 0 inlinks.
- Anchor text uses the site's own words, never keyword-stuffed.
- No link points to a 404 or a redirecting URL after the fix.
- Every count comes from the crawl export, not from a guess.

## Failure fixes

| Symptom | Fix |
| --- | --- |
| Orphan count does not drop after implementation | The links were added to a noindex page or a page Google cannot crawl. Check the source page is indexable. |
| A page has hundreds of inlinks but still does not rank | Inlinks are mostly from the footer or nav on every page. Add body links from relevant pages instead — one contextual link beats fifty footer links. |
| Client wants the same keyword anchor on every link | Explain it looks unnatural and can trigger a spam flag. Vary the anchor using the page's own words. |
| Too many pages to map by hand | Map the top 30 pages by traffic and revenue first. The long tail can follow the same rules later. |
| Links added but crawl shows no change | The site may be cached or the changes were not published. Confirm the live page actually contains the link. |
