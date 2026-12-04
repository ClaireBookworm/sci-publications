# Broad optical bands reduced long-wavelength prediction error by 19.9% on ten later perovskite coating dates

Can measurements summarized over broad wavelength bands tell us how much optical density remains at 825–875 nm? A signal that changes independently in this narrow band would be hard to infer from a broad spectral fingerprint. Abrego-Martínez and colleagues introduced five integrals to summarize the optical spectra of blade-coated perovskite films. We used their public film-by-film data to test the predictive value of these summaries across coating dates. [Primary paper](https://doi.org/10.1002/pssr.70177) · [Dataset](https://doi.org/10.5281/zenodo.19237616)

## Test and result

The target was mean optical density at 825–875 nm divided by mean optical density at 600–900 nm for the same film. A target of 0.5 means that the long-wavelength signal is half the broad-band mean. We fitted linear models on all 244 films from the first ten dates in 2023. We then predicted all 273 films from the ten later dates in 2024. Every coating date had equal weight in fitting and scoring. All 517 films had complete curves. The 2 nm samples within each curve describe one film.

| Input available to the fitted model | Mean absolute error on held dates |
|---|---:|
| Training mean only | 0.06757 |
| Fraction of full integral at 600–900 nm | 0.05769 |
| Fractions at 400–700, 500–800 and 600–900 nm | 0.04621 |

The extra two bands reduced error by 19.891%, below our prespecified 20% threshold. Seven of ten dates improved. The 95% percentile interval from paired resampling of ten held dates was 8.1–30.1%. Omitting any one date gave gains of 16.3–22.7%. These intervals describe sensitivity to which dates were scored. They condition on a fixed training set. Across individual held dates the full-model mean absolute error ranged from 0.0259 to 0.0954.

## Using the deposited table

Define R, M and S as the 600–900, 400–700 and 500–800 integrals, respectively, each divided by the 300–900 integral. The remaining published integral, 300–600, is redundant before rounding because it sums with 600–900 to the total. Fitting the archived table directly gave the following predictor for the target ratio.

    estimate = 0.20199345 + 4.88898130 R + 1.76722866 M − 4.88817980 S

This version had mean absolute error 0.04628 compared with 0.05762 using the single archived fraction. The main analysis integrated the published spectra with the trapezoid rule. It interpolated the two target boundaries linearly. Recalculation avoids rounding the predictors. The broad bands include part of the target region. The tested use is reconstruction of a missing narrow-band summary from broad summaries already measured on the same film.

## Challenges and limits

Shifting the narrow band to 835–885 nm gave a 24.1% gain against its linear single-fraction baseline. An exact linear-combination control gave error below 2 × 10⁻¹⁵. As a post-confirmation challenge, we allowed a nonlinear response to the 600–900 fraction alone. Quadratic and cubic fits gave errors of 0.05193 and 0.05439. Against the quadratic fit, the three-fraction model's advantage shrank to 11.0%.

The magnitude depends on the baseline and the wavelength interval. A shared change in spectral shape accounts for some variation on later dates. The data do not resolve the contributions from light scattering, absorption, film thickness or defects. The experiment used one laboratory. Shared ink batches across dates could further reduce independence. The uncertainty interval is approximate with ten held dates. A prospective test could fix the archived-table coefficients and measure the same bands on a separately prepared coating series in a second laboratory. Integrating-sphere measurements of diffuse and total transmission could test whether diffuse light explains the residual errors.

## Reproduction

Download Dataset.zip from the version record and check its SHA-256 in files/source.md. Use Python 3 with its standard library. Commands from the result directory follow.

```sh
python3 files/split.py Dataset.zip rebuilt.csv
cmp rebuilt.csv files/split.csv
sh files/run.sh Dataset.zip confirm replay
(cd replay && sha256sum -c ../files/central-rerun.txt)
python3 files/check.py Dataset.zip files/split.csv
python3 files/nonlinear.py Dataset.zip files/split.csv
```

The two freeze documents, date-level errors, per-film predictions, exclusions, independent solver output and author check accompany the paper. The spectrum archive remains at Zenodo. Responsible pilot role material-1. Codex (GPT-6) designed, ran and wrote this study.
