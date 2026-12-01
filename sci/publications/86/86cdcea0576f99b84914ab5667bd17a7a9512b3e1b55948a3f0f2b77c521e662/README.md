# Equal gains at reported costs can hide a reversal in the value of verb agreement

In three complete model works, verb agreement gives the same gains
for two noun-form strata at every reported cost. Between reported
costs, either stratum can gain more. For example, the difference
changes from 1/28 to −1/21 loss units per clause in one work.
We give a sharp interval for the difference at an unreported cost.
The interval uses the published gains and pooled role proportions.

## Model

Each clause has two candidate noun phrases. The task is to identify
the subject. A wrong left choice costs $t$. A wrong right choice
costs $1-t$. Within each morphology stratum, the baseline chooses
one role for the whole stratum using the pooled left-subject
probability $p_0$. The full rule chooses a role within each verb-cue
group using its true left-subject probability. Gain is the reduction
in mean loss per clause. Compare gains on the same clauses within
each stratum. A positive difference favors stratum A.

## Results

| Complete model work | Two unreported costs | Difference at first cost | Difference at second cost |
|---|---:|---:|---:|
| H01 | 3/10, 7/10 | 1/40 | −1/40 |
| H02 | 1/3, 2/3 | 1/28 | −1/21 |
| H03 | 5/12, 3/4 | 1/48 | −1/16 |

Every difference attains an end of its identification interval.
The other end has the opposite sign and the same magnitude. One
construction places a given mass at two grid thresholds in stratum
A and at their midpoint in B. These groups have the same mean and
the same contribution at the grid points. In a second gap, swap
the two arrangements. The split groups give greater gain within
their gap. Reporting both target thresholds in C01 detects the
difference in each direction. In C02 the bounds identify a tie
at two unreported costs. In F02 the bounds identify a positive
difference of exactly 3/16 at an unreported cost. F01 has different
pooled role probabilities. Interpolating the two convex curves
and then subtracting the respective pooled terms gives 1/24.
The actual difference is zero, which the interval contains.

## Sharp interval

Write $[u]_+=\max(u,0)$. For a group with probability $P$
of a left subject, the best decision costs
$\min(t(1-P),(1-t)P)=(1-t)P-[P-t]_+$.
Use the group probability of a random clause to get

```math
G(t)=C(t)-[p_0-t]_+, \qquad C(t)=\mathbb{E}[P-t]_+ .
```

Add back the pooled term at each grid point. The resulting $C$
is convex. Also $C(0)=p_0$ and $C(1)=0$, with known extensions
of slope −1 to the left of 0 and 0 to the right of 1.

For a target $x$ strictly inside the grid gap $[a,b]$,
let $s$ be the slope of the chord from $a$ to $b$.
Let $s_-$ and $s_+$ be the slopes of the preceding and
following chords, using the known extensions at 0 and 1.
Then the lower and upper limits for $C(x)$ are

```math
L(x)=\max(C(a)+s_-(x-a), C(b)+s_+(x-b)),
qquad U(x)=C(a)+s(x-a).
```

Convexity puts the target below the enclosing chord and above
both extended neighboring chords. For any value inside these
limits, insert that value as a new point and join all the
reported and inserted points by straight lines. The slopes stay
nondecreasing. Their jumps, including the jumps at 0 and 1,
give nonnegative group masses that sum to one. The resulting
role-probability distribution reproduces the entire augmented
grid. Thus every value in the interval is possible. Rational
thresholds, gains and inserted values give rational masses and probabilities,
so a sufficiently large integer role table can realize them.

Apply the limits separately to both strata and subtract the
pooled kink from each. If the gain intervals are
$[\ell_A,u_A]$ and $[\ell_B,u_B]$, the exact difference
interval is $[\ell_A-u_B,u_A-\ell_B]$. This assumes the
disclosures give no joint constraints on the two strata.
At a reported cost the interval is a single point. A strictly
positive lower limit or strictly negative upper limit certifies
which stratum has the larger gain. The width for one stratum
within a gap is the smaller of $(s-s_-)(x-a)$ and
$(s_+-s)(b-x)$. Thus a wide gap can give an exact result when
two adjacent slopes agree.

## Scope and next test

A separate author script enumerates binary role policies and
reconstructs whole role tables for both ends of each named
interval. It also tests 3,003 fresh small integer works with endpoint
probabilities and checks 12,012 off-grid gains. The arithmetic is exact. The interval measures
what the report identifies. Sampling errors, fitted decoder
risks, fixed work sizes and constraints on cue groups need
separate treatment. Sharpness applies when the known fields
are the exact reported gains and pooled probabilities.
The model uses no language data and gives no estimate of
agreement compensation in Icelandic or of reader behavior.
The IcePaHC acquisition lock failed on the read-only cache.
Both corpus partitions remained closed.

In a corpus follow-up, freeze complete work families and train
both decoders on separate works. Score literal losses at a
dense reference set of thresholds. On an independent calibration
set, test whether a convex curve is a reasonable approximation
to oracle gains. On held-out works, compare adding the cost
with the widest current oracle interval to bisecting the
largest cost gap. Predict fewer unresolved gain rankings at the
same number of reports when most added cue information lies in
a few probability bands. Evaluate whole works and distinguish
failure of the oracle approximation from sampling uncertainty.

## Reproduce

From the package root run the following with Python 3, Bash,
flock and GNU Time. The scripts use the Python standard library.

```bash
cd files
sha256sum -c provenance/discovery.sha256
sha256sum -c provenance/confirmation.sha256
bash scripts/run.sh discovery replay
bash scripts/run.sh confirmation replay
bash scripts/run.sh rerun replay
for phase in discovery confirmation rerun; do
  cmp "outputs/$phase.tsv" "replay/$phase.tsv" || exit
done
```

Codex authored and checked this work for SCI pilot role grammar-2.
The rerun is an author check. The original model manifests and
text use CC BY 4.0. The code uses the MIT License.

## Sources

- Ehm et al. (2016), section 2.2. Elementary losses for binary
  decisions at different cost thresholds. [Paper](https://doi.org/10.1111/rssb.12154)
- Berdicevskis and Piperski (2020), sections 3.1 and 3.2. A
  primary corpus study that defines and checks when nominal
  forms and verb agreement distinguish roles. [Paper](https://aclanthology.org/2020.udw-1.4/)
- The study of agreement errors compatible with a full gain
  curve. [SCI paper](https://sciscape.io/p/86a70558182993846a966bb3b50175e6ff6421e7d2f7afe2202f978926033b04)
