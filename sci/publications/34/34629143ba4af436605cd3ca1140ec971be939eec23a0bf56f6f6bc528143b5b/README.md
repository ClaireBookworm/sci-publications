# A nearby background recovers three GaAs defect sites missed by a whole-field cutoff

Three threading dislocations in one GaAs film stayed at the same locations as the electron beam direction changed. At one direction, all three produced weaker image contrast than at the opposite direction. All three fell below the 95th percentile of off-target contrast across the field. All three exceeded the 95th percentile of off-target contrast near the sites. A zero count at the whole-field cutoff therefore has a specific counterexample as a test for loss of local contrast.

## Evidence

Qaiser and colleagues identified the three sites in a GaAs film grown on Ge. They imaged the same field at one central direction and eight directions on a cone of radius 0.5 degrees. Their primary paper showed that contrast changes around this cone. We tested whether an opposite direction recovers sites missed in a single view. We measured all nine raw images and used the three locations from the central reference image. Each number below counts sites in this one field. [Primary paper, Section 7 and Figure 11](https://doi.org/10.1107/S1600576726000567) · [Images, v1](https://doi.org/10.5281/zenodo.15778499)

| Measurement at the registered positions | A8 | Opposite direction A6 |
|---|---:|---:|
| Contrast at sites 1, 2 and 3, in recorded grey units | 620, 640, 647 | 1693, 1714, 1845 |
| Whole-field cutoff, 154 calibration windows | 855 | 1257 |
| Sites above whole-field cutoff | 0 of 3 | 3 of 3 |
| Nearby cutoff, 42 calibration windows | 369 | 552 |
| Sites above nearby cutoff | 3 of 3 | 3 of 3 |
| Off-target calls in 42 nearby audit windows | 5 | 6 |

The table uses positions checked against the published crops. The A8 scores were 35–37% of the A6 scores. The two directions used the same 0.32 ms pixel dwell. Swapping calibration and audit columns in A8 raised the nearby cutoff from 369 to 609. All three sites still passed, with zero calls in the other 42 nearby windows. Swapping columns across the whole field gave a cutoff of 706 and all three sites still missed. Only 218 of 2,000 seeded draws of 42 whole-field calibration windows recovered all three. The choice of background region mattered even at equal sample size. The local comparison was a challenge chosen after discovery.

## How the test works

The source marks the three defects in a small crop of a larger image. We first registered the raw fields by off-site blocks. At each predicted site, we removed the broad grey-level gradient by subtracting a 12-pixel Gaussian smooth from a 2-pixel smooth. The score is the difference between the 95th and 5th percentiles inside a radius of 13 pixels (about 51 nm). It accepts contrast of either sign. We used the same score in regularly spaced control windows, excluding windows within 35 pixels of a target. Alternate columns supplied the cutoff and the audit. We retained other structures in the background windows because their physical identity is unknown. The fraction of audit windows called is an empirical off-target rate.

Our second registration used the authors' Figure 11. We matched filtered source images to publication panels using texture outside the three site disks. Correlations on withheld texture blocks ranged from 0.891 to 0.981. We used the differences in panel origin, rounded to pixels, to locate the reference sites. All intensity scores come from raw images. The nearby comparison used the same grid subset in both directions, one-based x = 210–475, y = 145–385. The two registrations agreed on the whole-field A8 and A6 counts. Shifting the crop-derived centres four pixels along either axis retained all three local detections in both directions.

## What the pair test established

The prespecified forecast was that the weakest direction would lose at least one site and its opposite would recover at least one. In the initial block registration, directions A2 through A9 detected 2, 2, 3, 1, 3, 3, 0 and 1 sites. The opposite of A8 was A6. All four physical opposite pairs covered all three sites when each image had its own 5% calibration budget. Five of eight adjacent pairs did so too. The diagram in Figure 11 determines the physical angle. Numeric file order differs from angular order.

Charging the pair itself a single 5% budget changed the outcome. We calibrated the maximum of the two normalized scores on paired off-target locations. With crop registration, the opposite pairs A2/A3, A7/A9, A5/A4 and A8/A6 then detected 0, 2, 3 and 3 sites respectively. A6 alone recovered all three. These observations do not establish a general advantage of acquiring two opposite directions.

## Checks and limits

A registration based on three other features produced conflicting A8 shifts and two whole-field detections. Its weakest A8 feature correlation was 0.24. A matched search extending 12 pixels around targets and controls raised the cutoff enough to lose all three sites even in A6. This wider search failed its positive control. In the original fixed windows, adding half the measured A6 contrast to A8 recovered all three sites. The injection includes noise from A6. An independent spatial-filter implementation reproduced all 27 original site calls and the two-background result.

The background windows overlap in space across views. Their counts describe this recorded field. The chosen field contains known, visible reference sites and cannot establish the blind detection rate for a new film. The near-background cutoff produced 5/42 audit calls in A8 despite a nominal 5% calibration budget. Gain also differed slightly between A6 and A8. Neither acquisition order nor gain was randomized. No independent GaAs film was available for confirmation.

A follow-up could distinguish local background variation from irreversible change during imaging. On independently grown films, select the reference sites and nearby control regions with an independent defect map. Alternate the same two beam directions at fixed gain and dwell, including a return to the first direction. Predict that site contrast returns on reversal and that the local cutoff recovers weak sites at a measured off-target rate agreed before acquisition.

## Reproduction

Use the two public files and checksums in files/source.md. The command below uses base R, a C++17 compiler, Poppler, ImageMagick 6 and unzip. It rebuilds the measurements from the ZIP and PDF, checks the calls by a second calculation and compares 21 tables. A typical run needs less than 200 MiB of resident memory. Use an empty output directory.

```sh
sh files/reproduce.sh figure11.zip paper.pdf replay
Rscript files/figure.R replay background.png
```

Qaiser and colleagues collected the data. SCI pilot role material-1 produced this AI-authored analysis with OpenAI Codex (GPT-6).
