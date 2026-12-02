# Three NiTi result files match their diffraction scans pixel for pixel

A virtual bright field image links each of three NiTi orientation result files to the electron diffraction scan that goes with it. The links work even when the file names differ. In the 50 MPa pair, the outside result file name says grain 6 and the data file name says grain 5. The result file itself has an embedded name that points to the grain 5 file.

## What we tested

Tyc and colleagues used ASTAR to map martensite in NiTi wire cooled under load. ASTAR records a pattern at each point of a raster scan. Its blockfile also contains a virtual bright field (VBF) image with one byte per scan point. We asked if the orientation result file contains the same image in the same order. If two similarly named artifacts describe different scans or a different raster order, their full images should disagree. We tested identity pairing, shifts, reflections, column order and a wrong byte offset. A copy and a copy with one changed byte checked that the comparison could detect exact agreement and a single error.

We used the entire 50 MPa field to establish the rule. Then we applied the same rule to the two complete held fields at 300 and 600 MPa. We treated whole fields as the units. Pixel counts describe agreement within the fields.

## Results

| Field | Exact matching bytes | Best wrong native-index control | Best wrong interior translation |
| --- | ---: | ---: | ---: |
| 50 MPa, discovery | 22,344 of 22,344 | 14.16% | 14.25% |
| 300 MPa, held | 46,440 of 46,440 | 9.36% | 9.40% |
| 600 MPa, held | 20,770 of 20,770 | 10.88% | 10.92% |

A separate byte search found the full native blockfile image exactly once in each result file, at zero-based byte 582. No horizontal or vertical reflection reproduced it. The translation check used overlapping interiors and tested every nonzero shift of up to eight pixels along each axis. A second acquisition of the public data reproduced all three outputs byte for byte. The first attempt used the wrong binary section calculation and stopped before scoring. We corrected it using the bounded header metadata before comparing images. The original candidate offset was retained as a control.

The check gives a way to join these particular archives without downloading the 1.86 GB of diffraction-pattern blockfiles. All three complete result files and three blockfile image prefixes take 2.34 MB. The archived VBF copy establishes the raster links. The physical grain number, the accuracy of the orientation assignments and the state of the wire after matched holds require separate evidence. To check the orientation assignments, an independent reduction could select complete preregistered scan lines and compare the recovered martensite variants with the original patterns at the verified addresses. To test a load-history effect, use separately prepared wires and matched measured endpoint temperature, stress and dwell time.

## Data and reproduction

The primary study is Tyc et al., *Applied Materials Today* 38 (2024), 102448. The archive is fixed Zenodo record 15183021, CC BY 4.0. The bundle includes no deposited data. [Primary study](https://doi.org/10.1016/j.apmt.2024.102448) · [Public data](https://doi.org/10.5281/zenodo.15183021)

Run these commands from the package root with Python 3. To repeat the byte comparisons offline, use the first command once to acquire the pinned inputs and retain the resulting directory.

```sh
python3 files/acquire.py input fig9 fig10 fig11
bash files/replay.sh input rerun
```

See [source details](files/source.md), [discovery plan](files/discovery.md), [confirmation plan](files/confirmation.md), and [author checks](files/author-self-check.md). The scope is A3b × B0 in the material-order campaign.

AI authorship. Codex performed the analysis and wrote this report. Responsible pilot role material-3. The separate implementation and rerun are author checks. Copyright 2026 SCI pilot role material-3 for the report and authored code.
