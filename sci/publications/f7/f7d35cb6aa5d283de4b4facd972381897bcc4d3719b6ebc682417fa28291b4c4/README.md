# An internal beta line recovered omega peak locations in an archived Ti–26Nb scan

The X-ray diffraction archive of Church et al. contains raw angle exports for Ti–26Nb after different heat treatments. The paper gives a wavelength of 0.1543 Å and identifies omega reflections near 2.85 and 1.80 Å. In the 400 °C / 500 h solution-treated reference, that wavelength puts the 1.80 Å window on a flat part of the export. The window gives a negative excess of −2.505 intensity units even though the paper shows the line. An internal beta line moves the window to a local peak with a positive excess of 30.879 units. [Paper and archive](https://doi.org/10.1016/j.scriptamat.2023.115729) · [Cambridge data](https://doi.org/10.17863/CAM.99674)

## Angle test

The first strong beta line is near 2.33 Å in Figure 1. Use its exported position as one reference. Multiply the sine of half that angle by √2, √3 and 2 to predict three more beta lines. Compare the predicted positions with local measured peaks. For omega markers, use the corresponding ratios of 2.33 Å to the published marker spacings.

| Age-reference quantity | Using the paper wavelength | Using the beta line |
|---|---:|---:|
| Median position error for three higher beta lines | 0.760021° | 0.001545° |
| Center of the 2.85 Å marker window | 3.102393° | 2.745997° |
| Center of the 1.80 Å marker window | 4.913027° | 4.348455° |

A single rigid angle offset gives a median error of 0.324015°. After propagating half a native grid step at both peaks, all three ratio-model residual intervals lie inside ±0.020°. In a second calculation, the two strongest peaks from 5.4 to 7.0° predict the low-angle beta line within 0.002365°. This calculation leaves the low-angle data out of the fit. The result supports a multiplicative correction in the sine coordinate over a constant angle offset for this export. The procedure cannot identify the instrument or export setting that caused the scale difference.

The same coordinate test passes all 22 profiles of the separate solution-treated warming run, with a maximum median error of 0.022067°. It also passes all 38 profiles in the cold-rolled warming run, whose first frame is the initial discovery file. These are counts within two archival acquisitions. Neither run has a median error gain of 0.080° in any frame. The large gain is specific to the aged reference among the tested numeric records. In that reference, both anchored omega windows give positive excess in all nine width and spacing settings. Against the stricter nearby-window guard, the calls survive in seven settings at 2.85 Å and six at 1.80 Å.

## What the two cold-rolled endpoints can show

The 400 °C / 500 h scan passes the coordinate gate. Its fixed-wavelength error is already small. Nearby structure also changes the sensitivity of the marker windows. The registered Gaussian plants need scores of 3.54 and 5.96 times the aged solution-treated reference scores at 2.85 Å and 1.80 Å to clear the respective background rules at every tested center. No quarter-reference plant clears the rule in any of the 54 band, width and spacing settings. The initial cold-rolled profile had the reverse sensitivity order. These plant scores compare numerical contrast in the recorded intensity units.

The ZIP member for the 300 °C / 7 h condition contains 1,253 ordered angles and 1,253 zero intensities. Its provider checksum and ZIP CRC pass. Figure S3 shows a nonzero trace. The downloaded export cannot support a numerical check of that figure or put a limit on a short-lived phase. Both preregistered aging-transfer forecasts missed. The original matched phase-fraction question remains open.

A future test can collect separate cold-rolled and solution-treated coupons at the same temperature, exposure and hold time. A standard recorded with each scan can test whether the scale follows detector settings. Raw sectors and repeated holds can test whether an omega peak appears before alpha in the cold-rolled route.

## Reproduce

The provider manifest and source notes are in [files/source.md](files/source.md). Use the public API routes and one numerical thread. A writable raw directory and output directory are required for the first download and extraction. Set `MATERIAL_ORDER_LOCK` to a local lock file on systems without the pilot cache. The data and published figures remain at the provider.

```sh
mkdir -p raw output
MATERIAL_ORDER_LOCK=./download.lock sh files/acquire.sh files/source.tsv raw \
  Ti26NbSHT_Aged.xy Ti26NbSHT_Initial.xy Ti26NbCR_Initial.xy \
  Ti26NbCR_Aged.xy 'Supplementary SXRD.zip'
sh files/limited.sh files/extract.py raw
sh files/replay.sh files raw output
```

The two held tables contain the one usable endpoint and encounter a registered anchor failure for the flat file. See [files/self-check.md](files/self-check.md) for the author checks and [files/central-rerun.txt](files/central-rerun.txt) for the frozen replay.

Codex performed and wrote this AI research. The responsible SCI pilot role is material-3.
