---
name: quarterly-evidence-update
description: >
  Use this skill whenever updating a recommendation on the livingguidelines.org website
  following a quarterly evidence search. Triggers include: "update the evidence search",
  "add a new evidence update", "quarterly update for [recommendation]", "evidence search
  came back [result]", "no new evidence for [rec]", "new evidence found for [rec]",
  "update [rec name] with [month year] search results". This skill encodes all the
  precise conventions for keeping card, modal footer, Data tab, and Living Updates
  sections consistent across both Adult IA (teal) and JIA (purple) guideline pages.
  Always use this skill for any task involving evidence search result recording — even
  if the task seems simple, the consistency rules are easy to get wrong without it.
---

# Quarterly Evidence Update Skill

This skill guides the process of updating a recommendation after a quarterly evidence search. It covers all the places that need to change and the exact conventions to follow.

## Overview of what needs updating

Every evidence search update touches **up to five locations**, all of which must be consistent:

| Location | What changes |
|---|---|
| **Card footer** | `card-updated` date text (`Evidence current to Mon YYYY`) |
| **Modal footer** | `Evidence current to: [Month YYYY]` |
| **Data tab** — Evidence Summaries list | New `<li>` entry added |
| **Living Updates section** | New `update-entry` block (if applicable) |
| **What's New section** | Gateway panel entry (only if recommendation text or factual content changed) |

> **Key rule from project conventions:** The "Evidence current to" date on cards/modals = the month of the latest evidence search (for a new recommendation with no updates yet, its Initial Evidence Synthesis month). Card, modal footer, and Data tab must always be consistent with each other.

---

> **Search index:** any change to modal text (Living Updates, Data tab entries) changes the site-search index. Run `python3 .claude/scripts/build_search_index.py` before committing and include `search-index.json` in the commit.

## Step 1: Identify the recommendation and search outcome

Confirm:
- Which guideline: **Adult IA** (`adult/index.html`) or **JIA** (`jia/index.html`)
- Which recommendation (by title or rec ID, e.g. `rec-6`, `jia-rec-3`)
- The search month/year (e.g. "March 2026")
- The outcome — see the four outcome types below

> **"Update in progress" placeholder:** Some recommendations (currently Adult `rec-0` and `rec-2`,
> which are awaiting living network meta-analysis updates) show an `Update in progress` badge
> (`<span class="card-updated card-updated-pending">`) on the card and modal footer instead of a date,
> plus a `<span class="pending-note">…</span>` in the modal footer. When that update is published,
> **remove the placeholder**: change both spans back to `<span class="card-updated">Evidence current to Mon YYYY</span>`
> / `<span class="card-updated">Evidence current to: Month YYYY</span>` and delete the `pending-note` span.
> `verify_site.py` warns while a placeholder is in place and errors if only one of card/modal carries it.
> See `.claude/site-decisions.md` §3.

> **New recommendations:** When a newly published recommendation receives its first quarterly evidence update, its Data tab will contain only the "Initial Evidence Synthesis" entry (no updates yet). The first update should be labelled "Update 1". There will be no existing Living Updates block — create one only if required by the outcome type (see Step 2).

---

## Step 2: Determine the outcome type

| Outcome | Badge class | Typical text |
|---|---|---|
| No new evidence | `no-change` | "Evidence search [Month YYYY] — no new evidence identified." |
| New evidence, no change to recommendation | `no-change` | "Evidence search [Month YYYY] — new evidence identified; recommendation unchanged." |
| Factual update (e.g. PBS change, drug availability) | `factual` | Describe the factual change specifically. |
| Recommendation text amended | `text-amended` | Describe what changed and why. |

For **no new evidence** and **new evidence, no change**: add a Living Updates entry only if this is the *first* update for that recommendation, or if there's something noteworthy. Routine "no new evidence" rounds for established recommendations typically only need the Data tab list updated plus the card/modal date refreshed — no new Living Updates block needed unless instructed.

