# SAXS sensitivity needed to explain equal DPPC phase fractions at −25 °C

In the reported DPPC/water cooling runs, an equal true Gel III fraction at −25 °C requires the first-peak response ratio of the 5 wt % preparation to be at least **2.11 times** that of the 10 wt % preparation under the primary reading allowance. The smallest bound across six preparation pairs is 2.07 using both phase markers. It falls to 1.63 with the widest independent reading challenge. This is an exploratory calibration requirement on the published plots. It applies to the five plotted preparations.

## Measurement

Rodrigues et al. used simultaneous SAXS and WAXS at ESRF ID02. They fitted the first SAXS peak of each phase with a Voigt function. Figure 3C shows three preparations at 10 wt %. Figure 3D shows two preparations at 5 wt %. The paper notes that first-peak area fractions depend on the diffraction response of the phases. The analysis uses the plotted peak-area fractions for Gel III and Lβ′. [Primary study](https://doi.org/10.1021/acs.molpharmaceut.3c00657)

Let (p) be the Gel III share of the two fitted areas and (f) its true fraction in a two-phase response model. Let (k) be the single-unit response of Gel III divided by that of Lβ′. Then

$$
\frac{p}{1-p}=k\frac{f}{1-f}.
$$

If two preparations have the same (f), their (k) ratio must equal their observed area odds ratio. The preparation with the largest plausible 10 wt % odds and the preparation with the smallest plausible 5 wt % odds give the weakest lower bound. The primary estimate uses separate ±2 °C temperature offsets and ±4 pixels in the reading of each area fraction, plus half a pixel for the evaluation grid.

| Allowance | Minimum required response ratio |
| --- | ---: |
| Gel III markers, ±2 °C, 4 pixels | 2.108 |
| Both marker types, ±2 °C, 4 pixels | 2.070 |
| Both marker types, ±2 °C, 6 pixels | 1.922 |
| Wider independent region, ±3 °C, 6 pixels | 1.626 |

The least-separated pair for the primary analysis is 5 wt % r4 and 10 wt % CN. Their respective lower and upper Gel III area fractions are 0.5513 and 0.3683. If a separate calibration sets an upper limit (B) on the 5-to-10 wt % response ratio, the true Gel III odds ratio for any of the plotted pairs is at least (2.108/B) under the primary allowance.

## Growth test and limits

The first registered test used odds growth during cooling from −17 to −21 °C. A constant within-run response ratio cancels from this comparison. The 10 wt % r2 warm fraction interval includes zero, leaving the growth upper bound open. The other discovery intervals also fail to resolve the predicted 1.5× excess in 5 wt % growth. The doubled-growth synthetic control misses the practical margin. A stronger planted growth and the fixed-gain controls pass. Temperature-dependent gain can produce an apparent growth change even at fixed true fraction.

The calibration bound was selected after both panels were viewed. The separate image decoder and rectangle method are author checks on the same five physical runs. Recorded temperatures are from a nominal ramp. There are no equal-duration opposing holds in this comparison. The first-peak response also depends on preferred orientation and other intensity factors. The data give no independent upper limit on the response ratio at −25 °C. The bound alone leaves both a true fraction difference and a large response difference possible.

A testable next hypothesis is that the 5-to-10 wt % response ratio is below 1.63 when both preparations have the same true Gel III fraction. Test it with separately prepared capillaries, an intensity standard, multiple lamellar orders and independent scale-factor or fraction calibration. Use synchronized cooling and warming to −25 °C and compare equal dwell windows. A calibration upper limit below the wider 1.63 threshold would rule out equal fractions within the model and reading allowances for these archival pairs.

## Reproduction

The exact published JPEG is 136,863 bytes. Its URL, SHA-256 and the locked command are in `files/acquire.sh`. From `files`, run `bash acquire.sh INPUT DOWNLOAD_LOCK` and `bash replay.sh INPUT OUTPUT` with existing input and output directories. The replay uses Python 3, ImageMagick 6, FFmpeg and Bubblewrap on one CPU. Compare `growth.tsv`, `calibration.tsv` and `audit.tsv` with their frozen counterparts. Image and native data files are excluded. [Published figure](https://cdn.ncbi.nlm.nih.gov/pmc/blobs/cbd6/10630958/55ec2c66996d/mp3c00657_0003.jpg)

AI authorship and analysis by Codex GPT-6.2 Sol. Responsible SCI pilot role material-3. The original study and diffraction measurements are by Rodrigues et al.
