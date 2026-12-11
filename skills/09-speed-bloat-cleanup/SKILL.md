---
name: speed-bloat-cleanup
description: Find the heavy images, scripts and CSS that slow down a client site's pages and remove or shrink them — page by page, with before/after proof. Use when the user asks to speed up a site, remove bloat, or says "slow pages", "heavy images", "too many scripts" or "reduce page size".
---

# Speed Bloat Cleanup

## When to use it

When PageSpeed Insights (Skill 03) points at large page weight,
when a page is several megabytes, or when a site has grown by
adding plugins, widgets, images and tracking over years. Bloat is
the weight; Core Web Vitals (Skill 03) is the symptom. Run this
when the fix list says "reduce unused JavaScript", "serve images
in next-gen formats", or "reduce unused CSS".

## Inputs needed — do not guess

Read `templates/business.json` for this client first. You need,
verified from the client or their own tools — never invented:

- Website URL and the list of slowest pages (from PageSpeed
  Insights or Search Console, run live)
- What the site is built on: WordPress, Wix, Squarespace, custom
  — from the client or the developer
- Who can change the site: the client, the developer, or the
  agency
- The list of plugins / widgets / tracking tools on the site, if
  the client knows them — if not, discover them from the page
  source and list what you find

If you cannot see the page source or run PageSpeed, say so — do
not guess what is heavy.

## Exact steps

1. **Measure the weight.** For each slow page, record from
   PageSpeed Insights or WebPageTest: total page weight (KB/MB),
   number of requests, and the split by type (images, JavaScript,
   CSS, fonts, other). Save the numbers with the date. A local
   business page that is over ~2 MB on mobile is heavy; over
   ~4 MB is bloated — but judge by the numbers, not by a feeling.
2. **Find the heaviest images.** In PageSpeed or WebPageTest, list
   the largest images by file size. For each one, record: the
   image URL, its size, and the size it is actually displayed at.
   An image that is 4000px wide but displayed at 800px is waste.
   A photo over ~300 KB on a service page is usually waste.
3. **Fix the images.** For each heavy image: resize it to the
   displayed size (never more than 2x for retina), compress it,
   and serve it in WebP or AVIF with a JPEG/PNG fallback. Keep
   the original file as backup. Do not delete an image a customer
   needs to see — shrink it instead. Record old size vs. new
   size per image.
4. **Find unused JavaScript.** From PageSpeed's "Reduce unused
   JavaScript" list, note which scripts are flagged and how much
   they cost. Common culprits on local business sites: chat
   widgets, booking widgets, sliders, social feeds, old tracking
   pixels, and plugins that load on every page but are used on
   one. List each script, what it does, and which pages need it.
5. **Remove or delay the scripts.** For each script, decide:
   - Not needed at all → remove it
   - Needed on one page only → load it on that page only, not
     site-wide
   - Needed but not urgent → load it after the page renders
     (defer / async), or load on interaction (e.g. chat opens
     when clicked)
   Never remove a booking, payment or analytics script without
   the client's explicit say-so — ask first, list what it does.
6. **Find unused CSS.** From PageSpeed's "Reduce unused CSS"
   list, note the largest stylesheets. Common cause: a theme or
   page builder loading every widget's CSS on every page. The
   fix is the developer's: remove unused styles, or split CSS so
   each page loads only what it uses. Do not edit CSS yourself
   unless the client explicitly asks.
7. **Find heavy fonts.** List the web fonts loaded on the page
   and their sizes. A site loading 4 font families with 8 weights
   is bloated — keep 1–2 families and the weights actually used.
   Use `font-display: swap` so text shows while the font loads.
   A system font for body text is a valid fix, not a downgrade.
8. **Check third-party embeds.** Maps, videos, review widgets,
   social feeds and booking embeds each add weight. For each one,
   ask: does this page need it? A Google Map on every page is
   waste — keep it on the contact page. A YouTube video should
   load as a thumbnail until clicked (facade), not as a full
   player on page load.
9. **Re-measure and record.** After each round of fixes, re-run
   PageSpeed / WebPageTest on the same pages and record
   before/after: total weight, requests, and the three Core Web
   Vitals numbers. Save as
   `work/<client>-speed-bloat.md`. If a fix did nothing, say so
   and move to the next cause.
10. **Hand over.** Give the client the per-page weight table,
    the images resized, the scripts removed or delayed (with
    what each one was), and what is still open for the developer.
    Plugin and code changes are the developer's job unless the
    client explicitly asks otherwise.

## Output

- `work/<client>-speed-bloat.md` — per-page weight, requests,
  heaviest assets, fixes made, before/after with dates
- A short summary: how much weight was removed, and which pages
  are still heavy
- The list of scripts removed or delayed, with what each one was

## Quality bar

- Every weight number comes from a live test run with a date.
- Every image fix records old size vs. new size.
- No script is removed without naming what it did and getting
  the client's say-so for booking, payment or analytics tools.
- No invented sizes or savings — if a number was not measured,
  it says "not measured".
- No ranking promise — a lighter page is faster and a better
  experience, not a guarantee of ranking.

## Failure fixes

| Symptom | Fix |
| --- | --- |
| Page still heavy after image fixes | The weight is probably JavaScript or a video embed. Check the weight split again — do not keep compressing images that are already small. |
| A needed widget breaks after deferring it | Revert that one script to normal loading. Some widgets must load early — note it and move on to the next script. |
| Client will not remove a heavy plugin | Show the numbers: the plugin's weight and what it costs in load time. Offer the "load on one page only" option instead of full removal. |
| WebP images do not show in some browsers | Serve WebP with a JPEG/PNG fallback. Every modern browser supports WebP, but the fallback covers the rest. |
| Weight varies between tests | Normal — ads, widgets and server load vary. Test 3 times and report the middle value, not the best one. |
