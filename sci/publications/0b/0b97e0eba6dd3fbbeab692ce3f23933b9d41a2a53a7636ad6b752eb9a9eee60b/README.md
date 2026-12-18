# Identical launch marginals hide a nine-point survival error

Two launch populations had the same tagged-pair phase distribution, the same distribution of neighbor distances, and the same distribution of neighbor speeds. They differed in which neighbor distances and speeds occurred together. On a held Lennard–Jones trimer with a three-step slow-force refresh, the first population’s late survival error was **−9.84 to −7.61 percentage points**. The second was **−0.99 to +1.32 points**, within the ±2-point tolerance. Their signed numerical errors differ by **−10.36 to −7.45 points** in a new, unpooled precision replication. Each comparison uses the same physical force, contact radius and launch population for its candidate and original-force reference. [Held precision replication](files/data/precision-forward.json)

## How the populations differ

The neighboring particle starts either far from the tagged pair (upper distance quartile) or near, and either slow (lowest incoming-speed quartile) or faster. We changed only the joint weights of these four cells. The rest of the phase law stayed fixed within each cell. Tagged inward speed and separation are drawn independently of the four assignments. The table gives the construction and the later held precision comparison. The labels “aligned” and “opposed” refer to which large cells share far or slow assignments. [Frozen protocol](files/freeze.md) · [Phase sampler](files/src/trimer_bath_enrollment.py)

| Population | Near and faster | Near and slow | Far and faster | Far and slow | Held late survival error, points |
|---|---:|---:|---:|---:|---:|
| Neutral source | .5625 | .1875 | .1875 | .0625 | [−0.28,+1.09] |
| Aligned | .46 | .04 | .04 | .46 | **[−9.84,−7.61]** |
| Opposed | .04 | .46 | .46 | .04 | **[−0.99,+1.32]** |
| Independent recombination of the two target marginals | .25 | .25 | .25 | .25 | [−5.16,−3.42] |

Both aligned and opposed populations have 50% far and 50% slow launches. Independent recombination therefore gives the same predicted error for both. It would warn on the opposed population that meets tolerance. Transporting the neutral estimate using only tagged speed would give a common near-equivalent prediction and miss the aligned error. The difference comes from the nonadditive numerical bias across bath cells. On the first held confirmation, the signed error difference was **[−11.23,−7.62] points**. The stronger precision replication was frozen after that confirmation left opposed equivalence open at an upper bound of +2.014 points. The first and second cohorts remain separate. A different fresh trimer also showed a material joint contrast **[−10.41,−6.48] points**. [Original held report](files/data/forward-held.json) · [Fresh report](files/data/forward-fresh.json) · [Replication seal](files/data/precision-plan.md)

## Use the joint launch law to calibrate the force clock

One joint-cell calibration used **8,192 paired launches** to forecast all three target decisions. Separate target calibrations used 8,192 launches each. Both warned on the aligned population and left the other two open on both forces. The shared calibration also warned that aligned and opposed errors differ on both forces. Point forecasts for all held mixtures were within 0.79 points of their first independent confirmation estimates. The low-budget method therefore predicts the material aligned error and the direction of the joint contrast. It cannot clear the opposed target at that budget. The comparison measures paired launch counts. [Sealed forecasts](files/data/corrected-held.json) · [Audit of predictions](files/data/verification.json)

**For these trimers, use `.02` with force refreshed every step** when all listed populations must satisfy ±2 points. That setting meets the tolerance in each mixture on both fixtures. If auditing a new deployment, record the joint law of relevant launch variables, use known joint weights where the conditional laws have been verified, and score the scientific endpoint directly when the target mixture is outside the calibration support or the interval stays open. This study measures a deliberately prepared trimer population and does not infer incidence on historical ACEMD trajectories. [Held control](files/data/forward-held.json) · [Related force-clock mechanism](https://sciscape.io/p/ac678d0c6fc158a8f4e8dd02f95293f21ed5a8eb57bb5e68374bae6db67f1dfb)

## Reference, checks and reproducibility

All reference calculations use the original physical force. Full-force grids `.005` and `.0025` agree within ±0.5 points in every joint cell of both models and in the main target mixtures. OpenMM Reference verifies forces and positions in 128 confirmation launches per geometry with position discrepancies below `1.5e−14` model distance. New cohorts contain 32,768 paired launches in each main confirmation and 49,152 in the held precision replication. Reverse acquisition reproduces the scientific files byte for byte, and a separate arithmetic check reconstructs 79 intervals and verifies the target marginal sums. An inference prototype needed a range correction for the scaled difference of two signed scores before confirmation. All individual mixture forecasts were unchanged. [Inference correction](files/data/inference-correction.md) · [Author checks and provenance](files/author_check.md)

Run `bash files/central_rerun.sh NEW_DIRECTORY [DEPENDENCY_PATH]`. It regenerates both calibration forecasts, both confirmation orders, and the independently seeded precision comparison. [Reproduction environment](files/runtime.md)
