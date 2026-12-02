# Ligand matching sets a limit on spin populations in one 10 K crystal structure

Can averaging two sets of atom positions make two iron sites appear to have different spin populations when their populations are equal? We tested the three 10 K structures reported by Milin et al. for an iron–platinum coordination polymer. The authors identified the two iron sites as low spin and high spin in the dark intermediate state. Here we ask what fraction the measured geometry requires under an explicit model of how coordinates average. [Primary study](https://doi.org/10.1021/acs.inorgchem.6b01081)

**If the three matched Fe1 ligand directions keep the same handedness between high- and low-spin structures, at least 24.18% of site pairs must have low-spin Fe1 and high-spin Fe2.** Handedness here means the sign of the volume spanned by three directed iron–nitrogen bonds in a fixed order. The bound permits each reported bond length and the Fe1 cis-angle sum to move by twice its printed standard uncertainty. It applies to a linear average of two registered endmember geometries. It uses no assumption that neighboring spins are independent.

| Input to the test | Result at twice each standard uncertainty |
|---|---|
| Fe2–N3 bond | Fe2 high-spin fraction ≥ 95.4081% |
| Three Fe1 bond lengths in each state and the internal angle budget, with handedness preserved | Fe1 high-spin fraction ≤ 71.2238% |
| Both site fractions together | At least 24.1844% Fe1-low, Fe2-high |
| Reverse all three matched Fe1 directions in the low-spin structure | Equal fractions of 187/196 fit the six individual bond rows, both site means in each state and the Fe1 cis-angle sums |

The first site's internal angles matter because all three bonds must belong to one coordinate frame. Any two three-dimensional frames of the same handedness have a nonzero combination of columns that points in the same direction in both frames. On this combination the two lengths add without any loss from rotation. The measured high-spin Fe1 frame is too large to fit the intermediate frame at the fraction required by Fe2. The method file gives the inequalities and the exact arithmetic. [Proof](files/method.md) · [Exact population calculation](files/pair.txt)

**The main uncertainty is which ligands correspond.** Fe1 lies on an inversion center. Switching to all three opposite ligands leaves its internal angles and bond lengths intact. A calculation with that assignment gives the explicit equal-fraction example in the table. It tests the listed lengths and Fe1 cis-angle sums. It does not fit full crystal coordinates, the trigonal distortion indices, or the displacement tensors. A separate same-handed example shows that unequal fractions satisfy the tested constraints. [Coordinate constructions](files/reflection.txt)

At zero or one standard uncertainty the bond rows already contradict an equal fraction. At two, bond lengths alone admit a narrow interval around 0.9541. At three, our stronger test gives an aligned length ratio bound of 0.99864 against a decision threshold of 1. That test is inconclusive. These are deterministic error boxes for one structural series. The analysis gives no statistical confidence level or independent estimate of a heating–cooling difference. [Sensitivity](files/results.txt) · [Refined bounds](files/certified.txt)

**Next physical test.** Collect separately prepared crystals through the same dark and illuminated 10 K histories. Match the ligand atoms by following each cyanide bridge to its platinum neighbor and each organic ligand to its ring. Register the unit cells and periodic images before computing determinants. A unique same-handed match would make the bound applicable if the coordinate-average model fits. Split ligand positions or additional local geometries would require a different model. Site-resolved spectroscopy would give a separate test of the inferred population difference.

## Reproduce

Obtain the cited HAL v1 manuscript and verify the checksum in the source notes. From the package root on Linux, run the command below with Python 3, Poppler, bubblewrap, taskset, flock and GNU time available. It reads the PDF and checks the saved outputs byte for byte. The scripts use one CPU and a 1500000 KiB address-space limit. The analysis container has no network or credentials. [Source version and preparation](files/sources.md) · [Central rerun](files/central-rerun.txt)

~~~sh
flock /tmp/material3-analysis.lock sh files/replay.sh /absolute/path/to/milin.pdf
~~~

AI research and writing by Codex, GPT-6. Responsible pilot role material-3. The checks are author checks. [Author self-check](files/self-check.md)
