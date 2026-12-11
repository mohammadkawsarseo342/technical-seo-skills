---
name: core-web-vitals-fixes
description: Turn PageSpeed Insights and Search Console Core Web Vitals data into a concrete fix list, page by page — LCP, INP and CLS — for real client sites. Use when the user asks to fix Core Web Vitals, improve PageSpeed scores, or says "LCP", "CLS", "INP", "PageSpeed" or "site is slow on mobile".
---

# Core Web Vitals Fixes

## When to use it

When Search Console shows Core Web Vitals URLs as "Needs
improvement" or "Poor", when PageSpeed Insights scores are low, or
when customers complain the site feels slow on mobile. Run after
the crawl (Skill 01) so you know which pages matter most — fix the
pages that earn traffic and bookings first, not the whole site at
once.

## Inputs needed — do not guess

Read `templates/business.json` for this client first. You need,
verified from the client or their own tools — never invented:

- Website URL and the list of pages that matter most (homepage,
  top service pages, top location pages, booking/contact page)
- Google Search Console Core Web Vitals report (mobile + desktop),
  or the client exports it
- PageSpeed Insights results for the top pages (run live — do not
  reuse old screenshots)
- What the site is built on: WordPress, Wix, Squarespace, custom,
  etc. — from the client or the developer, not a guess
- Who can change the site: the client, the developer, or the agency

If Search Console is not connected, work from PageSpeed Insights
only and say so. Never invent a score.

## Exact steps

1. **Get the real numbers.** Open Search Console → Experience →
   Core Web Vitals (mobile first, then desktop). Record, per URL
   group: how many URLs are Good / Needs improvement / Poor, and
   which metric fails (LCP, INP or CLS). Note the date — the data
   is a 28-day rolling average, so today's fix will not show up
   tomorrow.
2. **Test the top pages live.** Run PageSpeed Insights on the
   homepage and the top 5–10 service/location pages, mobile first.
   Record for each: performance score, LCP, INP, CLS, and the top
   3 opportunities PageSpeed lists (e.g. "Reduce unused
   JavaScript", "Serve images in next-gen formats"). Save the
   results with the date.
3. **Find the LCP element.** For each slow page, note what the
   Largest Contentful Paint element actually is — usually the hero
   image, a headline, or a video poster. If it is an image, it
   needs to load first: preload it, compress it, and serve it in a
   modern format (WebP or AVIF) at the exact size displayed. If it
   is text blocked by a web font, the font needs to load faster or
   fall back sooner.
4. **Find the CLS causes.** Look for layout shift: images without
   width/height, ads or banners that load late, fonts that swap,
   cookie banners that push content down. The fix is to reserve
   space: set image dimensions, reserve a fixed space for banners,
   and use font-display: swap with a matching fallback font.
5. **Find the INP causes.** Interaction to Next Paint is usually
   heavy JavaScript: chat widgets, booking widgets, sliders,
   trackers. List every third-party script on the page and ask:
   does this page need it? Remove or delay what is not needed on
   that page. A chat widget on a blog post is a common waste.
6. **Make the fix list page by page.** Save as
   `work/<client>-core-web-vitals.md`: one section per page, with
   the current numbers, the failing metric, the cause, and the exact
   fix (what to change, where, and who does it). Order the list by
   traffic and bookings, not by score — a slow booking page matters
   more than a slow old blog post.
7. **Do not chase a perfect score.** A mobile score in the 70s–80s
   with all three metrics passing is a good result for a real local
   business site with a booking widget and photos. A score of 100
   is not the goal — passing metrics on the pages that earn money
   is. Say this to the client plainly.
8. **Re-test after each round of fixes.** Wait at least 28 days
   before judging Search Console, but re-run PageSpeed Insights
   immediately after a fix to confirm the lab numbers moved.
   Record before/after with dates. If a fix did nothing, say so
   and try the next cause — do not keep repeating the same fix.
9. **Separate mobile and desktop.** Mobile is what Google uses for
   ranking and what most local customers use. Fix mobile first.
   Desktop numbers are a bonus, not the priority.
10. **Hand over.** Give the client the fix list, the before/after
    numbers, and what is still open. Code, hosting and plugin
    changes are the developer's job unless the client explicitly
    asks otherwise.

## Output

- `work/<client>-core-web-vitals.md` — per-page numbers, causes,
  exact fixes, owner, before/after with dates
- A short summary: how many URLs pass / need improvement / are
  poor, and the top 3 fixes
- A note on what was deliberately not chased (e.g. a perfect 100)

## Quality bar

- Every number comes from a live PageSpeed or Search Console run
  with a date on it.
- Each fix names the actual cause (the LCP element, the shifting
  element, the blocking script) — not "make it faster".
- Fixes are ordered by business value, not by score.
- No invented scores, no "before 40, after 95" claims unless both
  runs are recorded.
- No ranking promise — passing Core Web Vitals is a ranking signal
  and a better experience, not a guarantee of ranking.

## Failure fixes

| Symptom | Fix |
| --- | --- |
| Score improves but Search Console still shows Poor | Normal — Search Console is a 28-day average of real users. Wait 28 days after the fix, then re-check. |
| LCP will not drop below the threshold | The LCP element is probably a large hero image or video. Compress it, preload it, and check the server response time — a slow server caps everything. |
| CLS keeps failing after image dimensions are set | Check ads, banners, cookie notices and font swaps. Something is still inserting content late — record a video of the load to see it. |
| INP fails on pages with a booking widget | The widget's JavaScript is the cause. Ask the developer to load it on interaction (click to load) instead of on page load. |
| PageSpeed score differs every run | Normal — lab scores vary with network and server load. Run it 3 times and report the middle value, not the best one. |
