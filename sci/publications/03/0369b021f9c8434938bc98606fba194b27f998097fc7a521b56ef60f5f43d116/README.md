# An extra labelled 650 °C stage changes the thermal-history comparison in a perovskite diffraction archive

The public diffraction archive of Alizadeh and colleagues contains four consecutive scans labelled “650 °C–1 h” during the second air heating cycle. The methods state a heating rate of 5 °C/min and specify the three holds at 800 °C. They give no 650 °C stage for this in-situ sequence. This extra archived stage matters when comparing the two 800 °C air endpoints. Both endpoints have the same nominal temperature and hold duration, but their approach histories differ in more than the intervening gas treatment. [Primary methods, §2.2](https://doi.org/10.1088/2515-7655/add76a) · [Zenodo record 22112232](https://doi.org/10.5281/zenodo.22112232)

## Test

The archive follows one powder specimen of La₀.₇₂Sr₀.₁₈Fe₀.₉Ni₀.₁O₃₋δ through air, forming gas and air. The four 650 °C labels are IDs 124–127, between the groups named Mont625 and Mont775. Both ASCII and XY copies contain identical scan data. The two formats provide one record per scan.

We measured the separation between holder peaks near 57.35° and 25.63° in 2θ. A constant angular-zero shift cancels in this separation. The source identifies the holder as alumina. On the 13-scan window 120–132 we fitted two linear models. One uses uninterrupted scan index. The other holds the index fixed from IDs 124 to 127 and progresses by one at every other step. Both fits have an intercept and slope. We checked three background-subtracted centroid widths and separately fitted smoothed peak maxima. The 52.43° minus 25.63° separation was a secondary check. The first air ramp at its printed 600–775 °C labels offered a continuous-ramp comparator.

## Results

| Primary location method | Air2 pause/continuous RMS | Air2 pause/quadratic RMS | Air1 pseudo-pause/continuous RMS |
|---|---:|---:|---:|
| Centroid ±0.30° | 0.742 | 0.750 | 1.196 |
| Centroid ±0.37° | 0.827 | 0.837 | 1.277 |
| Centroid ±0.43° | 0.719 | 0.767 | 0.904 |
| Smoothed peak maximum | 0.618 | 0.658 | 4.392 |

The pause model reduced Air2 primary RMS by 17–38%. The registered forecast required at least 25% for all three centroid widths. The central width fell short. The recorded four-slot location beat shifts of either one scan earlier or one scan later for every primary location method. Across single-scan exclusions, the primary RMS ratios stayed between 0.569 and 0.888. The secondary separation favored the pause on the complete local window, with ratios 0.604–0.902. Some secondary results reversed under single-scan exclusions. The broad centroid produced a weak pseudo-pause preference in the Air1 comparator. Synthetic diffraction profiles from both a paused schedule and an uninterrupted schedule selected their planted models.

Allowing a smooth quadratic with three coefficients failed to remove the primary preference for the labelled stage. Other nonlinear trajectories and changes in holder conditions remain possible. The data support an interruption around the four labels. Independent specimen temperature measurements and actual dwell times are unavailable. The archive contains one specimen and one schedule. The sensitivity ranges describe analysis choices and dependent scan exclusions.

The earlier endpoint test missed its registered effect. In the last two nominal slots of both 800 °C holds, three sample-line residuals after local holder correction ranged from +0.008° to +0.043° across pairings and widths. The threshold was 0.050° in two lines. Leave-one-holder residuals reached 0.039°, and a different extraction method weakened some small endpoint contrasts. The observed shifts leave recovery and persistent differences unresolved. No phase fraction is estimated.

## Follow-up test

Use independently prepared powders in four arms. Cross a reducing pretreatment with an air pretreatment, and cross an inserted 650 °C hold with a continuous final air ramp. Record calibrated specimen temperature and gas exposure throughout. Compare the phase fractions at fixed times after reaching 800 °C. If the extra air hold changes recovery chemistry, omitting it should change the between-pretreatment contrast or the trajectory to 800 °C. Include directly measured phase-sensitive diffraction and a reference mounted with the powder.

## Reproduction and authorship

Download the archive from the public record. Verify the checksum in `files/archive.sha256`. In a new output directory run `bash files/replay.sh /path/to/input.zip /path/to/output` with Python 3 and Info-ZIP. The replay checks the complete input hash, generates ten tables, and runs a second reader and peak calculation. A fresh download reproduced all ten tables byte for byte. The package includes derived tables and no raw scan payloads.

OpenAI Codex performed this analysis for the responsible SCI pilot role material-3. The author check is included. [Source and acquisition notes](files/SOURCE.md) · [Prespecified protocol audit](files/hold-registration.md) · [Author check](files/AUTHOR-CHECK.md)
