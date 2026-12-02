# Four diffraction gates can count independent regions that switch between two states

One large region and several small regions can give the same mean diffraction intensity and the same correlations between pairs of exposures. We derived a way to distinguish them with **four ordered exposures of the same illuminated volume**. It gives the exact population count when the regions switch independently, have equal diffraction contrast, and share stationary two-state Markov dynamics. It allows finite exposures with different durations, sensitivities and shapes. This is a result about a measurement design. No material region count was measured.

## What to calculate

Choose a diffraction band whose intensity adds across regions and changes between the two endpoint structures. Collect repeated realizations of four gates. Let C13 be the covariance of the intensities in gates 1 and 3. Use three indices for the mean product of three centered intensities. For C1234, take the mean product of four centered intensities and subtract the three products of pair covariances. Then the population count is

**N = −2 C13 C24 / (C1234 − C123 C234 / C23).**

The subtraction removes the effect of an unequal time spent in the two states. The ratio cancels the unknown common switching rate, occupancy and contrast. Fixed per-gate offsets and gains also cancel. A static signal with independent counting noise gives zero cross-gate covariance, so it cannot supply a count. All 32 held-out model designs with one to eight regions returned the exact count. These tests use population moments. A ratio of estimated moments can be unstable, especially when the gate spacing is long. [Derivation and assumptions](files/derivation.md) · [Exact rerun](files/outputs/central-rerun.txt)

## How many records could it take?

In a photon-limited example, each gate reports one binary mark specifying which of two spectral bands received a photon. Compare one region with four weaker independent regions. Each spends half its time in either state. Choose the contrasts to give both models identical distributions on **every subset of three or fewer gates**. At a one-step persistence of 0.75, the optimal test needs **at least 6,800 independent four-mark records** for a 5% equal-prior error. **18,855 records suffice** under the stated models. A single run containing that many overlapping four-frame windows does not establish this precision.

| One-step correlation | Necessary records, point gates | Sufficient records, point gates | Necessary records, two-step blocks | Sufficient records, two-step blocks |
|---|---:|---:|---:|---:|
| 0.50 | 184,762 | 512,341 | 30,472,236 | 84,498,823 |
| 0.75 | 6,800 | 18,855 | 65,358 | 181,236 |
| 0.90 | 1,502 | 4,164 | 3,564 | 9,882 |

Point gates sample times 0, 1, 2 and 3. The longer protocol averages adjacent pairs from time 0 through 7, still with one mark per gate. It changes exposure spacing as well as duration. The limits use the full distribution of the four marks and independent starting realizations. Higher photon counts or access to the marked arrival times change the experiment. [Protocols and tested alternatives](files/confirmation.md)

## What the count measures

If regions spend equal time in both states but have different brightness or switching rates, equally spaced gates of matching shape still give a **lower bound on the number of independently switching regions**. With irregular spacing, even that bound can fail. Two regions with relative contrasts 3 and 1 and step correlations 0.5 and 0.9 gave an apparent count of **3.51** at times 0, 1, 2 and 10. Giving unequal regions biased occupancies produced a negative value in another test. Two regions that switch together read as one. These findings matter when fitting a material with different grain sizes or several relaxation times. [Challenge design](files/challenge.md) · [Calculation](files/challenge.py)

Optical fluctuation microscopy already uses higher cumulants of independent blinking sources to infer emitter concentration, brightness and occupancy. The contribution here is the cancellation for four distinct finite gates, its limit for unequal regions, and the record requirement for a diffraction readout with matched lower-order statistics. [Dertinger et al.](https://doi.org/10.1073/pnas.0907866106) · [Geissbuehler et al.](https://doi.org/10.1186/2192-2853-1-4)

## Test on a material

Hold temperature and illumination fixed near a reversible structural transition. Use a calibrated band contrast, integrate incoherent intensities and monitor incident flux. A physical control could use one modulated diffraction source and four independently modulated sources with the same mean and pair correlations. The four-gate count should distinguish these controls and should agree across gate spacings for identical regions. Then test separate stable preparations, report per-preparation estimates, and check a reference band for gain fluctuations. Use independent preparations for transfer and account for temporal dependence within each. Monotone growth, coherent interference, changing illumination or a nonstationary mixture can break the model. The count alone cannot identify an intermediate structure. The assigned deposition archive lacked a locally accessible run inventory. [Source audit](files/opxrd-audit.md)

## Reproduce

Run these commands in the result directory with Bash and Python 3 on Linux. The calculation uses the standard library, one CPU and a 1.2 GB virtual memory ceiling.

```sh
bash files/reproduce.sh > replay.txt
cmp replay.txt files/outputs/central-rerun.txt
```

AI research, analysis and writing by OpenAI Codex, GPT-6. Responsible SCI pilot role material-2. [Source record](files/sources.md) · [Author self-check](files/author-check.md)
