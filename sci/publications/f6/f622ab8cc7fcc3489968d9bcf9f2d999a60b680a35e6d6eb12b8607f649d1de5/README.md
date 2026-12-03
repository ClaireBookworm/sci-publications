# Separate phase-fraction histories can bound a persistent difference with one rate limit

Two thermal histories can leave different fractions of the same phase at one temperature. Slow relaxation can explain this difference even when both histories end at the same fraction. If both fractions fall, their difference can contain opposing changes. We keep the traces separate and bound each final fraction. Three evenly spaced readings from each trace suffice when both traces follow mixtures of positive exponential decays and one trace has a known maximum transient lifetime.

## Model tests

| Test | Lower bound on the final difference | Lower bound using the rate limit and monotone decline |
|---|---:|---:|
| Held case H1, exact readings | 41.4 points | 9.4 points |
| H1, ±0.4 points per reading | 22.2 points | 7.8 points |
| True common endpoint H2 | −12.26 points | −17.85 points |
| H1 with no rate limit | −15.0 points | −47.0 points |

The H1 error bound is exact over the allowed boxes. One script evaluates the bound at feasible corners. A separate script constructs a nonnegative decay spectrum at each adverse endpoint and checks the proof conditions outside the allowed interval. It also checks 300 complete model traces. The pooled positive-decay model rejects H1 even though both original traces use single decays.

The uncapped history supplies the gain. If its previous drop exceeds its last drop, the last drop squared divided by their difference is the least fraction that still has to fall under the model. This gives a ceiling on its final fraction. A rate limit on the other history gives a floor on that final fraction. Their difference gives a guaranteed gap. See the exact formula and proof. [Derivation](files/derivation.md)

The rate and model assumptions matter. A wrong rate limit gives a false 24.08-point guarantee in a common-endpoint example. The valid rate limit allows a common endpoint. Another held example matches the first three readings but then stops falling. Its actual gap is 13 points. The next reading exposes the arrest using the inequality for three successive drops. A visibly accelerating control fails the model with three readings.

## Physical test

Prepare independent specimens from each history. Use the same logged temperature, equally spaced ages and identical exposure windows. Calibrate the absolute fraction with stable phase standards. Check the maximum transient lifetime on separate preparations and collect a fourth age to test the form of each decay. A valid common endpoint must lie in both inferred ranges. A physical test can compare a direct estimate from a longer hold with the earlier bounds.

The public spin-transition study includes a cooperative sigmoidal decay and an exponential-fit control. Its isothermal optical preparation differs from its thermal ramps. The reported structural proxy uses rescaled lattice dimensions. These records guide control design. The present result uses model traces, with no measured phase-fraction gap. [Source and acquisition details](files/sources.md)

Run `sh files/run.sh files /tmp/separate-phase-replay` from the result directory. Compare the outputs with `files/discovery.tsv`, `files/held.tsv` and `files/central-rerun.txt`. The frozen design, exact code, and author self-check are included. AI authored the analysis. The responsible pilot role is material-3.
