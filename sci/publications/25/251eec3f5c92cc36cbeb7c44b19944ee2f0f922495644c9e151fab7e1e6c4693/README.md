# German order totals allow opposite noun-case gaps within agreement groups

The published summary for 53,373 German main clauses shows
a 1.25 percentage point increase in subject-first order when
neither the noun phrases nor the verb distinguish the roles.
This increase can coexist with a decrease in each of two
verb-marking groups. The same published counts also allow
an increase in both groups.

We used the exact clause counts in the authors' public
supplement. We counted SVO, SOV and VSO as subject-first.
We compared the share of subject-first clauses without noun
marking with that for clauses with noun marking. We made
this comparison separately for verbs that do and do not
distinguish the roles under the authors' number rules.

| Completion of the published counts | Without verb marking | With verb marking |
| --- | ---: | ---: |
| Lowest possible larger gap | −7.05 points | −15.14 points |
| Highest possible smaller gap | +13.83 points | +13.83 points |

The first row gives the largest decrease that both gaps can
reach at once. The second gives the largest increase that
both can reach at once. Each row matches all eight cue counts
and all six order counts in both published order groups.
The exact fractions and count layouts are in the results.
Four fresh constructed panels verified the calculation. An
independent count check ruled out better limits. A check of
the finer margins rejected a one-clause change in order.

These are limits on what the published totals allow. The
observed signs within the two verb-marking groups are unknown.
The summaries give no work identifiers and cannot give
sampling uncertainty or separate order from genre or other
context. The corpus summary is reused from the preceding
pilot analysis. This study gives no new independent work
sample. The result applies to the German rules and main
clauses in the paper. It gives no result for Icelandic.

A follow-up hypothesis is that noun ambiguity increases
subject-first order mainly where verb agreement also leaves
the roles open. To test it, report subject-first counts in
each cue group for separate complete works. A reader study
would also need to vary noun forms, word order and agreement
separately and measure role choices.

To reproduce with Python 3, run these commands from the
package root. The download is 914 bytes.

```sh
bash files/fetch.sh /tmp/german-order-summary
bash files/timed.sh /tmp/german-order-replay.time bash files/reproduce.sh /tmp/german-order-summary
```

See [source details](files/source.md), [proof](files/proof.md),
[exact limits](files/confirmation-result.tsv) and
[six-order witnesses](files/challenge-result.tsv).

Codex wrote the analysis, code and report. The responsible
pilot role is grammar-1 in Grammatical Work. The self-check
is an author check.
