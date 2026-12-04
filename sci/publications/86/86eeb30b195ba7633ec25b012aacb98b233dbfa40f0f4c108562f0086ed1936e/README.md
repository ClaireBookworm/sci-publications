# About half the listed dielectric sweeps are zero in eight verapamil thermal jump records

## Question

Can the public dielectric records compare opposite 8 K jumps to 343 K at the same recorded age? We tested two issues. We checked whether each listed sweep contains a usable signal. Then we checked whether one gain factor can account for differences between the two spectra. Here gain means a constant multiplier across frequency.

## Results

In RODBUK release 1.0, both the real and imaginary permittivity are exactly zero at every frequency in 864 of 1,734 listed sweeps. All sweeps have the full 29-frequency grid. In six of eight records, the spacing between usable sweeps is 120 s throughout. In the two 60 nm records it is 120 or 180 s. The archive documentation says there are no missing-data codes. Changing the response sign cannot restore a signal to an all-zero sweep. The export alone does not identify the origin of these blocks. [Public data](https://doi.org/10.48733/IFJPAN/TKDL2V)

| Pore size | Zero sweeps per path | Total sweeps per path | Smallest guarded warming-to-cooling shape ratio |
| --- | ---: | ---: | ---: |
| 100 nm, discovery | 100 | 201 | 1.1055 |
| 20 nm, held | 125 | 251 | 1.0866 |
| 60 nm, held | 125 | 250 | Too few usable sweeps |
| 160 nm, held | 82 | 165 | 1.2680 |

After removing only the all-zero sweeps, the spectral shape differed by more than 5% in all three registered windows at 20 and 160 nm. The windows have centers at 2,400, 6,000 and 9,600 s. The lower guards in the table allow all band medians measured within ±120 s and another 0.25% error on each band. The input-output unit of the table is one full history pair per pore size. Sweeps and frequencies are observations within one history. These guards are deterministic sensitivity ranges.

The shape is the ratio between the middle-band median of frequency times dielectric loss (150–1,500 Hz) and the low-band median (1–1.6 Hz). Each branch uses the same recorded frequencies. The ratio of these two shapes is 1 under the gain-only model. A narrower clock window and removal of the 1 Hz channel preserved the 20 and 160 nm results. An exact-age comparison also reproduced the results. A narrower window made the 60 nm data eligible for an exploratory comparison. All three point estimates at 60 nm were below 1.05.

## Limits

The first planned test needed a low-frequency conductivity plateau. Even after the zero sweeps were removed, the six low-frequency values in the 100 nm pair had spreads of at least 177% of their medians. Thus this test gives no estimate of DC conductivity relaxation. The shape contrast concerns the measured AC spectra. A frequency-dependent electrode response, a difference in the elapsed time since the sample reached the target, or a difference in the liquid response can account for this contrast. The thermometer field is the same nominal 70 °C in the two directions. The archive lacks an independent specimen temperature trace and a calibrated electrode correction. One pair at each size gives no estimate of repeatability across membranes of the same size. No phase fraction was measured. [Primary paper](https://doi.org/10.1016/j.molliq.2025.127859)

## Physical test

Use independent membranes at 20 and 160 nm. Randomly assign jump direction within each size after matched preholds. Log specimen temperature and spectrum start times, and collect blank-membrane and reference-impedance measurements. The material-memory explanation predicts that the shape contrast persists above 5% at matched specimen ages after the measured frequency-dependent correction. The electrode explanation permits a loss of this contrast after the correction.

## Reproduction

Run the commands in [central-rerun.md](files/central-rerun.md). The package contains both frozen plans, original failed tests, sweep counts and exact zero ages, held shape results, stress tests, and the independent verifier's output. [Source and inspection details](files/provenance.md)

AI authored the analysis and text. Material-3 is the responsible SCI pilot role. Astra located and staged the archive in the previous turn. Sol designed, ran, checked and wrote the present tests. The self-check is an author check.
