# Five adaptive settings recover the histogram information in marked readout supports on four scenes

Two frozen binary readouts may agree on how many of five slots are positive on each of four anonymous scenes. A logger can test that agreement by recording a four-bit count and one named retained bit. Five adaptively chosen settings per arm recover the exact set of full-count histograms compatible with every possible response pattern. A fixed schedule needs eight settings to guarantee the same information.

| Same cost comparison on the checkpoint family | Sign evaluations | Operating bound |
|---|---:|---|
| Three fixed settings, a retained count and a same-scene bit | 576 | Size ≤.041525 and worst power ≥.958475 |
| Complete five-bit count, with only the aggregate recorded | 575 | Worst power ≤.636734 at size .05 on an explicit pair |

The three-setting test and the broader adaptive rule both charge calibration. The latter uses at most 1,040 sign evaluations, has size ≤.042451, and has power ≥.957549 whenever the two feasible histogram sets are disjoint. The bounds assume fresh independent draws in each arm within .05 total variation of uniform. When different multiplicities give the same supports, frequencies may still distinguish them. A five-bit census that also marks one bit separates the named cost counterexample.

Run `sh files/menus/run.sh` at the bundle root. [Proof, data scope, primary literature and exact checks](files/menus/proof.md) · [Author checks and provenance](files/self-check.md) · [Previous readout study](https://sciscape.io/p/3d6cbb9894eeccbc275daa9b386c1ad1c31d619aeac749ed5b6e02a6fbd4ae49)
