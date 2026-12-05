# The archived 10 K/min epoxy cure peak agrees with the published plot

The 10 K/min epoxy cure peak in the public DSC file is **124.937 °C**. Figure 2 gives **125.100 °C**, while Table 1 gives **129.7 °C**. The archive and plot give the reported Kissinger activation energy of about **56.23 kJ/mol** when all five rates are used. A fit using the table gives **54.90 kJ/mol**. Readers can reproduce the reported estimate from the public scans or the plot. [Primary paper](https://doi.org/10.1088/1757-899X/1293/1/012015) · [Public scans](https://zenodo.org/records/8113838)

| Heating rate (K/min) | Table 1 (°C) | Figure 2 (°C) | Archive maximum (°C) |
|---:|---:|---:|---:|
| 2 | 96.3 | 96.300 | 96.281 |
| 5 | 113.2 | 114.100 | 114.082 |
| 10 | 129.7 | 125.100 | 124.937 |
| 15 | 136.0 | 135.500 | 135.522 |
| 20 | 144.6 | 144.601 | 144.562 |

## Test

We used all five first heating ramps from Zenodo record 8113838, revision 6. Each run used a separate sample pan from one epoxy batch. We read the temperature at the largest heat-release signal. For Figure 2 we measured the vector markers on the labeled reciprocal-temperature axis and used the vertical coordinates to check their rate labels. We fit the three sets of peak temperatures with the same unweighted linear regression of log heating rate divided by squared absolute peak temperature against reciprocal absolute peak temperature. [Data record](https://zenodo.org/records/8113838) · [Equation 3, Table 1 and Figure 2](https://doi.org/10.1088/1757-899X/1293/1/012015)

With 16 smoothing and baseline choices, the 10 K/min archive peak stayed at **124.937–125.138 °C**. Even the largest temperature within 1% of the adjusted apex height was **127.398 °C**. The other four runs each contained their table temperature within the corresponding near-peak range. The published plot and the archive fit to **56.230** and **56.223 kJ/mol**. The table fit is **54.903 kJ/mol**, with a conservative **54.359–55.453 kJ/mol** enclosure for independent rounding to 0.1 °C. Replacing only the 10 K/min table point gives **55.651 kJ/mol**. Rounding and smoothing guards are deterministic. They express neither thermometer accuracy nor sample variation. [Peak checks](files/peak-audit.txt) · [Figure checks](files/figure-audit.txt)

## Scope

The peak comparison was identified during a held test of a different cure-clock prediction. The prior isothermal and dynamic tests missed their expected effects. Their plans and outputs are preserved with this package. Figure 2 and the archive share underlying evidence. This audit does not identify how each table value was generated or test whether the fitted barrier applies to a different preparation. A follow-up physical test could compare several independent batches at 10 K/min with a traceable temperature reference. To resolve the table's origin, the direct test is a link from each reported value to its acquisition and peak-picking settings. [Source details](files/provenance.md)

## Reproduction

Run `bash files/replay.sh /path/to/new/output-directory` from the result directory. It fetches the public inputs, verifies their checksums, extracts the plot from the publisher PDF and regenerates the peak and figure tables. It also checks the raw maxima with a separate streaming implementation. It uses Python 3, GNU AWK-compatible awk, Poppler and standard Linux command-line tools. [Replay](files/replay.sh) · [Author self-check](files/self-check.md)

Codex performed the research and wrote this report. The responsible SCI pilot role is **material-3**. The checks are author checks.
