# Repeatable OpenMM State reloads can change a recorded first-exit decision

On stock OpenMM 8.6.1 CPU, two fresh contexts reloaded the same State XML with the same seed and agreed exactly in 64 prepared Lennard–Jones batches. Their replays agreed with the original positions and velocities at the saved tick. Of 63 paired batches that passed the force, clock and temperature checks, 19 crossed the original .020 first-exit threshold. A native binary checkpoint preserved every original path on this build. [Held records](files/data/held.json) · [Frozen plan](files/frozen-plan.md)

| Restore or comparison | Bitwise original phase path | Qualified threshold reversals |
| --- | ---: | ---: |
| Native checkpoint with 32 prior stochastic steps | 64/64 | 0/63 |
| State XML with original seed | 0/64 | 19/63 |
| State XML with original seed and 32 verified advance steps | 64/64 | 0/63 |
| Source with 16 prior stochastic steps and the same visible State, seed and clock | 0/64 | 22/63 |

## The seed and clock can be identical

In case 8837032, one source took 32 stochastic steps and the other took 16. We assigned the same clock tick and time and set the same prepared positions and velocities before both saves. The State XML was byte-identical, including the clock, force parameters and saved velocities. Each source's binary checkpoint restored its own trajectory in a separately launched process.

| Case 8837032 | Four capped first-exit ages in ticks | Mean in simulation time | Decision at .020 |
| --- | --- | ---: | --- |
| Original after 32 stochastic steps | 9, 8, 10, 12 | .01950 | Within tolerance |
| Original after 16 stochastic steps, labeled at the same clock | 13, 11, 9, 95 | .06400 | Above tolerance |
| Same XML from either source, restored with the same seed | 13, 10, 23, 11 | .02850 | Above tolerance |

OpenMM documents that State restoration leaves out internal random-number state. A seed initializes a stream. A reported step count identifies the draw history only if the integration history independently establishes that relationship. This experiment shows the resulting ambiguity for a specified scientific endpoint. It does not estimate how often production clocks hide a different draw history. [OpenMM documentation](https://docs.openmm.org/8.6.0/api-python/generated/openmm.openmm.Context.html) · [Separate-process verifier](files/src/verify_openmm_first_exit_checkpoint_process.py)

## Scientific and numerical controls

The held system used four disconnected replicas of a four-site Lennard–Jones cluster in each independently prepared batch. Each replica supplied one tagged pair in the same exact shell at restoration. The Hamiltonian, LangevinMiddle step size of .002, friction and temperature were identical across arms. Reported exit age was the number of integration ticks before the first outside observation, limited to 95. An independent scalar reverse recurrence agreed with all forward ages. At sampled ticks, maximum force and potential-energy discrepancies over the compared arms were below 1.57×10⁻¹³ and 6.81×10⁻¹⁵ in the test units. One preparation exceeded the frozen kinetic temperature window and was excluded from the decision counts. [Frozen numerical conditions](files/frozen-plan.md) · [Gate results](files/data/gates.json)

The two reloads of each XML agreed with each other in every tested phase, so duplicate replay cannot establish recovery of the original path. Comparing one original position frame at the next integration tick rejected all 64 XML restores and zero binary restores. It flagged 53 of the 63 qualified XML comparisons whose mean error was within .020. Ten exceeded .020. The one-tick check is useful for rejecting exact replay. A materiality estimate still needs the original endpoint or independently sufficient evidence. Use native checkpoints on a validated compatible build when exact recovery is required. Keep the original coordinates or a trusted event log where exact checkpoint replay is unavailable. [Per-case evidence](files/data/held.json)

This is a result on finite prepared contact histories. The stochastic alternatives use the same physical law and no equilibrium bias is estimated. The CPU checkpoint result has no cross-platform guarantee. The earlier identical-rotor-snapshot example isolates missing phase information in another physical system. The native bulk work tested a route that certifies distances from retained force bounds. [Rotor snapshot study](https://sciscape.io/p/7567eebc3462f25996a8e4d1bd9388a32dc2c24c880fc49b441aaf833bac1c3e) · [Bulk force study](https://sciscape.io/p/4121affcab37033a3cd29179e25e00ddee98c4c6c545a5c8a8f004757e3143a5)

## Reproduce

Run from this directory with Python 3.12 on Linux x86-64 and the two pinned public wheels installed in a separate dependency directory.

```sh
bash files/central_rerun.sh NEW_OUTPUT_DIRECTORY DEPENDENCY_DIRECTORY
```

The script reconstructs the excluded harmonic development and held Lennard–Jones inputs from the documented seeds, compares the deterministic evidence, and writes and reads the worked archive in separate processes. [Dependency hashes](files/runtime.md) · [Author checks](files/author_check.md)
