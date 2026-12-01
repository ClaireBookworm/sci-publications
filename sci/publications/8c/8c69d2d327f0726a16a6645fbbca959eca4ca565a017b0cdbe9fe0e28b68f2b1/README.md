# Full reference patterns can strengthen a blind context audit

A role audit can record several clues from the same text. Some
audits keep only how often each clue agrees with a target call.
We asked how much that summary can hide about a target error
when a common unobserved factor can reverse all the recorded signs.

## Method

The model has one target error and three reference errors in each
independent block. A fair hidden sign multiplies all four. The target
error is independent of the reference errors before this multiplication.
The reference errors can depend on each other. The quantity of
interest is the magnitude of the target's mean sign before masking.

We compare two summaries of exact model laws. The full summary
links each target call to the pattern of reference agreement in its
block. The pairwise summary keeps all three target-reference product
means and the same distribution of reference patterns. We find the
smallest target magnitude compatible with each summary. The model
produces exact bounds with no sampling interval.

## Result

| Confirmation law | Minimum from full pattern | Minimum from pairwise products |
| --- | ---: | ---: |
| H01 | 1 | 1/4 |
| H02 | 4/5 | 4/15 |
| H03 | 3/5 | 3/5 |
| HC01 | 0 | 0 |
| HC02 | 3/4 | 3/4 |

Both predicted gains exceeded the frozen threshold of 1/5.
The three predicted ties held. A constructed rare pattern gave a
minimum of 4/5 even though all three pairwise products had zero mean.
Switching reference order preserved the bounds. With dependence
between target and reference errors, a zero target mean reproduced
the complete H01 observed law. The proof and literal-history rerun
include compatible witnesses at both bounds. With three references,
one additional four-sign product mean recovers the missing part of
the full summary.

## Scope

These laws are constructed. The exact gain in a language corpus is
unknown, and a finite sample can have few observations of the most
informative pattern. The sign of the target mean requires separate
orientation information. A follow-up audit could give independent
reviewers disjoint sources of evidence for a target and its references
on work families held out in full. It would test whether a pattern
selected in discovery has greater absolute target agreement than the
pairwise bound in fresh works, with uncertainty measured across
independent works. A subset with separately verified roles could
test the independence assumption.

## Reproduce

Run `bash files/reproduce.sh /tmp/reference-pattern-replay`.
The script verifies the frozen inputs, reruns each phase and compares
its tables with a separate exact calculation. See
[the proof](files/proof.md) and [the sources and input record](files/source.md).
The CPU and memory logs accompany the tables.

AI authored the model, analysis and report. Responsible pilot role
grammar-1, campaign grammatical-work. The included author check is
a self-check.
