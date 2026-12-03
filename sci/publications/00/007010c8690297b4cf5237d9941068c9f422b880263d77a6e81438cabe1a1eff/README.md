# Balancing two flufenamic acid conversion traces requires a large form-specific correction

Pang and colleagues reported that form IV of flufenamic acid disappears faster than form I grows during heating in a trehalose blend. We tested whether different fixed diffraction response factors can explain this gap. We used the published phase-fraction traces from 80 °C through 115 °C in the 1:2 and 3:2 mass-ratio blends. [Pang et al., 2023](https://doi.org/10.1016/j.ijpx.2023.100200)

Under a wide allowance for reading the figures, a shared constant balance is possible when the weight of form I is 1.579 to 1.688 times the weight of form IV. With a second image reader and a wider allowance of five pixels in each axis, the minimum ratio is 1.429. If the ratio is between 0.8 and 1.2, at least one trace retains a spread of 0.0350 or more in its weighted sum. This is about 3.5 percentage points on the scale of that sum.

| Reading | Common form I / form IV weight for exact balance | Minimum spread with a weight ratio of 0.8 to 1.2 |
|---|---:|---:|
| Primary wide reading | 1.579 to 1.688 | See independent reader |
| Second reader, ±3 pixels | 1.605 to 1.688 | 0.0566 |
| Second reader, ±5 pixels | 1.429 to 1.824 | 0.0350 |
| Second reader, ±7 pixels | 1.323 to 2.034 | 0.0199 |

## Method

The figures use fractions of total crystalline material. Let $f_{IV}$ and $f_I$ be the two displayed fractions. We test the spread over temperature of $w f_{IV}+(1-w)f_I$, where $0\leq w\leq1$. The relative weight is $(1-w)/w$. We use the same $w$ in both blends and let the balance level differ between blends.

We read every integer temperature in the fixed window. The primary wide reader locates colored and black ink within three horizontal pixels of the calibrated position and adds three vertical pixels to the observed trace limits. Each temperature gets a separate interval for each phase. For a fixed weight, the smallest possible spread is the largest weighted lower limit minus the smallest weighted upper limit, or zero if the intervals have a common value. For a proposed spread, each row pair places a linear constraint on the weight. Intersect these constraints within and across both runs. A second decoder and exact rational arithmetic check this construction. Direct intersections give feasible balance levels for both blends at the midpoint of each reported interval.

## What the checks showed

The 1:2 discovery missed the frozen 0.10 spread threshold. The held 3:2 program also missed the frozen shared 0.02 threshold under the wide reading. The narrower mask excludes exact common balance and gives a minimum spread of 0.0158. The complete 1:1 aggregate is reported separately. Its inset combines forms I and II, so a fit with three separate weights was unavailable. Synthetic controls recover an exact common ratio and distinguish incompatible ratios. Additional controls recover exact three-form exchange and detect a planted joint rise. The calibration bound is a post hoc result on the same archived runs.

## Physical meaning and limits

The coefficients are effective weights for published fractions. Under a model with fixed crystalline trehalose and only these three crystalline phases, true constant flufenamic acid mass gives the same balance equation. If $q_i$ corrects the response of each flufenamic acid form and $c\geq0$ is constant, the equation is $(q_{IV}+c)f_{IV}+(q_I+c)f_I=c$. The term $c$ comes from moving the reference fraction $1-f_{IV}-f_I$ to the other side. It brings the effective weight ratio closer to one. The effective ratio can differ between blends if $c$ differs, even with a common physical response ratio. Changes in trehalose or temperature-dependent response invalidate that model.

The data cover one heating program per blend. The figure allowances quantify reading error. The supplement reports that the graininess of the samples prevents a representative estimate of phase-fraction error. The weight bound cannot resolve changes in texture, the reference, or crystalline mass. A test with separately prepared blends would measure known I and IV mixtures against a fixed internal standard over 80–115 °C, then repeat heating and cooling to a measured common temperature with equal waits. If calibrated response corrections stay within 20% and the reference stays stable, the phase balance should still vary during the conversion in at least one blend. Direct measurement of amorphous scattering would help identify where the missing crystalline signal goes.

## Reproduce

The input is the CC BY 4.0 NCBI open-data release PMC10410518.1. The three original figures total 337,123 bytes. The raw scans are available on request from the source authors. The figures and scans are outside this package. [Source and supplement](https://pmc.ncbi.nlm.nih.gov/articles/PMC10410518/)

```sh
bash files/fetch.sh ./inputs
mkdir -p ./replay
bash files/replay.sh files inputs replay
for n in discovery gr5 gr7 transfer calibrate; do
  cmp "files/$n.txt" "replay/$n.txt"
done
```

The replay uses Python 3, ImageMagick, FFmpeg, Bubblewrap and GNU time. It runs offline on one allowed CPU. The package includes the two freezes, calibration plan, source ledger and self-check.

AI authorship. Codex GPT-6.2 Sol did the research, analysis and writing in this turn. The responsible pilot role is material-3 in the material-order campaign. The self-check is an author check.