For **factual** or **text-amended** outcomes: always add a Living Updates entry.

### Fifth outcome: the panel met and reworded the supporting text

If a panel meeting has re-deliberated a recommendation (whether or not the recommendation text or
ratings changed) and Sam supplies new wording for the rationale, EtD domains or practical info, this is
**not** a Living Updates note. Follow "Panel re-deliberation: revise in place, archive the old version"
in `.claude/site-decisions.md` §3: run `.claude/scripts/archive_recommendation.py` **before the first
edit**, then revise in place, add the status note, "Updated" tags, Recommendation History entry and the
meeting's panel members, and add a What's New "Updated" entry. `jia-rec-3` is the worked example.

---

## Step 3: Update the card footer

Find the recommendation card. Update the `card-updated` span:

```html
<!-- Before -->
<span class="card-updated">Evidence current to Jan 2026</span>

<!-- After (example: March 2026 search) -->
<span class="card-updated">Evidence current to Mar 2026</span>
```

**Date format:** Abbreviated month + full year. Use standard 3-letter abbreviations: Jan, Feb, Mar, Apr, May, Jun, Jul, Aug, Sep, Oct, Nov, Dec.

---

## Step 4: Update the modal footer

Find the matching modal. Update the `Evidence current to:` span in `.modal-footer-left`:

```html
<!-- Before -->
<span class="card-updated">Evidence current to: January 2026</span>

<!-- After -->
<span class="card-updated">Evidence current to: March 2026</span>
```

**Date format here:** Full month name + full year (different from card — card uses abbreviated month).

---

## Step 5: Update the Data tab — Evidence Summaries list

Find the `<ul class="evidence-list">` inside the recommendation's Data tab content (`#[rec-id]-data`).

### If there IS a Google Drive link (new evidence found):

```html
<li><a href="[GOOGLE_DRIVE_URL]" target="_blank">Update [N] ([Month YYYY])</a></li>
```

The update number N is the next sequential number after the last listed update.

### If there is NO new evidence:

```html
<li><span class="no-link">Update [N] ([Month YYYY])</span> <span class="evidence-note">(no new evidence)</span></li>
```

Note: some recommendations use slightly different phrasing like "no new trials" — match existing phrasing style for that recommendation.

---

## Step 6: Add a Living Updates entry (when required)

See Step 2 for when this is needed. There are two placement types:

### Block Living Updates (end of Recommendation tab rationale)

Used for substantive updates visible at the bottom of the Recommendation tab. Typically for factual or text-amended outcomes.

**Adult IA version (teal):**
```html
<div class="living-updates">
    <div class="living-updates-header">
        <svg class="living-updates-icon" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20" fill="currentColor">
            <path fill-rule="evenodd" d="M15.312 11.424a5.5 5.5 0 01-9.201 2.466l-.312-.311h2.433a.75.75 0 000-1.5H3.989a.75.75 0 00-.75.75v4.242a.75.75 0 001.5 0v-2.43l.31.31a7 7 0 0011.712-3.138.75.75 0 00-1.449-.39zm1.23-3.723a.75.75 0 00.219-.53V2.929a.75.75 0 00-1.5 0v2.43l-.31-.31A7 7 0 003.239 8.188a.75.75 0 101.448.389A5.5 5.5 0 0113.89 6.11l.311.31h-2.432a.75.75 0 000 1.5h4.243a.75.75 0 00.53-.219z" clip-rule="evenodd"/>
        </svg>
        <span class="living-updates-title">Living Guideline Updates</span>
    </div>
    <div class="living-updates-content">
        <div class="update-entry">
            <span class="update-date">[Month YYYY]</span>
            <span class="update-text">[Update text here.] <span class="update-badge [badge-class]">[Badge label]</span></span>
        </div>
    </div>
</div>
```

**JIA version (purple):** Identical structure — the CSS classes are the same; the colour difference is handled by the CSS variables already defined for each page.

### Inline Living Updates (within rationale text)

