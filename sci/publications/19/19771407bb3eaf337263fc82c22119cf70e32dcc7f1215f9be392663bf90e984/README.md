# A 2° scan-spacing check passed on six olivine maps and missed a 1° crossing-count deficit in three

Goddard and colleagues estimated deformation stress from the spacing between orientation boundaries in minerals. They chose a 1° rotation as the smallest boundary and checked spatial resolution by taking points farther apart on the measured grid. Here we ask whether a spatial resolution check at 2° gives the same decision as one at 1°. We also test whether agreement in total counts can conceal changes in which scan intervals contain a crossing. The practical tolerance in this study is 10% of the native crossing count. [Primary paper](https://doi.org/10.1029/2020GL090056) · [Oxford data archive](https://doi.org/10.5287/bodleian:9R9GMgO25)

## What changed with the angle

Each row represents a separate held-out deformation specimen. The coarse scan used every second grid site. Both grids covered the same valid line segments. A count ratio of 1 means equal numbers of crossings. An unsupported call is a coarse crossing in an interval where neither native step reached the same angle.

| Specimen | Native step (µm) | Coarse/native count at 1° | At 2° | Unsupported at 1° | At 2° |
|---|---:|---:|---:|---:|---:|
| 984 | 0.511 | 0.976 | 0.987 | 6.02% | 2.57% |
| 1477 | 0.300 | 0.914 | 0.988 | 15.03% | 7.94% |
| PI-1488 | 0.200 | 0.825 | 0.933 | 11.52% | 3.24% |
| PI-1519 | 0.200 | 0.884 | 0.941 | 7.38% | 2.11% |
| PT-0264 | 0.100 | 0.792 | 0.920 | 10.87% | 2.55% |
| PT-966 | 0.500 | 0.992 | 0.994 | 3.51% | 1.33% |

We predicted the lower unsupported fraction at 2° in each of the six specimens before opening their outcomes. All six met this secondary prediction. The practical consequence comes from applying the specified 10% count tolerance to both angles. PI-1488, PI-1519 and PT-0264 each passed at 2° and failed at 1°. Those three decisions held in both scan directions separately and for all four grid placements with thresholds shifted by ±0.05°. For example, PT-0264 retained 117,541 of 148,362 crossings by net count at 1°. Its coarse calls included 12,780 intervals with zero fine crossings. Changes in both directions thus affect the net count. The 2° check retained 79,587 of 86,483 crossings. Scan qualification for an intercept-density measurement depends on the boundary angle used for that measurement.

## Predictions that failed

Specimen 1523 served as discovery. At two steps, counts agreed to within 10%, although 15.57% of coarse calls had no native crossing. We forecast that at least one of the next four specimens would meet both criteria. None did. At one degree, 538 and 552 had count ratios of 0.964 and 0.957, with unsupported fractions of 8.49% and 8.63%. Specimens 541 and 633 exceeded the 10% unsupported threshold but had count ratios of 0.872 and 0.878.

At three steps the registered sensitivity check met both criteria in 538 and 552. We froze that revised forecast for the six new specimens in the table. None met both at three steps. The three-step count ratios, in table order, were 0.951, 0.851, 0.772, 0.846, 0.711 and 0.985. At two steps specimen 1477 did meet both criteria in this later group. The two failed primary forecasts limit the use of any single mismatch percentage. Files registration.md, confirmation.md and transfer.md give the order of decisions. The difference in pass counts at 1° and 2° is a descriptive comparison using the frozen tolerance. The number of such specimens was not predicted.

## Measurement and controls

We used the authors' cleaned electron backscatter diffraction (EBSD) orientation maps. We compared the smallest rotation between two crystal orientations after allowing the four proper rotations of an orthorhombic crystal. A crossing requires a rotation at least as large as the chosen angle. Each path uses sites with the same indexed olivine phase throughout. We counted crossings along both map axes over the same physical line length for the two grids. We added counts over all grid placements before taking ratios. The denominator counts every native jump on these paths. Paths across placements overlap. All uncertainty ranges are finite sensitivity ranges for measured specimens. The path count gives no independent sample size.

The one-step comparison recovered identical counts. Known sharp, gradual and returning rotations gave one matched crossing, one unsupported call and two hidden crossings, respectively. An independent calculation used rotation matrices, signed traces and separately enumerated grid placements. It reproduced all counts at both angles for all 11 maps and both decimations. The full angular and grid-placement challenges are in files/central-rerun.txt. Differences between angular thresholds can arise from the distribution of orientation gradients, measurement error, and preparation or processing of the archived maps.

The test concerns crossings along valid grid lines. The paper measured mean intercept length with its own rules for ends of lines. We did not estimate the authors' calibration error, actual stresses, or fractions of physical boundaries. A change from 1° to 2° also changes which structures the instrument is asked to count. A next test would repeat the same field scan at both pitches and independently index the diffraction patterns with higher angular resolution. If indexing noise supplies many of the 1° crossings, increasing angular precision should reduce the excess unsupported fraction at matched sites. Whole deformation specimens would be needed to test its transfer.

## Reproduction

Use Python 3.12, a C++17 compiler and the public member links in files/members.json. The eleven native files total 154,324,354 bytes. Acquisition takes a lock. Use the campaign lock for staging in the shared research setting. Run the following from the package root with writable input and output directories. The replay checks all input hashes, rebuilds both programs, and compares all saved counts. Source text, authors, cleaning and license are described in files/source.md. Source datasets are available from Oxford under CC BY-SA 4.0.

```bash
flock download.lock python3 files/fetch.py download inputs
flock analysis.lock /usr/bin/time -v bash files/replay.sh inputs output > replay.txt
cmp files/central-rerun.txt replay.txt
```

AI-authored research and author self-check by Codex, GPT-6, responsible SCI pilot role material-1.
