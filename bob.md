---
card_schema: bob/2
project: Research Ring Website
type: website
status: active
priority: medium
importance: medium
path: /Users/PTT2/Documents/GitHub/PROJ_researchring_website
deadline: null
target: Ongoing — keep content current; add publications, grants, news as they occur
effort_remaining: as-needed
weekly_commitment: 1–2h
last_updated: 2026-12-15
blockers: null
blocking_others: null
---

## Objectives

- Maintain the public-facing Research Ring website at alerrt.org/research (or equivalent custom domain)
- Keep publications, grants, media/news, staff, and in-progress project entries current
- Support Hunter in adding content without requiring Peter's involvement for routine updates

## Team & Dependencies

| Name | Role | Affiliation | Waiting on Peter? |
|------|------|-------------|-------------------|
| Hunter Martaindale | Co-maintainer, content source, push approver | ALERRT / Texas State | No |

## This Week

- 2026-12-15 (Jessie's fork, pending pull request): Operator XR walkthrough (`training_opxr.qmd`) rewritten from Jessie's OP-2 guide, with a tabbed quick guide, updated setup and calibration steps, and a shutdown section. Not yet reviewed by Peter or Hunter.
- Decision for Peter: the Scholar-stats design conversation with Hunter has been unscheduled since 2026-07-29 — schedule it, or shelve the pipeline and accept the hardcoded banner

## Upcoming Milestones

- ~Dec 2026 (AJPH First Look): replace "Article forthcoming." on the correctional officer mortality entry with the AJPH DOI — trigger is `PROJ_noms_co_cod` production
- When the Brazil UoF training-needs paper is accepted: move it from In Progress to Research Output (preprint is CrimRxiv; confirm DOI use)
- When the Brazil gun-ownership paper appears online at IJCACJ: replace its "Article forthcoming." with the article link
- LCAN card stays at stage A until data collection starts; when the IRB clears, decide whether to add a "Data collection" stage to the tracker (changes every card)

## Start Here Next Session

- Last session (2026-11-06): In Progress page updates (habituation R&R → D; Brazil UoF submitted → D with CrimRxiv preprint; new USA UoF card at C). Live after a GitHub Pages publish stall; the recovery steps are in `docs/logs/2026-11-06_in-progress-updates.md`.
- Jessie is taking over the equipment walkthroughs (`training_*.qmd`); editing notes are in CLAUDE.md under "Ring Resources". The Tobii FAQ "use mine, just ask" line needs a real shared-login answer.
- `git fetch` and check `git log` for anything Hunter pushed since the last push.
- Scholar-stats question: read `~/.claude/projects/-Users-PTT2--claude/memory/research_ring_scholar_stats_architecture.md` (2026-07-29) and `docs/logs/2026-09-04_bob-prune.md` before resuming. Do not re-investigate `PROJ_alerrt_cv` from scratch.
- Key-exposure record and open items: `docs/logs/2026-09-06_openalex-key-exposure.md`.
- Content-editing and render/deploy procedure: `CLAUDE.md`. Push requires separate explicit approval from Peter or Hunter.

## Notes

- Scholar-stats banner on the Research page is hardcoded; a pipeline sourced from Hunter's `PROJ_alerrt_cv` is a candidate but unresolved pending a design conversation with Hunter. Open questions in the memory file and `docs/logs/2026-09-04_bob-prune.md` (see Start Here).
- Credentials never go in tracked files (convention in `CLAUDE.md`, added 2026-09-06 after an outside reader found a hardcoded OpenAlex key; key rotated, live tree scrubbed, history rewrite declined). Same habit exists in `PROJ_allostasis_stress/code/2_census.R` — fix when that project is next touched.
- gitleaks pre-commit hook live on Peter's laptop (2026-09-29; `.git/hooks` is local, so Hunter/desktop need their own). History scan flags only the rotated OpenAlex key (commit dfc5a509), expected.
- Landing-page AAD screenshot (`resources/aade_screenshot.png`) refreshed 2026-11-10 after the activeattackdata.org redesign; it bakes in the 2000–2025 counters, so retake it when the data year rolls over (headless Chrome, 1440x849 @2x, resized to 2364x1394).
- Supported Output = projects ALERRT funds without providing research support, not outside team-member collaborations (settled with Hunter 2026-07-29).
- History: `DEVLOG.md` covers build-out through 2026-05-19; `docs/logs/` from 2026-09-04 onward. Conventions live in `CLAUDE.md`, not here.

<!-- Budget: ≤ 150 lines total. History lives in docs/logs/, conventions in CLAUDE.md. -->
