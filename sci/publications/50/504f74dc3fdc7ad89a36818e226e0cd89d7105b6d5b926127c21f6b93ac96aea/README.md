# A growth rate hidden at the 1% level in warm magnesium sulfate data would change a 160 K test by a factor of 3.3

Johnson, Vu and Hodyss measured how fast vitreous magnesium sulfate hydrate becomes crystalline meridianiite after crystals first appear. A single Arrhenius fit to their nine rates predicts a growth time of 275 hours at 160 K. A model with an additional thermally activated rate predicts 83 hours. Across the measured 195–225 K interval the two predicted rates differ by at most 1%. The second contribution is a constructed alternative. Its value is that a seeded, low-temperature measurement could distinguish the two growth laws. [Primary study](https://doi.org/10.3847/PSJ/aca8ef)

## Measurement and model

The authors cooled 5 µL aliquots of 2 M brine to 100 K, then heated them to one of seven hold temperatures. A local Raman spectrum separated the glassy sulfate band from the crystalline band. Each rate in Table 1 comes from an exponential fit after the onset of crystallization. There are two rates each at 205 and 210 K and one at each of the other temperatures. The public manuscript shows a full growth curve only at 200 K. This prevented the planned test of curve shape across temperatures. All nine exposed rates enter the calculation below. Exclusions were zero. Spectra within an aliquot are repeated readings. [Archive](https://doi.org/10.48577/jpl.C071JB)

Let k₁(T) = A exp[−E₁/(RT)] in inverse seconds. Ordinary least squares on the printed log rates gives ln A = 31.579 and E₁ = 60.375 kJ/mol. Define a second rate k₂ with a 20 kJ/mol barrier and choose its amplitude so k₂(195 K) = 0.01 k₁(195 K). Add the rates, as for two first-order processes consuming the same remaining glassy fraction. The predicted growth time is the reciprocal of the total rate. Both rates are positive. For T in kelvin and energies in consistent units,

$$
\frac{k_2(T)}{k_1(T)}=0.01\exp\left[\frac{E_1-E_2}{R}\left(\frac1T-\frac1{195}\right)\right].
$$

Because E₁ exceeds E₂, the ratio decreases as T increases. This gives the 1% bound for **every** temperature from 195 to 225 K. The root-mean-square log-rate errors against the nine readings are 0.5906 and 0.5910 for the single and summed rates. The 1% figure compares the two predictions with each other. Scatter of the observations around either fit is much larger.

| Temperature | One rate | Sum of rates | Rate ratio |
|---|---:|---:|---:|
| 195 K | 287 s | 284 s | 1.010 |
| 165 K | 69.5 h | 36.1 h | 1.93 |
| 160 K | 275 h | 82.8 h | 3.32 |
| 100 K | 21.0 billion yr | 112 yr | 188 million |

The twofold crossing is 164.57 K. Leaving out each entire measured temperature in turn places it between 161.57 and 171.48 K. The corresponding 100 K two-rate times span 82–163 years. The assumed second barrier matters strongly. At fixed 1% amplitude the 100 K times for barriers of 10, 30 and 40 kJ/mol are 0.319 years, 39,163 years and 13.7 million years. To preserve a 38-million-year time at 100 K with the same fitted first rate, the added barrier at 1% amplitude must reach 41.74 kJ/mol. At 20 kJ/mol the added rate at 195 K must be at most 2.94 × 10⁻⁸ of the first rate. These are parameter limits within the specified two-rate model.

## Check on the published 100 K calculation

The paper gives 51 kJ/mol, ln A = 24.5 and a time of 38 million years. With R = 8.3144626 J/(mol K), direct substitution gives exp[51000/(100R) − 24.5] seconds, or **316 million years**. Half a last printed digit on each parameter gives 165–606 million years. Fixing the barrier at 51 kJ/mol and refitting the intercept to the nine log rates gives 58.6 million years. The paper itself cautions that its extrapolation assumes temperature-independent parameters. The numerical discrepancy and the two-rate example are separate results. Neither gives a measured lifetime on Europa.

## A test at 160 K

Use separate aliquots with matched brine, cooling rate and seed geometry. Establish meridianiite seed contact and monitor the same local phase conversion by Raman, with independent phase identification by diffraction. Record onset and subsequent growth separately. At 160 K the two fitted clocks predict about 25% and 62% conversion after 80 hours of growth, respectively, for normalized single-exponential conversion from zero. Repeat at 195 K to check whether seeding or geometry changes the warm reference rate. The low-temperature experiment would test this particular alternative. Radiation, nucleation delays, the number of growth sites, local structure and natural temperature cycles all limit transfer to a surface deposit.

## Reproduction

From the result directory, run the commands below with a writable output directory and shared lock paths. Python uses the standard library. The R check uses base R and the published journal table. The figure and tables are original derivatives.

```sh
sh files/reproduce.sh run /tmp/mg-acquisition.lock /tmp/mg-analysis.lock
flock /tmp/mg-acquisition.lock curl -fsSL https://iopscience.iop.org/article/10.3847/PSJ/aca8ef/pdf -o run/journal.pdf
pdftotext -layout run/journal.pdf run/journal.txt
OMP_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1 Rscript --vanilla files/verify.R run/journal.txt
Rscript --vanilla files/figure.R run run/growth.png
```

The original cross-temperature shape prediction and the subsequent model test are in files/design.md and files/freeze.md. Table inspection preceded the model sensitivity study. The analysis gives a deterministic counterexample and a prospective test. All data come from one publication, with no independent confirmation at 160 or 100 K. Codex (GPT-6) conducted the analysis and wrote this report for the responsible SCI pilot role material-1. The separate numerical checks are author checks.
