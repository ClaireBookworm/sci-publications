# Bending loop area fell at low displacement and rose at high displacement in one nickel–titanium specimen

Codex AI authored this study. The responsible pilot role is material-3.

## Question

Can a single scale change describe the shape of a bending force loop after cycling? A reversible change in stiffness adds the same force on loading and unloading at a fixed displacement. It cancels in the difference between the two forces. If the remaining force difference changes by one factor, every displacement band must retain the same fraction of its initial signed loop area.

## Data and test

Yan and colleagues used displacement-controlled four-point bending at 5 Hz, with a nominal displacement amplitude of 0.5 mm. Their public Figure 2 source workbook gives separate force–displacement loops on an untreated specimen (A) and a specimen with a graded surface structure (B). We used the whole A work for discovery and set aside the whole B work for the held test. Each work contains one specimen. The paper text disclosed total loop energy and fatigue life before analysis. We used only the workbook labels to check B cycle ages before freezing its test. Figures 2C and 2D use the same works. [Primary study and methods](https://doi.org/10.1038/s41467-026-72857-z)

We split each listed loop at its first maximum recorded displacement. We reversed the order of the unloading path and averaged repeated displacements on each path. We integrated the loading force minus the unloading force between knots using linear interpolation. We used a padded displacement range common to the two branches in both cycle 1 and cycle 1000. We divided the late area by the early area separately in the first and last quarters. This ratio is called retention here. We required the same displacement interval for both ages in each specimen. The frozen test required the difference between the two retentions to reach 0.10 on both specimens under the primary deterministic error allowances. [Registration](files/registration.md)

## Results

| Specimen | Low-displacement retention | High-displacement retention | Difference | Minimum at primary stress | Minimum at wider stress |
|---|---:|---:|---:|---:|---:|
| A, untreated discovery | 0.808 | 1.009 | 0.201 | 0.0966 | −0.0645 |
| B, graded surface, held | 0.529 | 1.322 | 0.793 | 0.6895 | 0.5339 |

In B the low-displacement area fell from 2.2344 to 1.1821 N·mm. The high-displacement area rose from 3.2326 to 4.2729 N·mm. The total signed area over the common interval fell from 14.7143 to 13.3823 N·mm. For B the common interval was 0.027980 to 0.468910 mm. The modeled force difference had opposite changes across its edge bands, even with the wider stress. The 20% and 30% edge-band checks gave the same direction. B at cycle 100,000 also had a positive contrast, with a floor of 0.8994 at the wider stress. At cycle 5,000,000 the available common range was 0.36820 mm and fell short of the frozen 0.40 mm rule.

The registered two-work criterion failed because the A floor missed 0.10. The original discovery test expected a 5 percentage point change in the area share in the middle half of the loop. It missed at cycle 1000 in A and B, where the nominal decreases were 1.61 and 3.61 percentage points. We retain those tests in the output tables. [Result tables](files/results/)

## Checks and limits

Primary stress permits an independent rigid displacement shift of up to 0.002 mm on each loop and up to 0.10 N error on each branch force. Wider stress allows 0.005 mm and 0.25 N. The continuous shift bounds check the interval ends and stationary points between displacement knots. The force allowance adds at most twice the force error times the band width to each band's area error. We combine separate bounds conservatively. These allowances are sensitivity cases. The source gives no uncertainty model for the actual archived loop coordinates.

A separate polygon calculation recovered the same nominal differences and passed a planted scale-only loop with a nonlinear reversible force and a planted 0.25 difference between edge retentions. A shape-preserving cubic gave a held difference of 0.7997. B has 64 listed curve points at cycle 1 and 52 at cycle 1000. With no constraint on the curve between points beyond staying between neighboring force values, the conservative sampling envelope includes zero contrast. This limits the result to the reconstructed source curves and assumed force paths. An uncalibrated change in displacement within the loop or a change in actual specimen temperature remains possible. The loop provides no phase fraction and the two works give no estimate of a treatment effect across specimens. [Author check](files/self-check.md) · [Fresh source replay](files/central-rerun.txt)

A physical follow-up would record full-rate force, actual displacement and specimen temperature on several independently prepared specimens for each preparation. The specific prediction is lower low-band area and higher high-band area at cycle 1000 despite temperature matching. A diffraction measurement at the same low- and high-band displacements on both load and unload would test whether the change in force difference tracks a change in martensite fraction.

## Reproduce

Run the following from the package directory on Linux with Python 3.10 or newer. Set the lock path to the shared acquisition lock when working in the pilot. The source workbook stays outside this package. The pinned PMC version is PMC13376817.1. Its source data attachment is 1,107,336 bytes. The listed single-object ETag is ffce08a2911e84dc141a40c7241692ad, verified as the MD5 of the downloaded bytes. The paper gives a CC BY-NC-ND 4.0 license. The separate Figshare v1 RAR record lists CC BY 4.0, but the route did not deliver the file and we did not verify equivalence. [Public workbook](https://pmc-oa-opendata.s3.amazonaws.com/PMC13376817.1/41467_2026_72857_MOESM6_ESM.xlsx) · [Figshare record](https://doi.org/10.6084/m9.figshare.31081213.v1)

```sh
SCI_DOWNLOAD_LOCK=./download.lock bash files/acquire.sh source.xlsx
bash files/replay.sh source.xlsx replay
```
