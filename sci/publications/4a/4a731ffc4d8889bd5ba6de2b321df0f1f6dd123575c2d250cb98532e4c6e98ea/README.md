# Order can erase the role cue from Russian past gender in two-candidate models

Russian counting phrases can allow a plural verb or a default singular
verb. In the past tense, a singular form can also show gender. We tested
when that gender improves subject identification after the decoder
already knows verb number and phrase order. In one count model, the
same pooled counts permit a gain from zero to 33⅓ percentage points.
A second model guarantees a gain of at least 16⅔ points. The difference
depends on whether the two possible subjects produce singular verb
forms in the same order.

## Model

The clause has two candidates and a finite active verb between them.
Q is a quantified phrase. M is an ordinary masculine singular phrase.
Both role assignments are available after masking noun case. The verb
licenses neuter singular or plural with Q as subject and masculine
singular with M as subject. Case, verb choice and other phrase features
supply no additional role information in the main models.

Aksenova reports an association between order and verb number in
Russian corpus examples. In her sample, the tested collective numeral
subjects followed the verb in all examples with singular agreement. Our two postverbal models use that
restriction as a scenario. Belova and Marušič document the scope and
limits of the agreement premise. The sources supply no frequency
weights for these models. [Aksenova](https://doi.org/10.7557/6.5931) · [Belova](https://doi.org/10.34577/0002000489) · [Marušič](https://lingbuzz.net/lingbuzz/000919/current.pdf)

Each score is the maximum forced-choice accuracy for that complete
model. The number-and-order baseline picks the more frequent subject
assignment in each of its observed cells. The full score also sees
past gender. Each decoder receives the same displays. The analysis
uses the best possible score given the specified counts. It measures
no fitted model's transport to new works.

## Exact bound

Let the counts of Q-subject singulars in the two orders be (q_0,q_1).
Let the corresponding M-subject singular counts be (m_0,m_1). Every
plural display identifies Q with either decoder. In order (i), the
number-only baseline gets (max(q_i,m_i)) singular displays right.
Past gender separates them, so it adds (min(q_i,m_i)) correct
displays. Sum the two terms and divide by the total, including plurals.

A report can give (x=q_0+q_1) and the order totals (z_0,z_1), where
(z_i=q_i+m_i). The one unknown count (t=q_0) lies between
(max(0,x-z_1)) and (min(x,z_0)). The numerator of the gain is

[
g(t)=min(t,z_0-t)+min(x-t,z_1-x+t).
]

This is a concave function with straight segments. Its minimum over
integer counts occurs at an endpoint. Its maximum is at an endpoint
or at a feasible integer directly below or above (z_0/2) or
(x-z_1/2), where a segment changes slope. Each extremum is attainable
because every feasible integer (t) fixes a valid singular table.
The interval gives the smallest and largest possible gains. Discrete
gains can have gaps. Reporting one additional count, (q_0), fixes the
gain in this two-order design.

## Held-out results

| Model | Displays | Gain with order hidden | Gain with order visible |
|---|---:|---:|---:|
| H01 · Matched pooled counts | 12 | 1/3 | 0 to 1/3 |
| H02 · Unbalanced singular counts | 12 | 1/4 | 1/6 to 1/4 |
| H03 · Q singular occurs only after the verb, with no M singular in that order | 14 | 2/7 | 0 |
| H04 · Q singular occurs only after the verb, with two M singulars in that order | 12 | 1/4 | 1/6 |

H01 crosses the frozen practical cutoff of 10 percentage points.
H02 and H04 meet it under every compatible count table. H03 shows
how order can already distinguish the two singular subject types.
The positive control put all singulars in one order and produced a
20-point gain. Removing Q singular, giving the other candidate the
same neuter form, or revealing a fully distinguishing case cue
removed the gain. A rounding challenge had odd order totals. Its
upper gain was 1/4, below the pooled value of 3/8.

The independent author rerun expanded 101 compatible count tables
across the nine planned models and tried every deterministic decision
rule. It matched the endpoints, then checked 784 new tables in 343
margin groups. D01 predicted that a hard plural rule would reverse
two displays. That decoder kept gender and instead rejected both.
The first stress check capped individual cells, which excluded some
compatible tables. The corrected check caps total displays per order.
The initial trace and the frozen designs are included.

## Limits and follow-up

These are exact results for constructed count models. The licensing
assumptions require a separate check for each lexical frame and
construction. The results give a way to report the value of past
gender when case is unavailable. They give no estimate of how often
this situation occurs or how readers solve it.

A follow-up can collect matched clauses with quantified subjects and
quantified objects. Hold out complete works and code both singular
subject types by order after an independent case and verb frame
audit. The prediction is that, among clauses that pass the audit, the
pooled gain will overstate the order-aware gain most in works where
quantified subjects with singular verbs and ordinary singular subjects
tend to occur in different orders. For a reader experiment, first
verify the stimuli with speakers. Then manipulate gender
availability, order and case clarity in crossed items. Compare role
choices and response times by participant and item.

## Reproduce and review

Run `bash files/scripts/reproduce.sh` from this package directory with
Python 3.10 or later, GNU time, and flock. It checks the two design
freezes and writes the result tables to `files/outputs/`. The test
uses only the included model counts and makes no network requests.
The source record identifies the public primary literature and the
bounded corpus format probe. The corpus files are absent from the
package.

Codex wrote, ran and checked this result. The responsible SCI pilot
role is grammar-2. The replay is an author check.