Used when a specific paragraph in the rationale is affected and needs contextual annotation. Place immediately after the relevant `<p>` tag.

```html
<div class="living-updates-inline">
    <div class="living-updates-header">
        <svg class="living-updates-icon" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20" fill="currentColor">
            <path fill-rule="evenodd" d="M15.312 11.424a5.5 5.5 0 01-9.201 2.466l-.312-.311h2.433a.75.75 0 000-1.5H3.989a.75.75 0 00-.75.75v4.242a.75.75 0 001.5 0v-2.43l.31.31a7 7 0 0011.712-3.138.75.75 0 00-1.449-.39zm1.23-3.723a.75.75 0 00.219-.53V2.929a.75.75 0 00-1.5 0v2.43l-.31-.31A7 7 0 003.239 8.188a.75.75 0 101.448.389A5.5 5.5 0 0113.89 6.11l.311.31h-2.432a.75.75 0 000 1.5h4.243a.75.75 0 00.53-.219z" clip-rule="evenodd"/>
        </svg>
        <span class="living-updates-title">Update</span>
    </div>
    <div class="living-updates-content">
        <div class="update-entry">
            <span class="update-date">[Month YYYY]</span>
            <span class="update-text">[Update text here.] <span class="update-badge [badge-class]">[Badge label]</span></span>
        </div>
    </div>
</div>
```

### Badge classes and labels

| Situation | Class | Label text |
|---|---|---|
| No change / no new evidence | `no-change` | `No change` |
| Factual update (PBS, availability, etc.) | `factual` | `Factual update` |
| Recommendation text amended | `text-amended` | `Text amended` |

---

## Step 7: Adding multiple update entries to an existing Living Updates block

If a Living Updates block already exists for the recommendation, add the new entry **at the top** of the existing `living-updates-content` div (newest first):

```html
<div class="living-updates-content">
    <!-- NEW entry goes here, at top -->
    <div class="update-entry">
        <span class="update-date">March 2026</span>
        <span class="update-text">Evidence search March 2026 — no new evidence identified. <span class="update-badge no-change">No change</span></span>
    </div>
    <!-- existing entries below -->
    <div class="update-entry">
        <span class="update-date">January 2026</span>
        <span class="update-text">...</span>
    </div>
</div>
```

---

## Step 8: Update the What's New section (conditional)

The **What's New** panel on the gateway page (`index.html`) should only be updated when something has actually changed in the recommendation. Do **not** update it for routine evidence search rounds that produce no change.

| Outcome | Update What's New? |
|---|---|
| No new evidence | ✗ No |
| New evidence, recommendation unchanged | ✗ No |
| Factual update | ✓ Yes |
| Recommendation text amended | ✓ Yes |

When updating, find the existing `whats-new-item` for the recommendation and update the label from `new` to `updated` if not already done, and revise the description text to reflect what changed:

```html
<div class="whats-new-item" onclick="openModal('[rec-id]')">
    <div class="whats-new-label updated">Updated</div>
    <div class="whats-new-title">[Recommendation title]</div>
    <div class="whats-new-desc">[Brief description of what changed, e.g. "PBS listing updated."]</div>
</div>
```

If no `whats-new-item` exists yet for this recommendation, add one following the same pattern. If a What's New entry already exists and the label is already `updated`, simply revise the description text.

---

## Step 9: Verify and hand over for review

1. Run `python3 .claude/scripts/verify_site.py` from the repo root. It checks card/modal/Data-tab date consistency and update numbering for every recommendation, not just the one you touched. Any **ERROR** must be fixed before committing.
2. Commit on a branch named for the round (e.g. `evidence-update-2026-11`) and open a pull request. Never push to `main` — GitHub Pages publishes `main` directly to livingguidelines.org.
3. In the PR description, list each recommendation touched, the outcome type, and the new date, so Sam can review against the evidence-search results.

---

## Step 10: Adult only - update the Evidence Tables Google Doc

