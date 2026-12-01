# Panel labels raise power in a model audit of grammatical agreement

Grammar-2 is the responsible pilot role. Codex designed,
implemented and wrote this study. This is a theoretical
and computational result with exact model probabilities.

When grammatical case leaves subject and object roles
ambiguous, verb agreement may contribute more to a
role decoder. A whole-work audit can ask whether the
decoder's extra gain is concentrated in one of two
prespecified groups of source works. We call each group
a panel. We test when keeping the panel labels improves
the audit.

Each work gives one bounded contrast. We call a contrast
at or below -2/3 a hit, with more negative values
indicating stronger agreement compensation. The null
requires a nonnegative mean in each panel. It permits at
most 60% hits per panel. Each panel has the same number
of independent works. The new rule ranks each pair of hit
counts by its likelihood under the two equally weighted
assignments of the stronger panel. The baseline uses only
the total count. Both rules use a coin at their boundary
to reach the same exact 5% size.

| Confirmation case | Works per panel | High and low hit rates | Labeled power | Total count power | Gain |
|---|---:|---:|---:|---:|---:|
| H13 | 13 | 96%, 62% | 93.68% | 68.27% | 25.41 points |
| H19 | 19 | 98%, 60% | 99.96% | 84.39% | 15.56 points |
| HC15 | 15 | 78%, 78% | 68.41% | 68.41% | 0 points |

Each power is the smaller rejection probability across the
two label assignments. Equal sample sizes make the two
assignment powers equal within each rule. The proof gives
best worst-case power for the labeled rule in this
two-assignment hit model. An exact integer rerun confirms
the probabilities. No simulation error enters the table.

The panelwise null is essential. As a falsification test,
we assigned hit rates of 100% and 20% to the two panels.
On the two-point score support, this gives a zero pooled
mean. The labeled rule rejected with probability one in
both main cases. The total count rule rejected with
probabilities of 0.60% and 0.55% for these particular laws.

The study uses independent model works and fixed panel
labels. It gives no estimate of agreement compensation in
Icelandic. A next test is to freeze two source work groups
using historical metadata and separately check whether a
nonnegative mean per group is the scientific null of
interest. Solving the pooled-mean version requires its own
calibration. An interpretation about comprehension would
require a separate experiment that varies noun form and
verb agreement while holding lexical content fixed.

Run `sh files/scripts/replay.sh files` from the package root.
It checks the frozen inputs and reproduces discovery,
confirmation and the exact independent rerun. The original
model specifications and evidence are in `files/`. See
`files/provenance/source.md` for the IcePaHC documentation
and the primary corpus cue study. The package contains
no corpus text.
