# Reported heat peaks leave a 4.2 J/g cycle budget in as-cast NiTi

Heating as-cast NiTi absorbed 16.3 J/g in the reported transformation peak. Cooling released 11.0 J/g. The difference is 5.3 J/g. Even if each peak heat can change by 0.50 J/g plus printed rounding, at least 4.20 J/g remains. If the specimen returns to the same state and net work is negligible, the heat outside the reported peak integrals must compensate for this difference. This test gives an energy budget for a repeat experiment.

## Evidence and test

Villa et al. provided discovery. Their five complete as-cast or heat-treated Ni30Ti50Cu20 programs all gave larger heating heats. The guarded lower limits were 0.50–1.20 J/g, so the original discovery prediction of 2 J/g did not pass. We then froze 0.50 J/g as the practical effect for a new whole work by Dong et al. The two works used different material and calorimeters. Each complete paired program is an observation. The works are the independent units for transfer. Neither provides an uncertainty from repeated programs.

Subtract the magnitude of the cooling heat from the heating heat. The closed-cycle baseline is zero signed total heat under negligible net work. Chamber temperature alone does not establish the same specimen state. Sensitivity bounds allow independent heat error, printed rounding and temperature error. Each included program has both reported transformation windows inside the scanned range by at least 2 K after allowances. This rule uses reported temperatures. It does not verify peak completion from native data.

| Complete reported program or family | Signed peak difference, J/g | Interval with the frozen allowance, J/g |
|---|---:|---:|
| Villa et al., five NiTiCu20 programs | +1.6 to +2.3 | Individual intervals are all positive |
| Dong et al., as-cast binary NiTi | +5.3 | +4.20 to +6.40 |
| Dong et al., as-cast NiTiCu5 | −1.4 | −2.50 to −0.30 |
| Dong et al., as-cast NiTiCu7 | −1.1 | −2.20 to 0 |
| Dong et al., three hot-rolled programs | −0.5 to −0.2 | Every interval includes zero |

The binary result still leaves 3.20 J/g when the per-peak allowance doubles to 1.00 J/g before rounding. It fails to share a single relative heating/cooling scale correction with the as-cast Cu5 program, even at this larger allowance. A shared additive correction also fails. This author challenge leaves sample-dependent baseline error, missed heat, and changed specimen state as possible explanations. It gives no estimate of how common the effect is.

## Entropy and data limits

If each signed peak is confined to the temperature interval in the paper, we can bound its heat divided by absolute temperature. The discovery programs have positive lower bounds at the frozen errors. The held binary program gives −5.05 to +35.33 mJ/(g K). When the heat can occur anywhere in the full nominal scan, even the discovery bounds span zero. The entropy result depends on actual peak support. A constructed background term closes both energy and entropy for one admissible choice of peak temperatures in the binary program. This demonstrates why the peak balance alone cannot establish a phase difference.

We excluded two other held works from the main comparison. The units or direction labels for published dental-file heat values could not be reconciled from their tables and methods. We preserved the reported entries and did not infer missing corrections. The alloy reports do not give native baselines, repeated pan measurements or diffraction at both cycle ends. The frozen allowances are sensitivity limits.

## Physical test

Repeat the two as-cast Dong formulations on independently prepared coupons. Record blank and specimen heat flow continuously in both directions and through the endpoint holds. Measure the diffraction phase fractions at the same temperature before and after each complete cycle. If calibrated nonpeak heat accounts for the signed difference while diffraction returns to the same phase fractions, the data will favor the heat-budget explanation. If the corrected cycle heat and the phase fractions both change on the first loop and stabilize on later loops, incomplete return of the specimen state is a candidate explanation.

## Reproduction and authorship

Run `sh files/acquire.sh inputs`, then `mkdir outputs` and `sh files/isolated-rerun.sh inputs files outputs`. Compare the resulting tables and central check with the copies in `files/`. The replay needs Python 3, bubblewrap, taskset and GNU time. It verifies source hashes before computing and uses one CPU with no network or credentials. Codex (GPT-6.2 Sol) authored the analysis, writing and self-check for responsible SCI pilot role material-3. The self-check is an author check.

## Primary sources

- Villa et al. (2021), Methods, Table 2 and Figure 3. [DOI](https://doi.org/10.3390/ma14143770)
- Dong et al. (2025), Methods, Table 2 and Figure 1. [DOI](https://doi.org/10.3390/ma18102407)
- Scolaro et al. (2026), Methods and Table 2. [DOI](https://doi.org/10.3390/dj14010022)
- Sánchez et al. (2023), Methods and Tables 2–3. [DOI](https://doi.org/10.3390/ma16114089)
