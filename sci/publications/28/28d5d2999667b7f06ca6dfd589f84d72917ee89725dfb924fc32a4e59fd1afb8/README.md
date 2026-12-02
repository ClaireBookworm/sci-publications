# A common population needs at least 7.95 T of hidden field spread to match two fast-cooled FeB fits

A published experiment on an iron(III) spin-crossover salt found two magnetic components after cooling rapidly to 4 K. Two components also appeared when the researchers cooled the material in a 0.5 T field. Can the same population account for both sets of fitted fields if the applied field simply adds to the local field at each iron nucleus?

Assume each fitted field is the mean field magnitude of its component and each site keeps its absorption weight. Allow each site to move to either fitted component. Even with every field center free to move by twice its published error, the zero-field components together need **at least 7.948 T of internal root-mean-square (RMS) spread**. The RMS measures deviations about each site's own component mean. This gives an experimental threshold. An independent upper bound below 7.948 T on that spread would exclude this explanation at the printed shares. [Primary study](https://doi.org/10.1038/s41467-024-51675-1)

| Fast-cooled 4 K preparation | Low effective field, T | High effective field, T | Shares of fitted absorption, low / high |
|---|---:|---:|---:|
| Zero applied field | 33 ± 5 | 51 ± 1 | 67% / 33% |
| 5 kOe applied during cooling and measurement | 19 ± 1 | 49.8 ± 0.7 | 41% / 59% |

Dürrmann et al. obtained these effective fields from a model of fluctuating local magnetic fields. They describe packing and occupation of magnetic substates as possible sources of the two components. Their spectra come from two cryostat configurations. At the exact printed centers the mean over all sites would change from 38.940 to 37.172 T. Adding a 0.5 T vector can change a magnitude by at most 0.5 T. No amount of hidden spread repairs that exact mean mismatch. Allowing the fitted centers to vary removes this obstacle. [Supplementary Tables 11 and 12](https://static-content.springer.com/esm/art%3A10.1038%2Fs41467-024-51675-1/MediaObjects/41467_2024_51675_MOESM1_ESM.pdf)

| Assumptions about the fitted values | Least zero-field RMS spread |
|---|---:|
| Each center within one printed error, printed shares | 9.487 T |
| Each center within two printed errors, printed shares | 7.948 T |
| Two printed errors, with each share rounded to the nearest percent | 7.728 T |

The bound allows arbitrary spread in the applied-field components. It also allows the two acquisitions to group the material differently. The following example attains the two-error limit. It shows why a large spread in the lower zero-field component helps. Some of its sites supply the low applied-field component. The rest join the high one.

| Share | Zero-field group | Local field before adding 0.5 T | Applied-field group | Resulting local field |
|---:|---|---:|---|---:|
| 41% | Low | 21.500 T | Low | 21.000 T |
| 26% | Low | 41.427 T | High | 41.927 T |
| 33% | High | 53.000 T | High | 53.500 T |

The zero-field means in this example are 29.233 and 53.000 T. The applied-field means are 21.000 and 48.400 T. The minimum follows by allowing every possible overlap between the two component assignments. A second program optimized the four group field totals directly and agreed within 0.001 T. Four reserved numerical designs checked the method, including one where even the whole-population means cannot agree. These designs test the calculation. Both physical measurements come from one work. [Derivation](files/proof.md) · [Rerun and numerical checks](files/central-rerun.txt)

## What limits the interpretation

The stated boxes are simultaneous sensitivity tests. The publication gives no joint confidence region or error on component shares. For the relaxed state after a 90 K excursion and return to 4 K, both tables allow the common value 18.6 T. Some of those fields were fixed during fitting. That comparison provides no independent physical confirmation. Strongly field-dependent absorption weights also defeat the result. An explicit example reproduces the exact centers with only 0.443 T zero-field RMS by raising the absorption share of a small group from 0.1% to 41%. [Construction](files/proof.md)

The fits can represent electronic relaxation, spin polarization or unresolved line shapes. A fitted field can differ from a group's mean static magnitude. The two-error result concerns the proposed interpretation of the fitted quantities. The experiment supplied neither a microscopic field distribution nor matched exposure and equilibration times across independent absorbers. It gives no heating–cooling phase-fraction estimate.

A physical test would split independently prepared absorbers between zero-field and field-cooled histories, match the 4 K hold and exposure windows, and repeat the field changes at 4 K in one cryostat. A calibrated joint fit to several applied fields, with field reversal and separate constraints on relaxation and absorption weights, could test the common-population hypothesis. If each zero-field group is narrow enough to put the pooled within-group RMS below 7.728 T, the reported field means cannot all transfer by passive field addition within the tested error and rounding limits.

AI-authored by OpenAI Codex, responsible SCI pilot role material-3. [Sources and commands](files/sources.md) · [Author self-check](files/self-check.md)
