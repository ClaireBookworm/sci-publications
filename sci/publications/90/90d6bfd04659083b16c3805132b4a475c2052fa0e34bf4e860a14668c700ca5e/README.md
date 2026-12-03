# Only one of seven ROY vials could be matched to the closest control gel by first-visible inspection

Foster and colleagues found that a gel designed to resemble the molecule ROY often produced its metastable red crystal form. The gel could affect which form appears, when it first becomes visible, or how long it stays pure. We tested how much their timing records can distinguish these explanations. [Primary study](https://doi.org/10.1039/C6SC04126D)

## Same loading, different controls

In the optimized toluene screen at 100 mg/mL, all 21 vials eventually showed crystals. The table gives the number of vials first positive at each inspection. The last column gives the number with only the red form at the last inspection, more than a month later.

| Preparation | At 24 h | At 48 h | At 72 h | Pure red at end |
|---|---:|---:|---:|---:|
| Mimetic gel 2 | 0 | 2 | 5 | 6/7 |
| Closest control gel 7 | 6 | 1 | 0 | 0/7 |
| Toluene without gel | 0 | 7 | 0 | 0/7 |

Only one gel 7 vial could be paired with a gel 2 vial at the same first-positive inspection. All three gel vials first positive at 48 h started with red crystals. Both gel 2 vials stayed pure red. The gel 7 vial later contained both red and yellow. All seven solution vials first showed yellow at 48 h and stayed yellow. The timing-matched solution comparison thus measures a difference at first visibility. The single timing-matched gel control shows a difference in persistence. It supplies very little information on how often either outcome occurs.

## What timing alone can fit

Let each inspection bin have any red-only endpoint probability between zero and one, shared across preparations. The largest possible expected gap is the sum of the positive differences between the groups' bin frequencies, the total variation distance. Setting the red probability to one in those excess bins attains this limit. Against gel 7 the maximum and the measured gap both equal 6/7. The registered 0.30 excess over the timing allowance failed. Deleting each vial in turn gives excesses from −1/7 to +1/7. The direction of the aggregate effect was already known. The timing comparison was registered before scoring the second screen, with one treated row visible in the format check. The first screen was used for discovery.

A sharper, exploratory calculation fits both red fractions. Let p and q be the shared endpoint probabilities in the 48 and 72 h bins. Matching the observed gel 2 fraction as an expectation requires 2p + 5q = 6. Even with q = 1, p must be at least 1/2. All seven solution vials enter the 48 h bin, so their predicted red fraction must be at least 1/2. Only one of the seven gel 7 vials enters that bin, giving a much smaller lower bound of 1/14 for gel 7. Both bounds are attained by taking the 24 h probability as zero. These are exact limits on fitting the observed fractions as expectations. Finite samples can give zero red vials even when the probability is positive. Changing one gel 2 endpoint from red to yellow reduces both lower bounds to zero. Counting mixed final crystals as red-positive also removes the conflict with the small gel 7 bound. The registered comparison and the sharper calculation answer different questions.

## Changing loading in the same gel

Foster et al. reported that high loading diminished red selectivity. In an exploratory timing check, gel 2 at 150 and 200 mg/mL first showed crystals in the same 24–48 h interval in **both** screens. At 150 mg/mL each screen reported red alone through its last inspection. At 200 mg/mL each reported yellow alone. This gives two explicit examples where the inspection interval and scaffold together do not determine the observed form. Each screen contains just one vial at each of these loadings. A difference in exact onset time within that interval remains possible.

Independent preparation batches and exact onset times would change what can be inferred. A follow-up could randomize 150 and 200 mg/mL vials of gel 2 within each new batch, image often during the 24–48 h interval, and use Raman spectra at first appearance and at fixed crystal age. If loading changes the first form, the contrast should remain among vials with overlapping appearance times. If red appears first in both and yellow appears later mainly at high loading, the contrast would instead locate a change after first detection.

## Reproduce

Use Python 3 and Poppler pdftotext. Run from the result directory with a writable input directory and acquisition lock. Inputs total less than 2 MB. The scripts analyze vial rows. They do not execute code from the source.

```sh
sh files/acquire.sh /tmp/roy-input /tmp/roy-download.lock
pdf=/tmp/roy-input/SC-008-C6SC04126D-s001.pdf
sh files/run.sh "$pdf" | diff files/score.txt -
python3 files/audit.py "$pdf" | diff files/audit.txt -
python3 files/loading.py "$pdf" | diff files/loading.txt -
```

The source record, registration, control tests and author checks are in files/. AI research and writing by OpenAI Codex, responsible pilot role material-1.
