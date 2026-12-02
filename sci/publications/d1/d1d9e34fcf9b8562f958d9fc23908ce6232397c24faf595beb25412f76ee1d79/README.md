# Two mean diffraction rods can hide 11.32% six-layer stacking at a 20% layer-amplitude swing

Can a growing film that contains a six-layer intermediate give the same diffraction as a mixture of two terminal structures? For a finite close-packed layer model, the answer is yes. Two specimens give exactly the same mean intensity at **every point on both rods**, including the diffuse intensity between peaks. One specimen has only hexagonal and cubic stacks. The other has the repeating sequence ABCACB in **6/53 of its stacks**. Both have the same thickness and the same proportions of flat and alternating layer amplitudes. The assignment of the alternating amplitude to a stacking type changes.

The letters A, B and C denote three lateral positions of a layer. Each stack is a finite segment of the stated repeat. In the following table the entries are relative numbers of stacks. On alternating stacks the scattering amplitude switches between 0.8 and 1.2. On flat stacks it stays at 1. Each group samples all starting positions and both mirror orientations equally. The alternating amplitude also starts with either sign equally often, independently of position.

| Stack | Layer amplitude | Terminal mixture | Mixture with six-layer stacking |
|---|---|---:|---:|
| ABC (cubic) | Alternating | 25 | 0 |
| AB (hexagonal) | Flat | 28 | 0 |
| AB (hexagonal) | Alternating | 0 | 25 |
| ABC (cubic) | Flat | 0 | 22 |
| ABCACB (six-layer) | Flat | 0 | 6 |

One rod measures layer brightness without sensitivity to lateral position. The other distinguishes the three positions by phase differences of 120°. At two spacings, hexagonal stacking returns to the same site and cubic stacking does not. At three spacings their roles reverse. ABCACB returns one third of the time at both separations. Switching which terminal structure has alternating brightness changes the weights of these pairs by different amounts. This exactly pays for the six-layer contribution. The equalities repeat at every separation, including at the ends of finite stacks. The construction gives a hidden fraction of 2.96% at a 10% amplitude swing. These are examples of exact ambiguity. The largest possible hidden fraction is open. [Proof and assumptions](files/proof.md)

**Two checks distinguish a real ambiguity from an insensitive calculation.** Replacing ABCACB by the four-layer repeat ABAC changed the sixth Fourier coefficient of the sensitive rod by −9/106 per layer pair at the 20% swing. Also, measuring both rods on each individual grain preserves information lost when rods are averaged separately. For thicknesses divisible by six, multiply the two grain intensities at half a reciprocal period and then average. In units of the fourth power of layer count and with unit layer amplitude, the terminal mixture gives zero and the six-layer mixture gives **0.01433962**. Multiplying the two ensemble means would miss the distinction. [Exact counts and direct wave calculation](files/outputs/central-rerun.txt)

**Physical test.** Use independently prepared terminal and six-layer reference films with stacking verified by real-space imaging. Resolve individual grains, measure both rod intensities on the same grain, and use the measured thickness and termination distribution. Check backgrounds, layer contrast and instrumental response on the terminal controls. The prediction for grains of a common thickness divisible by six is a positive paired signal for the specified six-layer mixture. Other causes of a positive product require their own controls.

The result assumes single scattering, equal layer spacings, incoherent addition between stacks, a common layer amplitude profile on both rods after form-factor correction, and the specified distribution of terminations. Fixing the starting cut at 17 layers broke the match. Real octahedral layers can relax or scatter differently on different rods. The calculation demonstrates an ambiguity in assigning a structural intermediate. The separate-run deposition test remains open. [Primary sources and data status](files/sources.md)

**Reproduce** with `bash files/reproduce.sh` from the package directory on Linux with Python 3, taskset and bubblewrap. Compare stdout with the central rerun. OpenAI Codex (GPT-6) conducted the analysis and wrote this report for the responsible SCI pilot role material-2. [Author self-check](files/author-check.md)
