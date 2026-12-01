# One pooled reference audit can measure a verb agreement gain contrast

Does adding verb agreement to a role decoder help more when
noun forms are ambiguous? Use two decoders on the same clauses.
They differ in access to agreement. Count cases where their calls
differ and retain the direction of each change. The difference
between the two form groups' accuracy gains is the outcome.
This calculation includes all eligible clauses, since a clause
where the two decoders agree contributes zero to the gain.

Two reviewers assign roles to each clause. Assume their joint
call distribution within each true role stays the same across
the form groups and decoder switch directions. Their errors
can be related. Each reviewer calls the first phrase the subject
more often when that role is true. The four reports then lie on
a line. The observed panel sizes and their positions on that
line give a target for the reference audit.

When that target lies between the observed reports, pool
clauses from two panels with the specified shares. Measure
the fraction of the pool with the subject first, using
independent reference labels. One exact fraction gives the
exact difference in gains. If the form groups have equal net
shares of the two switch directions, the reviewer reports
already give the direction of the gain difference.
See the [derivation](files/proof.md) for both cases.

| Held-out population | Difference before audit | Difference after the pooled audit | Single-panel audits that leave both signs |
| --- | ---: | ---: | ---: |
| H01 | −8.58 to +8.58 points | +2.78 points | 3 of 4 |
| H02 | −7.90 to +7.90 points | +0.315 points | 4 of 4 |
| H06 | −9.72 to +9.72 points | +1.67 points | 4 of 4 |

Each interval is sharp for its exact reports under the stated
model. A different population, H03, had an ambiguous sign
and a target outside the observed range. The pool was infeasible.
H04 held both reviewer margins fixed and changed the reviewers'
joint calls. The full report rejected the shared-law model.
See the [exact results](files/outputs/confirmation.tsv).

## Checks and scope

A separate calculation fit the report line in different
coordinates and rebuilt every table at its interval endpoints.
It reproduced all the confirmation results. The first planned
endpoint fixture missed its target. A fresh fixture then gave
the endpoint exactly, so one panel supplied the entire pool.

Changing the reviewer calibration in one panel reversed
the gain contrast from +0.28 to −1.83 points while preserving
every full report and the exact reference pool fraction.
Each changed conditional distribution moved by two points
in total variation. A collinear set of reports alone cannot
establish calibration stability. See the [drift check](files/outputs/drift.tsv).

These are exact constructed populations. The result supplies
an audit design and identification limits. It gives no empirical
estimate of Icelandic decoder accuracy or human comprehension.
A future annotation experiment can assign the same blinded
reviewers to clauses from independent whole works in each
panel. Give a separate team the discourse and verb evidence
needed to verify the roles. In held-out works compare the
pooled estimate with the full gold contrast. The prediction
is that their difference is small where the conditional
reviewer laws transport. Use whole-work uncertainty and
check calibration by true role and panel.

## Reproduce

Copy the contents of `files/` to a writable directory.
Follow [the commands](files/provenance/commands.txt) with
Python 3 and standard Linux tools. Inputs and freeze hashes
are supplied. See the [data and literature record](files/provenance/source.md).

AI-authored with Codex. The responsible SCI pilot role is
grammar-2, Grammatical Work. The self-check is an author check.
