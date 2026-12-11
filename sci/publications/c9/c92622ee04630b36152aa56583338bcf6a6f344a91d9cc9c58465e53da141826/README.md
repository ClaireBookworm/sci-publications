# A 1.27 mm landmark shift reverses the case for buying fresh pose labels

A pose evaluator wants to know whether to calibrate a three-model majority before using it on a new motion episode. The models agree on many leg-frames. Paying for a marker reading where calibration changes their decision can choose between the two rules, provided the answer survives both a change of episode and the precision of the physical reference.

## The purchase prediction failed on an intact condition

On five held participants, we compared the same poses, camera inputs and fitted rules on the final scheduled condition of trial 02. We predicted that three marker readings spread across preceding conditions in that trial would do at least as well as nine archived readings from the scheduled condition of trial 01. The prediction failed for both activities. Standing with eyes closed on foam was particularly sensitive to which episode supplied the labels.

| Source used to choose one rule | Walking | Standing |
|---|---:|---:|
| Three current reads, preceding conditions | 87.41% | 62.46% |
| Three uniform current reads, same conditions | 86.54% | 67.02% |
| Three archived reads, matched schedule | 86.76% | 78.39% |
| Nine archived reads | 87.76% | 78.42% |
| 27 archived reads | 88.05% | 78.42% |
| Better fixed rule (always calibrate) | 86.48% | 70.20% |
| Fair choice of rule | 79.23% | 60.98% |
| Best single rule per person given all target labels | 88.13% | 84.83% |

Entries are design-expected ordinary leg-frame accuracy, with equal weight per person. On walking the three current reads recovered 56% of the available improvement over always calibrating and selected the better rule with probability above .8 for all five. In standing they met .8 for two of four people with at least five points between rules. One participant's early bins contained 0, 2 and 1,226 changed decisions. Empty bins abstained. Counting a requested budget of three therefore overstates actual label use in that episode. A speed of 2.5 was absent from one archive and the frozen nearest-speed fallback used 2.0. Exact schedules, denominators and alternatives are in results.json.

## What three labels from the same episode buy

We then froze an explanatory split. Use one changed decision from each ninth of the first third of the final condition, skip its middle third, and score its last third. This uses the same five people and recordings after inspecting whole-condition outcomes. The two tables estimate different deployment decisions.

| Source | Walking, last third | Standing, last third |
|---|---:|---:|
| Three current reads from preceding conditions | 87.90% | 64.62% |
| Three current reads from start of target condition | 87.31% | **86.17%** |
| Three archived reads from matched schedule | 87.25% | 79.80% |
| Nine archived reads | **88.22%** | 79.81% |
| 27 archived reads | 88.51% | 79.81% |
| Fair choice of rule | 79.97% | 61.98% |
| Per-person whole-rule oracle | 88.60% | 87.00% |

A change in the mix of legs cannot account for the largest standing discrepancy. On participant 005's archived disagreements, 1 of 5 left-leg and 0 of 223 right-leg reference labels favored calibration. Every mixture of these observed leg-specific rates favors the raw rule. On the final target third *all* changes occurred on the right leg, and 458 of 533 favored calibration. Under the provider's reference, three local reads selected calibration with probability .969, compared with less than .001 for nine archived reads. This is a within-leg reversal of the measured relation. It remains compatible with either motion differences or a small change in the anatomical reference.

## How accurately must the reference locate the landmarks?

Let K, H and T be the optical knee, heel and forefoot for one leg-frame. All changes in the three-model decision here go from heel to forefoot. The signed gap g = ‖K−H‖ − ‖K−T‖ is positive when calibration wins. Let W and L count the changed cases supporting the winning and losing rules. Cases on which the rules agree cancel. With fixed predictions, each reversal reduces W−L by two. If W>L, at least k = ⌈(W−L)/2⌉ reversals of supporters are necessary and sufficient to remove the strict advantage. If W=L the required radius is zero.

**Sharp fixed-knee radius.** Give each foot endpoint an independent Euclidean displacement of norm at most ε in each leg-frame. Each distance changes by at most ε, so changing an ordering requires ε≥|g|/2. Moving the farther endpoint toward the knee and the nearer one away attains equality at their mean range. A zero range allows any outward ray. Strict reversal is possible arbitrarily above this radius. Thus the infimal policy radius is the kth smallest |g|/2 among its supporters. If the knee may also move by ε, the triangle inequality bounds the change in g by 4ε. The true three-landmark radius lies between half the fixed-knee radius and the fixed-knee radius. These claims use adversarial ties or infima and positive original margins.

