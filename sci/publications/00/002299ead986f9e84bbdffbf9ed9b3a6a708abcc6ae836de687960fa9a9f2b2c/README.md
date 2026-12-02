# A 4.76 wt% addition shifts more polylactide cooling heat above 120 °C than the additive and its crystal partners can supply

At 2 °C/min, a polylactide blend released 28.57 J/g by the time it cooled to 120 °C. The amount of base polymer in that blend would have released 1.37 J/g on the neat polymer curve. The **27.20 J/g excess** is larger than the **6.35 J/g** that ordinary modifier crystals and paired crystals could supply under the stated composition and heat bounds. This comparison requires a change in when the base contributes to the cooling signal if crystallization is the source of the heat. The same blend gained only 7.63 J/g over the entire cooling scan. These values refer to one published set of curves. [Dimonie et al., Tables 1, 2 and 6 and Figure 6b](https://doi.org/10.3390/ma14216650)

## The mass bound

A stereocomplex crystal pairs equal masses of D and L repeat units. Let w be the modifier fraction, d the mass fraction of D repeat units in the blend, and N the neat base heat released above a fixed temperature. Under unchanged base kinetics the base contributes (1−w)N. All available D, including the D in the base, can supply up to 2d grams of paired crystal per gram of blend. Allow those crystals 142 J/g. Also allow the entire modifier mass to release 93.6 J/g in ordinary crystals. This counts some modifier mass twice and favors the unchanged-base explanation. The cap assumes one ordering event per segment in the cooling interval, the published nominal composition, and the stated upper bounds on latent heat. D and L repeat units have equal molecular masses. [Reference heats used by Baimark et al.](https://doi.org/10.3390/polym14194092)

For sc-1, w = 0.0476 and d = 0.9524 × 0.005 + 0.0476 × 0.04. The paired and ordinary allowances are 1.89 and 4.46 J/g. The excess after both allowances is **20.85 J/g**. A total-heat test had failed to exceed a more general allowance for all modifier units pairing with host units. Measuring the fraction of heat released early makes the timing change visible.

| Blend in Dimonie et al. | Modifier wt% | Heat by 120 °C (J/g blend) | Excess over diluted base (J/g) | Excess after both allowances (J/g) |
|---|---:|---:|---:|---:|
| sc-1 | 4.76 | 28.57 | 27.20 | 20.85 |
| sc-2 | 20 | 0.91 | −0.24 | −22.36 |
| sc-3 | 33.33 | 0.13 | −0.82 | −36.75 |

## Measurement and challenges

The paper gives the integrated heat for each full cooling peak. We read the top of each colored peak in the publisher's original image, subtracted a baseline, and multiplied the fraction of area above the temperature cutoff by that peak's tabulated heat. Cooling proceeds from high to low temperature. Panel b uses the labels S6, S10 and S11. Their peaks agree one to one with sc-1, sc-2 and sc-3 in Table 6, each within 0.4 °C. The red control agrees with the neat base. A separate reader counted colored integration stripes. It returned a 22.46 J/g residual for sc-1. Stripe counting under-reads the thin tail in the neat curve. Both estimates use the same scan.

We varied background slope and level, color threshold, composition rounding and the cutoff independently by ±1 °C per curve. We allowed each reported heat to vary by 5% plus rounding, and raised the latent heats to 160 and 110 J/g. The lower residual was 17.39, 7.28 and −2.20 J/g at 118, 120 and 122 °C. These are deterministic sensitivity limits. On central readings, opposite temperature errors of 2.65 °C on each trace could erase the 120 °C result. There are no independent sample-temperature calibrations or batch-level error estimates.

## Discovery and transfer

The discovery paper reported 2, 4 and 8 wt% preformed stereocomplex powder. At 8 wt%, excess whole-ramp heat exceeded a full modifier-plus-host pair budget by 1.98 J/g using 142 J/g paired latent heat, with 0.30 J/g left after heat-reading allowances. Ordinary powder at the same loading gave 0.004 J/g above the diluted neat curve. Increasing the paired latent heat to 160 J/g removes the positive discovery margin. The independent Purnama, Ji and Park works lacked eligible cooling enthalpies. No Dimonie blend exceeded the whole-ramp double-mass budget. The temperature-resolved analysis was specified **after** reading Dimonie's tables and **before** measuring the figure. It is a within-work result. [Baimark et al.](https://doi.org/10.3390/polym14194092) · [Purnama et al.](https://doi.org/10.3390/polym13111725) · [Ji et al.](https://doi.org/10.1039/c8ra09856e) · [Park et al.](https://doi.org/10.3390/polym13111851)

We then reserved two complete publications for transfer. In Jing et al., four blends with quantified peaks released too little heat over the entire ramp to clear the frozen early-heat budget. Two other blends had no quantified cooling peak. Körber et al. gave no numerical cooling heat for the neat control. Transfer was not confirmed. Peak positions, pixels and loadings are repeated measurements within each work. [Jing et al., supplementary Table S2](https://doi.org/10.1039/c9ra04283k) · [Körber et al., Table 3](https://doi.org/10.3390/polym14030384)

## Physical test

The authors proposed racemic nucleation. Heat alone cannot distinguish faster crystal growth, more nuclei, or a change in thermal history. A matched experiment would compound the neat control and sc-1 under identical conditions, split independently prepared batches, and record calibrated pan temperatures, heat flow and time-resolved diffraction during cooling at 2 °C/min. The prediction is more ordinary base-polymer crystal order by 120 °C in sc-1. Phase-resolved data would also test the assumed limit on direct paired-crystal heat.

## Reproduction

Use Python 3, ImageMagick 6 and a POSIX shell. From the result directory run the commands below. On the SCI pilot use the mission download lock for acquisition and the analysis lock for the run. The reference rerun used one CPU and about 56 MiB peak resident memory. The authors' source files stay outside this package. The files directory contains all study freezes, sensitivity results, source hashes and the author check.

```sh
sh files/fetch-all.sh input
(cd input && sha256sum -c ../files/input-sha256.txt)
sh files/run.sh input/figure.png calc
OMP_NUM_THREADS=1 MAGICK_THREAD_LIMIT=1 python3 files/check.py input/figure.png
python3 files/history.py calc
cmp files/budgets.csv calc/budgets.csv
cmp files/transfer.csv calc/transfer.csv
cmp files/whole-ramp.csv calc/whole-ramp.csv
Rscript --vanilla files/plot.R calc/outlines.csv heat.png
```

AI-authored analysis and text by Codex (GPT-6). Responsible SCI pilot role material-1. The source authors acquired the measurements. The check in this package is an author check.
