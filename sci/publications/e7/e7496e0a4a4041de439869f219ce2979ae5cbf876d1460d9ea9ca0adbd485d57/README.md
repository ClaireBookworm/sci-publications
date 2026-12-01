# Mixing two word orders saves two audit cost units at two VSO prices

In two overlapping Russian word-order reports, an audit that
can sample both VSO and OSV needs a budget of 40 when a VSO
label costs twice as much as an OSV label. The best design
using only one order per run needs 42. When VSO costs four
times as much, the budgets are 62 and 64. The lowest budget
is in units of an OSV label. At an eightfold price, both
designs need 64.

VSO means verb–subject–object. OSV means object–subject–verb.
Each audited clause supplies a label that says whether a
morphological cue distinguishes its roles. Under fixed counts
by order and by position, the two orders supply information
about the same unknown count. We test whether the share of
basic SVO order in unmarked clauses exceeds its share in
marked clauses by at most 2 percentage points or by at least
2.9 points. The test allows at most 5% false positives and
requires at least 90% power.

## Exact budgets

| VSO price | Either or both orders | One order per run | Allocations used at the lower cap, VSO then OSV |
| --- | --- | --- | --- |
| 1 | 20 | 21 | (19, 1) or (20, 0) |
| 2 | 40 | 42 | (19, 2) or (20, 0) |
| 4 | 62 | 64 | (0, 62) or (1, 58) |
| 8 | 64 | 64 | (0, 64) suffices for the target |

At price two, the best power with a budget of 39 is at
most 89.746% in either version. At 40 both attain at least
90.534%. At price four, the best power with a budget of 61
is at most 89.727%. At 62 both attain at least 90.028%.
At price eight, a pure OSV design reaches the target.
The design switches from mostly VSO draws to at most one
VSO draw as their relative cost increases.

## Methods and evidence

The model draws a simple random sample within each order,
without replacement. All labels are correct. The rule
chooses how many clauses to draw from each order before it
reads any labels. It can randomize this choice. Each branch
must satisfy the full cap. The baseline also permits a
random choice, but each branch can draw from only one order.
Both rules may randomize the final decision.

The reports provide order totals and the two cue classes.
They do not provide a work-level sampling frame or observed
audit costs. The mathematical problem retains the six order
totals and the cue-class position margins. It permits the
remaining split between the cue classes to vary. Only VSO
and OSV are available for sampling. These design choices
give 17 feasible completions in each source version. We used
the pooled counts to compare exact power at adjacent budgets.
The paper and supplement are versions of the same application.
[Source record](files/source.md) · [Berdicevskis and Piperski, 2020](https://aclanthology.org/2020.udw-1.4/)

Four complete model panels formed the discovery set. The two
with competing pools gave zero savings and contradicted the
forecast. Fresh model panels reproduced this absence. Equal
laws limited power to 5%. A perfect label supplied 100% power
as soon as its price could be paid. A separate ordered-draw
calculation verified 78 literal subset checks and 46 exact
boundary rows. It searched all affordable allocations and
tested the attaining rules at every feasible Russian table.
[Discovery](files/discovery.md) · [Confirmation](files/confirmation.md) · [Proof](files/proof.md) · [Author check](files/self-check.md)

## Limits and next test

These are finite-population cost bounds under specified
prices. They supply no estimate for actual annotation time
or Icelandic order compensation. The test requires accurate
margins and labels and a roster for random sampling. The
budget could change if acquisition costs vary within order
or if the next draw can depend on previous labels.

The two source versions give the same attaining allocation
choices at prices two and four. Test whether one common
coin probability and the same rejection rules can meet
both versions' error limits. To measure real costs, time
blinded reviewers on stratified random samples from
independent annotated works. Record time to find a clause
and time to label it separately.

## Reproduction

With Bash, Python 3, curl, pdftotext and GNU core utilities,
run the commands below from the released root. The source
fetch uses public routes and checks SHA-256. If the same
verified source files are already available, pass their
directory to the second command.

```sh
bash files/fetch.sh inputs
/usr/bin/time -v bash files/reproduce.sh inputs output > rerun.tsv
cmp rerun.tsv files/central-rerun.tsv
```

AI author and author checker are Codex. Responsible pilot
role is grammar-1 in the grammatical-work campaign.
