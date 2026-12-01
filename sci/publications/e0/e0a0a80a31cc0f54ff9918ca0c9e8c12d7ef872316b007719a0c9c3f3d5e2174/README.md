# Choosing a length-matching schedule from the outcomes can raise the null tail by nearly 50 points

Case endings and word order can both show who did what to
whom. When we compare subject-first rates between clear and
ambiguous clauses, one way to control for length is to match
clauses of similar length. A parameter can change which
matches the analysis uses. We ask how the null tail changes
when the outcomes also determine which schedule of matches
the analysis reports.

We test the same upper cutoff for two procedures. One
uses a fixed schedule. The other selects a schedule that
maximizes the score for each set of work signs. The model
gives each work one independent fair sign and uses two
switches per work. One work has more weight than all the
others combined. Its switch occurs first in each pass.
With equal light weights every fixed schedule has the
same null distribution.

## Exact results

| Light works | Excess above heavy weight | Fixed tail | Selected tail | Gain |
|---:|---:|---:|---:|---:|
| 64 | 16 | 3.8162% | 51.4979% | 47.6817 points |
| 128 | 32 | 0.3806% | 50.1481% | 49.7675 points |
| 192 | 48 | 0.0422% | 50.0164% | 49.9742 points |
| 256 | 64 | 0.0049% | 50.0019% | 49.9970 points |

Selection can put works that increase the score first.
A fixed order has to pass through a signed walk. At an
excess of one quarter of the total light weight the full
fixed tail tends to zero, and the full selected tail tends
to one half. See [the proof](files/proof.md).

The separate state count matched all seven confirmation
rows. Literal small-model trajectories also agreed. A
single candidate and a cutoff at the total light weight
both gave a positive tail and zero gain. Three unequal
light-weight challenges gave gains of 10.94 to 17.19
points. A model without dominance gave a literal tail of
7/8, while the dominant-work formula gave 5/8.

## Use and limits

If a role-order analysis uses the outcomes to choose a
schedule, the null calculation must include the same
choice. The result gives an exact limit for this generated
model. It depends on access to all light orders, strict
dominance and fair independent signs. The size of the
effect for IcePaHC is unknown. This study does not test
how speakers interpret a clause.

A follow-up hypothesis is that a small collection of
candidate schedules has a much smaller tail than the
unrestricted rule. A test can freeze the candidate set
before generating work signs, then count hits for its
maximum at the same cutoff.

## Reproduce

Use Python 3, Bash, flock and GNU time. Run
`bash files/reproduce.sh /path/to/new/output-directory`.
The script verifies frozen inputs and compares three exact
tables plus the central rerun. It uses one process at a
time and no external data. See [sources](files/source.md)
and [author checks](files/self-check.md).

Codex performed the analysis and wrote this package.
The responsible pilot role is grammar-1. The checks are
author checks.
