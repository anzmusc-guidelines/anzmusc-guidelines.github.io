# livingguidelines.org — working notes for Claude

This repo is the public website for the **ANZMUSC Australian Living Guideline for the
Pharmacological Management of Inflammatory Arthritis** — an NHMRC-endorsed living guideline
(GRADE / Evidence-to-Decision) with two guideline pages: **Adult Inflammatory Arthritis** and
**Juvenile Idiopathic Arthritis (JIA)**. Clinical content is authored in MAGICapp; this site
presents it.

The site is maintained by **Sam Whittle** (rheumatologist and guideline lead; not a web
developer) with **Vanessa Glennon** (project manager — evidence searches, headshots, Google Forms,
Evidence Tables doc). Explain technical choices in plain language.

## Before you change anything

1. Read `.claude/site-decisions.md` — settled decisions, **known non-bugs you must not "fix"**,
   and parked items.
2. For recurring jobs, load the skill first:
   - adding a recommendation → `new-recommendation`
   - recording a quarterly evidence search → `quarterly-evidence-update`
   - adding/replacing a panellist photo → `panellist-headshot`
   - panel members, COI links, publications, media, abbreviations, text pages,
     sharing recommendation links → `site-page-updates`
   - website traffic / Google Analytics questions or reports → `analytics-report`
3. Make sure you're on current `main` (`git fetch origin main`) before branching.

## How changes get published

- GitHub Pages serves `main` directly to **livingguidelines.org** (`CNAME`). There is no build
  step and no staging site. **A push to `main` is a live change.**
- So: **always work on a branch and open a pull request.** Never push to `main`, never
  force-push, never merge the PR yourself unless Sam explicitly asks.
- To let Sam preview, serve the repo locally (`python3 -m http.server`) and open
  `/adult/`, `/jia/` etc. in the built-in browser, or share screenshots.
- Before every commit: `python3 .claude/scripts/verify_site.py` must report **no errors**.
  Mention any *new* warnings in the PR.

## Division of labour

- **Sam owns all clinical content decisions.** Claude does the mechanical work: HTML edits,
  formatting, reference hyperlinking, verification, consistency across pages.
- **Clinical text is reproduced verbatim** from the panel/MAGICapp source — never summarise,
  reorder or rephrase. Preserve source bullets as `<ul>/<li>` and source hyperlinks as `<a>`.
- **Never edit original panel rationale on your own initiative.** Editorial or factual context added
  without a panel decision goes in Living Updates blocks beside the untouched text. The one exception is
  a **panel re-deliberation**: when the panel itself revises the rationale / EtD / practical info, the
  text is revised in place - but only after the old version has been frozen with
  `archive_recommendation.py` (see `site-decisions.md` §3 and the `quarterly-evidence-update` skill).
- If something looks wrong in clinical content, or you deviate from a skill, **don't silently
  change it** — list it in the PR description under "Notes for Sam".
- Flag known quirks rather than quietly accepting or "fixing" them.

## Site map

| Path | What it is |
|---|---|
| `index.html` | Gateway — choose Adult or JIA; What's New / Coming Soon; pathway-card rec counts |
| `adult/index.html` | Adult IA guideline (teal) — cards, condition tabs (RA/PsA/axSpA/SLE), modals `rec-0…` |
| `jia/index.html` | JIA guideline (purple) — cards, modals `jia-rec-1…`, no condition tabs |
| `scripts.js` | Shared JS for both guideline pages (modal, tabs, filters, focus trap) |
| `panellists.html` | Panel members, headshots in `images/headshots/` (64 px circles) |
| `coi.html`, `methodology.html`, `how-to-use.html`, `who-we-are.html`, `funding.html`, `abbreviations.html`, `publications.html`, `media.html`, `contact.html` | About/resource pages |
| `404.html` | Root 404 — all links root-anchored |
| `sitemap.xml`, `robots.txt` | SEO; sitemap `lastmod` = real commit date |
| `.claude/` | Claude's notes, skills and checks — **not published** by GitHub Pages |
| `.claude/data/adult-references.csv`, `jia-references.csv` | Master reference lists (ref number → DOI/PubMed) used for citation superscripts |
| `.claude/data/adult-magicapp-urls.csv`, `jia-magicapp-urls.csv` | Master list of every rec's "View in MAGICapp" URL — `verify_site.py` enforces it; never ask Sam to re-collect |
| `header.css`, `header.js` | Shared phone header (compact logo row, Menu button, accordion) and click/keyboard dropdowns, on every page |
| `search.js`, `search.css`, `search-index.json` | Site-wide search in every page header. The index is **generated** — never hand-edit |
| `.claude/scripts/build_search_index.py` | Rebuilds `search-index.json` from the pages — **run after any content change**, then commit the JSON |
| `.claude/scripts/verify_site.py` | Whole-site integrity check — run before every commit |
| `<adult|jia>/archive/*.html` | Frozen, superseded versions of recommendations (public, `noindex`, not in sitemap or search). **Never edit** - `verify_site.py` checks each against `.claude/data/archive-manifest.csv` |
| `.claude/scripts/archive_recommendation.py` | Freezes a recommendation's current version as an archive page before a panel-driven rewrite |
| `.claude/scripts/rec_links.py` | Generates the direct-link list (numeric + slug) for every recommendation |
| `.claude/scripts/ga4_report.py` | Pulls GA4 reports via the Data API (credentials from the cloud environment, see `analytics-report` skill) into a Markdown digest |

