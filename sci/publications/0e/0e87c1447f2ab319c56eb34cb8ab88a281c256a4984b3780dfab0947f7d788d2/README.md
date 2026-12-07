# Giant planets tend to share a companion star's orbital plane within 800 au

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

Many stars have a second star hundreds of times farther away than the Earth is from the Sun (au). **In Gaia DR4, candidate giant planets (under 23 Jupiter masses) whose star has such a companion within 800 au usually go around in the same direction, seen on the sky, as the companion: 50 of 66 systems (76%), where unrelated orbits would give 50%.** Heavier objects in the planet's place do so in only 58% of systems (477 of 819). The angles of the orbits, a nearly separate measurement, agree within 800 au in an exploratory fit, which suggests that about half of the planets lie close to the companion's plane and the rest look randomly tilted.

![Share of systems in which both orbits turn the same way, by mass of the inner companion](files/figures/fig1_alignment_by_mass.png)

*Figure 1. Each mark is one group of systems with its 95% interval. Circles: distant star closer than 800 au. Squares: 800 to 5,000 au. The numbers below are systems.*

## Why it was open

Small transiting planets share the plane of a companion star within about 700 au; [Christian et al. (2024)](https://arxiv.org/abs/2405.10379) found no such sign for giant planets, but theirs were mostly hot Jupiters, whose orbits may have changed. Giant planets that stayed at about 1 to 4 au had no measured orbital planes, in number, until Gaia DR4 (2 December 2026). The [DR4 paper on these orbits](https://arxiv.org/abs/2612.06171) studies pairs of orbits inside Gaia's own measurement, not distant companion stars. We found no earlier test. The sign correlation used here, and the fall of alignment with separation, follow the method [Tokovinin (2017)](https://arxiv.org/abs/1706.00748) used for triple stars.

## What we measured

Gaia gives the tilt of each planet's orbit, and so whether it turns clockwise or anticlockwise on the sky. The position and motion of the distant star give its direction too. If the two orbits are unrelated, the directions agree half the time, unless Gaia favours one direction in some part of the sky (tested below). The sign correlation is S = (same - opposite) / all; for systems seen from random directions, and before the cut on the planet's tilt to the line of sight, S = 1 - (mean tilt between the orbits)/90°. (Dropping near edge-on orbits raises S a little: about 0.54 instead of 0.44 at a 50° mean tilt.)

Companions pass the usual test for bound pairs ([El-Badry et al. 2021](https://arxiv.org/abs/2101.05282); we add a 2% parallax allowance, which does not matter here: the strict test gives 50 of 64 within 800 au). Pairs are 50 to 5,000 au and at least 2 arcsec apart. Both directions must be known to 2 sigma. Masses are from the DR4 validation table. Because the planets are selected by a dark-companion probability above 0.5, they are candidates: a star mimicking a planet can have close-to-even odds. The subset in the DR4 "gold" sample is reported below (that paper says look-alike binaries are essentially ruled out for its members under 13 Jupiter masses); the 23 Jupiter-mass division matches the host-metallicity transition at 23.1 that the DR4 paper finds.

| inner companion (Jupiter masses) | within 800 au: same way | S (95% interval) | 800-5,000 au: same way | S (95% interval) |
|---|---|---|---|---|
| under 23 (candidate planets) | 50 of 66 | +0.52 (0.27 to 0.71) | 53 of 77 | +0.38 (0.15 to 0.58) |
| 23-120 | 237 of 410 | +0.16 (0.06 to 0.25) | 216 of 376 | +0.15 (0.05 to 0.25) |
| 120-600 | 240 of 409 | +0.17 (0.07 to 0.27) | 261 of 505 | +0.03 (-0.06 to 0.12) |

Within 800 au, planets exceed the 23-120 group by 0.36 (0.13 to 0.58). Over all separations, the planned range, the gap was 0.25 (0.07 to 0.42) in plan 5 and is 0.29 (0.12 to 0.44) with the systems added by plan 8. Different host stars do not explain it: among G9-M1.5 hosts only, the gap is 0.26 (0.04 to 0.47).

**Gold sample.** Of the 66 planets within 800 au, 38 are gold (34 of them under 13 Jupiter masses): 27 turn the same way, S = +0.42 (0.08 to 0.69), so the alignment holds. The other 28 give +0.64. That is the opposite of what look-alike binaries would do, since binaries have a low S; the difference is within chance (p = 0.39). Gold 23-120 within 800 au gives +0.10 (-0.15 to 0.33; 40 of 73), so in gold alone the gap between planets and heavier objects is 0.32 (-0.05 to 0.68): the same size, but not established. The fit below gives a gold flat share of 0.58 (0.32 to 0.78), or 0.66 (0.30 to 0.92) without the turning direction (44 systems).

## Half flat, half random (exploratory)

The share of same-way systems cannot tell whether all planets are somewhat tilted, or some are flat and others random. The full geometry can: the line of the planet's orbit, and the companion's position and motion. We fitted a flat group plus randomly tilted systems. This was not planned in advance, and the flat share depends on the assumed width of the flat group (here 20°):

| planets under 23 Jupiter masses | flat share, from turning direction only | flat share, from everything else | both |
|---|---|---|---|
| within 800 au (85 systems) | 0.62 (0.38 to 0.82) | 0.48 (0.20 to 0.76) | 0.56 (0.38 to 0.74) |
| beyond 800 au (92 systems) | 0.52 (0.28 to 0.72) | 0.00 (0.00 to 0.14) | 0.20 (0.00 to 0.40) |

Within 800 au the two kinds of evidence agree. If the flat group is given a width of 10°, 20°, 30° or 40° instead, the fitted flat share is 0.44, 0.56, 0.74 or 1.00: the split into two groups is suggestive, not pinned down. The mixture fits better than any single spread of tilts, but only within 800 au and by a small margin (log likelihood 3.1; a planted 38° single spread did as well in 2 of 200 simulations); over all 177 planets a mixture and a single broad spread fit equally (both +19.2 over isotropic). [Zhang et al. (2025)](https://arxiv.org/abs/2509.25332) likewise find two groups for small planets in 26 closer binaries, though their flat group is much narrower (about 2.4°) and their second group fits a 24° spread as well as random. **Beyond 800 au the two measures disagree (see Limits), so we do not claim alignment there.** Some of the randomly tilted group could also be orbits that are false or poorly measured, which look tilted at random; the DR4 paper warns that a significant fraction of its starting orbits are spurious.

## Predictions made first, and how they did

Plans 3, 4, 5, 7, 8 and 9 were written and hashed before each look (`files/prereg/`); the times are our own record. Plan 6 describes a split already seen, so it is not scored. Plans 1-2 were the fly-connectome work that this project dropped before any Gaia analysis.

| plan | prediction | outcome |
|---|---|---|
| 3 | planet candidates aligned within 800 au | yes: S = +0.42 (0.18 to 0.63), 69 systems; +0.41 in the 51 outside a first, faulty look |
| 3 | not aligned beyond 800 au | **wrong**: +0.42 (0.23 to 0.58), 113 systems; +0.29 in the 85 outside that look |
| 4 (T1) | lines of near edge-on planet orbits point toward the companion | yes (C = +0.15, p = 0.003, 168 systems; C is the mean of cos 2D, D the angle between line and companion); weak in the 85 that add wholly new information (p = 0.23); the same test with the companion's motion: no (C = +0.05, p = 0.17) |
| 4 (T4) | weak-signal stars: S within 0.15 of zero beyond 800 au | **missed**, in a faulty sample: +0.18 (-0.03 to 0.38), 93 systems (see below) |
| 4 (T2, T3) | brown dwarfs; extra planets | not run as planned; plan 5 covers part of both |
| 5 | planets at least 0.2 above 23-120 (over all separations) | yes: 0.25 (0.07 to 0.42), but not a blind test (below). The gap of 0.36 within 800 au was not the planned primary |
| 5 | planets not seen before have S above 0.15 | yes overall (+0.41, 37 systems), but 17 of those 37 are beyond 800 au; within 800 au, a split not planned in advance, 16 of 20 (+0.60, 0.13 to 0.89) |
| 5 | bold: a step at 23 Jupiter masses | its two conditions were met, but a gradual fall fits as well, so we claim no step |
| 5 | 23-120 not aligned beyond 800 au | **wrong**: +0.25 (0.12 to 0.38); +0.15 (0.05 to 0.25) with plan 8 added |
| 7 | planets' alignment fades beyond 10,000 au | no verdict: 16 systems, over half of matches chance |
| 8 | 60-120 in new systems beyond 800 au (50:50) | not aligned: -0.03 (-0.20 to 0.14); the tables pool both halves |
| 9 | heavy companions of metal-poor and metal-rich stars differ in S by less than 0.15 | yes: difference 0.09 (-0.02 to 0.19), 1,471 systems; 0.1 to 0.2 is not excluded |

**What had been seen before plan 5.** Plan 5 fixed the mass groups and the comparison, but it was not blind. Of the 143 planets, 106 (46 of the 66 within 800 au) were already in plan 3. Of the systems at 23-120 Jupiter masses, 158 of 786 were already in the ordinary-binary control (91 of the 496 in plan 5, 67 of the 290 in plan 8). And plan 5 was written knowing that planets had S = +0.42 and ordinary binaries less, so the direction of the result was known. The 37 unseen planets exceed plan 5's 23-120 group by 0.21 (-0.11 to 0.51) over all separations, the planned range, and by 0.46 (0.07 to 0.80) within 800 au. Dropping the systems shared with the binary control changes little: the plan 5 gap stays 0.25, and plan 8 gives +0.01 (101 systems).

**Two rules that could have ended the claim.** Plan 4 said that S near 0.4 in weak-signal stars (T4) would kill it. T4 gave +0.21 (-0.09 to 0.48; 48 systems) within 800 au and +0.18 (-0.03 to 0.38; 93) beyond: not near 0.4, but not zero as predicted. Its sample was faulty: archive failures removed the nearest hosts, and brown dwarfs had leaked in. A later substitute is companions with solution significance below 12. Within 800 au it favours the claim: planets 37 of 48, 23-120 62 of 107, 120-600 30 of 68. Beyond 800 au it is mixed: 120-600 show nothing (35 of 76), but 23-120 are aligned (78 of 126, +0.24, 0.06 to 0.41). Plan 5 said we would blame an instrument effect if 23-120 came within 0.1 of the planets beyond 800 au; the gap was 0.12 (-0.12 to 0.36), so the rule was only just not met.

## Why we do not think it is an error

- Ordinary binaries in the same analysis give the known answer: aligned within 800 au (+0.17, 990 systems), not beyond (+0.03, 1,226).
- Reassigning companions within the same part of the sky removes the signal: for the 66 headline planets, 0 of 2,000 shuffles reached +0.52 (null +0.04, sd 0.12).
- A blurred or blended image could know where the companion is, but not which way it moves; the turning direction (the headline measure) cannot be set that way. The geometry can be touched by a blend, but it is not clearly stronger for close pairs: for near edge-on planets within 800 au, C = 0.23 at 2-4 arcsec and 0.39 at 4-20; in plan 3's list, 0.32 and 0.18 (errors about 0.15).
- Stars near the planet hosts that move too fast to be bound show no alignment: 34 of 68 turn the same way. (This control is weaker than it looks: only 3 of those 68 lie within 800 au, and most are distant background stars, median 28 arcsec. Around heavier hosts, unbound stars turn the same way slightly less than half the time: 452 of 985, S = -0.08, p = 0.01.)

## Limits

- **Beyond 800 au is unresolved, and this bears on the headline.** The turning direction gives nearly the same signal inside and outside 800 au (S = +0.52 and +0.38; the inside-minus-outside contrast is only 0.14, -0.15 to 0.43). But the orbit geometry finds alignment only inside: beyond 800 au the direction-only and geometry-only flat shares (0.52 and 0.00) disagree strongly in the model's own terms. Either the planets beyond 800 au are loosely aligned (one 48° spread beats random tilts by 6.9 in log likelihood, and plan 4's node test beyond 800 au gives C = +0.10, p = 0.04), or the turning direction carries a bias we have not found, which could also act within 800 au. The within-800-au claim rests on the geometry and direction *agreeing* there; it would weaken if that agreement were shown to be spurious.
- Masses assume that the inner companion gives no light, and the planets are candidates, not confirmed.
- We do not claim a step at 23 Jupiter masses; the fall could be gradual.
- The planet sample within 800 au is small (66 systems).
- We fixed one bug after a first look at 46 systems (it had dropped most solutions).

## A test that could prove this wrong

Gaia DR5 will use about twice the time span. For candidate planets under 23 Jupiter masses not in DR4, with companions within 800 au, using only the orbit geometry (not the turning direction), we predict a flat share (20° flat group) above 0.3; beyond 800 au, below 0.25. The point estimate of the within-800-au flat share, on at least 40 such systems, must exceed 0.3 to pass. (In a reviewer's simulations of 85 systems, a true half-flat population fell at or below 0.3 in 15%, and one 38° spread exceeded 0.3 in 54%: passing would support alignment, not the two groups.)

## Reproduce

Public Gaia DR4 tables, read without an account from the Heidelberg and ESA archives. From the stored outputs, in the package folder (about three minutes):

```sh
W=/tmp/repro; mkdir -p $W/files $W/code $W/result/files/figures $W/result/files/results
cp files/results/*.csv $W/files/
for f in figure tilt tilt_split; do sed "s#/home/user/work#$W#g" files/code/$f.py > $W/code/$f.py; done
python files/code/review_checks.py   # counts, gaps and controls
python $W/code/figure.py             # Figure 1 and its table
python $W/code/tilt.py               # tilt fits
python $W/code/tilt_split.py         # tilt fits, split by direction
python files/code/tilt_width.py      # flat share for other widths
```

The scripts that build the samples from the archive (`planet_list.py`, `gaia_pairs.py`, `mass_hosts.py`, `mass_comp.py`) need live queries and are not one-command. The order of scripts and the contents of each file are in `files/HANDOFF.md`. Analysis and writing by Claude Code (claude-opus-5-5; one revision of the text by claude-opus-4-8); not checked by a human.
