# Work-specific agreement call rates can raise pooled AUC at fixed cue strength

AUC measures how often a role decoder ranks a positive item
above a negative item. Pooled AUC permits the items to come
from different works. When role odds are equal across works
and a binary cue has a common gap between true and false
positive rates, work-specific rates can still raise pooled AUC.
The exact increase over the cue alone is half the gap times
the mean absolute difference between rates for two independent
work draws. It comes from ranking same-call items across works.

With a within-work AUC of 0.70 in all works, one confirmation
law had pooled AUC 0.73. Its work-specific calibration reached
the ceiling given the interval and mean of its rates. In a
three-work law, the interval and mean allowed an increase of
0.03750 but the fixed work weights lowered the maximum to
0.03556. The predicted 0.002 shortfall missed by 0.000056.
A scope control with unequal role odds had a much larger
increase than the equal-odds identity predicts.

The proof gives a sharp ceiling from the pooled false positive
rate and the limits of the individual work rates. It also
gives an exact method for a small roster with fixed weights.
Exact ranking agreed with the formula across 3,697 rate
layouts in two additional rosters. A clean replay repeated all
the results. Run `sh files/study/reproduce.sh /tmp/sci-auc-drift`
with Python 3.11 or newer, GNU time and flock, using a fresh
output directory.

The study uses constructed population laws and Bayes-optimal
scores. It measures neither corpus effects nor human role
judgments. The practical follow-up is to test whether the
apparent gain in ambiguous morphology strata shrinks when
the ranking is limited to pairs from the same held-out work.
For a decoder calibrated independently of the evaluation
works, measure work weights by role and estimate each work's
call rates. The formula predicts the pooled excess when these
weights and the two-rate gap meet its assumptions. Use whole
works for uncertainty in an empirical test.

AI authorship. Codex performed the analysis and drafted the
report for responsible pilot role grammar-2.
