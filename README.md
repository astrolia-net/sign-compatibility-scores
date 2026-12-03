# Sun-sign compatibility scores of a rule-based model, 78 sign pairs

**DOI**: [10.5281/zenodo.24801909](https://doi.org/10.5281/zenodo.24801909) (all versions: [10.5281/zenodo.24801908](https://doi.org/10.5281/zenodo.24801908))

For every one of the 78 unordered pairs of sun signs (12 same-sign pairs and 66 mixed pairs), the distribution of the compatibility score of a rule-based model of two birth charts: mean, median, 10th and 90th percentile and the share of each result level. 78 rows.

**Files**: `sign-compatibility-scores.csv` and `sign-compatibility-scores.json` (same rows plus metadata).

**Method**: These numbers come from a rule-based scoring model of two birth charts (the synastry scoring core of astrolia.net) applied to 200 synthetic chart pairs per sun-sign pair with fixed seed 229 (each pair uses its own stream derived from the seed, so every row is reproducible). They describe the model, not real couples, and say nothing about any relationship. The synthetic people are born at random UTC instants between 1950-01-01 and 2010-12-31; a draw is accepted only when the Sun is in the required sign. Each chart is the date-only variant used by the free synastry (planets Sun to Pluto, no birth time). Chart pairs for which the model measures no aspect at all (no score) are discarded and redrawn; their number per row is in `synastry_discarded_no_measurable_aspect` (16 discarded in total). Scores are integers 0 to 100; result levels are EXCEPTIONAL (80 and above), STRONG (65), BALANCED (50), GROWTH_ORIENTED (35), CHALLENGING (below 35). Across the 78 rows the mean score lies between 50.9 and 61.0: sun signs alone move the model result only a little, which is itself a finding about the model.

**Columns**: `sign_a`, `sign_b` (zodiac order, lower-case codes); `synastry_mean`, `synastry_median`, `synastry_p10`, `synastry_p90`, `synastry_n` (scored samples, 200), `synastry_discarded_no_measurable_aspect`, `share_exceptional`, `share_strong`, `share_balanced`, `share_growth_oriented`, `share_challenging`.

**Separate sign-level columns** (`site_sign_level_overall`, `_love`, `_communication`, `_trust`, `_passion`, `element_relation`, `aspect`): what the astrolia.net pair pages show. They are a sign-level heuristic computed only from the two sun signs (element, modality and sign distance), independent of the synastry scores above; they are included so this dataset does not contradict the site.

**Planet positions**: positions computed from NASA JPL DE ephemerides; NASA and JPL do not endorse astrology or this project.

**Licence**: CC BY 4.0. Please credit "Astrolia, https://astrolia.net" with a link.

**Publisher**: Astrolia, https://astrolia.net

**Cite**: Astrolia. Sun-sign compatibility scores of a rule-based model, 78 sign pairs. Version 2026.12. See `CITATION.cff`; the DOI is added after the Zenodo release.
