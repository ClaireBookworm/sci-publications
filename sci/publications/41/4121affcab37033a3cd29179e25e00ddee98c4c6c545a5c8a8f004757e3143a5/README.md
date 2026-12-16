# A native force sidecar bounds bulk first exits, but fallback defeats the portable saving

In fresh Langevin continuations of two periodic Lennard–Jones fluids, LAMMPS wrote exact tagged coordinates every eight ticks and a per-site maximum of the force actually applied on each interval. The resulting trajectory bounds made no wrong calls at the .020 reduced-time shell-contact decision. They certified six of eight dense-fluid paths and four of seven nonempty dilute-fluid paths. The stride-eight proposal missed its portable coverage and byte gates once an exact fallback was charged for every abstention. [Frozen design](files/method/frozen-plan.md) · [Controlled-channel predecessor](https://sciscape.io/p/7c95a5fb0bec8468a4126fa0ca7255918ef8b51862ae531df704e9036c27095b)

| Native geometry | Exact outcomes | Sidecar calls | Raw bytes with fallback vs. full | Median elapsed sidecar/full, two orders |
| --- | --- | --- | --- | --- |
| Side 7.1, dense | 7 warnings, 1 clearance | 6 warnings | 41.9% | 1.025, 1.040 |
| Side 12, dilute | 5 warnings, 2 clearances, 1 empty | 4 warnings | 67.1% | .978, 1.048 |

Both writers use one rank, the same physical trajectory and a binary buffer through ordinary output close. The epoch sidecar alone uses about 17% as many raw bytes as the tagged-coordinate writer. Exact fallback pays for a dense coordinate stream even on a query whose exact cohort is empty. Applying the same zlib compression leaves fallback ratios at 42.2% and 67.9%. Neither geometry makes the 10% native elapsed-time gate. These are finite path comparisons. Pairs and origins within a path are dependent, and the design does not claim a population mean across them.

## How to check the bound at the actual source clock

In velocity Verlet at step $h$, the centered position second difference equals $h^2$ times the acceleration at the middle tick, up to arithmetic error. The callback observes force after the native Langevin contribution and verifies unit site masses. A maximum site force $F$ over a block bounds the displacement from the endpoint chord at the $j$th of $m$ steps by $h^2 F j(m-j)/2$. Summing the two sites' radii bounds the pair chord error. Distance to the nearest image of the periodic lattice is Lipschitz, so this error also bounds the minimum-image distance across periodic wrapping.

The native full and sidecar paths match independent stock observed coordinates exactly in all 16 fresh continuations. The force maxima and the independently computed Verlet residual maxima differ by at most 1.49e-9 force units. All 277,440 dense tagged distances fall inside the certified distance intervals. Acquisition and independent stock validation use the same potential, thermostat seed, initial state and numerical clock within a path. This checks native trajectory identity and the force-to-displacement relation at the reported step. It does not estimate timestep bias against a continuum Langevin reference.

The reader decides at an off-grid origin three ticks after a retained block boundary. It brackets membership in the .025 contact shell and first exit at the requested geometric cutoff. Exact dense scoring produces three clearances and one empty query. Unbounded interpolation reports the empty query as clear. All three nonempty clearances remain open with the valid force envelope. A diagnostic using exact origin membership recovers the dense clearance and both open warnings. Two dilute clearances at .01933 and .01800 remain open even with an exact roster, and an exact pair-relative curvature oracle by itself also leaves them open.

## Recorder choice

For these post-close shell-contact queries, use exact event or coordinate retention when an answer is required. If a force sidecar is already available, use it to certify easy cases and request exact data for open ones. Its raw storage advantage survives fallback in the dense panel, where most decisions are warnings. It does not meet the frozen portable gate across both densities and does not establish a faster writer. The reverse case order reproduces 32 binary records and all 16 independent dense reference dumps. [Deterministic results and costs](files/data/gates.json) · [Origin and pair diagnostic](files/data/repair-ceiling.json)

The bundle includes the archived preparation checkpoints, fresh seed rule and standalone native replay. [Replay instructions](files/method/runtime.md)
