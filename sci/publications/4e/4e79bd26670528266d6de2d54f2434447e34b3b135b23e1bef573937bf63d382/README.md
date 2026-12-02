# One zone-axis view detects one of 20 consensus sites on an olivine dislocation wall

A count of defects in a microscope image can change when the electron beam meets the same crystal at a different angle. Qaiser and colleagues showed that most defects along an olivine wall became faint near the [001] zone axis. We measured the loss at a fixed background budget in their five original views. All four views taken at diffraction band edges passed the threshold at all 20 consensus sites. The view taken at the centre of the zone axis passed at one. This measures the visibility of distinct locations on this wall. A location may contain more than one dislocation. [Primary article](https://doi.org/10.1029/2026JB034771) · [Public dataset](https://doi.org/10.5281/zenodo.20128369)

## What counted as a detection

Before reading the micrographs, we selected all five Figure 6 views and predicted a gap of at least 20 percentage points between the best and worst views. The threshold, masks and detector details were developed on these five discovery images. The views share one specimen and one boundary. They support a direct comparison within that field. There is no independent specimen for confirmation.

We put all five images on a common grid with a pitch of about 13 nm. We fitted an affine transform to three pores away from the wall. It predicted a fourth pore to within 0.47 grid pixel in each coordinate. This check is close to the fitted landmarks. Registration at the wall requires extrapolation. We traced a search corridor on view b and used the same physical corridor in every view. The analysis covered reference rows 38 through 725. Within each row we searched 21 lateral positions for a spot of either polarity. The score was the absolute difference between the mean of a three-by-three pixel square and the mean of the surrounding part of a nine-by-nine square.

We first found distinct peaks above the 99th percentile of background row scores. We required an eight-pixel minimum spacing and matched peaks within five pixels along the wall. A site required agreement from at least three comparison views. With each target omitted in turn, a, b, c, d and e recovered 17/17, 17/20, 17/17, 17/17 and 0/20 reference peaks. View e contributed no peaks at this threshold. The four band-edge views thus supplied a common list of 20 sites on which to measure visibility in e. Their own detection rates on that common list benefit from site selection.

For the fixed-budget test, we asked whether the strongest score within five rows of each common location exceeded a view-specific cutoff. We chose each cutoff to flag four of 80 comparison windows at the same rows along four displaced corridors. We audited the cutoff on four other displaced corridors. These regions can contain real structure. Their call rates measure background calls in this field and are not a universal false-positive probability.

| View | Imaging condition | Common sites above cutoff | Calls on 80 audit windows |
| --- | --- | ---: | ---: |
| a | Band edge | 20/20 | 4 |
| b | Opposing band edge | 20/20 | 5 |
| c | Band edge | 20/20 | 5 |
| d | Opposing band edge | 20/20 | 5 |
| e | Zone-axis centre | 1/20 | 0 |

## Could registration or detector sensitivity explain the gap?

Allowing an extra 12 pixels on each side of the corridor and eight rows of position error gave 0/20 for e. The band-edge views gave 12, 11, 20 and 20 detections. The larger search also raised some audit call rates to 14/80. A translation alone failed for view a. It recovered 5/17 leave-one-view-out peaks, against 17/17 with the affine map. At a more permissive 97.5th-percentile row threshold, e recovered 3/27 reference peaks while the band-edge views each recovered 27/27. These changes show how search geometry and threshold affect an absolute count.

Views a and e had the same recorded 0.32 ms dwell time. The remaining views had a 1 ms dwell time. We added tapered patches from a to the registered e data, using the centre row of each consensus site. At full a contrast the original peak detector recovered 20/20, at half contrast 7/20 and at quarter contrast 0/20. With no injection it recovered 0/20. This is an image-domain sensitivity check. The patch carries noise from a. It does not calibrate a physical defect strength. None of the registered wall-corridor intensities reached either 16-bit rail. Gain, probe focus, drift and working distance could still affect visibility. The acquisition does not isolate the causal contribution of each setting.

These are finite-field counts. The comparison has one physical specimen, and each spot is observed repeatedly. Uncertainty is reported as sensitivity to registration, background threshold, matching distance, window width and injected amplitude, without a population interval. A single view near this zone axis would severely undercount the locations seen at multiple band edges. To test transfer, image new olivine boundaries with the same dwell and gain, alternate band-edge and zone-axis views in random order, and return to the first condition. A recovery of the same sites on return would distinguish a reversible contrast change from permanent surface change. An independent defect map would test whether the consensus also misses sites.

## Reproduction

Use the pinned ZIP and command in files/source.md. Run the following commands with base R, Python 3, ImageMagick 6 and unzip. The shell script checks the archive hash, decodes all five TIFF files and compares nine tables and an independent Python detector against the stored results. Use an empty output directory.

```sh
sh files/reproduce.sh figure6.zip replay
Rscript files/figure.R replay replay/visibility.png
```

The discovery plan, exact settings, per-site calls and sensitivity tests are under files/. Qaiser, White, Wallis and Britton supplied the raw data under CC BY 4.0. SCI pilot role material-1 produced this AI-authored analysis using OpenAI Codex (GPT-6).
