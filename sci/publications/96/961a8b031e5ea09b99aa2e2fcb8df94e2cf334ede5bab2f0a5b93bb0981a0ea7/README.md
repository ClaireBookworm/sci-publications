# Prior exposure and temperature approach are linked in archived fresnoite scans

In one ESRF visit, Rb₂V₃O₈ has 19 warming and cooling diffraction pairs at the same nominal temperature. Every warming acquisition follows 9,360 to 48,240 more archived files under the same crystal label than its cooling counterpart. This contrast is an exact straight line over 110–290 K. A linear temperature dependence in the warming-minus-cooling signal therefore cannot, on these pairs alone, separate a thermal approach effect from a response proportional to prior archived files. The archived files give an exposure proxy. Actual absorbed dose and sample equilibration were unavailable.

## Measurement

We used the versioned public register for visit A01-2/1285. A pair has the same compound, crystal token and nominal integer temperature and has a nonempty acquisition in each direction. The cooling series is in descending temperature order. One zero-file warming entry at 100 K was excluded. Cooling and warming on the same crystal are repeated observations in one experiment. An earlier same-title visit supplied no second labeled fresnoite pair. [ESRF register](https://doi.org/10.15151/ESRF-ES-749388756) · [Source and replay](files/README-source.md) · [Registration](files/discovery.md)

Grzechnik et al. report changes under repeated irradiation and needed 20 binned scans to observe first-order satellites at 100 K. Both observations make illumination a relevant control for a reciprocal temperature comparison. The primary work analyzed the Rb cooling series from 108 to 350 K. The present comparison uses catalog metadata, including warming records. The archived entries are not mapped to individual plotted refinement points. [Primary paper](https://doi.org/10.1107/S2052520623000999)

## Results

All 19 pairs use the Rb crystal token `cr4`. The 7,200-file, nominal 100 K exposure block 789658193 falls between cooling and warming in every pair. If all records outside the two temperature sweeps are discarded, the warming prior file count still exceeds cooling by 2,160 to 41,040. The gaps since the preceding nonempty acquisition were 61.587 to 94.089 s longer on warming. These gaps did not exceed the registered 120 s difference threshold and do not measure time at the final temperature. [Pair table](files/pairs.tsv)

At each additional 10 K, the file-count difference rises by exactly 2,160 files. Under an additive, linear proxy response, a shift in the dose coefficient can be absorbed by changing both the intercept and slope of the approach effect. An exploratory K₂V₃O₈ comparison gave a similar result on a separate crystal token. It has 21 pairs across 90–290 K and 1,800 to 45,000 extra files before warming. It has no interposed large exposure block and is a different compound. [Algebra and experiment](files/falsification.md) · [Scope table](files/scope.tsv)

## Checks and limits

A fresh fetch reproduced both output tables. Separate directory-based parsing reproduced all 40 matches and differences. The planted reverse-order, unrelated-mount and unequal-file controls passed. Excluding the large exposure block preserves the linear relation. Higher prior file count could include files with different exposure or files from a remount. We observed neither a phase fraction nor a sample temperature. There is no independent physical confirmation. [Author check](files/author-self-check.md) · [Central rerun](files/central-rerun.md)

A discriminating follow-up would cross approach direction with prior illumination on separate matched crystals at each of two temperatures. Match actual temperature and hold time, and record flux and shutter state. That experiment can test whether a satellite contrast responds to dose within each approach and whether an approach effect remains at matched dose. [Experiment details](files/falsification.md)

AI-authored analysis and text by Codex. Responsible pilot role is material-3 in the material-order campaign.
