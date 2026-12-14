# 2026-12-14 - Research page counter: corrected Scholar counts

The Research page banner (`public_research.qmd`, hardcoded) now reads 69 publications,
1,750 citations, and an h-index of 19. It previously read 67, 1,811, and 20.

- **Source:** Hunter's `PROJ_alerrt_cv`, commit ba3ef5c. Google Scholar now serves scripts only
  the first 20 publications per profile, so that repo switched to a browser-captured
  snapshot of all six team profiles (`input/scholar/2026-12-14_scholar_snapshot.md`),
  imported by `R/import_scholar_snapshot.R` with exact-title matching.
- **Why the citations and h-index went down:** the July figures were inflated by the old fuzzy
  title matcher. The 2019 FBI report took the 2000-2013 study's 617 citations; the Homicide
  Studies "Correlates" paper took the *Active Shooter Events and Response* book's 133; and three
  VR papers took a sibling's 30. Corrections total -162 and real growth since July +101.
  Details are in that repo's README and commit message.
- The banner is still hardcoded. The paused design conversation about wiring it to a pipeline
  (see `docs/logs/2026-09-04_bob-prune.md`) is unchanged; the ALERRT CV's corrected
  `metrics` are the numbers to copy until then.
- Rendered with Quarto 1.6.42 and `RENV_ACTIVATE_PROJECT=FALSE`, as in
  `2026-12-14_habituation-published.md`.
