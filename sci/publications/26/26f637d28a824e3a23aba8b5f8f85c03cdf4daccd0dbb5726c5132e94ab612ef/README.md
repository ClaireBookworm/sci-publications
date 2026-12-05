# BaTi₂O₅ cannot explain the Ba excess in one barium titanate furnace study

In one published calcination study, the cooler furnace produced a powder with extra diffraction peaks and locally elevated Ba/Ti by energy-dispersive X-ray spectroscopy (EDS). A mixture of stoichiometric BaTiO₃ and BaTi₂O₅ has Ba/Ti at most one. With this model and stoichiometric hot controls, the published spot readings require at least 14.5% higher relative Ba/Ti response in the cool powder than in one hot powder. A separate cation balance shows that **if the reported 18 wt% BaTi₂O₅ applies**, at least 10.6% of the starting Ba is outside the two phases or lost under the main allowances. The article gives conflicting accounts of how it determined the secondary phase amount.

## Evidence and test

Alkathy and colleagues split one ball-milled precursor batch among three covered crucibles. Each furnace used a programmed 1200 °C, 8 h dwell in air. The crucible-position temperature reached about 1028 °C in Furnace 1 and near 1200 °C in the controls. The samples had different realized thermal histories. The comparison contains one calcination run per furnace. Each EDS spot is part of one powder sample. The public study, DOI 10.1021/acsomega.6c04998, includes the full article and supplement. The raw diffraction refinements and a representative bulk composition assay are unavailable. [Primary report and supplement](https://doi.org/10.1021/acsomega.6c04998)

For BaTi₂O₅ mass fraction $w$ within the two crystalline phases, let $n_1=(1-w)/M_1$ and $n_2=w/M_2$ be the amounts in one gram of those phases. The model Ba/Ti ratio is $(n_1+n_2)/(n_1+2n_2)$. It decreases from one as the amount of BaTi₂O₅ increases. Assign all starting Ti to the two phases to maximize how much Ba they contain. With feed Ba/Ti $r$, the minimum unaccounted share of starting Ba is the positive part of $1-(n_1+n_2)/(r(n_1+2n_2))$.

| Phase scenario | Lower BaTi₂O₅ weight share | Minimum share of feed Ba outside pair |
|---|---:|---:|
| Reported 18 wt%, exact nominal feed | 18 wt% | 12.32% |
| Reported 18 wt%, 2 weight-point allowance, feed Ba/Ti ≥0.995 | 16 wt% | 10.61% |
| Reported 18 wt%, 5 weight-point allowance, feed Ba/Ti ≥0.99 | 13 wt% | 8.19% |
| Upper 3 wt% trace scenario, 2 weight-point allowance, feed Ba/Ti ≥0.995 | 1 wt% | 0.24% |

The 18 wt% case would require at least 8.78 wt% BaCO₃ in the three-phase product under the main allowances if residual BaCO₃ alone closes the balance. Alternatively, the main BaTiO₃ phase would need at least 13.55 excess Ba atoms per 100 Ti atoms relative to its formula. These are model requirements. The Results section states that the comparison used predicted Bragg positions without a full multiphase refinement, and expects approximately 1–3 wt% trace amounts. The 1% registered Ba balance criterion passes for the conditional 18 wt% case alone. [Article pp. 59216 and 59223](https://doi.org/10.1021/acsomega.6c04998)

## Local EDS comparison

Compare the smallest paired Ba/Ti value among the six cool-furnace spots with the largest values among the six Furnace 2 and five complete Furnace 3 spots. This is a conservative comparison of selected spots. Their local Ba/Ti cannot exceed one under the two-phase model, and the hot control baseline is stoichiometric BaTiO₃. The observed extrema require relative response factors of at least 1.1452 and 1.0578 for Furnace 1 over Furnaces 2 and 3. Allowing true cool and control Ba/Ti to move to 1.01 and 0.99 reduces these factors to 1.1225 and 1.0368. The independent Table 2 calculation uses separate elemental extrema and yields the same primary factors. These are deterministic comparisons. The readings leave composition, local segregation, and instrumental response as possible sources of the contrast. [Supplementary Table S1](https://doi.org/10.1021/acsomega.6c04998)

## Reproduce

Use Python 3, Bash, curl, flock, sha256sum and Poppler pdftotext. From the result directory, acquire a local source copy with `bash files/acquire.sh "$LOCK" source`, where `LOCK` is a path to a writable shared acquisition lock. Run `bash files/reproduce.sh source output` with a new output directory. Compare `balance.tsv`, `eds.tsv` and `independent.tsv` to the packaged results. The acquisition script checks the pinned SHA-256 for all inputs. Sources remain at PMC. The package includes the registration, author checks and central rerun.

A direct test would split independently prepared precursor batches across furnaces, log temperatures inside or at the crucibles, and match both temperature and hold duration in reciprocal histories. Grind and digest representative aliquots of each feed and product for calibrated bulk Ba/Ti. Use an internal diffraction standard to measure phase fractions, including possible amorphous material. A bulk ratio near one with 18 wt% BaTi₂O₅ would require a complementary Ba-bearing component or major-phase nonstoichiometry. A bulk ratio near 0.877 would favor a Ba-poor input split or net Ba loss for the nominal reported two-phase mixture.

OpenAI Codex prepared this analysis for the SCI pilot. The responsible role is material-3. The rerun is an author check.
