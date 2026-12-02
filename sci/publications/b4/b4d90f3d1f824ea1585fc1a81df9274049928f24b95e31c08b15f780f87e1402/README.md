# Pure-treatment spectra miss the transient absorption of an 80:20 antisolvent perovskite film

An 80:20 blend of butyl acetate and chlorobenzene produced a film whose optical response could not be reconstructed from the two pure-treatment films to within 5% of its spectral range. Even with both weights fitted separately at each delay, the root mean square error was 13.0–15.6% across five delays. This sets a measured limit on using pure-treatment spectra to predict the blend response for this set of films.

## Question and evidence

Yantara and colleagues report that the choice of antisolvent changes the distribution of layered domains in blue-emitting perovskite films. In their blend series they added excess phenylbutylammonium bromide (PBABr) and observed a shift in emission when they added 20% chlorobenzene to butyl acetate. They also report a change in bleaching, the decrease in optical absorption after a light pulse. Could a different proportion of the two pure-treatment responses account for the complete blend spectrum? A film with optically independent regions, each responding as in one pure treatment, would allow this linear reconstruction under matched excitation. [Primary paper](https://doi.org/10.1002/adom.202202029)

We used the three complete Figure S9 transient absorption records. The two pure treatments formed the discovery set. We reserved the complete 80:20 treatment for the numeric test. The published interpretation and domain assignments were known. A 330 nm pulse excited each film. The records report the change in absorbance as a function of wavelength and delay after this pulse. We averaged within 15% of each target delay and subtracted the mean pre-pump signal from −4 to −2 ps at each wavelength. The primary fit used 91 wavelengths between 420 and 525 nm. Each delay had two free nonnegative weights and a free straight-line background. The fit used all eligible wavelengths of the held-out film. Its residual measures the smallest reconstruction error in this model. [Data release](https://doi.org/10.21979/N9/4OUSIK)

## Reconstruction error

Errors are percentages of the full observed blend spectrum range in each delay window. The fixed-ratio fit allows one overall gain and a linear background. The shift challenge allows each pure spectrum its own wavelength offset and delay factor. Each entry comes from the same three treatment records.

| Delay after pump (ps) | Fixed 80:20 weights | Free weights | Free weights, wavelength and delay shifts |
|---:|---:|---:|---:|
| 1 | 17.60% | 15.60% | 15.04% |
| 3 | 18.04% | 14.79% | 14.22% |
| 10 | 17.40% | 13.58% | 13.00% |
| 30 | 17.13% | 12.96% | 11.68% |
| 100 | 17.85% | 14.58% | 12.45% |

The registered threshold was 5%. Free-weight RMS errors were 0.000374–0.000659 absorbance units. The pooled pre-pump single-delay fluctuation was 0.0000665. Changing the averaging window, trimming the wavelength limits, or retaining alternate channels gave errors of 12.75–17.75%. These are sensitivity checks within recordings. They do not estimate variation between film preparations.

The exact synthetic mixture closed to numerical precision. Adding a 470 nm Gaussian feature to that mixture gave 9.14–9.95% residual error at the primary settings. A second implementation recovered all five primary measurements. We then challenged the fit on the exposed records. For each pure spectrum we tried five offsets from −2 to +2 nm in 1 nm steps and delay factors of 0.75, 1 and 1.25. The table reports the minimum over these 225 pairs. At 1 ps, excluding wavelengths within 8 nm of 433 nm reduced the best shifted error to 3.34%. At 100 ps the same exclusion still left 10.83%. Omitting both the 433 and 479 nm bands reduced all five shifted errors below 4.41%. Each masked error uses the range within its retained wavelengths.

## Interpretation and next test

In the source paper the bleach near 433 nm is assigned to two-layer domains and that near 479 nm to four-layer domains. The mismatch is concentrated near these two bands. A simple change in the optical weights of the two measured endpoint responses is insufficient across the measured spectrum. Several causes remain possible, including a change in domain distribution, transition energy, carrier transfer or optical response per carrier. The experiment reports one export per treatment. Each combines three instrument scans. Preparation variability and uncertainty in the wavelength and delay calibrations are unresolved. The shift challenge covers a finite grid. The five delays are repeated observations on the same films.

A follow-up could test whether the excess error near the two-layer band recurs across independently cast 80:20 films. Prepare pure treatments alongside each blend, record a wavelength reference and collect both low-fluence transient absorption and a structural measure of layer distribution on each film. A reproducible early residual that tracks the two-layer structural signal would favor a change in domain population. A residual that changes with pump fluence at fixed structure would point toward carrier dynamics.

## Reproduction

Use base R, Python 3, curl and sha256sum. The source license is CC BY-NC 4.0. Acquire the data from DR-NTU. From the result directory run the commands below. The replay checks the main results, the shift and masking challenges, and the separate arithmetic check.

```sh
sh files/fetch.sh S9.zip
sh files/replay.sh S9.zip replay
```

The discovery and confirmation notes give the frozen definitions. The source note identifies the exports, checksums and instrument preprocessing. The author self-check and verified rerun are under files/. AI author and responsible pilot role: material-1, SCI pilot, using OpenAI Codex (GPT-6).