Each guideline page has a slug map (`window.adultSlugMap` / `window.jiaSlugMap`) so
`/adult/#hcq-retinopathy` deep-links to `rec-18`. Every rec needs a slug.

## Conventions worth remembering

- **Dates:** card `Evidence current to Mon YYYY`; modal footer `Evidence current to: Month YYYY`;
  Data tab updates `Update N (Month YYYY)`. All three must agree. (Wording changed from
  "Updated…" in Dec 2026 so the date reads as evidence currency, not a change to the rec.) The date is the latest evidence-search month,
  including for a new rec (its Initial Evidence Synthesis month, not the panel-meeting month).
- **What's New** changes only when a rec is new or its content/facts actually change — not for
  routine "no new evidence" rounds.
- **Adult page is the reference standard**; make JIA consistent with it, not the reverse.
- **MAGICapp links** must deep-link to the specific recommendation (`/section/` or `/rec/`) and match
  `.claude/data/<adult|jia>-magicapp-urls.csv`.
- **Reference superscripts:** prefer DOI over PubMed links; `rel="noopener"`.
- **Accessibility:** text contrast ≥ 4.5:1; don't revert the sentinel-based modal focus trap.
- **Analytics:** every page carries GA `G-XQKQVSHVS5` immediately before `</head>`. `scripts.js`
  sends `view_recommendation` / `view_recommendation_tab` events (with slug, title, guideline) when
  a modal opens or a tab is chosen; keep `trackRecommendation()` intact when editing the modal code.
- **Site search:** after editing any recommendation, panellist, publication, abbreviation or text page,
  run `python3 .claude/scripts/build_search_index.py` and commit `search-index.json` (the verifier
  errors if it is stale). Header markup for the box is duplicated on every page, like the nav.
- **Header on every page** = top strip (search + partner links) → logo → Menu button → `nav#site-nav`.
  A new page copies the whole header and loads `/search.css`, `/search.js`, `/header.css`, `/header.js`.
- Spelling: Australian English. "Macular" (adjective), not "macula", e.g. "macular abnormalities".
  Monitoring wording: "6-monthly or less frequently".

## Things that live outside this repo

Ask Sam for these when a task needs them — don't guess:
Most live in Sam's Google Drive folder "Guideline Website Working Documents":
- Recommendation content (MAGICapp; Google Docs; `Adult Recommendations Text original build.xlsx`,
  `JIA_Guideline_Content_UPDATED.xlsx`) and panel lists (`Guideline Panellists.xlsx`, JIA docs)
- Quarterly search-update sheets (e.g. `IA LGL Search Updates for website August 2026.xlsx`).
  For JIA, Vanessa's `JIA LGL Search Updates for website.xlsx` is the working record of every
  search (new rows highlighted green); the JIA Data tabs should match it exactly
- Adult Evidence Tables Google Doc (Adult only; JIA has none) `1o9ncE6gWrJWJylOAXFOqd1nxLZzEz1jZFkjGs8ysMfw` — Claude
  keeps it in step with the Adult Data tabs through the Google Docs connector (`quarterly-evidence-update` Step 10)
- The feedback Google Forms (adding a rec to the dropdown is a manual step for Sam/Vanessa)

## Open backlog (as of Nov 2026)

- Adult evidence searches recorded to Nov 2026 (5 Dec 2026). Adult rec-5 and rec-9 are marked "Update in
  progress" in Vanessa's sheet; Sam chose not to show a badge on them — record their next round when it arrives
- Adult rec-0 and rec-2 show an "Update in progress" badge pending living-NMA updates after the next
  panel meeting; the Thomas 2026 Cochrane NMA (CD013562.pub2) is to be linked from rec-2 then
- 10 of 50 panellist headshots still outstanding (Vanessa collecting)
- Google Analytics API access: Sam to create the read-only service account, register the six
  custom dimensions and store the key in the cloud environment (steps in `analytics-report` skill);
  the first per-recommendation digest can follow a month or so after that
