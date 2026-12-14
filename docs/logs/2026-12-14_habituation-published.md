# 2026-12-14 - VR stress habituation study published

Hunter reported that the VR stress habituation paper (In Progress, stage D after the
2026-11-06 R&R) is published.

- **Citation:** McAllister, Martaindale, Shakya, Gaitan, Johncox, & DeArman, "Impact of
  repeated VR-based law enforcement training on stress reactivity," *Psychoneuroendocrinology*,
  196, 108117. DOI `10.1016/j.psyneuen.2026.108117`.
- **Research Output:** new `## 2027` year section with entry `{#pub-2027-repeated-vr-stress}`.
  Year 2027 is the Crossref print year (vol. 196, Feb 2027), matching Hunter's CV and the
  ALERRT CV. The summary keeps the authors' hedge: the visit-3 alpha-amylase decline may
  reflect familiarity with procedures rather than habituation. The MAP Lab collaboration line
  was carried over from the In Progress card.
- **In Progress:** the "Examining Stress Habituation Across Repeated VR Scenario Exposures"
  card was removed (7 cards remain).
- **PDF archive:** `resources/articles/article_2027_impact_of_repeated_vr_based_law_enforcement_training_on_stress_reactivity.pdf`.
- **Render (fixed in a follow-up commit):** `65c5585` was first pushed without rendered `_site/`,
  on the mistaken belief that CI renders. It does not: `publish.yml` only copies the
  committed `_site/` to `gh-pages`. Both pages were then rendered with a portable Quarto
  1.6.42, which matches the rest of `_site/`; the machine's own 1.10/1.11 would mix versions.
  The render used `RENV_ACTIVATE_PROJECT=FALSE`, because this machine's renv library holds only
  `renv`. Checks: the callout is collapsed (`aria-expanded="false"`), and In Progress shows
  7 cards and 7 trackers. The new bootstrap CSS hash differs only in unused bslib rules.
- `bob.md` was not touched (shared bob/2 card).
