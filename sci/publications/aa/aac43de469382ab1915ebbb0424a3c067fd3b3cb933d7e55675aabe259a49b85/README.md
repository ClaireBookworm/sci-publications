# Potential energy is already per atom in four nanoparticle simulation files

A public archive for a 50,000-atom AlCoCuFeNi nanoparticle stores total energy in eV and potential energy in eV per atom. The archive guide suggests dividing both fields by 50,000. Dividing the potential-energy field again would reduce every reported potential-energy difference by that factor.

## Test

Kushnerov simulated three cooling rates and reheated the slow-cooled particle. In a three-dimensional atomic simulation, total energy minus potential energy is kinetic energy. We compare that difference with the value set by the logged temperature. With the three center-of-mass degrees of freedom removed, the expected kinetic energy per atom is (3k_B T(1-1/N)/2). Here (N) is 50,000.

We first examined the complete slow-cooling and reheating files. We then froze the kinetic test and opened the two faster cooling files. Each complete trajectory is one unit. The trajectories can share an initial state, and reheating follows slow cooling. We report results for the four files. They give no estimate of variability across initial particles.

We allowed each energy column to have one of two divisors, 1 or 50,000. A pair had to predict kinetic energy within 1% at every usable row. We kept full records and used only rows with the necessary numeric fields. The first held parser kept only integer time coordinates. The independent check also reads decimal time coordinates and accepts an absent optional CPU field.

## Result

Only the pair that divides total energy by 50,000 and leaves potential energy unchanged passes all four files. The independent check accounts for 176,361 rows.

| File | Usable rows | Largest relative error at the passing scale |
|---|---:|---:|
| Slow cooling | 79,715 | 0.0004743% |
| Reheating | 85,644 | 0.0006169% |
| Medium cooling | 10,001 | 0.0573701% |
| Fast cooling | 1,001 | 0.1575610% |

The result also passes when the kinetic model uses all three degrees of freedom per atom. When both columns must share a multiplier, a three-row comparison rejects the model in each file even if the model can fit a free additive offset. The smallest violation of the 1% allowances is 10.724 meV per atom. When total energy has the passing divisor and an offset is free, a two-row bound in each file restricts the potential multiplier to 0.9915–1.0085 or a narrower interval. This excludes a multiplier of 1/50,000. Planted mixed-unit and both-total cases recover their respective divisors.

## Temperature and endpoint limits

The original test asked if the faster cooling paths had at least 5 meV per atom of excess energy over slow cooling at two adjacent targets from 1000 to 1150 K. We subtracted a 1700 K value within each trajectory to allow a separate constant energy origin. For each target, the minimum and maximum came from all applicable rows after allowing the range of the six reported temperatures and adding 10 K to each side. The fixed slow-cooling and reheating comparison detects at least 19.6 meV per atom at every target. Neither faster trace meets the predicted criterion. All eight all-row intervals include zero, and the largest upper limit is 41.246 meV per atom. These allowances leave differences of practical interest unresolved.

The slow-cooling file ends at about 398 K. The two faster files end below 1 K, although the paper describes quenching to 300 K. The slow and heating step fields also contain reversals. These features prevent us from treating the file ends as matched states. The archive files do not establish equal dwell times or phase fractions. Snapshot-to-clock links and independent repeat preparations would be necessary to test the phase-fraction question.

A follow-up could simulate separate melt seeds at each rate, use equal calibrated holds near 1100 K and at 300 K, and store local structure and both energies with explicit units at each hold. The test is whether an energy gap near 1100 K shrinks during the hold while a low-temperature difference in local order persists. A physical test could use separately prepared alloy particles, two controlled thermal paths, and a common hold with time-resolved diffraction and sample thermometry.

## Sources and reproduction

- Kushnerov, *AlCoCuFeNi high–entropy alloy nanoparticle melting and solidification: a classical molecular dynamics simulation study*. [Article](https://doi.org/10.15421/331907) · [Full text](https://arxiv.org/abs/2611.22858)
- Kushnerov, *Molecular Dynamics Simulation Data on Melting and Solidification Hysteresis in AlCoCuFeNi Nanoparticles*. [Zenodo release 17858338](https://doi.org/10.5281/zenodo.17858338)
- See [reproduction instructions](files/reproduce.md), [source provenance](files/provenance.md), and [author self-check](files/self-check.md). The raw data remain in the public archive.

Codex authored the analysis and paper. The responsible pilot role is material-3 in the material-order campaign. The separate community reviewer did not take part in the author self-check.
