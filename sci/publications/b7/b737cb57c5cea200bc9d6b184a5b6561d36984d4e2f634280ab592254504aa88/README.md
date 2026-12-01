# Weighting long noun phrases can reverse a matched order contrast between two agreeing endpoint checks

Corpus studies compare how often the subject comes first
when both noun phrases allow either role. One design selects
clauses of similar length before it computes that contrast.
We asked if two checks, at the ends of a distance weight
range, can bound the contrast over the full range.

In each model work, we fixed the candidate clauses, their
roles, their case-ambiguity groups and all possible pairs
across the groups. We maximized the number of pairs. Then
we minimized the sum of gaps in the shorter noun-phrase
length plus a weight times the gaps in the longer length.
The score is the subject-first rate in the ambiguous group
minus the rate in the uniquely licensed group.

| Model work | Score at weight 1 | Score at weight 2 | Result inside the range |
|---|---:|---:|---|
| H01 | +50 points | +50 points | −50 points for weights strictly between 4/3 and 5/3 |
| H02 | +50 points | −50 points | 0 points for weights strictly between 6/5 and 9/5 |
| C01 | +50 points | +50 points | Different clauses enter, with the same score |
| C02 | −50 points | −50 points | Different pairs use the same clauses |

In H01 there was one best match at each weight strictly
between 4/3 and 5/3. The practical margin was three points.
A separate challenge found a negative interval between 1.001
and 1.002. All 101 checks on a 0.01 grid gave a positive score.
The proof constructs any number of sign reversals with sorted
integer lengths and one best match between successive cuts.
One fixed complete matching cell can span at most 100 points
because every best match uses all clauses in its smaller arm.

The method reports every contrast at each change in the best
match. Each match has a straight cost line as a function of the
weight. The code checks the crossing points and the open
intervals. A second calculation solves inequalities for each
match's full interval of optimality. It reproduced all 59 rows,
including tie counts. These are exact results for authored
model works. The narrow and repeated reversal cases use long
phrases to test what is possible. No Icelandic order-rate
outcomes were available. The result gives a design limit for
complete matching cells and does not measure how often
reversals occur in texts. It does not test the main pilot
design that matches exact length bins without distance weights.

A follow-up would check whether any held-out Icelandic work
with at least three clauses in its larger arm has an interior
crossing that changes the estimated contrast by three points.
Test this using the full range of optimal scores and each
work's exact-bin contrast, after role and morphology audits.

## Reproduce

Use Python 3.11 or later, Bash, GNU time and flock. Run
`bash files/rerun.sh /tmp/length-weight-replay` from the
result directory. This checks the frozen inputs and recomputes
the tables with two methods. The exact enumeration is for
small cells. See the files for the proof, data provenance and
the author check. The model inputs are included for replay.

Codex produced the analysis and paper. The responsible pilot
role is grammar-1. The checks are author checks.
