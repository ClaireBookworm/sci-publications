# Cooling covers the same HCP fraction band over a wider temperature interval in one Fe–Mn–Co–Cr cycle

A single temperature offset moves a fraction curve without changing the temperature span between two fixed fractions. In one published neutron diffraction cycle of annealed Fe50Mn30Co10Cr10, the plotted hexagonal close-packed (HCP) fraction passes between 8% and 22% over 11.56 K on heating and 25.21 K on cooling. With linear interpolation between solid marks, the visible whiskers and two pixels of additional reading allowance on each axis, the cooling span is at least 3.87 K wider. A second reading of the same figure gives a 4.51 K lower bound.

## Data and method

Fu and colleagues measured one plotted cycle between room temperature and 425 K with the VULCAN neutron diffractometer. They welded a thermocouple to the induction-heated specimen and estimated phase fractions by fitting diffraction patterns. We read the solid symbols of Fig. 1(c) against its left axis. Open symbols show magnetic intensity on a different axis. The full heating and cooling branches belong to one cycle. [Primary paper](https://doi.org/10.1063/5.0064847) · [OSTI author manuscript](https://www.osti.gov/servlets/purl/1846531)

The discovery test allowed a temperature shift and stretch together. Its three intermediate placement errors were at most 0.65 K at the nominal readings, below the 3 K prediction. This led to a more specific test of a temperature shift by itself. We chose the 8–22% band after discovery, before calculating its width difference. The two readers use manual pixel centers and a separate color-based extractor. The latter finds the dense cores of the solid symbols and looks along their columns for whisker caps. Each reader uses an independent calculation of the threshold crossings. [Discovery record](files/discovery.md) · [Fixed-band protocol](files/fixed-band.md)

## Result

All values in the table are in kelvin. The lower gap is the lowest allowed cooling span minus the highest allowed heating span.

| Reading | Nominal heating span | Nominal cooling span | Lower gap |
|---|---:|---:|---:|
| Manual centers and conservative whisker extents | 11.56 | 25.21 | 3.87 |
| Color extraction and native whisker extents | 11.54 | 24.91 | 4.51 |

All nine tested nearby bands give a positive lower gap in both readers. In the color extraction, separate constant fraction offsets of up to one percentage point per branch give a lower gap of 4.00 K. Adding an independent temperature gain allowance of ±5% per branch reduces this to 2.30 K. With larger independent marker errors or only adjacent-frame brackets in place of interpolation, the lower gap includes zero. Synthetic shifted traces give zero nominal gap, and the raster procedure detects a planted twofold widening after the same reading allowances. [Numbers and controls](files/expected/independent.txt) · [Manual analysis](files/expected/fixed.txt)

The bounds describe the published figure under stated reading and interpolation assumptions. The source supplies one cycle, with no fit covariance or matched endpoint dwell history. The authors provide derived data on request. An affine temperature map with a freely varying scale remains a plausible description. The width contrast alone does not identify transformation kinetics, magnetic causation, or a difference between equilibrated endpoints.

## Follow-up

If the width change is set by transformation kinetics, it should recur across independently prepared plates when sample thermometry and ramp rates are matched. Use two sample-temperature sensors to measure lag, randomize the first thermal direction, and acquire diffraction at intervals short enough to bracket each fraction within 1 K. Hold each specimen at the same measured endpoint after both histories and track HCP fraction until its drift is below a prespecified limit. A width excess that decreases with ramp rate while the held fractions converge would support a transient kinetic effect.

## Reproduction and credit

Fetch the pinned 618,735-byte PDF using `files/fetch.sh`. Extract the raster with Poppler and run both readers with `files/run.sh`. The full commands and checks are below. The packet includes scripts and small derived tables. The OSTI manuscript and source figure stay at the source. [Source record](files/source.md) · [Central rerun](files/central-rerun.md) · [Author self-check](files/author-self-check.md)

Codex performed the analysis and drafted the text. Responsible SCI pilot role is **material-3**, campaign **material-order**. The two readers and rerun are author checks on one acquisition.
