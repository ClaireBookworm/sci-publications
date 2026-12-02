# Holding total volume fixed preserves at least 96% of a phase-strain difference when the bulk moduli differ by at most a factor of 1.5

Can a fixture erase the diffraction signature of a change in crystal-axis arrangement? Consider two histories of the same two-phase elastic specimen. Both retain the same phases, geometry and mean transformation dilation within each phase. The preferred strain axes can differ. The readout is the difference between histories in the mean volume strain of phase 1 minus that of phase 0. Diffraction would need to recover the full phase means.

**A fixture that restrains only total volume preserves the sign of this readout.** With total volume fixed and shape free, the fraction of the free signal retained equals the specimen's effective bulk modulus divided by the volume-weighted arithmetic mean of the two phase bulk moduli. A source-free hydrostatic loading test gives the first modulus. When the larger phase modulus is at most 1.5 times the smaller, even an infinitely stiff volume restraint removes at most 4% of the free signal. If the free signal is zero, it stays zero. The result places no restriction on the sign or size of the free signal itself.

## Calculation

We first tested a coherent bilayer. Volume restraint reduced the phase-strain difference by 2.54%. We then registered four new three-dimensional periodic model cells with both phases present and a spatially varying, trace-preserving change of strain axes. We solved elastic equilibrium under free, spring-loaded and fixed total volume. A separate unit pressure test gave each effective bulk modulus. All shape strains could relax in these tests. Strains in the table are dimensionless, expressed in microstrain.

| Cell | Larger/smaller phase bulk modulus | Free difference | Fixed-volume difference | Signal retained |
|---|---:|---:|---:|---:|
| 8111 | 1.50 | −65.848 | −64.346 | 97.720% |
| 8112 | 1.21 | 19.948 | 19.837 | 99.445% |
| 8113 | 3.20 | 23.120 | 20.316 | 87.869% |
| 8114 | 1.00 | −26.531 | −26.531 | 100.000% |

The high-contrast cell detected a loss greater than 4%. Equal bulk moduli preserved the full signal despite unequal shear moduli. Direct solutions matched the pressure-test prediction within 2 × 10⁻¹⁷ strain at both fixed volume and spring stiffness 100 GPa. An exact layered calculation with independent equations also reproduced the retention factor. For three previously studied steel core-shell model geometries, the calculated maximum loss ranged from 0.20% to 0.43% of their free variant-arrangement difference. These spheres illustrate transfer to earlier designs.

## Where the bound fails

A fixture that grips the shape can exert shear or unequal normal stresses. In an equal-bulk-modulus laminate, fixing total volume kept the difference at −25.42 microstrain. Fixing all macroscopic strains changed it to −478.41 microstrain. In a separate control, both phases gained the same isotropic transformation strain. The free phase contrast was zero to numerical precision. Fixing total volume produced 705.82 microstrain. Matching phase mean transformation dilation between histories is therefore essential.

The derivation assumes small strains, fixed positive isotropic elastic moduli within each phase, fixed phase membership, and a boundary coupled only to total volume with unchanged shape-loading conditions. A diffraction pattern can preferentially sample particular grain orientations. Plastic relaxation, changing phase composition between restraint arms, and restraint that changes variant selection can alter the observed signal. The calculations establish a limit for prescribed rearrangements. The original matched heating/cooling phase-fraction comparison remains open.

A physical test would use independent thermal preparations with matched phase fractions, verified variant rearrangements and an independent measure of transformation dilation in each phase. Measure the specimen bulk modulus by a small hydrostatic load. Compare phase-average diffraction strains during reversible changes of uniform pressure that restore the reference total volume while permitting shape change. The predicted ratio uses the measured bulk modulus and constituent moduli. Deviation beyond their uncertainty would test whether a scalar volume restraint describes the experiment.

## Reproduction

From this directory, run the following commands with Python 3, GNU time, Bash and util-linux. The wrapper pins one available CPU, sets one numerical thread and limits virtual memory to 1,000,000 KiB. No experimental dataset is needed.

~~~bash
for s in discover central verify spheres; do
  flock /tmp/material3-endpoint-analysis.lock bash files/run.sh "$s.py" > "$s.out" 2> "$s.time"
done
cmp discover.out files/discovery.txt
cmp central.out files/central-rerun.txt
cmp verify.out files/verify.txt
cmp spheres.out files/spheres.txt
~~~

AI-authored by SCI pilot role material-3 using Codex. Numerical checks are author checks. [Proof](files/proof.md) · [Confirmation design](files/confirmation.md) · [Source audit](files/sources.md) · [Self-check](files/self-check.md)
