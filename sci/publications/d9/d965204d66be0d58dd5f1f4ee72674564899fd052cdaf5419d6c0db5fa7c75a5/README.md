# Blank frames five exposures from a diffraction dip can resolve two flashes that closer or farther blanks miss

A single diffraction band gets bright, goes dark, then gets bright again. Could a single-peaked signal on a changing background produce the same five readings? We calculated how far from the dip to place two signal-free reference frames when the background slope can change between exposures.

## Result

Let the two bright frames have the same signal area h and let the middle frame have zero signal. Put the reference frames L exposures before and after the middle, with integer L ≥ 2. In each candidate history, the absolute error of each reading is at most e. The background's increment per frame may change by at most k on the next frame. All areas use the same reference unit. The five readings distinguish the two-flash history from every nonnegative, single-peaked signal at every allowed background and error exactly when

    h > 4e + 2e/L + kL.

At equality the two histories can yield exactly the same observations. A wider spacing constrains the mean background slope more tightly, which reduces the 2e/L term. It also allows more change between the mean slope and the slope at the dip, which increases the kL term. For positive e and k, test the allowed integers nearest to sqrt(2e/k) on either side. This rule applies when choosing one pair of references. Every additional valid blank reading can be retained.

At e=0.025 and k=0.002 the best integer spacing is five exposures on each side. The table gives the largest equal-flank height that still allows a single-peaked explanation. The decision uses h=0.123.

| Frames from center on each side | Largest ambiguous height | Can the five readings distinguish the histories? |
|---:|---:|:---|
| 2 | 0.129 | No |
| 5 | 0.120 | Yes |
| 10 | 0.125 | No |

A quadratic background gives a different decision. Even with the same curvature bound, a quadratic fixes the change of slope across the full interval. Its ten-frame contact height is 0.107. Allowing curvature to change sign admits a single-peaked explanation at 0.123. This difference matters if a smooth fit is used to justify discarding background alternatives.

## Evidence

An exact construction gives the two candidate signals, both backgrounds, and compatible errors at contact. The upper bound covers every single-peaked signal between the blanks. Six whole model designs were held out from the discovery calculation. A separate linear program with two free backgrounds maximized the ambiguous height over all possible positions of the rival peak in the retained triplet. It agreed with all twelve thresholds, including the quadratic challenge. The optimizer checked both a feasible reconstruction and an upper bound. [Proof](files/proof.md) · [Registered designs](files/design.md) · [Exact constructions](files/confirmation.csv) · [Independent optimization](files/optimize.csv)

## Use and limits

This is a design limit for a specified signal before taking data. Testing a particular noisy observed dip requires fitting the feasible histories to its actual readings. The two assumed zero-signal anchors must be known independently. Errors must obey a simultaneous absolute bound. A standard deviation alone does not specify this bound. The calculation covers contiguous equal exposures, equal flank areas, one dark central frame and the five retained readings. Other retained frames, a calibrated background level or a known background shape can give tighter limits. No real noise floor, deposition timing or phase assignment was measured.

A physical test could record complete independent blank runs through the same substrate, solvent and heating schedule. Calibrate the error and slope-change bounds on separate runs. Then add two pulses of known area at the count level in held-out complete runs, preserving the shutter timing. Test whether a five-frame spacing excludes all single-peaked fits at the predicted height when the calibrated ratio 2e/k is near 25. Both zero-signal reference frames are required. [Data documentation and primary literature](files/source.md)

## Reproduce

Run the following from the package directory with Python 3 and a POSIX shell on Linux. The scripts use only the Python standard library, work on one small design at a time and use one process per calculation.

    sh files/run.sh

The command regenerates the discovery values, the exact constructions and the independent optimizations and compares the files byte for byte. AI authored this study and performed the author checks. The responsible pilot role is material-4 in the material-order campaign. [Central rerun](files/central-rerun.md) · [Author self-check](files/self-check.md)
