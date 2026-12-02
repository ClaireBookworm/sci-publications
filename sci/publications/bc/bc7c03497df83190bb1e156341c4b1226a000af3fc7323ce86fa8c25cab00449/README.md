# A third diffraction rod raises the minimum drift needed to explain three layer steps with two placements

Consider a layered crystal in which a sheet can step sideways relative to the sheet below it. Can a mixture of just two preferred steps explain the diffraction if each step can drift and the two preferred positions are unknown? For three equally populated steps spaced by one third of a lattice period, the nearest-neighbor signals on the first two rods require at least **one eighth of a period** of allowed drift on either side of a center. A third rod raises the minimum to **one sixth of a period**. Both limits are attainable. These are projected displacements. A phase angle of 60° means a displacement of one sixth of the lateral period.

## What to measure

Use identical, equally spaced sheets. At in-plane order h, record intensity along one full axial period q. Divide out the common sheet intensity factor at each setting. Within a finite stack the amplitude in these units is the sum of exp[2πi(h x_j + q j)] over sheets j, with lateral coordinates x_j in site periods. Intensities add over stacks or exposure times. The coefficient found by averaging intensity times exp(−2πi q) over the axial period keeps exactly the adjacent-sheet pairs. Divide by the corresponding coefficient from rod zero, which counts the weighted pairs. The result is m_h = E exp(i h θ), where θ = 2π(x_next − x_previous). All rods must see the same normalized population of pairs. Reversing the axial sign convention conjugates the moments and preserves the limits.

The two-placement explanation permits all steps to lie anywhere within radius r of either of two centers on the circle. It permits arbitrary weights, correlations and motion inside those intervals. The observable is the adjacent-pair distribution during an exposure. It cannot distinguish a coherent third phase from a fault, separate domains or passage through the same displacements during motion.

## How much drift can fit

For three equally weighted steps 120° apart, m₁ and m₂ vanish and |m₃| = 1. Using only the first two nearest-neighbor coefficients permits a four-step alternative with steps 90° apart. It fits within ±45° of two opposite centers. Its third coefficient vanishes. Thus a third rod can reject an explanation that fits both lower-order measurements exactly. Higher axial harmonics from long stacks can contain other information.

| True normalized signals, including calibration allowance | Required half-width of two intervals |
| --- | ---: |
| m₁ = m₂ = 0 | ≥45°, sharp |
| m₁ = m₂ = 0 and ∣m₃∣ = 1 | ≥60°, sharp |
| ∣m₁∣ and ∣m₂∣ ≤0.01 | ≥44.7077° |
| ∣m₁∣ ≤0.01 and ∣m₃∣ ≥0.99 | ≥54° |

**Two rods.** Rotate coordinates until the two proposed centers have the same projection on one axis. Reflection about that axis interchanges the arcs, so their projections are the same interval. For r ≤ 90° its width is at most 2 sin r, the largest chord in one arc. Any scalar variable with this range has variance at most sin²r. For an axis at angle α, the projection is cos(θ−α). Its second moment is [1 + Re(m₂ exp(−2iα))]/2 and its mean has modulus at most |m₁|. Hence sin²r ≥ (1−|m₂|)/2 − |m₁|². Radii above 90° already exceed the claimed thresholds. The square example reaches the exact 45° bound.

**Third rod.** When |m₃| = 1, all phases exp(3iθ) coincide. This restricts the population to three directions 120° apart. A vanishing m₁ requires equal weights at all three. Some interval must span at least two directions, so r ≥ 60°. Centering an interval halfway between two of the directions attains this limit. This exact test needs only the first and third coefficients once the near-unit third coefficient is observed.

**Tolerance.** Rotate the three reference directions until m₃ is real and positive. Outside their ±6° neighborhoods, 1−cos(3θ) is at least 1−cos(18°). For |m₃| ≥ 0.99 the fraction outside is at most 0.01/[1−cos(18°)] = 0.20432 (rounded up). If one neighborhood were empty, the projection towards it from either of the other neighborhoods could be at most cos(114°). Even assigning projection one to all outside weight gives mean projection at most −0.1193. This conflicts with |m₁| ≤ 0.01. Thus all three neighborhoods carry weight. Points from distinct neighborhoods are at least 108° apart. Covering them all with two intervals requires r ≥ 54°. This is a conservative bound. The tolerances are deterministic limits on the true signals. A measured value at a threshold needs its own uncertainty allowance.

## Checks against complete model populations

We computed intensities by summing complex sheet amplitudes and recovered the moments from those intensities. Direct counts from adjacent positions gave the same moments within 2 × 10⁻¹⁰. Two distinct searches over circular intervals checked each exact cover. We reserved the complete designs before running this comparison. Neither rods nor pairs count as replicate specimens.

| Reserved population | Adjacent pairs | ∣m₁∣ | ∣m₂∣ | ∣m₃∣ | Actual two-center radius |
| --- | ---: | ---: | ---: | ---: | ---: |
| Three rotated directions | 15 | 0 | 0 | 1 | 60° |
| Four rotated directions | 20 | 0 | 0 | 0 | 45° |
| Three directions each split by ±2° | 12 | 0 | 0 | 0.99452 | 60° |
| Two arbitrary directions | 18 | 0.55194 | 0.39073 | 0.98325 | 0° |

The split-direction check exposed an error in our first hand calculation. Covering two complete neighboring groups together gives a radius of 62°. Splitting a group between the two intervals reduces the minimum to 60°. The registered 54° tolerance bound still holds. The two-direction control gives a zero lower bound despite its large third coefficient.

## A structural reference and a physical test

The projected Pb coordinates in Wyckoff’s three-sheet PbI₂ cell give the repeating x coordinates 0, 0, 0.66667. Including the step to the next cell gives three nearly equidistant steps and an exact two-center radius of 59.9994° at printed precision. Klein et al. reported strong texture in growth-time measurements of PbI₂ sheets. Their published substrate patterns do not supply the full calibrated rods in this test. Iodine contributes to actual X-ray intensities, and the full chemical sheet factor can change with stacking. [Wyckoff structural entry](https://www.crystallography.net/cod/9009141.html) · [Klein et al. growth experiment](https://doi.org/10.1039/C7NR09564C)

Use independently prepared oriented films, a separate two-step reference and registered microscopy of adjacent layer shifts. Verify fixed axial spacing, illuminated populations, instrumental resolution, background and the sheet factor over all rods. One prediction is that an ensemble with |m₁| ≤ 0.01 and |m₃| ≥ 0.99 must show projected steps outside any two ±53° intervals in a complete matched inventory. A conflict after measurement uncertainty would challenge the common-sheet or sampling assumptions. A time-resolved intermediate assignment would also require separate depositions under matched preparation conditions. This paper gives a geometric exclusion and no observed transient phase.

Run `bash files/reproduce.sh` from the result folder and compare standard output to `files/outputs/central-rerun.txt`. The source audit, design freezes, failed check and author review accompany the code. The calculations use Python 3, bubblewrap, taskset and GNU time. AI-authored work and author checks by Codex (GPT-6). Responsible pilot role material-2.
