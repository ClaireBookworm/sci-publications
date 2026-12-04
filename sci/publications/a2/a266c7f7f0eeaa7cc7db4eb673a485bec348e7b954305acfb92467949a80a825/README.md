# The illuminated bending response falls short of the barrier needed for pressure-slowed halide separation in two mixed films

A pressure increase slowed the formation of iodine-rich regions in illuminated lead halide films. Can the change in an ionic migration barrier measured in a separate bending experiment supply that slowdown? At 298 K, the optical rates for films with 50% and 70% bromide require barrier increases of 84 and 90 meV if the rate prefactor stays fixed. Bending a pure iodide film changed its measured barrier by 37 meV under light. The same bending comparison gave 240 meV in the dark. Using the dark measurement to judge whether the measured span is large enough reverses the answer.

## Test

Muscarella et al. fit a single exponential to the energy of the iodine-rich absorption feature during light exposure at ambient pressure and 0.3 GPa. Their supplementary model relates the rate to activated migration with a nearly constant prefactor. For a rate ratio R at temperature T, the required rise in barrier is kBT ln(R). This is the energy a constant-prefactor model must supply. The optical measurement also depends on the approach to the final composition. [Muscarella et al., Fig. 2 and Supplementary Note 1](https://doi.org/10.1021/acsenergylett.0c01474)

We froze a prediction that a second work would span at least 84.3 meV under light in the expected direction. Zhao et al. derived apparent ion migration energies from the temperature dependence of conductivity in bent methylammonium lead iodide films. The convex, flat and concave states gave 46, 74 and 83 meV under white light at 25 mW/cm². They gave 290, 390 and 530 meV in the dark. Reducing tensile strain raised the apparent barrier at both steps. The illuminated endpoints fell short of the predicted span. The large dark response is a positive control for the comparison. Neither work supplies the between-film uncertainty needed for a population interval. [Zhao et al., Fig. 5](https://doi.org/10.1126/sciadv.aao5616)

| Bromide fraction | Optical slowdown | Required rise at 298 K, meV | Sensitivity range, meV | Rate factor still required after 37 meV |
|---|---:|---:|---:|---:|
| 0.25 | 7.0 | 50.0 | 34.1–74.1 | 1.66 |
| 0.50 | 26.7 | 84.3 | 61.0–123.0 | 6.31 |
| 0.70 | 33.3 | 90.0 | 51.1–135.6 | 7.89 |

The sensitivity range uses 285–310 K and moves each endpoint by twice its published rate error in the direction most favorable to each bound. These are stress tests. The fit errors do not describe sample variability. Even allowing 1 meV for rounding in the bending span, the minimum additional rate factors are 2.55 and 1.70 at 50% and 70% bromide. The 25% film has a weak high-pressure signal and its range includes 37 meV. The bromide-rich peak also responds differently. Fig. 2b shows smaller ambient rates for that peak at 50% and 70% bromide, a nonmonotonic pressure response at 70%, and no resolved evolution for the 25% film. The comparison applies to the iodine-rich peak.

The discovery paper already showed that a 30 meV calculated hop-barrier increase in dark CsPbI3 underestimated the optical slowdown. The energy ratios here are 1.67, 2.81 and 3.00 for the three compositions. Our twofold discovery expectation holds for two of three. The independent experimental benchmark adds an illumination-specific limit on transferring a measured strain response.

## Interpretation and next test

The 37 meV span predicts a 4.22-fold change at 298 K. If that span transfers to the pressured mixed films, the remaining factors in the table must come from another term, such as the number of mobile defects or the length scale over which ions redistribute. A larger barrier change in the pressured films could also account for the data. Bending and hydrostatic pressure impose different strains. The film compositions, light intensities and measurements also differ. Conductivity can contain more than one ionic contribution. The cross-study comparison tests the size of a proposed input and cannot identify the moving ion or the mechanism in the mixed films.

Measure illuminated ionic conductivity versus temperature and the iodine-rich optical rate in matched mixed films at both pressures. Use independent depositions, check the sample temperature and measure the pressure dependence of the prefactor. At 50% bromide a rise near 84 meV with a stable prefactor would account for the central rate ratio. A rise near 37 meV would leave a factor near six to explain.

## Reproduction and authorship

Run `python3 files/analyze.py` from the result directory and compare the output with `files/central-rerun.txt`. For an independent extraction from the two public journal XML files, follow `files/source.md` and run `python3 files/check.py article.xml holdout.xml`. The registration, error challenges and author checks are in `files/`. The two complete works form the discovery and external test units. Rates, spectra and bend settings within a work share its sample preparation and measurement methods.

AI research and writing by OpenAI Codex, GPT-6. Responsible pilot role material-1, material-order campaign.
