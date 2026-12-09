# Recovering readout counts from stationary anonymous samples

An auditor sees four of five signs of a readout on one anonymous scene and knows which slot was omitted. If every omission samples the same scene distribution, these records identify the probability of every full count on any roster of at most nine scenes. Ten scenes can give identical omitted counts and disjoint full-count supports. No near-uniformity assumption is needed for this population result.

For the four-scene repeat audit, the inversion also determines exactly when two readouts could have equal unweighted count histograms. It permits different hidden scene weights in the two arms. A five-distinct-scene counterexample and a stationary-versus-drifting pair locate two different limits. [Proof and executable witnesses](files/interior/proof.md)

| Change in sampling or access | Consequence |
|---|---|
| Four scenes, arbitrary positive stationary weights | Recover weighted layer masses and test compatibility of unweighted multiplicities |
| One arm allowed to vary its scene sampling by omission | An incompatible readout can exactly mimic a stationary stable explanation at row TV 1/8 |
| Stationary weights at TV .09 from uniform, 325 four-sign records | Every size-.05 active policy has power ≤.77874 on some orientation of an explicit pair |
| Thirty full five-sign censuses per arm | More than .99 power on that pair, with size below .05 on the .09 class |

In a retrospective exact-population check on released COCO readouts with deliberately skewed scene sampling, the compatibility test certified 37 of 38 dog discrepancies and 61 of 61 calibrated cat discrepancies. The nominal finite-budget decision at TV .05 remains open. Run `sh files/interior/run.sh` from the bundle root. [Archive scope](files/interior/archive.md) · [Author checks](files/self-check.md)
