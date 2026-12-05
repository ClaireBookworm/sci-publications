# A prompt loss term improves 40–80 ps forecasts of magnetic order in two gadolinium compounds

Can measurements made by 30 picoseconds (ps) predict how much magnetic order remains after a laser pulse? Lee et al. reported a fast and a slow loss of order in GdRh₂Si₂ and GdIr₂Si₂. They found little fast loss in GdCo₂Si₂. Their fits used the decay curves. We asked whether allowing some loss to have already occurred by the first fitted delay would improve a forecast of later diffraction measurements. [Primary experiment](https://doi.org/10.1103/PhysRevResearch.6.043019) · [Data](https://doi.org/10.5281/zenodo.13819444)

| Compound | Role | Error with a single decay from time zero | Error with prompt loss allowed | Reduction |
|---|---|---:|---:|---:|
| GdCo₂Si₂ | Discovery | 0.05172 | 0.04559 | 11.9% |
| GdRh₂Si₂ | Held material | 0.07786 | 0.01895 | 75.7% |
| GdIr₂Si₂ | Held material | 0.04441 | 0.02565 | 42.2% |

Each error is a mean absolute deviation in normalized ordered moment, first averaged over the measured delays from 40 to 80 ps and then equally over six pump fluences. A deviation of 0.01 corresponds to one percentage point on the normalized scale. Both held materials passed the registered 25% reduction. All six Rh fluences improved. Five of the six Ir fluences improved. At 0.75 mJ/cm² in Ir the error increased from 0.03020 to 0.03778.

## How to make the forecast

Use the archived square-root diffraction signal, which tracks the long-range magnetic order. Take the median pre-pump signal B. Fit the early signal as B − p − a[1 − exp(−t/τ)], with delay t in ps. Fix p to zero for the single-decay forecast. For the second forecast, allow p to range from zero to B. In both models require nonnegative a and a+p ≤ B, and use the same 2–500 ps grid for τ. Fit only the measured ordered moments at 3–30 ps. Carry the fitted curve forward without further adjustment. Thus only the forecasting rule transfers between compounds. Each held trace supplies its own early calibration. The source already corrected the Co peak shift and separated Rh spin reorientation. These are forecasts of the processed traces. A real-time forecast starting with detector counts would require those corrections too.

## Where the result holds

Removing any one fluence leaves gains of 67.6–84.7% for Rh and 28.8–50.8% for Ir. Starting the fit at 5 ps instead of 3 ps reduces the gains to 64.1% and 16.3%. The Ir result then misses the 25% target. Stopping the fit at 20 ps gives gains of 55.2% and 62.6%. Synthetic single-decay signals on all three measured delay grids gave zero forecast error to numerical precision for both methods. With an injected prompt loss of 0.12, the prompt model recovered the later values, while the single-decay errors exceeded 0.095. A separate implementation using linear least squares reproduced the primary errors to nine decimal places.

These results quantify the predictive value of a fast contribution already described in the primary experiment. The delayed measurements alone cannot distinguish a prompt amplitude from an advance of the exponential time origin. The time grid, background corrections and normalization can also affect the comparison. A prospective test would repeat the six fluences on fresh crystals with an independently measured pump–probe time zero and denser sampling from 1 to 5 ps. The prediction is that keeping the 3–5 ps observations will improve the Ir forecast more than discarding them. The archive provides one series per compound. Fluence deletion measures sensitivity within those series. It does not measure variation between crystals.

## Reproduce

Use Python 3.12, NumPy 2.2.6 and h5py 3.13.0. Run these commands from the result directory. The fetch script checks every provider file digest. The replay checks SHA-256, reruns each forecast and control, and compares the outputs byte for byte.

```sh
python3 files/fetch.py input Fig7a.nxs Fig7b.nxs Fig7c.nxs
sh files/rerun.sh input
```

The discovery note omitted the third panel in the first index reading. The dated order of work is preserved in the discovery and confirmation notes. Both held panels were reserved before either was downloaded. Raw data remain with the public provider. AI research and writing by Codex (GPT-6), SCI pilot role material-1.
