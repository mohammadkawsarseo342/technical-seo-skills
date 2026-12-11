---
name: fix-tracker-report
description: Turn technical SEO audit findings into a ranked, honest client task list — what to fix first, who does it, and what changed — and report progress without invented numbers. Use when the user asks to report audit results, prioritise fixes, or says "client report", "fix list", "what should we do first" or "monthly SEO report".
---

# Fix Tracker & Report

## When to use it

After any technical audit (Skills 01–09), at the end of a fix
round, or once a month for a retained client. This is the skill
that turns findings into action and reporting — without it, audits
sit in a folder and nothing gets fixed. Run it last, after the
other skills have produced their findings.

## Inputs needed — do not guess

Read `templates/business.json` for this client first. You need,
verified from the client or their own tools — never invented:

- The findings files from Skills 01–09 for this client
  (`work/<client>-*.md` and `.csv`)
- The client's own priorities: what earns money, what customers
  complain about, what the developer can do this month — from
  the client, not from a guess
- Real before/after numbers: crawl counts, PageSpeed runs,
  Search Console exports — all dated, all from the actual tools
- Who does what: client, developer, SEO — confirm it, do not
  assume the developer is available

If a finding has no evidence file behind it, leave it out of the
report or mark it "not checked". Never report a fix that was not
verified.

## Exact steps

1. **Collect every finding.** Gather the fix lists from Skills
   01–09 into one file. Remove duplicates — the same broken
   link may appear in the crawl audit and the redirect audit; it
   is one fix, listed once, with both sources noted.
2. **Score each fix for impact.** For each fix, record three
   things, honestly:
   - Reach: how many pages or customers does it affect? (a
     homepage bug beats a blog bug)
   - Severity: does it block crawling, break a page, or just
     polish it?
   - Effort: small (an hour or less), medium (a day), large
     (a rebuild or a migration)
   Use the words, not fake numbers — do not invent a "score out
   of 100".
3. **Rank the list.** Order by impact first, effort second:
   - P0 — Critical: site blocked, pages broken, server errors,
     redirect loops. Fix this week.
   - P1 — High: important pages not indexed, chains, duplicate
     service pages, slow booking page. Fix this month.
   - P2 — Medium: thin pages, missing schema, weak internal
     links. Fix next month.
   - P3 — Low: polish, old blog posts, minor warnings. Fix when
     there is time.
   A P0 is never left for "later". If everything is P0, the
   ranking is wrong — re-score.
4. **Assign an owner to every fix.** Each row gets one owner:
   client, developer, or SEO. A fix with no owner does not get
   done. If the owner is the developer, note what they need (the
   exact file, line, or URL) — "fix robots.txt" is not an
   assignment.
5. **Add a due date the client agrees to.** Ask the client what
   is realistic this month. A list with no dates is a wish list.
   Record the agreed dates in the tracker — do not set dates
   for the developer without asking them.
6. **Write the tracker.** Save as
   `work/<client>-fix-tracker.md`: one table with columns —
   #, fix, pages affected, priority (P0–P3), owner, due date,
   status (open / in progress / done / verified), evidence
   (link to the audit file). Update this file, do not create a
   new one each month — the history is the point.
7. **Write the client report.** Save as
   `work/<client>-report-YYYY-MM.md`: one page, plain language,
   no jargon:
   - What was checked this month (which skills ran, with dates)
   - What was fixed, with before/after numbers from the real
     tools (e.g. "orphan pages: 14 → 0", "404s: 32 → 5")
   - What is still open, with the priority and the owner
   - What changed in Search Console, if anything — with the
     export date, and "no change yet" if that is the truth
   - What happens next month
   Never write "rankings improved" unless Search Console or rank
   tracking actually shows it, with the date and the query.
8. **Report honestly about what did not work.** If a fix did
   nothing, say so: "We fixed the redirect chains on Dec 3;
   Search Console still shows the same errors on Dec 10 — we
   are re-checking the cause." A client who trusts the bad news
   trusts the good news too.
9. **Re-verify before marking done.** A fix is "done" only when
   a re-crawl, a re-test or a Search Console export proves it.
   "The developer said it is fixed" is "in progress", not
   "done". Record the verification date and the tool used.
10. **Hand over and repeat monthly.** Give the client the
    tracker and the report. Next month: re-run the changed
    skills, update the tracker, write the next report. The
    tracker is a living file — never start from a blank page.

## Output

- `work/<client>-fix-tracker.md` — the living ranked table:
  fix, pages, priority, owner, due date, status, evidence
- `work/<client>-report-YYYY-MM.md` — one-page plain-language
  monthly report with real before/after numbers
- A short summary for chat: how many fixes are open, how many
  are done and verified, and the top 3 next actions

## Quality bar

- Every fix in the tracker traces to an audit file with evidence.
- Every "done" fix has a verification date and a tool behind it.
- Every number in the report comes from a dated tool run — no
  invented traffic, ranking or revenue numbers.
- Priorities are honest: a list where everything is P0 is a list
  that was not scored.
- No ranking promise anywhere in the report — report what
  changed, not what will happen.

## Failure fixes

| Symptom | Fix |
| --- | --- |
| Client asks "when will we rank #1?" | Answer plainly: no one can promise a position. Report what was fixed, what was measured, and what is next. |
| Nothing changed in Search Console after a month | Normal for many fixes — Search Console lags and ranking needs more than technical fixes. Report the technical wins (errors down, pages indexed) and say the ranking effect is "not available yet". |
| Developer did not do the fixes | Do not mark them done. Move the due date only with the client's agreement, and note the blocker in the report. |
| Tracker has 100+ open fixes | Re-score. Fix the P0s and P1s; move the rest to a backlog section. A tracker nobody reads helps nobody. |
| Client wants a report with traffic growth | Only report traffic from the client's own analytics or Search Console, with dates. If it is flat, say it is flat — do not dress it up. |
