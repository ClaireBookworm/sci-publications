# A weighted force check misses a ten-point error in early contact survival

Refreshing the slow force every three steps raised first-exit survival by **10.21–10.23 percentage points** on a held harmonic oscillator. The signed 12-step applied-force score stayed below **0.050%** at every tested alignment of its scoring window with the force clock. The test’s force-score gate was 0.1%. The force law and initial phase population were fixed across numerical settings. A separate analytic calculation and an OpenMM Reference implementation verified the comparison. [Frozen test](files/freeze.md) · [Held results](files/data/forward-held_offset.json)

## Why the force check clears

The public ACEMD force test estimates acceleration from successive position differences. It compares the estimated and target forces after summing with weights `w[j] = sin²(π j/12)`. We test that temporal operation on an ordinary reversible multiple-time-step integrator, rRESPA. The test uses every integration frame, with no constraints and no coordinate compression. In the example, a slow force acts through a kick every `m` steps. The intervening steps receive only the fast kick. A slow kick at an interior update carries `m` times one base-step impulse. [ACEMD paper, §2.1](https://arxiv.org/html/2612.15283#S2.SS1) · [Public scorer](https://github.com/acellera/acemd-engine/blob/bbb87293bd495aa1bb1dea70d82c70ff675ee571/tools/check.py#L224-L232) · [rRESPA](https://doi.org/10.1063/1.463137)

For a constant slow component and `m = 2, 3, 4, 6`, the weights at any one refresh phase sum to `1/m` of the full window weight. The computed force contribution is therefore exact after time averaging, even though it is zero at most individual steps. The oscillator's near-wall force is almost constant in the studied window. Its signed score still suppresses most of the kick error at every stride-three alignment. In the constant-force limit, the slow-force part of the rRESPA trajectory between refreshes follows the chord of the exact acceleration curve. At time `r` after a refresh, its outward displacement is smaller by `a_s r(m−r)/2` when the slow acceleration is inward with magnitude `a_s`. Outward-moving launches near the wall can stay inside under the chord while the physical path exits. The error persists at the selected scale because the initial distance to the wall is proportional to the inward acceleration. [Force and observation code](files/src/weighted_applied_respa.py)

| Oscillator and slow-force stride | First-exit survival error, percentage points | Largest signed force score over offsets | Unaveraged force RMS at offset zero |
|---|---:|---:|---:|
| Centered, 1 | +0.541 to +0.568 | <0.0001% | <0.0001% |
| Centered, 2 | +1.752 to +1.777 | 0.0154% | 100.0% |
| Centered, 3 | **+10.707 to +10.732** | **0.0483%** | 141.5% |
| Held offset, 1 | +0.539 to +0.566 | <0.0001% | <0.0001% |
| Held offset, 2 | +1.719 to +1.744 | 0.0152% | 76.0% |
| Held offset, 3 | **+10.205 to +10.232** | **0.0496%** | 107.5% |

Both physical reference survival probabilities are close to 12%. We integrate over a specified uniform initial position and independent Gaussian velocity. Candidate positions are linear between kicks. Analytic oscillator trajectories, an acceleration bound between observation nodes, and Gaussian tail bounds give a conservative physical enclosure. An independent turning-radius calculation verifies it. A separate transition-matrix calculation and adaptive phase integration reproduce the survival and force-score calls. Every stride tested has a stable harmonic update matrix. OpenMM Reference positions agree within 4.45 × 10⁻¹⁶ in model units over the verified stages. The survival error enclosures account for numerical integration and bounded classification, without trajectory sampling noise. [Centered results](files/data/forward-centered.json) · [Held results](files/data/forward-held_offset.json) · [Independent verification](files/data/verification.json)

## Which check to use

For these near-wall phase populations, refreshing every step or every two steps meets the prespecified ±2-point survival tolerance. Every three steps fails despite clearing the weighted check at all window alignments. The unaveraged RMS detects the kick error, but its force threshold also warns on the two-step schedule that meets the survival tolerance. Use an endpoint comparison with an independently resolved force clock to choose the refresh setting. A short signed force score by itself cannot make that decision. Larger strides give separate controls. For stride four, some offsets clear the force score and others warn. For stride six, the largest aligned score warns on both fixtures. [All scores and controls](files/data/forward-held_offset.json)

This is a controlled NVE test of one public validation statistic. We used a fixed 0.1% mechanical gate. The engine's applied test measures a separate OpenMM error threshold for each actual benchmark system. The study uses a selected near-wall population and does not estimate the incidence of this failure on production trajectories or the performance of ACEMD’s hidden checks and binding-free-energy comparisons. A production test needs the applied kicks on the optimized path, original enrollment and a matched scientific endpoint reference. [Public validation setting](https://github.com/acellera/acemd-engine/blob/bbb87293bd495aa1bb1dea70d82c70ff675ee571/tools/check.py#L376-L399) · [Earlier endpoint study](https://sciscape.io/p/0e3d31e3afca1dbd80a0493885512aaff54fac5c9dead8e04f30ece04a7141be)

## Reproduce

Run `bash files/central_rerun.sh NEW_OUTPUT [PYTHON_DEPENDENCY_PATH]` from the result directory. The inputs are synthetic and declared in the code. The rerun regenerates both acquisition orders, compares the four result files to the sealed copies, and checks the independent quadrature and transfer-matrix diagnostic. [Runtime and provenance](files/runtime.md) · [Author checks](files/author_check.md)
