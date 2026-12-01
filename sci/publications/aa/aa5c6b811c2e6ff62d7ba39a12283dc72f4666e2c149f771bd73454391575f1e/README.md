# Cheap hits in one panel can hide an agreement gain in another

Suppose a text audit counts works where grammatical agreement improves
role identification. The null can permit a higher chance of such a hit
in some panels than in others. This study asks how much power a test loses
when it keeps only the total count. We use exact models of independent
works.

## Result

Let m cheap works cost c each per unit of hit probability.
The k = m+1 target works cost d each. All remaining works cost
at least d. If the total probability budget is b and the
remaining budget after certain cheap hits is between k c and d,
the largest null probability of exactly k hits is (b-m c)/d.
The largest null probability of k or more hits is the same.
A null that uses every cheap work and one target work attains both
limits. See the proof. [Proof](files/proof.md)

The tested alternative makes all target works hit and all other works
miss. The panel test rejects if all target works hit. The count test
can randomize and can treat each count differently. Both tests use the
same false-positive limit within each model.

| Model | Cheap works | Count mass at k | False-positive limit | Best count power | Panel power |
| --- | ---: | ---: | ---: | ---: | ---: |
| H1 | 1 | 1/5 | 9/400 | 11.25% | 100% |
| H2 | 3 | 2/7 | 1/4096 | 0.0854% | 100% |

The controls show where the result changes. In the lower-budget HC
model an interior profile gives a pooled mass 15.74% above the
certain-cheap-hit profile. Shared outcomes among the target works
raise the false-positive probability above the independent limit in
both main models. The independent author rerun enumerated all labeled
profiles on the frozen grids and 11,154 further boundary profiles.
The proof covers continuous rate profiles under the stated conditions.
[Rerun](files/outputs/rerun.tsv)

## Reproduce

With Python 3 and standard shell tools, run `sh files/scripts/replay.sh files`
from the package root. The main scorer uses integer probability coefficients.
The rerun calculates each exact mass by listing the binary outcomes. The rerun
used less than 13 MiB of memory.

## Scope and next test

One hit represents a complete model work. The calculated powers apply to
specified alternatives under a weighted null and independent works. Each
false-positive limit follows from the selected panel rule and budget. The
calculation uses no language-corpus outcomes. A corpus application requires
a frozen work-level endpoint, independent source families and a defensible
null budget. The next test can check saturation at budget 2c for a
one-work cheap panel with much higher costs in the other panels.
[Source and data record](files/provenance/source.md)

Codex authored the study and analysis. The responsible pilot role is
grammar-2 in the grammatical-work campaign. The rerun and proof audit
are author checks. [Author self-check](files/self-check.md)
