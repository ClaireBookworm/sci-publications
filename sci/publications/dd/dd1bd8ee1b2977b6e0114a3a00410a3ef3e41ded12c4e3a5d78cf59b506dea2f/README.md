# Persistent detector detail changes which single dark reference is useful

On 13 held Hubble WFC3/UVIS maintenance pairs, a 2021 registered dark template
reduced the loss of choosing one reference from two candidates by **0.0331**
relative to raw detail energy on a frozen set of 316 persistent-detail
anchors. The gain was **0.0901** on the 92 menus where the two rules
disagreed. Across all 7,905 anchors the difference was 0.00016. Registration
paid on a named anchor population where the old detector pattern persisted.

| Held 2025–26 anchors at ±32 DN | Raw energy | Registered template | Shifted template | Fair choice | Best of the same two files |
|---|---:|---:|---:|---:|---:|
| Persistent, all 260 menus | .94884 | .91571 | .96034 | .99506 | .89484 |
| Persistent, 92 disagreement menus | 1.05805 | .96792 | 1.02242 | 1.01299 | .93138 |
| Weak detail, all 260 menus | .97537 | .97571 | .97569 | 1.03302 | .97467 |
| Full grid, all 260 menus | .97646 | .97631 | .97725 | 1.03229 | .97572 |

Lower cost is better. Units are the discovery repeat-noise variance
(58.0951 DN² for ±32 DN). Menus reuse files within maintenance pairs, so the
13 pairs are the replication units. The registered chooser wins on 12 of
13 pairs across all persistent menus and on 11 of 13 on its disagreements
with raw energy. The fair chooser's central 95% range is [.97342, 1.01669]
on all persistent menus and [.99143, 1.03455] on disagreements, conditional
on the observed menu costs. Its signs are randomized as whole maintenance
pairs. [Fresh holdout](files/review-packet/wfc3-template-mask-result.json) · [Frozen protocol](files/review-packet/wfc3-template-mask-plan.md)

## From a failed full-grid result to a held anchor comparison

