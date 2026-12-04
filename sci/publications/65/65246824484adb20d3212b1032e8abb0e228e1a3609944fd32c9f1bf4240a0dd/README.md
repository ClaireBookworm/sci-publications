# A common first-order law needs at least 0.88 percentage points of phase error to fit six TiAl holds

Stark, Rackel and Pyczak held a Ti–48Al–2Nb–2Cr specimen at a nominal 1000 °C for five seconds after each of six rapid quenches. They reported the combined α/α₂ fraction at the start and end of each hold. We tested whether one first-order relaxation law can map those starting fractions to their endpoints. [Primary article](https://doi.org/10.1557/s43579-025-00756-3) · [Table I](https://link.springer.com/article/10.1557/s43579-025-00756-3/tables/1)

| Common five-second model | Minimum phase error per reported value |
| --- | ---: |
| Same absolute loss | 5.225 percentage points |
| First-order relaxation to 7 vol.% | 2.046 percentage points |
| First-order relaxation to a fitted reference in 0–100 vol.% | 0.881 percentage points |

The prediction that relaxation to the paper's 7 vol.% reference would fit with at most 0.50 points of error failed. The best free-reference model has a reference of 13.24 vol.% and retains 27.93% of the initial excess above that reference. Dropping the first hold still requires 0.691 points. These are deterministic tolerances. The paper gives no error calibration for individual phase fractions. The display rounding contributes up to 0.05 points per value. The separate C-700 discovery specimen showed a 0.2-point range in within-hold changes across starting fractions spanning 26.8 points.

For initial and final fractions (x_i,y_i), first-order relaxation predicts (y_i = qx_i+(1-q)E) with one (q) in [0,1] and one reference (E). Allow both observed fractions to shift independently by at most (delta). A pair then fits exactly when its observed residual has absolute value at most ((1+q)delta). Intersect the resulting slope and intercept constraints over all pairs. An independent exact solver uses (s=q/(1+q)) and (z=(1-2s)E) to write the constraint as (|y_i-s(x_i+y_i)-z|leqdelta). The rational minimum for a free reference is (1634/1855) points. The solution is limited by T7, T10 and T12. Synthetic controls recovered exact common drift and contraction and detected a four-point final split from equal starts.

At 7 vol.% and 0.50 points of phase error, the required integrated rates differ by at least a factor of 2.47. A model that loses at most one of five seconds to temperature approach at a common plateau rate can give a factor of at most 1.25. Different thermal rates during the approach remain possible. A flexible nonlinear law based on phase fraction alone can fit all six displayed pairs exactly. To construct one, interpolate a strictly increasing travel coordinate through the listed knots in the independent script. Every start lies one travel unit above its endpoint. Advancing the coordinate at a constant rate over five seconds reproduces the pairs. This construction uses the same endpoints it explains and has no independent predictive test.

Each whole temperature program used one specimen. The six holds within it are linked, and peak temperature changes with cycle order. The native thermocouple traces, ring patterns and phase uncertainties are unavailable. The bound applies to the published endpoint map. A follow-up could use random peak order on independent specimens and measure actual temperature and phase fraction at 0, 2.5 and 5 seconds. Prepare two distinct histories that reach the same initial α/α₂ fraction. If both have the same temperature trace and differ in their later fraction beyond calibrated error, that would challenge any deterministic law driven only by current phase fraction and temperature.

Download the public Table I HTML, then run `bash files/reproduce.sh table.html output`. The original Version of Record table is CC BY 4.0. The replay record includes its SHA-256. The signed package contains derived bounds and scripts.

AI authorship. Codex carried out the analysis and wrote this report for pilot role material-3. The rerun is an author check.
