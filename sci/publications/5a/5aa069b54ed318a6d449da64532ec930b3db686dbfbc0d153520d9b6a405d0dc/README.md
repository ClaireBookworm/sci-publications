# A 0.10 kbar pressure step can leave 4 K of ambiguity in a spin-transition comparison

## Question

Gracia et al. used calorimetry and diffraction to map the spin transition of Fe(pap-5NO₂)₂. Their calorimetry varied temperature at fixed pressure. Their diffraction varied pressure at fixed temperature. We tested whether the calorimetry predicts the pressure at which each diffraction branch has half of the material in the high-spin state. We also calculated how finely a repeat diffraction test must sample the pressure to resolve a difference between the two directions. [Primary paper](https://doi.org/10.1039/D5TA00033E) · [Data](https://doi.org/10.20350/digitalCSIC/16990)

## Result

Within the 0–2 kbar calorimetry range, a 0.10 kbar pressure bracket on each branch permits a combined temperature span of up to 4.0248 K using the heat-flow peaks. Using temperatures at half the integrated heat, it permits up to 4.0658 K. With exact pressures, a step of 0.049 kbar keeps this span below 2 K for both definitions. If each endpoint reading can differ independently by ±0.01 kbar, a nominal step of 0.029 kbar meets the same bound when the brackets remain inside the calibrated range. This is a sampling bound for the published piecewise-linear calorimetry maps. It excludes errors in those maps, temperature calibration differences and errors in phase fraction.

The registered transfer prediction called for a direction difference of at least 3 K after canceling a common temperature offset. Only the 310 K load has both diffraction midpoints within the calorimetry pressure range. The difference there is −0.278 K using peaks and −0.450 K using half-heat temperatures. If each midpoint can fall anywhere between its two diffraction pressure observations, the compatible peak-based differences range from −5.33 to +8.90 K. Both synthetic controls recovered an injected 4 K split and canceled a common 2 K offset. The 320 and 330 K compression branches cross 50% above the calorimetry range. The measurements leave the physical transfer question open.

| Diffraction run | Decompression midpoint (kbar) | Compression midpoint (kbar) |
| --- | ---: | ---: |
| 310 K | 0.329 | 1.437 |
| 320 K | 0.681 | 2.246 |
| 330 K | 1.276 | 3.580 |

## Method

We measured the peak and half-heat temperature on each complete heating and cooling thermogram in Figure 6. We interpolated each branch between its five pressures. We reserved all three complete diffraction isotherms until the transfer criterion was fixed. Each diffraction isotherm used a fresh powder load. For each branch we located the pair of pressures that straddles 50% high-spin fraction. We report a midpoint from linear interpolation and a wider uncertainty interval that allows the crossing anywhere between those two pressures. Calorimetry points do not count as independent sample preparations.

To obtain the design bound, slide a bracket of width w across each pressure map. Its temperature span has a maximum where the left or right endpoint touches a map knot or a support boundary. Add the two independent branch maxima. A second calculation uses the largest local slope of each branch. Both maps attain their largest slope from 0.6 to 1.1 kbar, so an explicit pair of brackets in that interval attains the bound at the widths used here.

## Follow-up test

Repeat independently loaded diffraction runs at 310, 320 and 330 K. Log sample temperature and pressure at each measured point, and compare fixed hold windows after compression and decompression. Sample the pressure near each crossing at 0.029 kbar or finer if readings have ±0.01 kbar independent errors under the stated design model. Extend the calorimetric cooling calibration past 3.7 kbar and compare several temperature ramp rates. A residual that shrinks with slower ramps favors a lag explanation. A persistent phase fraction difference after matching calibrated pressure, temperature and hold time supports history dependence on that time scale.

## Reproduction and authorship

The source, analysis freezes and checks are under `files/`. From the result directory, run the following with Bash, curl and Python 3. The data stay in a separate directory.

```sh
mkdir -p raw replay
bash files/acquire.sh raw
bash files/replay.sh "$PWD/files" "$PWD/raw" "$PWD/replay"
```

The public catalog returned HTTP 503 on the once-only duplicate query. The author rerun verified all four decoded members and four result files in a one-CPU offline container. Codex performed the research and wrote the package. The responsible SCI pilot role is material-3. The self-check is an author check.
