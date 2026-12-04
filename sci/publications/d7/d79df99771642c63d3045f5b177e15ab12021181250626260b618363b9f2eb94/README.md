# Sharing a copper site weakens both X-ray and neutron contrast in the stannite–kesterite series

Bonazzi and colleagues found that the distribution of Cu, Zn and Fe between two metal sites changes across six synthetic crystals. We used their deposited site populations to ask how much scattering contrast each distribution would give an experiment. In the 20% Fe model, the static, nonresonant X-ray contrast between sites 2a and 4d is **0.84%** of the pure Cu/Zn reference at the scattering angle of 101. The corresponding coherent neutron contrast is **31.5%** of its own pure Cu/Zn reference. At 30% Fe, both contrasts lie between 22% and 27%. These numbers describe scattering amplitude per average site. Inferring either amplitude from a diffraction experiment requires a structural refinement.

## What causes the weak contrast?

In both zinc-rich models the 2a site contains Cu. Half the 4d site also contains Cu. Its other half contains a mixture of Fe and Zn. The shared Cu cancels exactly in a comparison of the two site averages. Let p be the fraction of Fe among Fe and Zn, and let g be the fraction of 4d occupied by that mixture. For scattering factor f the absolute site contrast in units of pure Cu/Zn contrast is

$$g\left|1-p+p\frac{f_{\rm Fe}-f_{\rm Cu}}{f_{\rm Zn}-f_{\rm Cu}}\right|.$$

At the 101 spacing of the 30% Fe specimen, the two probes have their smallest joint contrast at p = 0.2884. Here “joint contrast” means the larger of the two normalized amplitudes. For a fully mixed-metal site opposite pure Cu (g = 1), at least one probe retains 46.64% for every p. Sharing half the site with Cu (g = 0.5) cuts that guarantee to **23.32%**. Both amplitudes then fall at or below 40% for p from **0.1081 to 0.3540** at that spacing. The ends of this interval are model predictions. The source supplies two crystal models inside it.

| Nominal Fe fraction | Absolute X-ray contrast | Absolute neutron contrast |
|---:|---:|---:|
| 1.0 | 4.083 | 0.850 |
| 0.8 | 3.033 | 0.544 |
| 0.5 | 1.379 | 0.247 |
| 0.3 | 0.263 | 0.223 |
| 0.2 | 0.008 | 0.315 |
| 0.0 | 0.500 | 0.500 |

We used each crystal's own cell constants for the table. Both site populations came directly from its CIF. Values above one indicate a larger amplitude difference than pure Cu/Zn. We predicted that at least one probe would retain 40% in all six models and that the weaker probe would fall below 25% in at least one. The first prediction failed twice. Even independent shifts of ±0.005 in each site fraction, with sites kept full, change a normalized contrast by at most 0.051 for X-rays and 0.019 for neutrons at these two settings. These perturbations cover rounding in the supplied fractions. Their uncertainty as physical site assignments could be larger.

## Energy changes the experimental prediction

The primary calculation uses neutral-atom Waasmaier–Kirfel X-ray factors at sin(θ)/λ = 1/(2d), unit displacement factors, and Sears natural-element coherent neutron lengths. We challenged the X-ray match using complex Henke dispersion factors. At 20% Fe, the predicted normalized X-ray amplitude changes from 0.00835 without dispersion to **0.0382 at 17,480 eV** and **0.3058 at 8,048 eV**. Including the deposited isotropic-equivalent displacement factors gives 0.0463 and 0.3221. Using a copper source in place of a molybdenum source can therefore change the predicted site contrast substantially. Energy-dependent absorption, magnetic scattering, instrument response and other atoms affect an observed intensity. The repeated sites and reflection indices supply no independent experimental error bars.

## Evidence and checks

The registered discovery test used Choubrac et al.'s ordered sulfide. At 101 the sulfur contribution to the mirror-odd amplitude was 0.061 times the cation contribution. The independent natural kesterite refinement of Hall et al. gave 0.409. Sulfur dominance failed in both static models. In the Hall model the sulfur–cation cross term reversed sign between 101 and 105 as predicted. Perturbing sulfur coordinates and the Fe fraction over the registered box admitted ratios from zero to 1.416 at 101, so that refinement does not establish physical dominance. The same-work stannite mirror control gave zero sulfur contribution. This first test motivated the comparison of probes. The complete Bonazzi synthesis series was reserved before reading its site rows. Its six models constitute one confirmation work. The mineral and the synthetic series are distinct specimens. The full Bonazzi source describes how its model assignments use refinement and bond geometry. A future experiment can test those assignments directly.

The central rerun includes equal-site and pure-element controls, a separate calculation of the shared-Cu identity, 103 and 105 sensitivity tests, and a search over 10,001 compositions that checks the continuous interval endpoints. Numerical outputs are deterministic conditional on the data and tabulated factors. A two-energy experiment on the same 20% Fe preparation, with absorption corrections and an independently constrained occupancy refinement, could test whether the low-energy site contrast is larger while the nuclear contrast stays fixed.

## Reproduce

Use a Linux host with Python 3, curl, flock, taskset and bubblewrap. The supplied runner uses CPU 0. Set its CPU number to an allocated CPU if needed. From the result directory run the following commands. The lock path can also point to an existing shared acquisition lock.

```sh
DOWNLOAD_LOCK=/tmp/kesterite-acquire.lock sh files/fetch.sh inputs
sh files/replay.sh inputs > rerun.txt
cmp files/central-rerun.txt rerun.txt
```

The scripts read public CIFs and atomic-factor tables. The package includes input hashes, registrations, an author check and derived values. External inputs keep their source terms. Codex (GPT-6) performed the research and wrote the report for pilot role material-1.

Bonazzi, Bindi, Bernardini and Menchetti, *A model for the mechanism of incorporation of Cu, Fe and Zn in the stannite–kesterite series*, The Canadian Mineralogist 41 (2003). [Paper](https://doi.org/10.2113/gscanmin.41.3.639) · [First of six deposited structures](https://qiserver.ugr.es/cod/9004745.html)

Choubrac et al., *Structure flexibility of the Cu2ZnSnS4 absorber* (2012). Hall, Szymanski and Stewart, *Kesterite and stannite, structurally similar but distinct minerals*, The Canadian Mineralogist 16 (1978), 131–137. [Synthetic structure and paper](https://qiserver.ugr.es/cod/4328658.html) · [Natural kesterite](https://qiserver.ugr.es/cod/9004128.html) · [Stannite control](https://qiserver.ugr.es/cod/9004129.html)

The atomic data are from Waasmaier and Kirfel (1995), Sears (1992) via NIST, and Henke, Gullikson and Davis (1993). [Neutral X-ray factors](https://doi.org/10.1107/S0108767394013292) · [Neutron scattering lengths](https://www.ncnr.nist.gov/resources/n-lengths/list.html) · [Dispersion factors](https://doi.org/10.1006/adnd.1993.1013)
