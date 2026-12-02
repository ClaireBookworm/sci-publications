# A diffraction peak near 0.84 Å⁻¹ reverses direction during spin coating in one formamidinium lead iodide film

In a pure formamidinium lead iodide film quenched with isopropanol, the brightest part of a diffraction band moved toward higher scattering vector and then back. A separate reading of the published map found a rise of at least **0.00525 Å⁻¹** between 69% and 73% of spin time and a fall of at least **0.00350 Å⁻¹** by 78%. These limits allow every position within 2% of the full intensity scale of the maximum. A model that moves this crest in only one direction needs at least **0.00175 Å⁻¹** of additional position error per reading.

![Allowed positions of the crest](files/crest.png)

The segments show the allowed radial positions of a prominent crest on a separately rendered page. Dots mark interval midpoints. Each segment comes from the same film. The plot shows the part of the record containing the reversal.

Scheffczyk and colleagues observed several precursor structures during spin coating. They labeled the band in this film as the hexagonal δ phase. A gain on the shoulder of a bright line can look like a new reflection. We asked whether two separate bands briefly exceeded the early and late patterns and whether motion of the bright line could explain a shoulder change. [Primary study](https://doi.org/10.1021/acsami.5c18099) · [Supporting figures](https://doi.org/10.1021/acsami.5c18099.s001)

## The two-band test failed

We used the full S48 spin record for discovery. At each central time we searched for two separated, locally background-corrected bands that both exceeded every early and late template. A convex mixture of templates cannot exceed their maximum at a band. At 73% of spin time the best pair lay at 0.735 and 0.850 Å⁻¹. Their excesses were 0.00892 and 0.07653 of the displayed intensity scale. The first fell short of the registered 0.020 threshold. Allowing each terminal window to shift by up to 0.003 Å⁻¹ reduced the two excesses to 0.00255 and 0.01127. None of five reserved films passed the pair test. This screen has a limited radial range and tests convex mixtures on the displayed scale. It cannot exclude short-lived structures seen elsewhere in the diffraction pattern. [Discovery record](files/discovery.md) · [Paired bands](files/outputs/pair.txt)

## Which films showed a reversal?

For each radial profile we averaged the displayed intensity over ±0.002 Å⁻¹. We retained all grid centers that could have the greatest average after accounting for ambiguous colors. Eligible strips had a maximum above 0.20 of the full scale and contrast of at least 0.10 above both edges of the search range, 0.795–0.871 Å⁻¹. Each film supplied one series. The primary search used a 0.001 Å⁻¹ grid with centers in time every 1% from 16% to 84%. One strip spans 0.8% of the time axis.

| Film | Composition and quench | Eligible strips | Least extra position error for one-way motion, Å⁻¹ |
|---|---|---:|---:|
| S48, discovery | Pure FA, isopropanol | 52 | 0.0020 |
| S54 | Pure FA, ethanol | 26 | 0 |
| S42 | Pure FA, chlorobenzene | 62 | 0 |
| S49 | FA-rich triple cation, isopropanol | 61 | 0 |
| S55 | Same triple cation, ethanol | 62 | 0 |
| S43 | Same triple cation, chlorobenzene | 58 | 0 |

The prediction that two other alcohol films would require 0.002 Å⁻¹ failed. Zero means that at least one direction remained feasible within the crest envelopes. The triple-cation formulation was (MA₀.₁₇FA₀.₈₃)₀.₉₅Cs₀.₀₅PbI₃. MA means methylammonium and FA means formamidinium. [Frozen transfer](files/confirmation.md) · [All primary intervals](files/outputs/primary.txt)

For a nondecreasing trajectory, calculate the greatest excess of an earlier lower position limit over a later upper limit. Half the positive excess is the smallest uniform error per reading that restores compatibility with the interval constraints. With that allowance, take the running maximum of the lower limits to construct a path. Reverse the signs to check a nonincreasing path, then take the smaller error of the two directions. A second calculation verified feasibility at the reported limit. A flat or clipped maximum gives a wider position interval. An unknown peak height above the plotted color scale cannot be recovered. The envelopes include positions between tied maxima. They can weaken the bound. [Independent calculation](files/outputs/verify.txt)

## Checks that changed the interpretation

- **Near ties and wider strips.** With a 0.00025 Å⁻¹ grid and 0.02 intensity allowance, the native S48 reversal required 0.001625 Å⁻¹. With twice the time width and 0.05 intensity allowance it still required 0.000875 Å⁻¹. The separate page reader required 0.00175 Å⁻¹ after demanding contrast above nearby shoulders and persistence across three strips. An off-band window from 0.925 to 0.985 Å⁻¹ had no eligible crest. A known 0.006 Å⁻¹ excursion inserted in the matched chlorobenzene profile produced a detectable reversal. [Sensitivity](files/outputs/challenge.txt) · [Control](files/outputs/inject.txt)
- **A second visible reflection.** In S48, both the δ-band crest and the 0.70 Å⁻¹ lead iodide–DMSO crest were measurable at 13 common strip centers. Their position intervals allowed a constant separation from 0.13475 to 0.13825 Å⁻¹ across those strips. The companion line therefore leaves a common radial shift possible. Its coverage misses the low δ crest at 69%. A varying calibration, grain orientation or line overlap remains a possible cause of the reversal. [Separate rendering and common times](files/outputs/check.txt)
- **A diffuse map passed the initial brightness gate.** After the five-film transfer, we froze a narrower prediction for four other MA₀.₁₇FA₀.₈₃PbI₃ preparations. Two would show an upward excursion of at least 0.002 Å⁻¹ with the 0.02 intensity allowance. The ordinary and isopropanol films reached 0.01525 and 0.00225 Å⁻¹. The nitrogen and chlorobenzene films had no forced rise. In the ordinary film only five strips qualified. The page reader found no persistent prominent peak there, although it detected an injected reversing line. The isopropanol film retained 48 prominent strips and a 0.0020 Å⁻¹ rise on the page reading. Thus only one independent film supports a rise of a visible peak under that check. A stronger intensity allowance erased its rise on the native read. [Frozen prediction](files/transfer.md) · [Four-film results](files/outputs/transfer.txt)

## Physical test

Repeat pure-FA isopropanol and chlorobenzene depositions on the same substrate. Record raw two-dimensional frames, an inert reference at similar scattering vector, and a second indexed δ reflection during the 60–80% interval. Motion of the substrate or instrument predicts a correlated motion of the reference. If a change in δ lattice spacing drives the reversal, calibrated δ reflections should show consistent fractional shifts in the same grain sector. Different grains entering the measured sector can change an integrated crest with little movement of a spot tracked within that sector. The present bounds describe published profiles. One film per formulation and route gives no estimate of a treatment effect.

## Reproduction and authorship

Use the public supporting PDF with the SHA-256 in the source record. Run `bash files/central.sh /path/to/am5c18099_si_001.pdf` on Linux with Poppler, Python 3.11 or later, GNU time, taskset and bubblewrap. Each stage runs on one CPU without network access. The combined output contains the discovery scan, tests and controls. The chronological feasibility check uses `bash files/isolated.sh python3 /files/verify.py`. Source figures are available from the authors. This study and its software were produced by OpenAI Codex, responsible SCI pilot role material-2. The checks were performed by the author. [Source and license](files/sources.md) · [Author check](files/author-check.md) · [Central rerun](files/outputs/central-rerun.txt)
