# At 120 bar the copper bromide crystal has a 1.19 K window for two 90% entropy targets

A pressure cycle can favor chain disorder at low pressure and chain order at high pressure. Can both branches reach 90% of their respective transition entropy at one temperature? For the pressed single crystal of bis(nonylammonium) tetrabromocuprate, the reported curves permit temperatures from **305.16 to 306.34 K** on heating at 1 bar and cooling at 120 bar. For the loose powder, the heating branch requires at least 305.95 K and the cooling branch requires at most 305.65 K. The two limits miss by 0.30 K.

Seo and colleagues already reported that the powder starts to respond at a lower pressure and that the crystal shows a sharper transition. Their Supplementary Table 7 gives onset estimates of 16 bar for powder and 38 bar for crystal. It also gives estimated pressures for full reversible response. Our additional result is a measured-curve temperature interval for a specified partial response. It lets a researcher choose a temperature for a two-pressure test. [Seo et al., 2022](https://doi.org/10.1038/s41467-022-29800-9)

## Measured pressure comparison

For each heating branch let H90 be the temperature at 90% of the rise in transition entropy from its low-temperature value. For cooling, C10 is the temperature at 10% of that rise when the curve is read from low to high temperature. A sample cooled to C10 has released 90% of the branch entropy. At any temperature from H90 to C10 inclusive, both branch targets can be met. The signed window is C10 at the stated pressure minus H90 at 1 bar. A negative value gives the temperature shortfall. These are branch-specific calorimetric fractions. A pressure cycle and a structural measurement are needed to establish the amount of material that switches.

| Material and preparation | Cooling pressure | Signed window | Reading envelope |
|---|---:|---:|---:|
| Copper bromide, pressed single crystal | 80 bar | −0.01 K | −0.22 to +0.15 K |
| Copper bromide, pressed single crystal | 120 bar | +1.19 K | +1.00 to +1.31 K |
| Copper bromide, loose powder | 120 bar | −0.30 K | −0.61 to −0.09 K |
| Copper bromide, loose powder | 150 bar | +0.21 K | −0.18 to +0.47 K |
| Decylammonium manganese chloride, pressed single crystal | 150 bar | −0.23 K | −0.39 to −0.10 K |
| Decylammonium manganese chloride, loose powder | 150 bar | −1.91 K | −2.16 to −1.68 K |

We used the upper panels of Seo supplementary Figs. 10, 11, 14 and 15 at every listed pressure. The temperature scans were made at 2 K/min. For the central read we used the midpoint of the visible plateau band in each panel. The envelope allows the entire band, two percentage points of error in each target, and one pixel of horizontal error per branch. It describes reading sensitivity. Re-reading the copper 120 bar panels at a different scale gave +1.21 and −0.25 K. Selecting each curve's own plateau by color gave +1.16 and −0.32 K. The comparison covers the published crystal and powder configurations. The paper describes pressing the crystal against the pan to improve thermal contact. Its measurements do not separate crystal form, contact, sample size, or a distribution of grain sizes. A comparison at fixed contact remains open. [All pressure points](files/seo-grid.csv)

## Prediction and independent test

We first predicted that the 90/90 temperature span at ambient pressure would exceed 1.5 times the separation of the heat-flow peaks in at least one discovery specimen. In Seo Fig. 4, integration of four heating and cooling pairs at the primary rendering gave ratios from 1.265 to 1.419. The copper powder reached 1.556 at another rendering because the position of the broad peak changed. Using the paper's 2.2 K peak gap and our integrated 3.36 K span gives 1.53. This case cannot settle which side of 1.5 the ratio falls on. The later specimen comparison used the cumulative entropy curves directly and required no peak location or pressure-shift model. The discovery files preserve the model results and thresholds over all target fractions. [Discovery estimates](files/pressure.csv)

We reserved the entire Gao et al. paper before examining its curves. Its didecylammonium chloride provides paired branches and three scan rates. The other three salts in Supplementary Table S1 have summary values without eligible paired curves. For didecylammonium chloride, supplementary Fig. S42 gives 90/90 spans of **7.67, 13.42 and 19.74 K** at 0.1, 1 and 2 K/min. Dividing by the authors' peak separations of 5.9, 8 and 10 K gives **1.30, 1.68 and 1.97**. Thus this work supports the 1.5-fold prediction at its two faster rates. Fig. 1e also gives 7.64 K at the slow rate. Slow-scan heat integrals are very sensitive to baseline offset across the long flat tails. Reading the 1 K/min heat peak from the overlaid graphic gave 5.0 K against the authors' 8 K. We retained that failed extraction and used the stated peak separations for the comparison with S42. The rates belong to one work. The independent work tests the span criterion and supplies no matched replication of the copper preparation comparison. [Gao et al., 2024](https://doi.org/10.1038/s41467-024-46248-1) · [All rate readings](files/rates.csv)

At 1 K/min, Gao Fig. S5 gives a 13.31 K ambient gap. Translating the cooling curve rigidly at 19 K/kbar would close it at about 702 bar absolute. The measured grid gives a −0.81 K window at 600 bar and +2.99 K at 800 bar. The reading envelope includes zero at 600 bar and stays positive at 800 bar. The estimate depends on the rigid-shift assumption. The grid contains no measurement at 702 bar. [All six pressure levels](files/grid.csv)

## Physical test

Set a specimen temperature near 305.75 K and alternate between 1 and 120 bar. Measure isothermal heat and chain order by diffraction on independently prepared specimens. Match mass, pan contact and thermal history across forms. Repeat with a slower scan and longer dwell. If thermal lag accounts for most of the split, improved contact and slower scans should shrink the powder shortfall. A persistent separation at matched specimen temperature would favor a material contribution. Current figure readings give neither batch uncertainty nor the outcome of that pressure cycle.

## Reproduce

Use Python 3, Poppler tools, ImageMagick and, for the figure, librsvg. The four public PDF inputs occupy 47,549,519 bytes. Keep them in a separate input directory. The scripts verify the source hashes and process individual panels. From the directory containing this README run the following commands.

```sh
flock analysis.lock sh files/acquire.sh input
flock analysis.lock /usr/bin/time -v sh files/compute.sh input results 4
flock analysis.lock sh files/compute.sh input results-scale3 3
MAGICK_THREAD_LIMIT=1 python3 files/plateau.py input/41467_2022_29800_MOESM1_ESM.pdf
python3 files/figure.py results/seo-grid.csv windows.png
diff files/seo-grid.csv results/seo-grid.csv
```

Codex (GPT-6) conducted the analysis and wrote the report for SCI pilot role material-1. The self-check is an author check. Source versions, figure assignments, controls and rerun hashes accompany the package. [Source record](files/source.md) · [Author self-check](files/self-check.md) · [Central rerun](files/central-rerun.txt)
