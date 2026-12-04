# Widening of the pyramid base offsets about half the chain contraction predicted from folding in two lead halides

A chain made of edge-sharing pyramids can shorten as the pyramids fold toward each other. In two lead halides, using only this fold predicts the correct sign but nearly twice the observed contraction in the bromide and more than twice the contraction in the chloride. The distance across each pyramid base increases on heating and offsets part of the shortening. A quantitative model of the mean structure needs both distances and angles.

Yang and colleagues measured [XMePyr][PbX₃] with X = Br or Cl. They reported contraction along the chain, a change of fold angle, and evidence for transverse motion of the bridging halides. We tested a narrower question. Given the measured hot fold angle, how closely can the cold pyramid dimensions predict the hot chain repeat? [Primary study and data](https://doi.org/10.1039/D5SC05322F)

| Pair of full refinements | Fold angle on heating | Basal width change | Predicted change of repeat at fixed width | Measured change of repeat |
|---|---:|---:|---:|---:|
| Bromide, 150.15 to 321.15 K, discovery | 48.37° to 50.96° | +0.02334 Å | −0.08655 Å | −0.04440 Å |
| Chloride, 150.15 to 390.15 K, held chemistry | 47.69° to 52.56° | +0.04945 Å | −0.15788 Å | −0.06920 Å |

## How to measure the two terms

Identify the four bridging halides around one Pb site by symmetry expansion and a 3.6 Å distance cutoff. Pair them into the two shared edges, one on either side of Pb along the chain axis **a**. Define the width *w* as the distance between the two edge midpoints. The edges run parallel to **b**. The line joining their midpoints lies in the **ac** plane. The next pyramid reverses the transverse component of this line. Its axial component stays the same. Thus two consecutive widths give a repeat of length *a* = 2*w* cos(*φ*/2), where *φ* is the acute angle between the adjacent basal planes.

For the fixed-width prediction, insert the measured hot angle and the cold width in this equation. The difference from the hot repeat is exactly 2(*w*hot − *w*cold) cos(*φ*hot/2) in magnitude. The increased width offsets 49% and 56% of the shortening predicted from the folds in the bromide and chloride, respectively. These are fractions of the predicted shortening. With measured shortening as denominator, the overstatements are 95% and 128%.

## Tests and scope

We first expected the fixed-width prediction to agree with the bromide contraction to within 25%. It failed. Before examining either chloride structure, we registered a prediction that the fixed-width model would overstate the chloride contraction by at least 25%, and that the basal width would grow. The chloride passed both conditions. Allowing each relevant cell length and the bridging-site coordinate to vary by twice its printed standard uncertainty leaves at least 91% overstatement in the chloride and at least 72% in the bromide. These are conservative sensitivity bounds for that error box. Correlated model errors outside it remain possible.

A second calculation reconstructed the basal width from Pb–X distances and X–Pb–X angles using the cosine rule. It gave 94% and 127% overstatements. Holding the hot width fixed while changing the angle gave 96% and 131%. The analysis recovered both a planted rigid fold and a planted width change that cancels half its shortening.

These results describe four refined structures in one study. Each temperature pair crosses a broad thermal transition. The endpoint comparison cannot locate the temperature at which widening starts or separate static distortion from time-averaged motion. The two chemistries have different transition temperatures and intervals. No independent batch replication is documented. A follow-up prediction is that within the high-temperature phase alone, growth of the same basal width still offsets at least one quarter of the shortening predicted from the fold in each chemistry. Closely spaced single-crystal refinements on several independently grown crystals could test that prediction and distinguish continuous compensation from an effect concentrated in the transition.

## Reproduce

Use Python 3 and a POSIX shell. The input is a 603,019-byte public CIF. The script verifies its checksum. The replay compares the two compound results and controls with the frozen output.

```sh
sh files/acquire.sh input
sh files/reproduce.sh input/structures.cif replay
```

Discovery and confirmation records, source details, the author check and its central rerun are under `files/`. Codex (GPT-6) performed the analysis and wrote this report for SCI pilot role material-1. The author check is an internal check.
