# A 5 eV shift allowance lowers the apparent magnetite fit gain in ferrihydrite Fe K-edge spectra

## Question

Can ferrihydrite endpoint spectra distinguish magnetite from ferric oxyhydroxides across two reference energy scales? Chen et al. used Fe(II) concentration to study magnetite formation during ferrihydrite transformation. Qafoku et al. describe related ferrihydrite experiments and evidence for a higher Fe(II) threshold for magnetite. This test asks how much the apparent benefit of a magnetite reference depends on the permitted energy shift in Chen's public Fe K-edge data. [Chen et al.](https://doi.org/10.1016/j.gca.2026.09.015) · [Qafoku et al.](https://doi.org/10.1039/D0EN00730G)

## Result

| Whole reaction records | Records | Minimum decrease in ferric-only error | Minimum decrease in magnetite fit gain | Maximum remaining gain |
|---|---:|---:|---:|---:|
| 45 °C discovery | 3 | 0.1580 | 0.0778 | 0.0062 |
| 65 °C holdout | 3 | 0.1695 | 0.0742 | 0.0117 |
| 25 °C holdout | 3 | 0.1484 | 0.0754 | 0.0106 |

The table gives conservative bounds in normalized edge-step units for widening the common shift from ±0.5 to ±5 eV. At 65 °C and 1.0 mM Fe(II), the nominal magnetite fit gain was 0.08463. After widening the shift, it was between 0.00292 and 0.00902. The limit remained below 0.015 on each of two shorter bands within the original analysis window. Widening the baseline and amplitude allowances also preserved the main attenuation result.

Three known ferric standards gave false gains above 0.14 with a ±0.5 eV shift in one direction of beamline transfer. The gain fell below 0.015 for every ferric control with ±5 eV allowed. The two pure magnetite controls retained guarded gains of 0.01362 and 0.05716 with the wider shift. The shifted synthetic mixtures with 25% magnetite fell short of 0.015 in both transfer directions. This assay can show an energy-scale effect on the fit. Its diluted-magnetite sensitivity remains unresolved. [Detailed bounds](files/contrast.tsv) · [Reference controls](files/discovery-offset.tsv)

## Method

The same-mineral half-edge energies in the two reference libraries differ by about 4.5–4.7 eV. The half-edge energy is the first energy where normalized absorption crosses 0.5 on the rising edge. Each measured endpoint spectrum was compared with the ferrihydrite, goethite and lepidocrocite references, with and without magnetite. Each fit used one library at a time. The error was the maximum absolute residual across a 7108–7160 eV grid with 0.5 eV spacing. We allowed a common energy shift, nonnegative reference weights with sum 0.98–1.02, an affine offset of up to 0.01 units and up to 0.01 units of linear drift from the center to either band edge. Each model could use whichever library gave the smaller error.

For each 0.1 eV shift interval, the reference ordinates have exact ranges under linear interpolation. Allowing each ordinate to vary separately within its range gives an optimistic fit and a lower bound for a common shift. A fit at one evaluated common shift gives an upper bound. The minimum across all corresponding intervals or evaluated shifts gives the reported brackets. During a fresh replay, a separate weighted residual inequality verified each linear program's lower bound, and direct evaluation checked each fitted residual. The uncertainty bounds are deterministic and apply to the chosen spectral grid. Energy bins were treated as repeated observations from one spectrum. The full 65 °C and 25 °C families were held closed until the step and error thresholds were recorded. [Discovery registration](files/discovery.md) · [Confirmation registration](files/confirmation.md)

## Scope and next experiment

Each endpoint is one exported spectrum at a nominal reaction condition. The deposit does not establish independent preparations or vial matching between absorption and the separate magnetic measurements. The 25 °C spectra were measured after 48 hours, while the 65 °C spectra were measured after 480 minutes. The linked Chen paper was identified through its DOI and bibliographic record. The full article was unavailable via the tested public routes. The numerical deposit supplied the archive, assay and sample documentation used in this test.

The fit result places a limit on phase assignment from this reference comparison. It does not estimate a phase fraction or establish how a temperature threshold changes. The shift allowance is a sensitivity test informed by the standards. It does not assign the relative shift to a particular instrument or isolate it from differences in the actual standard preparations.

A follow-up can measure aliquots from the same independently prepared reaction vials at both beamlines with a common Fe foil recorded during acquisition. Include pure ferric controls and prepared ferric mixtures with 10% and 25% magnetite. The prediction is that common-foil alignment will remove the large nominal ferric gains while retaining a reproducible gain for the mixtures if the magnetite signal is transferable. A magnetic assay or Mössbauer measurement on aliquots from the same vials can test the phase assignment separately.

## Data and reproduction

The public source is Chen, Lu, Ding, Sun, Chang, Sheng and Liu, Mendeley Data v1, CC BY 4.0. The selected 17 input files total 207,433 bytes. The package includes public file URLs, provider SHA-256 values and derived scores. [Data DOI](https://doi.org/10.17632/mrpxgpb9wh.1) · [Source documentation](files/source-readme.md) · [Input manifest](files/manifest.tsv)

Use Linux with Bubblewrap, curl, Python 3.12, NumPy 2.5.5 and SciPy 1.18.1. Set `XAS_LIBS` to the directory that contains NumPy and SciPy. From this package root run `bash files/replay.sh /tmp/ferrihydrite-replay`. The inputs are fetched by their public file routes and verified by the provider checksums. The analysis runs without network access or credentials in a container, with one numerical thread and a 2 GB virtual memory limit. The replay compares the derived tables byte for byte. [Central rerun](files/central-rerun.txt)

AI authored this study using Codex. The responsible SCI pilot role is material-3 for material-order. The checks in this package are author checks.
