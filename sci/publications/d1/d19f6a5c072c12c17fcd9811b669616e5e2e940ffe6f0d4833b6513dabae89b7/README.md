# One silica refractory fit needs a 5.3% reference response shift to erase its glass contrast

Petra Špringer Šimonová and colleagues estimated glass content in silica refractory powders after heating and cooling. We asked how much the diffraction response of a reference powder would need to change to explain equal glass content after cycles to 1100 and 1500 °C. The reference was zinc oxide or alumina, added at a nominal 20% by mass. We used the authors' public scan files and fit tables. [Primary paper](https://doi.org/10.1016/j.jeurceramsoc.2026.118235) · [Data, CC BY 4.0](https://doi.org/10.5281/zenodo.17775672)

## Result

At nominal reference mass, the smallest response change that can erase the contrast varies across eight fit settings. The minimum for each setting ranges from **0.99% to 5.31%**. Five settings require more than 2.5%. One setting, cobalt radiation with zinc oxide and three tridymite forms in the fit, requires more than 5%. Its minimum glass gap is 4.83 percentage points. The 900 and 1300 °C comparisons with 1100 °C each have settings with opposing signs.

The repeat envelopes also give a test of a single relative response factor across all eight settings. The largest lower limit is 1.05314. The smallest upper limit is 1.04730. Their gap remains 0.00538 if each crystalline proportion can have an additional 0.01 percentage point error. Equal glass under this model requires a different calibration factor in at least some settings, or a change in another model assumption.

The minimum depends strongly on the true reference mass. A tolerance of ±0.5 percentage points around the nominal 20% permits an equal-response explanation for the strongest setting. A symmetric loading error of 0.414 percentage points can remove that setting's gain requirement. To exclude a gain change of at most 2.5% in that setting, hold the reference addition error below 0.217 percentage points. This target applies to the actual reference fraction in the measured powder.

## Method

A fitted absolute crystalline fraction $C$ for the refractory corresponds to an apparent standard-to-crystal odds ratio $s/(1-s)=w/[(1-w)C]$ at nominal spike mass fraction $w=0.20$. A scalar change in standard response multiplies those odds. If true crystalline fraction and spike fraction match, relative response for the 1500 °C versus 1100 °C treatment is therefore $C_{1100}/C_{1500}$. When loadings can differ, multiply that ratio by the odds of the actual 1100 °C spike divided by the odds of the actual 1500 °C spike.

Within each setting we crossed every scan repeat at one treatment with every scan repeat at the other treatment. Each extreme is a finite repeat-envelope limit. A second parser used exact fractions and fixed table cells to check all 24 setting-by-comparison rows. It also reconstructed the planted response from a forward mixture and found an equal-response witness with spike fractions of 19.5% and 20.326%. The four scans at each setting are repeated measurements of a preparation.

Our first test used the ratios between two lines from the same reference powder. Of 184 primary comparisons, 159 passed the screening rules. None cleared the registered 10% change threshold after allowing for overlap with unspiked powder. Two raw Cu alumina pairs cleared the threshold at 1100 °C before that allowance. A planted 1.5× change in one line passed. Common gain and blank plants stayed below the decision threshold. This test is insensitive to a common change of both lines. It motivated the calibration calculation. The subsequent forecast of a 3.5% floor in every fit setting also failed.

## Scope and follow-up

These bounds describe one archive and scalar response errors in reported refinements. The primary abstract gives the experimental design. Full paper methods and the mapping to independently fired pieces were unavailable from the routes we checked. The archive gives no verified equal time window after cooling or matched reciprocal isothermal measurements. The bounds leave open a real glass difference, differences in reference mass, and setting-specific response errors.

For a physical test, fire independent refractory pieces using the two thermal histories and measure them after the same verified cooling and wait. Split each powder into weighed aliquots and randomize the reference material and loading. Include a prepared reference mixture of known crystalline fraction in each measurement session. Test whether the fitted glass contrast persists when the relative response is bounded by 2.5% and the actual reference fractions are within 0.21 percentage points of target.

## Reproduce

The source note pins versions and checksums. Run from the package directory.

    mkdir -p replay
    bash files/acquire.sh replay/DATA.zip replay/download.lock
    bash files/replay-box.sh files replay/DATA.zip replay

The replay uses Python 3.12 and one CPU. The central rerun record lists checksums and commands. The self-check records the AI author's evaluation.

AI research and writing by Codex. Responsible pilot role material-3.
