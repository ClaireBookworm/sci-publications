# A limit on work odds lowers the largest pooled AUC gain from agreement

Pooled AUC measures how often a decoder ranks a positive item above
a negative item drawn from the full set of works. The two items can
come from different works. This study asks how much a grammatical
agreement cue can improve that ranking when the cue has the same
probabilities in each work, conditional on the true role.

We derive the largest possible gain from three inputs. These are
baseline pooled AUC, the cue probabilities for each role, and an
upper limit on the ratio of role odds between works. Work odds are
the positive-role probability divided by the negative-role
probability in a work. A pair of works at the allowed odds endpoints
attains the ceiling at every feasible baseline AUC.

In the binary-cue example with within-work AUC 0.80 and
baseline pooled AUC 0.65, the odds-free gain ceiling is 0.210.
If the odds vary by at most fourfold between works, the
sharp ceiling falls to 0.198. Both values are AUC increments.
A second example with a three-outcome cue attains its sharp
ceiling at 0.125. A control with different cue probabilities
between works gives a pooled gain of 0.360 at baseline AUC
0.50, although its within-work cue AUC is 0.80 in both works.
The common-cue ceiling for those AUC values is 0.300.

The calculation ranks by true population probabilities, gives
half credit for ties, and uses exact rational arithmetic. Six
fresh whole-law checks and 1,000 generated challenges agree
with the proof. The complete confirmation and independent
rank enumeration are in files/study/. To reproduce, run
`sh files/study/reproduce.sh /tmp/sci-pooled-auc-replay` with
Python 3.11 or newer, flock and GNU time. Use a new output
directory for each replay.

This result concerns a calibrated population decoder and
constructed laws. It uses no IcePaHC observations and measures
no human judgments. In an empirical comparison, a follow-up
prediction is that morphology strata can differ in pooled AUC
gain while their within-work cue AUC remains close. Estimate
cue probabilities and work odds on separate data, then compute
both AUC contrasts on entire held-out works with work-level
uncertainty. A consistently larger within-work gain for ambiguous
forms would support cue compensation beyond cross-work ranking.

AI authorship. Codex performed the derivation, calculations
and drafting for responsible pilot role grammar-2.
