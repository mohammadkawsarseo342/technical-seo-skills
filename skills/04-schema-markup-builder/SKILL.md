---
name: schema-markup-builder
description: Write valid JSON-LD schema markup for every page type on a client site — LocalBusiness, Service, FAQ, BreadcrumbList, Article, Review — and validate it before it goes live. Use when the user asks to add schema, fix schema errors, or says "JSON-LD", "structured data", "rich results" or "schema markup".
---

# Schema Markup Builder

## When to use it

When a client site has no structured data, when Search Console
shows schema errors, or when a new page type (service, FAQ,
location) is launched. Schema helps Google understand the page and
makes it eligible for rich results — it does not guarantee them.
Run after the crawl (Skill 01) so you know every page type that
exists.

## Inputs needed — do not guess

Read `templates/business.json` for this client first. You need,
verified from the client or their website — never invented:

- Business name, address, phone, website, hours, services, areas
  served — from `business.json`, filled in from the website
- The page types on the site: homepage, service pages, location
  pages, FAQ pages, blog posts, contact page
- The exact service names and descriptions as written on the
  website — schema must match the visible page, never add a
  service the page does not mention
- Any existing schema on the site (from a crawl or a page view) —
  so you do not create duplicates
- Reviews, ratings, prices: only if they are real and visible on
  the site. Never add a rating, a review count or a price that is
  not on the page

If a field is not verified, leave it out of the schema. Missing
fields are fine; false fields are not.

## Exact steps

1. **List the page types.** From the crawl, list every template:
   homepage, service, location, FAQ, blog, contact. One schema
   type per template — do not write a one-off schema for every
   single URL by hand.
2. **Map each page type to a schema type.** The common map for a
   local service business:
   - Homepage → `LocalBusiness` (or a more specific type such as
     `MedicalBusiness`, `RoofingContractor`, `Landscaping` — only
     if the type genuinely fits)
   - Service page → `Service` (+ `LocalBusiness` as provider)
   - Location / city page → `LocalBusiness` with `areaServed`
   - FAQ section → `FAQPage` (only for real questions and answers
     visible on the page)
   - Blog post → `Article` or `BlogPosting`
   - Every page → `BreadcrumbList`
3. **Write the LocalBusiness block first.** Use only verified
   fields: `name`, `address` (PostalAddress), `telephone`,
   `url`, `openingHoursSpecification`, `priceRange` (only if the
   website states it — use the site's own words, e.g. "$$", only
   if that is what the site shows), `sameAs` (real social profile
   URLs only), `areaServed` (real cities served). Never add a
   service, a city or a phone number that is not on the website.
4. **Write the Service blocks.** One `Service` per service page:
   `name` and `description` in the website's own words, `provider`
   pointing to the LocalBusiness, `areaServed` for the cities that
   page serves. Do not list prices unless the page lists them.
5. **Write FAQPage only from visible FAQs.** Each `Question` must
   have the exact question text and the exact answer text shown on
   the page. Do not invent questions. Do not mark up a FAQ that is
   hidden behind a login or not on the page.
6. **Never fake reviews or ratings.** `AggregateRating` and
   `Review` go in only if the ratings are real, visible on the
   site, and from real customers. Never invent a rating value, a
   review count, or a review text. If in doubt, leave it out —
   fake review markup is a manual-action risk.
7. **Validate before publishing.** Paste each block into the
   Schema Markup Validator (validator.schema.org) and Google's
   Rich Results Test. Fix every error. Warnings are acceptable
   only if the field genuinely does not exist — note them in the
   handover. Save the validation result (pass / errors fixed) with
   the date.
8. **Place the JSON-LD correctly.** One `<script
   type="application/ld+json">` block per page, in the `<head>` or
   before `</body>`. Do not put two LocalBusiness blocks on one
   page. If the site already has schema from a plugin, check for
   duplicates first — duplicate or conflicting schema is worse
   than none.
9. **Check Search Console after launch.** After 1–2 weeks, open
   Search Console → Enhancements and record which rich result
   types are valid, which have errors, and which pages show
   enhancements. Fix errors, note "not available" where Google
   shows nothing.
10. **Hand over the files.** Save every block as
    `work/<client>-schema-<page-type>.json` plus a
    `work/<client>-schema.md` listing: which pages got which
    schema, validation results, and what the developer must paste
    where. Schema changes are the developer's job unless the
    client explicitly asks otherwise.

## Output

- `work/<client>-schema-<page-type>.json` — one validated JSON-LD
  block per page type
- `work/<client>-schema.md` — page-type map, validation results,
  implementation notes
- A short summary: which pages got schema, what was left out and
  why

## Quality bar

- Every field in the schema is visible on the page or verified in
  `business.json`.
- Every block passes the Schema Markup Validator with zero errors
  before handover.
- No duplicate schema blocks on any page.
- No fake ratings, reviews, prices or services.
- No promise of rich results — schema is eligibility, not a
  guarantee.

## Failure fixes

| Symptom | Fix |
| --- | --- |
| Validator shows errors | Fix the field, do not delete the whole block. Common cause: a missing required field or a wrong type (e.g. a string where an object is expected). |
| Rich Results Test says "not eligible" | The page type may not support that rich result, or the content is not on the page. Check Google's documentation for that result type — do not force it. |
| Two LocalBusiness blocks on one page | Remove one. A plugin and a manual block are both firing — keep the one with the correct data. |
| Search Console shows schema errors after launch | Re-validate the live page (not the draft). The published page may differ from what was tested. |
| No rich results after 4 weeks | Normal — Google decides whether to show them. Schema is still worth keeping for understanding. Report it honestly as "not available". |
