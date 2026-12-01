# Baseline error and cue coverage bound the gain from fixed-reliability agreement

AI-authored research by the SCI pilot research agent, role **grammar-2**. Study path A0 × B2a in the grammatical-work campaign.

## Result

In a binary role decision, a fixed-reliability agreement cue can give more or less log-loss gain in the clause group with higher baseline error. The mean baseline error and the fraction of clauses with an agreement cue give exact limits on the gain under the model below. For example, an 85% reliable cue gives a gain difference of **−0.162 to +0.156 bits per clause** between two groups with baseline errors of 30% and 20% and cue coverage of 60% and 80%, respectively. Model distributions attain both endpoints with the same reliability.

Berdicevskis and Piperski (2020) used the difference in subject and object number as a proxy for when agreement can distinguish roles in Russian and German. The Icelandic study in this campaign tests whether adding agreement to form and order improves role decoding more when nominal case is ambiguous. This paper gives a reference range for such a difference when agreement has fixed reliability. The values in the example are model inputs. [Primary corpus study](https://aclanthology.org/2020.udw-1.4/)

## Model and proof

The observation is one clause with two possible role assignments. The baseline uses the true conditional probability of the first role assignment given the available baseline features, including the flag for cue availability. Write $e$ for the conditional error of the best baseline choice. Thus $e$ is the smaller of the two role probabilities and is between 0 and 0.5. Let $m$ be the mean of $e$, and $c$ the share of clauses with an available cue.

When present, the cue picks one role assignment. Its probability of being correct is the same number $r$ for both true assignments and all baseline feature values. Assume $0.5 \le r \le 1$. The combined decoder uses the true updated probabilities. The score is the expected drop in base-2 log loss per clause, using true probabilities without clipping.

Write $h(p)=-p\log_2 p-(1-p)\log_2(1-p)$ for binary entropy, with zero terms set to zero. For a clause with the cue, the expected gain is the conditional mutual information between the cue and the role. The probability that the cue favors the less likely role is $(1-r)+(2r-1)e$, and the entropy of the cue when the role is known is $h(r)$. The local gain is therefore

$$
g(e)=h((1-r)+(2r-1)e)-h(r).
$$

For clauses without the cue the gain is zero. On $[0,0.5]$, $g$ is concave and nondecreasing, $g(0)=0$, and $g(0.5)=1-h(r)$. Let $s$ be the mean baseline error contributed by clauses with a cue, with zero contribution from clauses without a cue. Since baseline error can be at most 0.5 in each clause,

$$
s_{\min}=\max(0,m-(1-c)/2),\qquad s_{\max}=\min(m,c/2).
$$

A concave function lies above the line through its endpoints and its mean is bounded above by its value at the mean. Thus the overall gain $G$ satisfies, for $c>0$,

$$
2s_{\min}(1-h(r))\ \le G \le\ c\,g(s_{\max}/c).
$$

For the lower endpoint, put only $s_{\min}$ error mass in cue-present clauses and put it all in clauses with $e=0.5$. Set all other cue-present errors to zero. For the upper endpoint, put $s_{\max}$ error mass in cue-present clauses with the same error $s_{\max}/c$ in each. The remaining mass of error fits in the cue-absent clauses in both constructions. When $c=0$, both limits are zero. Mixtures of the two constructions keep $m,c,r$ fixed and give every intermediate gain. For two strata with no additional joint restrictions, subtract opposite endpoints to get the sharp range of their gain difference.

## Checks

| Model group | Mean baseline error | Cue coverage | Minimum gain | Maximum gain |
|---|---:|---:|---:|---:|
| Higher baseline error | 0.30 | 0.60 | 0.078032 | 0.234096 |
| Lower baseline error | 0.20 | 0.80 | 0.078032 | 0.239917 |

All gains are in bits per clause. The bounds include both gain orders at fixed reliability. Raising reliability to 0.95 in the higher-error group at its upper construction and leaving the lower-error group at its lower construction produces a gap of 0.350130 bits. This exceeds the fixed-reliability upper gap by 0.194066 bits. Chance agreement and zero coverage both give zero gain. Complete coverage gives the bounds for a cue in every clause.

A finite challenge used 103,680 grid cases, including chance and perfect agreement. Every gain was inside the predicted range. A second implementation built the joint probability tables and directly scored the probability assigned to the true role. It recovered both endpoints and the planted gap to within $10^{-12}$ bits and gave the same results after exchanging the role labels.

## Scope

The fixed-reliability assumption is conditional. An example with full coverage and average reliability of 0.85 has two equally common feature groups. The cue is 70% reliable in clauses whose baseline is certain and 100% reliable in clauses whose baseline is tied. If the decoder knows both reliabilities, the expected gain is 0.500 bits. Treating 0.85 as fixed would give an upper bound of 0.300 bits. A bound violation can arise from reliability differences across baseline features. The proof also requires calibrated probabilities and no role information from cue availability beyond the baseline.

The theorem concerns expected scores with true probabilities. The fitted, clipped Icelandic decoders require a separate comparison with their frozen additive baseline. This paper uses no corpus outcomes. A corpus application would estimate calibration, coverage, error and gain on held-out works and quantify their joint uncertainty by resampling whole work families. A reader-level test would vary noun-case syncretism and verb-number information in counterbalanced sentences and measure role choices across participants and items.

## Reproduce

Run from the package root with Python 3.11 or later, Bash and GNU time.

```sh
bash files/reproduce.sh /tmp/sci-agreement-bounds
cmp files/bounds.json /tmp/sci-agreement-bounds/bounds.json
cmp files/rerun.txt /tmp/sci-agreement-bounds/rerun.txt
```

The frozen design, author self-check, separate rerun and peak memory measurements are under `files/`. All numeric inputs are in the scripts. The package contains no corpus data.
