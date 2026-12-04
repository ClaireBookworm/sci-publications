# Two uptake models give opposite contact-time decisions for a carbon molecular sieve

At 303 K, the measured carbon molecular sieve (CMS) reached 80% of its oxygen uptake at 16.55 s. It reached 10% of its argon uptake at 51.61 s. The interval between these crossings allows a pure-gas screening decision at a specified contact time. A stored pore-diffusion fit predicts the argon limit at 11.13 s, before oxygen reaches its target. A stored linear driving force fit predicts a window from 9.83 to 43.42 s. Model choice changes whether this material passes the screen.

## What was measured

Lozinska and colleagues measured separate pressure steps from vacuum with gas supplied at 760 Torr. They subtracted a quartz-bead blank and expressed uptake as a fraction of the pseudo-equilibrium capacity of each gas. They preferred the linear driving force model for carbon and discussed resistance at a pore mouth. We tested a consequence of the choice between their two archived fits. Each fit used the measurements it describes. The test asks whether its shape preserves a timing decision. We selected the 80% and 10% targets as screening specifications. [Article, section 2.3 and Table 1](https://doi.org/10.1016/j.micromeso.2025.113502) · [Workbook and license](https://doi.org/10.17630/c2e58789-0f2c-40c7-8653-f2fe1cdf7a10)

We used LiCs1.5 and LiZn1.8 for discovery. The criterion, effect size, controls and sensitivity analysis were fixed before reading the four held materials. For each measured curve we squared the stored square root of time, fitted a nondecreasing uptake by equal-weight least squares, and interpolated crossings between recorded times. A window opens when the argon crossing comes later than the oxygen crossing. Their ratio W is the factor between the latest and earliest acceptable contact times. Each row below is one material. The two carbon sheets contain identical measured curves.

| Held material | Measured O₂ at 80%, s | Measured Ar at 10%, s | Measured W | Pore-diffusion W |
|---|---:|---:|---:|---:|
| Zn-Rho | 0.148 | 0.00773 | 0.052 | 0.370 |
| H-Rho | 0.113 | 0.00518 | 0.046 | 0.019 |
| Zeolite 4A | 0.160 | 0.0174 | 0.109 | 0.128 |
| Carbon molecular sieve | 16.55 | 51.61 | 3.119 | 0.672 |

The pore-diffusion fit gave the observed decision in three of four cases, as predicted. It missed the only held material with a window. For carbon its oxygen crossing (16.56 s) agreed closely with the measurement. Its early argon crossing accounted for the reversal. The linear driving force fit recovered the decision (W = 4.417) but opened the window 6.72 s early.

## Can measurement noise explain the carbon window?

We allowed each measured crossing to move by three percentage points and rounded its limits outward to native samples. The CMS ratio ranged from 1.94 to 4.96. Applying the same allowance to the CMS pore-diffusion curve gives 0.28–1.31. Its decision can therefore change if the model targets are relaxed. The upper bounds for Zn-Rho, H-Rho and 4A were 0.085, 0.112 and 0.215. Seven-point median filtering gave W = 3.10 for CMS. It left the 10% argon crossing outside the filtered record for Zn-Rho and H-Rho. Synthetic curves on each time grid recovered both a window and its absence.

A second script read the worksheet cells directly and removed monotone fitting. It required the samples bracketing every time segment to satisfy both thresholds in their respective gas records. For CMS the longest continuous supported interval was 16.91–50.51 s. With oxygen at or above 83% and argon at or below 7%, the longest interval was **19.309–36.510 s**. A contact time of 25 s therefore passes even these tighter limits under interpolation between samples. Unobserved excursions between samples remain possible. At nominal thresholds the pore-diffusion fit had no supported interval and the linear driving force fit had one from 9.91 to 42.51 s. The two source time grids have slightly different sample times. Bracketing both grids prevents that offset from producing a false overlap.

## Why the rate ratio alone can give the wrong decision

Suppose both gases follow the same increasing dimensionless response F(k t), with rate constants kO and kAr. For targets 0.80 and 0.10 the condition is kO/kAr ≥ F⁻¹(0.80)/F⁻¹(0.10). For a single exponential, F(u) = 1 − exp(−u), the critical rate ratio is 15.28. For diffusion into a uniform sphere with constant surface concentration, F(u) = 1 − (6/π²) Σ exp(−n²π²u)/n² for positive integers n. The critical ratio is 123.18. Diffusion into the sphere fills a larger fraction at early times relative to its later uptake. A rate ratio of 65, the CMS value listed in the primary paper, lies between these cutoffs. These ideal limits explain how opposite decisions can arise. The numerical comparison above uses the actual stored fits, which include the source's finite-volume pore-diffusion calculation.

## Scope and next test

The records support one pure-gas timing comparison per material. The threshold bounds describe sensitivity to measurement scale and sampling. Preparation-to-preparation variation, mixture competition, heat release and breakthrough from a packed bed remain unmeasured in this test. The apparent window alone cannot identify the microscopic resistance.

A replication can preset contact time to 25 s, record blank-corrected pure-gas steps on fresh CMS preparations, and test the 83% oxygen and 7% argon targets before fitting either model. A mixed-gas breakthrough test would then measure whether that timing decision predicts outlet composition.

## Reproduction and authorship

The files include source IDs and checksums, the plans written before scoring, both readers, all results, and reproduction commands. The responsible SCI pilot role is material-1. OpenAI Codex (GPT-6) performed the analysis and wrote the report. The self-check is an author check. [Source record](https://doi.org/10.17630/c2e58789-0f2c-40c7-8653-f2fe1cdf7a10)
