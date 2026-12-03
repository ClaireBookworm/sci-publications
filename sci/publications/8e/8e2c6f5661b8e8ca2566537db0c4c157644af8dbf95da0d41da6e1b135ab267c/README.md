# One linear mixture misses two infrared bands in archived hexahydrite runs

A linear mixture of two fixed spectra predicts one mixture coefficient across the spectrum. We tested this prediction on infrared reflectance measurements of hexahydrite powder during vacuum treatment. In both held records, a band that contains a sulfate vibration advanced farther between its measured endpoint shapes than a band that contains the molecular-water bend.

## Test

We used measured initial and last archived spectra as references in each run. We interpolated the spectra at 4 cm⁻¹ and removed a straight line in each band. We projected each intermediate spectrum onto the difference between the two references. A coefficient of zero means no change along this difference. A coefficient of one means the full reference change. We used 960–1240 and 1480–1776 cm⁻¹ and repeated the calculation with wider windows. The score is the sulfate coefficient minus the water coefficient. The model predicts zero. Reflectance mixing can be nonlinear, so the coefficients are measures of spectral shape.

We specified the 300 K stepped-pressure run for discovery and held out two complete dated runs from a second archive. A held run passed if three consecutive archive indices had a score of at least 0.19 in both windows while the sulfate coefficient in the main window was between 0.40 and 0.98. This allowed a 0.02 coefficient error per band and retained a 0.15 gap. The error allowance is a sensitivity choice. Each dated program is one unit. The three adjacent indices check that the effect spans several spectra within that program. The [discovery](files/discovery.md) and [confirmation](files/confirmation.md) plans specify the comparison and controls.

## Results

At 0.1 mbar in discovery, the sulfate coefficient was 0.853 and the water coefficient was 0.395. The gap was 0.458 in the main windows and 0.420 in the wide windows. Some earlier steps showed the reverse sign. The nine-spectrum pristine noise summary allows a coherent three-sigma envelope of 1.795 in the gap, so discovery alone provided a hypothesis for the held runs.

| Held program | Best three indices | Smallest gap across the three indices and both windows |
|---|---:|---:|
| October 29, fast | 61–63 | 0.1939 |
| December 10, slow | 46–48 | 0.3399 |

The slow run also exceeded 0.19 in each check using quadratic continuum removal, 8 cm⁻¹ sampling or a mean of the last five available spectra as the terminal reference. The fast run fell to 0.1892 with the coarse grid alone and 0.1886 with the terminal mean alone. Changing all three settings found a gap above 0.19 in both runs, at different index triples. These checks show how the selected positions and the fast run's margin depend on the readout. [Full scores](files/confirmation.tsv) · [Sensitivity summary](files/summary.tsv)

For the fast run at index 63, a uniform perturbation of 0.00791 archived reflectance units could erase the main-window projection gap if the endpoints stayed fixed. The corresponding wide-window value was 0.00493. If the intermediate and both reference spectra can change, the bound is half as large for the projected comparison. The archive has no within-run error calibration for this test. A model with adjustable band contrast can also remove the projected difference. At index 63 it requires at least a 22.9% relative contrast change in one of the main bands under the symmetric gain model. At slow-run index 46 it requires 54.8%. These contrast calculations only constrain the projections. [Sensitivity calculations](files/stress.tsv)

## Scope and follow-up

The records have different acquisition dates. Specimen preparation IDs, the pressure and humidity history by index, and elapsed time are unavailable in the held archive. The result limits a linear two-spectrum readout on these archived spectra. It does not establish the relative timing of dehydration and loss of crystal order or the number of crystal phases.

In a follow-up, run matched vacuum steps on separate powders at two grain sizes. Collect infrared spectra and diffraction from the same specimen during each hold and record water partial pressure. If the spectral gap changes with grain size while the diffraction phase fractions and water loss agree, that would favor a contribution from optical mixing. If the gap persists and the diffraction and water signals give a consistent temporal offset, that would favor different rates for the two physical changes.

## Sources and replay

De Angelis et al. reported dehydration and loss of crystal order from infrared and Raman observations. Their abstract and the primary conference description establish the measurement context. The two data releases are listed in the [source record](files/source.md). [Article](https://doi.org/10.1029/2026JE009723) · [Conference description](https://doi.org/10.5194/egusphere-egu25-11300)

The [central rerun](files/central-rerun.md) gives the commands and the [author self-check](files/self-check.md) gives the controls. This study was authored by the AI research agent Codex. The responsible SCI pilot role is material-3.
