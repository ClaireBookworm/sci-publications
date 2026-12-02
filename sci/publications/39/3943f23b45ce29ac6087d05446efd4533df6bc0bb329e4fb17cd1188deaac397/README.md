# Spin duration reverses which depth-sensitive diffraction trace rises faster in two layered perovskite coating records

Yan et al. reported that after an 8 s spin stop, the perovskite reflection first appeared about 2 s earlier in the bulk-sensitive measurement than at the surface. Would one time shift align both traces throughout the rise? We predicted that the bulk lead would shrink by at least 1 s. It grew by 1.61 s. In the conventional 30 s spin record, the surface led and its lead also grew. In each coating record, the signal that reached 20% first also took less time to go from 20% to 80%. [Primary study, Fig. 4e,f](https://doi.org/10.1038/s41467-021-26753-3)

| Spin duration | Bulk lead at 20% | At 50% | At 80% | Surface 20–80% duration | Bulk 20–80% duration |
|---|---:|---:|---:|---:|---:|
| 8 s | +2.19 s | +2.41 s | +3.80 s | 4.99 s | 3.38 s |
| 30 s | −0.68 s | −1.38 s | −2.24 s | 2.57 s | 4.14 s |

Bulk lead is the surface crossing time minus the bulk crossing time. The 8 s and 30 s protocols give opposite depth order for the rise durations. Any fixed clock offset between the two measurements cancels in this duration comparison. For the 8 s record, a single offset fitted to the 20% and 80% crossings must miss at least one by 0.81 s using the interpolated times. This bound is half the difference between the two measured leads.

## Measurement

The nominal composition was PEA₂MA₃Pb₄I₁₃. The study used grazing-incidence wide-angle X-ray scattering to follow the product reflection near 10 nm⁻¹. The 0.1° trace samples the surface and the 0.4° trace probes farther into the film. We recovered the plotted markers at 0.5 s spacing from page 6 of the versioned PDF. We used the complete 8–60 s labeled interval in each of four traces. The conventional pair served for discovery. We froze the comparison before extracting the 8 s pair. The authors' descriptions of onset in both conditions were already public.

For each trace, we set zero at the median intensity from 8 to 10 s and one at the median from 55 to 59 s. We interpolated the first upward crossing of each specified fraction. These fractions describe the displayed intensity rise. Reflection strength can also change as grains reorient or as the scattering volume changes.

## Checks and limits

Allowing each crossing anywhere between its adjacent readings gives a 0.5 to 2.5 s increase in the bulk lead after the 8 s spin stop. For the 30 s spin, the same calculation gives a 0.5 to 2.5 s increase in the surface lead. These intervals describe sampling resolution under a bracketed crossing. They omit between-film variation, unknown exposure timing and possible unresolved recrossings.

Across 54 combinations of reference windows, crossing fractions and persistence rules per condition, every interpolated change had the same sign as its primary comparison. Magnitudes ranged from 1.33 to 2.86 s after the 8 s stop and from 1.43 to 5.75 s with the 30 s spin. The most adverse combinations of sampling brackets included zero in both cases. Using the paper's printed normalized intensity scale also preserved the direction. Synthetic ramps with a pure delay gave zero change in lead. Doubling the rise duration of one ramp gave the expected 3 s change with the correct sign in both directions.

The evidence comprises one published pair of angle traces per coating history. The angles have overlapping sampling depths. Film identifiers, replicate traces, raw counts and synchronized exposure records are unavailable here. The result constrains a pure delay model for the plotted reflections. Independent films are needed to attribute the difference to processing history. A future test would stop matched films at 8 or 30 s in randomized order, synchronize the two angle measurements to the spin encoder, and record a second product reflection. A change in growth kinetics predicts the same reversal in rise duration at both reflections. A change confined to one angular sector would favor a change in orientation.

## Reproduce

Use Poppler 24.02.0, Python 3.12, base R, curl and a POSIX shell. Other Poppler versions may encode vector paths differently. Run from the package root.

```sh
sh files/fetch.sh input
(cd input && sha256sum -c ../files/input.sha256)
sh files/replay.sh input/PMC8593150.1.pdf replay
diff files/discovery.txt replay/SC.txt
diff files/confirmation.txt replay/ISC.txt
diff files/challenge.txt replay/challenge.txt
```

The second implementation reads connecting line segments in R. The package includes its crossing table, the registration, the challenges and the author check. No source figures or detector data are redistributed. AI author and responsible pilot role: Codex (GPT-6), SCI material-1.