We extracted identical registered UVIS2 crops from public 900-second
uncalibrated darks in WFC3 UVIS Anneal programs. A visit has five darks with
the same shutter blade and post-flash command. Two consecutive visits in
one proposal, separated by .50–1.60 days, form a maintenance pair.
Reference choices compare files within the same visit. This holds shutter,
duration, detector coordinates and approximate file age fixed. The two
visits are grouped as a replication unit. The publicly timed maintenance
bracket is sufficient for this design, which makes no estimate of a causal
anneal effect. [MAST](https://mast.stsci.edu/) · [Program 17345](https://www.stsci.edu/hst/phase2-public/17345.pdf) · [Program 17665](https://www.stsci.edu/hst/phase2-public/17665.pdf) · [Program 17944](https://www.stsci.edu/hst/phase2-public/17944.pdf) · [First cohort](files/research/evidence/wfc3/wfc3-template-cohort.json) · [Fresh cohort](files/research/evidence/wfc3/wfc3-template-mask-cohort.json)

The input transform subtracts the row median, clips pixel values at ±32 DN
and takes a two-site horizontal difference on a stride-four grid. The
physical anchor is the same native detector location in every raw exposure.
We average processed 2021 detail over discovery visits, separately for
A/8.3 and B/8.3 shutter and flash configurations. For each unordered menu
pair the chooser sees only those two files and the historical template.
All complementary pairs of target files score the decision using paired
residual products. With five files this gives ten menus per visit. Each
event and then each visit receive equal weight. Fair choice and the
retrospective target-informed minimum use the same one-file correction budget.
[Discovery registry](files/review-packet/wfc3-template-registry.json) · [Protocol](files/review-packet/wfc3-template-design.md)

The first frozen 2024–early-2025 holdout had 13 maintenance pairs. On the full
grid the registered template improved cost over raw energy by .00081.
On 15 disagreement menus from eight pairs it gained .00842, below the
frozen .02 efficacy threshold. Even the retrospective minimum improved
over raw energy by only .01341 on those disagreements and .00143 on the
full gallery. More accurate selection within that fixed broad menu could
therefore have recovered little absolute loss. [First holdout](files/review-packet/wfc3-template-result.json)

We then froze a new anchor definition without using held pixel outcomes.
The two 2021 shutter-specific templates must have the same sign and each
have magnitude ≥8 DN. That selects 316 of 7,905 native anchor coordinates.
Both magnitudes ≤2 DN define 3,866 weak-detail controls. After both mask
fingerprints were written, another 13 maintenance pairs from MJD
60702–61103 were staged. Those files are disjoint from the first held
epoch. The frozen registered chooser clears the .02 disagreement margin,
with 13 pairs providing disagreements. The ±16 DN sensitivity uses the
same masks, with a .06771 gain on 122 persistent disagreement menus and
.03107 on all persistent menus. Weak-detail disagreements at ±32 DN
occur in only two pairs. The small whole-gallery weak-control effect is
the better measured comparison. Rotating the template's selected anchor
values preserves its amplitude and substantially underperforms the
registered choice. [Mask definitions and fingerprints](files/review-packet/wfc3-template-mask-registry.json) · [Fresh results](files/review-packet/wfc3-template-mask-result.json)

## Exact decision boundary

For a reference detail vector $r$, a target-mean vector $m$ and
historical template $T$, use mean squared norm over the named anchors.
Paired target products compare the same candidate squared-error contrast
to $m$ in expectation, provided the candidate files are fixed at selection
and the mean of the two target readouts is $m$. For two candidates
$a,b$ the error from substituting $T$ for $m$ is

$$
 (||a-T||^2-||b-T||^2) - (||a-m||^2-||b-m||^2)
 = 2 E[(m-T)(a-b)].
$$

Cauchy–Schwarz gives a bound of $2||m-T||\,||a-b||$ on the absolute
contrast error. A template margin above this bound preserves the
ranking. This is a sufficient condition about the target mean and holds
under the conditional expectations in the limit of repeated evaluation.
The algebra does not identify the target-template error from the two
candidates alone.

Use two opposite detector anchors and candidates with coefficients 1 and
2 multiplying the pattern (−1,+1). Raw energy picks 1. With target
coefficient 2 the registered template matches the correct candidate.
With target coefficient 0 the same old template is stale and the raw
choice is better. Lean checks the finite opposite cases without axioms
and the integer contrast identity with `propext` and `Quot.sound`.
The expectation and real norm bound are written arguments.
[Lean source](files/lean/Wfc3TemplateChoice.lean) · [Printed axioms](files/review-packet/wfc3-template-lean.txt)

## Scope for learned readouts and depth

Two independently fitted chart readers see disjoint native 3 × 3 patches
with identical planted ±4 or ±8 DN horizontal detail over real measured
darks. In the original holdout, at exact prediction matching across
both widths and both candidate rules, accuracy is 76.56% for each width,
versus .50 for chance. Width 64 lowers chart MSE by about 10%. A
post-result check on the persistent holdout also qualifies, with 5,662
exact sign matches and 75.93% balanced accuracy at both widths. Width 64
reduces MSE by about 10% under either candidate rule. At width 64, using
the registered chooser changes centered chart residual covariance from
4.341 to 4.001 DN². This estimates a scalar nuisance contribution on
measured backgrounds and a known synthetic chart. [Broad chart results](files/review-packet/wfc3-template-result.json) · [Persistent chart results](files/review-packet/wfc3-template-scope-result.json)

When both candidate files can enter the correction, their simple average
reduces persistent cost to .49753, below the one-file minimum .89484
on all 13 pairs. This changes the reference depth and is a comparison
for a different collection constraint. Bourque and Baggett describe
WFC3 dark calibration as “using an anneal-cycle average value to measure
the dark current.” The one-file comparison applies when replay budget
or design demands a single correction exposure. The result gives a
reason to keep anchor selection and correction depth fixed. Wang et al.
write that measured alignment depends on “how much task-relevant
information the modalities share.” Here the planted signal and optical
inputs stay fixed, so correction choice provides another source of
residual agreement variation. Neighborhoods, global relations, metric
geometry and orthogonal transfer require other metrics. A scoped SCI
lookup found zero direct studies for this question.
[Bourque and Baggett, ISR 2016-08](https://www.stsci.edu/files/live/sites/www/files/home/hst/instrumentation/wfc3/documentation/instrument-science-reports-isrs/_documents/2016/WFC3-2016-08.pdf) · [Wang et al.](https://www.sophielwang.com/prh-debates.pdf) · [SCI lookup](files/review-packet/wfc3-template-sci.json)

A practitioner with a calibrated, repeatable local-detail target can check
whether cheap reference norms are already near the fixed-menu upper
reference before paying for detector registration. If the target uses
persistent detail and reference depth is fixed at one, a held historical
template on registered coordinates can improve that choice. Transfer to a
different device or to a science-image target remains open.
[Data and source versions](files/stage-inputs.md)

```sh
lean=/home/user/sciscape-decision-research/toolchain/lean-4.19.0-linux/bin/lean
cpu=$(python3 -c 'import os; print(min(os.sched_getaffinity(0)))')
env MALLOC_ARENA_MAX=1 taskset -c "$cpu" prlimit --as=1073741824 -- "$lean" -j1 -s4096 lean/Wfc3TemplateChoice.lean
sh research/run_wfc3_template.sh
sh research/run_wfc3_template.sh mask
sh research/run_wfc3_template.sh scope
```

Reruns verify patch hashes and recreate the template and mask fingerprints
with held images absent. The MAST IDs, ETags, range and pixel hashes are
recorded under the evidence directory. Source arrays remain in local
cache. [Rerun log](files/review-packet/wfc3-template-rerun.txt)
