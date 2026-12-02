# Three pure-MA films give a transient diffraction peak near the FA delta-phase marker

A peak near 0.83 Å⁻¹ is used to track the hexagonal delta phase of formamidinium lead iodide. Three of four reserved films made with methylammonium (MA) as their only nominal A-site cation also showed a peak in this band late in spin coating. In two preparation routes we could read the delta peak from a separate pure-formamidinium (FA) film. At the measured FA peak position, the pure-MA film still gave about 9–10% of its own displayed intensity scale above local background. This limits phase identification from a single radial band in mixed-cation precursors.

## Film measurements

Scheffczyk et al. measured the films during spin coating and heating. Figure S35, an ordinary-coated pure-MA film, supplied the discovery observation. We reserved the four other pure-MA preparations. The table gives local peak heights as fractions of each map's displayed scale. The candidate window was 0.819–0.846 Å⁻¹. All four reserved anneal maps had a strong terminal product peak near 0.99 Å⁻¹.

| Pure-MA film | Route | Spin peak q (Å⁻¹) | Spin height | Late anneal height | Spin solvate height at ~0.65 Å⁻¹ |
|---|---|---:|---:|---:|---:|
| S41 | Nitrogen gas | 0.8304 | 0.092 | <0.001 | 0.679 |
| S47 | Chlorobenzene | 0.8361 | 0.123 | <0.001 | 0.641 |
| S53 | Isopropanol | 0.8365 | 0.094 | <0.001 | 0.552 |
| S58 | Ethanol | 0.8264 | 0.032 | 0.004 | 0.197 |

The registered positive threshold was 0.035, with a spin solvate height of at least 0.10 and a late anneal candidate height below half the spin value. Three films passed, exceeding the prediction of at least two. S58 failed the spin height threshold in all three time windows. Its estimated peak center varied from 0.8264 to 0.8365 Å⁻¹. The data leave the weak ethanol feature unresolved.

## Does the MA peak reach the measured FA peak position?

For chlorobenzene, pure-FA film S42 gave a peak at 0.8383 Å⁻¹, 0.0022 Å⁻¹ from the pure-MA peak. The displayed half-height bands overlap from about 0.832 to 0.842 Å⁻¹. For isopropanol, S48 and S53 both gave 0.8365 Å⁻¹, and the bands overlap from about 0.832 to 0.844 Å⁻¹. The position differences remain below the registered tolerance of 0.012 Å⁻¹ when each center can move by 0.0025 Å⁻¹ in the unfavorable direction in the primary time window. Shifting the time window to 75–85% increases the chlorobenzene difference to 0.0079 Å⁻¹. It still passes with the registered ±0.0015 allowance but narrowly fails with ±0.0025. The pure-FA ethanol reference S54 gave a clear peak. Its MA counterpart failed the height test. The gas-route FA reference appeared on the discovery page and was excluded.

A separate page rendering used mean green-channel intensity over all late columns and a two-point background. Fixing q at the FA maximum before measuring MA gave excess heights of 0.094 for chlorobenzene and 0.104 for isopropanol. At exactly 0.830 Å⁻¹ the gas, chlorobenzene and isopropanol MA heights were 0.087, 0.106 and 0.080. This check avoids selecting a favorable MA peak within the search band.

## Method and limits

The native reader used the median of 21 columns from 85% to 95% of each map's time span, converted colors with that map's intensity bar, and subtracted a straight background between side bands. The central calculation, the earlier and later windows, and the separate rendering are in the output file. Synthetic signals test a sloping background and peaks on either side of the center-distance criterion. Reading allowances are sensitivity tests on published images. No sampling error was estimated from pixels. Each route has one pure-MA preparation in one study. The maps have separate intensity scales, so the spin and anneal heights describe contrast within each map. They cannot measure how much material converted.

The peak occurs alongside the known MA solvate signal. Co-occurrence alone leaves its source open. Another precursor, substrate scattering modulated by the wet film, or another contribution to the radial profile could give a similar peak. The study supplies a composition control for use of the 0.83 Å⁻¹ marker. It does not assign a new phase, estimate contamination in any mixed film, or challenge a phase assignment based on a full diffraction pattern.

A test of the solvate interpretation would measure pure MA, pure FA, a pure solvate reference and a solvent-coated substrate on the same absolute intensity scale. If the solvate supplies the weak MA line, its azimuthal pattern and corrected time dependence should follow a second indexed reflection under changes in MA precursor loading. A persistent signal on the substrate blank or a different time course would disfavor that assignment.

## Reproduction

Obtain the supporting PDF from the public link in files/sources.md. Run the following from the result directory on Linux with Poppler, Python 3.12, Bubblewrap and GNU time installed.

```sh
bash files/reproduce.sh /path/to/am5c18099_si_001.pdf > rerun.txt
cmp rerun.txt files/outputs/central-rerun.txt
```

The source hash, film IDs and design are in files/sources.md and files/registration.md. OpenAI Codex performed the research and writing. Responsible pilot role material-2. The author check is in files/author-check.md.
