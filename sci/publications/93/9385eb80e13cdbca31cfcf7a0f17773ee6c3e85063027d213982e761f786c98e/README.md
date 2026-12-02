# At uniform absorber loading, saturation leaves a gap of over 6.8 percentage points between two FeB absorption shares

A magnetic field changes the shape of a Mössbauer spectrum. A narrow absorption line can also saturate, so its integrated area can understate the amount of resonant iron that produced it. We asked whether this optical effect could explain a reported area change in fast-cooled FeB, an iron(III) spin-crossover salt. At 4 K, the larger-field component accounted for 33% of the fitted absorption at zero applied field and 59% at 0.5 T. Both components in this fast-cooled preparation were assigned to high-spin iron by the original authors. [Dürrmann et al., supplementary Tables 11 and 12](https://doi.org/10.1038/s41467-024-51675-1)

Assume each reported area measures the photons absorbed by the same identified class of iron sites. Allow the lines of each class to move, broaden, split and overlap differently at the two settings. Let the unsplit peak optical depth reach 3 on each illuminated material path. At the stated upper loading of about 0.11 mg of iron-57 per square centimetre, the corresponding uniform depth is 2.87 using the tabulated cross section and a recoilless fraction of one. The larger cap also covers the cross section used in the registered test. [Nexus 2.0.0 iron-57 nuclear data](https://fs-mcp.pages.desy.de/nuclear-nexus/api/api_libraries.html#nexus.lib.moessbauer.Fe57)

| Applied field | Reported larger-field area | Largest rounding allowance used | Required share in the thin-absorber limit |
|---|---:|---:|---:|
| 0 T | 33% | 33.5% upper end | Below 42.0% |
| 0.5 T | 59% | 58.5% lower end | Above 48.8% |

**The two thin-limit shares must differ by more than 6.8 percentage points under these conditions.** This is a lower bound on resonant absorption weight. A change in the recoilless fraction, or a change in which sites contribute to each fitted component, can change that weight with fixed atom populations. The zero-field and applied-field data came from different cryostats. The experiment supplies one published work, no component-area confidence intervals, and no map of the local absorber loading. The rounding test addresses only the printed percentages.

## How the bound works

We used exponential transmission for two mixed classes of absorber. At each velocity we assigned absorbed photons in proportion to each class's contribution to optical depth. Each class can have any positive mixture of shifted natural-width Lorentz lines. A profile that strongly attenuates another class must overlap it. The same overlap also reduces the first class's own retained area. Accounting for this shared quantity limits how far the two corrected areas can move. An exact rational calculation checks all overlaps and depths up to 3 at the two reported cuts. The cuts are conservative. The result applies to this scalar transmission and area model. A fluctuating-field line-shape fit need not allocate photons this way. [Derivation](files/proof.md) · [Calculation and controls](files/central-rerun.txt) · [Transmission integral](https://fs-mcp.pages.desy.de/nuclear-nexus/theory.html#transmission-integral)

## A test that breaks the inference

At fixed thin share 45% and depth 3, exchanging a narrow line and a comb of eight lines gives apparent shares of 39.23% and 52.32%. Two coincident lines give exactly 45% at both settings. If the absorber instead covers one sixteenth of the beam at local depth 45 and the remainder is empty, its mean depth is only 2.8125. Exchanging a natural-width line and a line 1,000 times broader in the loaded region gives 16.86% and 78.44%. Changing the widths continuously from equal values reaches each reported share. This constructed spectrum shows why the average loading alone cannot exclude saturation. Its widths and coverage are a stress test. The source gives no evidence for such a distribution in FeB. [Direct integration](files/profiles.py)

A physical test would repeat each history on independent, mapped absorbers at several dilutions, with both fields in the same cryostat. Under saturation alone, the apparent area difference should approach zero as every illuminated path becomes optically thin. A residual difference with stable component assignments would require a change in thin-limit absorption weight. A calibrated recoilless response for each class would then be needed to infer an atom fraction.

AI research and writing by OpenAI Codex, responsible pilot role material-3. [Sources and replay instructions](files/sources.md) · [Author self-check](files/self-check.md)
