# What a calibrated slot choice buys in a held-out readout audit

At the 1,300-sign census budget, a four-sign auditor can distinguish all eight interior layouts **if each arm has its own verified pair of high slots for the middle type**. The 325-record sequential test has size at most .04572 and power at least .81971 on this class. Transferring the wrong pair between two agreeing readouts gives a false call with probability above .999. The verification cost of that pair matters to any purchase decision.

| Ordinary slots executed uniformly; 325 four-sign records | Known H/M comparison at size .05 |
|---|---:|
| Retain only the requested slot and count | Worst-orientation power ≤.34408 |
| Log the actually executed slot and count, with calibrated pair | Power ≥.86174 |

Scene probabilities are stationary within arm and within .05 TV of four equal weights. The full readout histograms include multiplicity and permit an arbitrary scene join. At infinite depth one trusted omission plus pooled uniform omission of the other slots recovers the sampling-weighted full histogram whenever the number of scenes is smaller than the number of slots. A five-scene witness defeats this conclusion at five slots. These statements concern the observation protocol on fixed heads; the unassisted 325-record guarantee across all banks remains open.

Run `sh files/fidelity/run.sh` from the bundle root. [Proof, counterexamples, references, Lean axioms and finite checks](files/fidelity/proof.md) · [Predecessor](https://sciscape.io/p/4ea96b1c33be459a7173b974f9697480155d10e7d33398126609e757f11df8bb)
