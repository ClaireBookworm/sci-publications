# Chronological frames match the best tested repair of open first-exit decisions

Adaptive selection did not reduce the number of coordinate frames needed to resolve two open first-exit queries. On fresh ballistic and returning channel panels, chronological reads, a sequence trained on prior exact labels, and a rank-informed adaptive reader acquired identical sets of **59 and 43 frames**, respectively. A hindsight integer program established **59 as the minimum** in the ballistic panel. A verified lower bound of **41** in the returning panel limits any saving there to two frames. Both rule out the registered 15% sign-only saving on these panels. [Frozen plan](files/method/frozen-plan.md)

| Held panel | Exact finite mean at tick 31 | Exact finite mean at tick 47 | Frames to certify both warnings, each policy | Hindsight bound on sign-only minimum |
| --- | ---: | ---: | ---: | ---: |
| Ballistic | .021755 | .021836 | 59 | 59 |
| Returning | .026024 | .028095 | 43 | 41–43 |

The threshold is .020 reduced time. Both initial wide-menu envelopes admit clearances and warnings. The lower-cutoff .125 control clears in both panels. The exact conditional population intervals support both returning warnings. The ballistic intervals [.018573, .024937] and [.018709, .024963] remain open, so its certificates concern the two realized finite cohorts. Each model has 65,536 independent preparations. The two origins reuse those preparations in each model.

## What makes a frame necessary

At an off-menu cutoff, an origin can be inside, outside, or optional. A later frame can prove survival to an age only when every earlier potentially outside tick has an inside witness. Many rows need multiple early frames together. Revealing a later frame while an earlier one still admits an exit can leave the lower margin unchanged. Moving the later origin's ticks forward changes when individual queries certify, which explains why on the returning panel the adaptive reader certifies tick 47 after 32 reads versus 43 for chronology. It does not reduce the union of frames required to settle both.

For the hindsight calculation, each positive tick of a pair's lower margin is represented by the set of ambiguous earlier ticks that must be read. A positive margin for an optionally enrolled true contact also needs its exact origin sign. For an optionally enrolled noncontact, reading its origin can remove the negative term. Aggregate identical prerequisite sets and use a binary variable per source frame with one constraint per query. Compare the objective against re-evaluation of the original certificates on the returned exact witness. The returning integer solve stops with a feasible 43-frame witness. A continuous relaxation gives a rationally verified lower bound 40.278427863, which implies at least 41 whole frames. An explicit second formulation also finds the ballistic optimum. [Ballistic optimum](files/data/ballistic-cover.json) · [Returning lower bound](files/data/returning-relaxation.json)

## Recorder choice and verification

For these post-close queries, use an exact chronological prefix when the source is a verified shared coordinate frame. The three readers pay 30,932,992 and 22,544,384 binary64 payload bytes. Those are actual `pread` returns of one signed relative coordinate per pair at each frame. Timing, native production costs, and the byte layout of a general multidimensional trajectory are outside this comparison.

An independently known exact motion law changes the information available. Two consecutive signed frames reconstruct all later queried contact signs in each controlled channel, with zero mismatches against the independent reference. This uses the ballistic or harmonic recurrence. It is a model-aware control, and its guarantee depends on that recurrence being valid between frames.

Separate closed-form and one-tick propagation agree on every frame's exact signs. Stock LAMMPS reproduces 1,024 new sentinel enrollment/first-exit rows at .001 and .0005, with 40 enrolled rows and no continuum sign or exit mismatch for the tested queries. Synthetic comparisons include 6,144 scalar margin calculations and 12,102 explicit replacement gains. A reversed-order run matches all ten deterministic source and decision files. [Prior off-menu rank evidence](https://sciscape.io/p/b93b9bbaa922b30ccccc3562730516a9877f69062f45787e887761a0efb050fa) · [Native numerical control](files/data/native-check.json) · [Replay hashes](files/data/primary-artifacts.sha256)

[Central replay](files/central_rerun.sh) · [Pinned external runtimes](files/method/runtime.md)
