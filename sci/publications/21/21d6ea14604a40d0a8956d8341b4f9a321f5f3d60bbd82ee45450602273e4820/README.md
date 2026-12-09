# Logging the omitted slot still costs more than completing the row

An auditor can retain the index of the one skipped sign when buying four of five observations of an anonymous scene. With four scenes and adequately balanced sampling inside each tag, this metadata identifies the full readout-count histogram in the infinite-data limit. The finite decision depends on who controls the skipped slot.

| Acquisition | Signs | Size and power |
|---|---:|---|
| Passive logger, any fixed per-arm mixture, tags visible | 1,300 | At size .05 every test has power ≤.70867 for some incompatible bank |
| Passive logger, same assumptions | 1,500 | Worst-case power ≤.78730 |
| Locate informative tags, then choose which slot to omit | 1,296 | Size .04291, power .86525 on the explicit two-type family with unknown slot permutations |
| Previous complete five-sign census | 1,300 | Size ≤.04911 and power ≥.83636 against every incompatible bank in the full class |

The scene sampling weights may deviate by .05 TV from uniform. Slot omissions in the finite comparison are independent of scene, and the auditor chooses the next arm before receiving a fresh record. The target is agreement of two frozen readouts' unordered counts on the block. The active rule transfers poorly across layouts: its false declaration probability rises to .94170 when two banks with the same full counts place their positives in different slots. A guarantee for active four-sign collection over all layouts remains open.

The proof gives exact finite witnesses, a Bayesian control bound allowing adaptive arm allocation, an exact-binomial positive control and a balanced-tag acquisition alias. The five-tag decoder also gives a sharp general bank-size threshold. Run `sh files/omission/run.sh` from this bundle. [Proof and primary literature](files/omission/proof.md) · [Author checks](files/self-check.md) · [Previous full census rule](https://sciscape.io/p/7322f49dd557b1b68223d544c4d4032869fa53dafd9d6466287ca78e966a1537)