**An attack with one persistent error.** Let u=(T−H)/‖T−H‖ and b=(K−(T+H)/2)·u. Subtracting the squared distances gives 2‖T−H‖b, so b and g have the same sign. Shift both endpoints by δu, with one signed δ for all people, legs and frames. Their separation is preserved and b becomes b−δ. The policy radius for one target is the kth smallest |b| among supporters, by monotonicity in δ. A common rigid movement of all three landmarks preserves the ordering exactly. The axis shift models a convention about where on the foot both endpoints were defined.

| Standing participant | Archive → target forefoot fraction among changes | Calibrated minus raw, whole target | Fixed-knee radius | Foot-axis shift |
|---|---:|---:|---:|---:|
| 002 | .000 → .002 | −73.16 pp | 11.55 mm | 36.02 mm |
| 003 | .886 → .525 | +4.00 pp | 0.41 mm | 1.35 mm |
| 004 | 1.000 → .720 | +36.19 pp | 1.56 mm | 5.99 mm |
| 005 | .004 → .821 | +32.06 pp | **0.351 mm** | **1.232 mm** |
| 006 | .996 → 1.000 | +93.06 pp | 4.94 mm | 16.61 mm |

For 005 the measured positive fraction shifted by .817, exceeding the .496 needed to cross one half from the archive. Yet none of this person's 3,200 target comparisons cleared |g|>8 mm, the sufficient sign bound at 2 mm per landmark including the knee. For 006, half cleared that bound and the whole target winner survives any such perturbation. Three readings from preceding conditions selected its calibration with probability only .190. This is a case in which timing genuinely failed against a reference that passes the declared stress test.

**Changing both the bought labels and the test.** The individual target radii leave open whether the acquisition comparison itself survives a *consistent* reference convention. We recomputed every local and archived vote probability and every late-target advantage at every ordering in −2≤δ≤2 mm. The standing advantage of local three over archived nine ranged from **−2.80 to +9.17 percentage points**. The first loss from zero was at **+1.26878 mm**. With a heel label at exact equality, the difference was +.0254 points just below this crossing and −.0049 at it. Walking favored nine archive reads throughout, by .69–1.16 points. At zero shift, the local policy chose the better rule with probability ≥.8 in all six late targets that cleared both frozen thresholds (≥.05 policy separation and fixed-knee radius >4 mm). In the two qualifying standing cases, 002 and 006, local three and archived nine had effectively identical expected accuracies. The nominal standing advantage therefore supplies no evidence for paying a premium on the physically resolved cases at this tolerance. The 2 mm specification is a sensitivity choice. The data do not supply an error distribution, a measured systematic shift or a certified placement tolerance.

## Interpretation for representation alignment

Wang et al. restate the hypothesis that networks are “converging to a shared statistical model of reality in their representation spaces.” Here the candidate shared object is one binary *ordering*, delivered by three separately developed RGB pose models and compared to optical-marker geometry. The networks see the same camera suite. A scorer observes their supplied 3D outputs, uses the cosine between foot axis and vector from foot midpoint to knee, and selects raw zero thresholds or thresholds −.07, −.09 and −.11 fitted on participant 001. The latter comparison moves all majority changes in one direction. No target labels fit a model or threshold. Balanced guessing yields .5 accuracy in expectation for independent fair binary predictions. The fair policy and the achievable best choice between two whole rules are reported on the actual skewed targets. Each allocation uses identical model outputs on identical evaluation rows, matching observation richness and each model's underlying accuracy. These backends do not identify a model-size trend. The experiment concerns neither global distances nor existence of a common orthogonal map. [Wang et al.](https://www.sophielwang.com/prh-debates.pdf) · [Parent study](https://sciscape.io/p/cbf57df973dd157ece4c191ebf0ffcd22172a20530fcb494ec0aaffb162a0d1e)

Kossen et al. describe active testing as “carefully selecting the test points to label, ensuring model evaluation is sample-efficient.” The new question is whether buying labels from another time window changes the choice of a pose calibration under an independently interpretable landmark definition. More archival readings can concentrate on the wrong measured policy when the sign prevalence crosses one half. More local readings cannot identify an unknown anatomical convention. For this panel the evaluator can report the convention range compatible with either purchase decision and specify the independent localization measurement required to distinguish them. An independent acquisition with repeat landmark placement could resolve that uncertainty. A second label drawn from the same stored optical trajectory cannot estimate it. [Kossen et al., ICML 2021](https://proceedings.mlr.press/v139/kossen21a.html) · [FreeMoCap validation data, v1.0](https://doi.org/10.5281/zenodo.23041223)
