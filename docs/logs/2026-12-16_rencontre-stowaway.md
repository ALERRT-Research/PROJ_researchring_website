# 2026-12-16 - Rencontre added to Lexical Stowaways

The repeated VR stress article went up on 2026-12-14 (see `2026-12-14_habituation-published.md`),
but its lexical stowaway was not added to the Lexical Stowaways page at the time.

- **Usage confirmed:** *rencontre* appears once in the published PDF
  (`resources/articles/article_2027_impact_of_repeated_vr_based_law_enforcement_training_on_stress_reactivity.pdf`),
  in Methods, describing the scenarios: "the facilitator initiated the rencontre by triggering
  gunshots or commanding the armed NPC to attack." The `PROJ_alerrt_cv` copy matches.
- **Page entry:** added to the top of the reversed list in `lexical_stowaways.qmd`, so it is
  #4. It links to DOI `10.1016/j.psyneuen.2026.108117` in a new tab, with the gloss "a hostile
  meeting or encounter between opposing forces or individuals; a clash or skirmish."
- **Sync:** local `main` was 3 commits behind (PR #8, Operator XR walkthrough rewrite) and was
  fast-forwarded before the edit.
- **Render:** single-file `quarto render lexical_stowaways.qmd` with the machine's Quarto
  1.11.9, not the portable 1.6.42 used on 2026-12-14. That changed the page's surrounding
  markup and added a new bootstrap CSS, a syntax-highlighting CSS, and
  `site_libs/quarto-html/scrollable-regions/`, all committed. `_site/` already mixes Quarto
  versions (1.6, 1.7, 1.10, now 1.11).
- **Commit:** `1effb14`, pushed with Hunter's approval.
- **Stowaway lexicon:** `DATA_lexical_stowaway/words.csv` already marked *rencontre* as used
  (`stress_habituation`, Hunter, 2026-11-16, commit `6830a87`). Its `used_in` field was updated
  to the published citation and DOI.
