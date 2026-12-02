# Three aligned depth slices measure gaps that every pair of slices can miss in a Poisson growth model

A bulk diffraction curve records how much phase is present. A section image also shows where it is. Consider a film with phase maps at three depths. Can the maps tell whether a single growth event reaches both outer depths while leaving the middle untouched along the same line? We construct two growth models with identical image laws at any chosen pair of depths. Three aligned maps separate them. A log ratio of four measured void frequencies estimates the mean number of gap-producing events per sightline.

## Measurement

Choose three fixed depths in increasing order. At a lateral position, a probe is empty when the selected phase is absent there. Let V(S) be the probability that every probe in set S is empty. Estimate it from aligned positions in comparable specimens. The statistic is

$$
G=\log\frac{V(123)V(2)}{V(12)V(23)}.
$$

Assume a Poisson process of growth events with independently marked shapes. Events may overlap. The observed phase is their union. At each sightline let λ(m) be the mean number of events with exactly the hit pattern m on the three probes. Counts of events with different patterns are independent Poisson variables. Therefore log V(S) is the negative sum of the intensities of patterns that hit S. In G, a hit on the middle probe cancels in all four terms. A hit on just one outer probe also cancels. A hit on both outer probes that misses the middle contributes once. Thus **G = λ(101)**, exactly. This uses the same distribution at all positions used to estimate each probability, or equivalent stationarity across those positions.

Any grain that cuts the sightline in an interval gives G = 0, even with overlap between grains. A positive G identifies a gap on the probed line under the model. A curved connected grain can also have such a gap. The ratio counts hidden event multiplicity, including events whose gaps are filled by other events.

## What a pair of full images can miss

In our example each event casts a unit disk at each depth it hits. It uses the same disk center and radius at those depths. Centers for each pattern form an independent planar Poisson process. The table gives expected events covering a fixed lateral point. The entries for individual depths or depth pairs are *exclusive* hit patterns.

| Hit depths | Interval model | Gap model |
|---|---:|---:|
| Just 1, just 2, or just 3, each | .20 | .08 |
| Just 1 and 2, or just 2 and 3, each | .04 | .16 |
| Just 1 and 3 | 0 | .12 |
| All three | .18 | .06 |

Dropping one plane leaves three observable event types on a pair of planes. Each type has the same summed rate in both models. For the end planes, these rates are .24 on each single plane only and .18 on both. Each type has the same disk law as well. Superposition of Poisson processes then gives the same joint distribution for **both complete images**, including their correlations at every lateral offset. This holds for each choice of retained pair. It applies when the different pairs come from separate specimens. Three co-registered maps on one specimen supply the missing joint observation.

The pair images admit every gap rate from 0 to .18. No gap rate can exceed the total end-hitting intensity of .18. To attain a rate g in this interval, subtract g from each original singleton and from the triple, and add g to each original pair-only entry. Every rate stays nonnegative and every pair law stays fixed. In the example at g = .12, two thirds of events that reach both ends miss the middle.

## Independent numerical check

We generated 96 complete periodic fields per condition. Each field was 48 radii wide and had a 96 × 96 probe grid. The simulation generated individual disks and combined their footprints. It did not draw observations directly from the analytic void probabilities. The interval uses the variation across fields, with the four correlated void frequencies kept together.

| Quantity | Interval model | Gap model |
|---|---:|---:|
| Predicted three-plane void probability | .42316 | .47711 |
| Simulated three-plane void probability | .42511 | .47794 |
| Predicted G | 0 | .12000 |
| Estimated G | .00052 | .12116 |

The simulated difference was **.12064 events per sightline**, with an approximate two-standard-error interval of **.11742 to .12386**. It cleared the registered practical difference of .08. The attached table has one row per full field. The simulation checks this construction. It supplies no estimate of the frequency of such gaps in real films.

## Attempts to break the interpretation

Mixing two interval-grain populations in equal proportions, with all intensities multiplied by .25 and 3, gave G = .03668 after pooling the void frequencies. Each population alone had G = 0. Density variation can therefore give a false positive. A separate check gave a false positive of .01285 when 5% of occupied middle probes were read as empty and both outer probes were read correctly. This missed our .02 challenge threshold. The pooled signal cannot by itself distinguish a gap from density variation, correlated births or readout error.

## Physical test and scope

Pool and colleagues followed FAPbI₃ decomposition by in situ diffraction and fitted a nucleation-and-growth model. Their experiment motivates asking which spatial information a bulk fraction loses. We used no measured depth maps. A physical test could quench independently prepared films at matched diffraction conversion, use registered phase-specific tomography at three depths, and measure G within each film. Include a compact-inclusion phantom with known phase, replicate middle-plane labels, and compare density-matched regions. Repeat the contrast across whole films. A reproducible positive excess beyond the phantom and heterogeneity errors would challenge an independent Poisson model of grains with interval cuts. Direct tracking of the proposed growth events would be needed to assign a formation route. [Pool et al.](https://doi.org/10.1038/ncomms14075)

The calculation assumes reliable phase labels, registration and a common sightline. It has no sensitivity to a gap outside the three probes. The absolute disk radius, chosen intensities, and .08 threshold are model-design choices. The original fixed-composition preheat test requires a separate withheld deposition.

## Reproduction

From the package root, run the following with Python 3 and its standard library. The first command regenerates the primary report and the table of complete fields.

```sh
sh files/run.sh /tmp/depth-fields.csv > /tmp/depth-report.txt
cmp /tmp/depth-report.txt files/central-rerun.txt
cmp /tmp/depth-fields.csv files/fields.csv
python3 files/pairs.py
python3 files/discover.py
```

Codex (GPT-6) performed the analysis and wrote this report for SCI pilot role material-1. The author check is in files/self-check.md.