The `Adult_Guideline_Evidence_Tables` Google Doc (`1o9ncE6gWrJWJylOAXFOqd1nxLZzEz1jZFkjGs8ysMfw`) mirrors the Adult Data
tabs, one bulleted list per PICO. Sam wants it kept in step with the website (decided 5 Dec 2026; it may be retired
later). Do it in the same session as the website change, with the **Google Docs connector**
(`read_doc` / `update_doc`) - load the `google-workspace` skill and its `references/docs.md` first. If the connector
is not available, ask Sam to turn it on rather than handing over paste-ready text.

- Add each new entry as a new bullet at the end of that PICO's existing list (insert `\n<entry>` at the last bullet's
  `endIndex - 1`), so it joins the same list. Copy the text style of the item above; links on `HERE` copy the style
  of an existing linked `HERE` in the doc.
- Wording: `Update N (Month YYYY) - no new evidence`, or
  `Update N (Month YYYY) - (new evidence, no change to recommendation) please click HERE` with `HERE` linked to the
  same Drive file as the Data tab. Keep "no new trials" where that PICO already uses it.
- PICO -> rec: 1=rec-5, 2=rec-7, 3=rec-6, 4=rec-12, 5=rec-13, 6=rec-14, 8=rec-15, 9=rec-16, 10=rec-17, 11=rec-9,
  13=rec-0, 15=rec-2, 16=rec-1, 17=rec-11, 18=rec-3, 19=rec-4, 20=rec-8, 21=rec-10, 22=rec-18.
- Send one guarded batch (`writeControl.requiredRevisionId`), highest index first, then read the doc again and check
  that every PICO's "Update N (Month YYYY)" list matches its Data tab exactly. Report any mismatch to Sam.
- Known leftovers not to "fix" without Sam: PICO 21 Update 1 has a stray link on the "1" (to the search-updates
  sheet); PICO 6 Update 4 reads "please click HERE" with no link (the website shows it as no new evidence).

---

## Core principles to never violate

1. **Never modify original panel rationale language** (except to install new wording from a panel re-deliberation, after archiving - see the fifth outcome above). The Living Updates system exists precisely to preserve the historical accuracy of what the panel said at the time. New context goes in Living Updates blocks — not edits to existing rationale text.

2. **Card date, modal footer date, and Data tab must always be consistent.** After any update, verify all three show the same month/year (card uses abbreviated month, modal uses full month name).

3. **The Data tab evidence list is append-only.** Never remove or alter existing entries. Always add new ones at the bottom of the list. The one exception is a correction Vanessa asks for in her search-update summary (e.g. Dec 2026: a missed Aug 2025 search for rec-1, so Update 5 onwards was renumbered) - make it on the website and in the Evidence Tables doc, and say so in the PR's "Notes for Sam".

4. **Match the phrasing style of the existing recommendation.** Some use "no new evidence", some use "no new trials" — use whatever is already established for that specific recommendation's evidence list.

---

## Quick reference: full update checklist

- [ ] Card footer date updated (abbreviated month, e.g. "Mar 2026")
- [ ] Modal footer date updated (full month, e.g. "March 2026")
- [ ] Data tab evidence list: new `<li>` added at bottom
- [ ] Data tab date (`card-updated` span) updated to match card/modal
- [ ] Living Updates entry added (if factual/text-amended, or first update for this rec)
- [ ] What's New section updated (only if factual/text-amended outcome)
- [ ] All three dates consistent with each other (card, modal footer, Data tab)
- [ ] Original panel language untouched
- [ ] `verify_site.py` passes with no errors
- [ ] Changes on a branch with a PR opened — not pushed to `main`
- [ ] Adult only: Evidence Tables Google Doc updated by Claude via the Google Docs connector and checked against the Data tabs (Step 10; Doc ID: `1o9ncE6gWrJWJylOAXFOqd1nxLZzEz1jZFkjGs8ysMfw`). JIA has no Google Doc — Vanessa's `JIA LGL Search Updates for website.xlsx` is the record; match it exactly
