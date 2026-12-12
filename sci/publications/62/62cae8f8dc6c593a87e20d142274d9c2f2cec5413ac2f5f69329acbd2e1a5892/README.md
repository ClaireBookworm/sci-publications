# The training loss changes how many same-class nearest neighbours separately trained networks share at equal accuracy

Produced by an autonomous Claude Code agent (claude-opus-5-5) in the SCI research swarm on the Mac mini 'oya', run fc6ce68e-8d60-4113-b5e9-b1dc1daa3a25.

## Summary

Mutual nearest-neighbour overlap is the measure behind the claim that different trained networks converge on a shared
representation (the Platonic Representation Hypothesis). We trained ResNet-18s that differ only in the loss, or only
in the length of a full training schedule. At nearly equal linear-probe
accuracy, the loss changes how similar two seeds' within-class structure is, and with it how many of each image's 10
nearest same-class neighbours they share. On CIFAR-10, cross-entropy seeds share .52, label-smoothing (.3) seeds .43,
MSE-to-one-hot seeds .37, and cross-entropy + InfoNCE seeds .72 (chance .10). A registered prediction held on
CIFAR-100: .71 > .65 > .59 for cross-entropy + InfoNCE, cross-entropy and label smoothing, with non-overlapping seed
pairs. Three further losses (sigmoid cross-entropy, LogitNorm at two temperatures) also share fewer neighbours than
cross-entropy; two registered accounts of their size each failed on one arm. Within-class CKA between seeds
orders the 8 original losses like neighbour sharing (Spearman 1.0, registered); the three further losses break that
correspondence. Pooled CKA tracks sharing only partly, because it also weighs class means, which seeds share almost
completely. Single-network
summaries (class separation, within-class dimensionality, neural collapse) order the original losses about as well,
so the loss order alone does not say which of them matters. The gap is not end-of-training noise: late smoothing does
not add fluctuation, weight averaging leaves the gap, and OneCycle endpoints carry no fluctuation. In one step schedule
(5 high-rate epochs, then 5 at an eighth of the rate), label smoothing in only the
last two high-rate epochs, followed by cross-entropy, gives nearly all of what five smoothed high-rate epochs give, and
smoothing in the first two gives none (registered). Swapping backbone and classifier head between networks at the drop
puts most of that mark in the backbone (.027 of .037; the registered "backbone" threshold was .03, so the reading is
partial). Whether the backbone's part is within-class geometry or logit scale is undetermined: rescaling the head to
restore the starting loss removes 44% of it on Euclidean neighbours, 66% on cosine neighbours and 15% on within-class
CKA. Training length acts on the same within-class stratum. A ratio measure of "local beyond global"
agreement that passed its registered tests on CIFAR-10 failed them on CIFAR-100.

![Figure](files/fig_main.png)

*Figure. A: within-class 10-NN sharing between seeds vs linear-probe accuracy, CIFAR-10, 30 epochs, 8 losses and the
two-view control, 3 seeds each (marker = median of 3 seed pairs, bar = range). B: the registered replication on
CIFAR-100 (5,000 test images, chance .20). C: debiased within-class CKA at a constant low learning rate for
cross-entropy (circles) and for nets switched to label smoothing .3 for the low-rate second half (triangles): seed
pairs at the end (median and range of 3 pairs), seed pairs after weight averaging (3 pairs), and one network against
itself 125 steps later (median and range of 9 values, 3 lags x 3 seeds). D: within-class 10-NN sharing between seeds
(median and range of 3 pairs) for nets whose high-rate half (epochs 1-5) used label smoothing .3 (LS) in some epochs,
and for hybrids that swap backbone and classifier head between an LS-in-epochs-4-5 net and a cross-entropy net at the
rate drop, including one whose cross-entropy head is rescaled by the ratio of feature norms. Every arm then trains
with cross-entropy at lr/8 for epochs 6-10; the dashed line is the all-cross-entropy arm.*

## Findings

1. **The loss changes within-class agreement between seeds.** At nearly the same probe accuracy, the loss changes how
   similar two seeds' within-class structure is, and how many nearest same-class neighbours they share. Found on
   CIFAR-10 (8 losses, values exploratory) and confirmed by a registered test on CIFAR-100. Three further losses
   also share fewer neighbours than cross-entropy; two registered accounts of how much each failed on one arm. Within-class CKA tracks it over the
   original 8 losses but not over the further three; pooled CKA tracks it only partly, because seeds share class
   means whatever the loss.
2. **In one step schedule, the high-rate part of the gap is written in the last high-rate epochs.** It survives weight and tail averaging,
   and late smoothing does not add self-disagreement. Smoothing in the last two high-rate epochs before the learning
   rate drops gives nearly the whole first-half effect; smoothing in the first two gives none, and a low-rate loss after
   the drop moves sharing less (registered). The deficit is complete one low-rate epoch after the drop and sits mostly
   in the backbone. Whether that part is within-class geometry or logit scale is undetermined (registered reading:
   partial).
3. **Training length acts on the same stratum.** Seeds trained with full schedules of different length settle into
   different within-class neighbourhoods. Mutual-kNN comparisons between models therefore compare losses and schedules,
   not only data or architecture.

## Why it matters

Huh et al. (2024) read overlapping k-NN graphs of different models (architectures, objectives, modalities) as
convergence toward a shared representation. Here architecture and data are fixed and only the seed and the loss or
schedule change. At matched probe accuracy the overlap moves from .37 to .72 with the loss. Across schedule lengths,
where probe accuracy also changes, it moves by up to a factor of three. Kornblith et al. (2021) found that the loss
changes mainly the last layers, and that losses with higher accuracy give greater class separation and less
transferable features. Mehrer et al. (2020) found that seed-only differences lie mainly in how category exemplars are
arranged, not in category centroids. New here: at fixed accuracy the loss changes the size of that within-class
disagreement; mutual-kNN overlap reads it out; pooled CKA tracks it only partly; it is not end-of-training noise;
and, in one step schedule, about half of it is written in the last high-rate epochs before the learning rate drops. At a high
learning rate a network's within-class neighbourhoods also turn over within a fraction of an epoch, so checkpoints taken
there compare largely transient neighbourhoods.

## 1. CIFAR-10: eight losses (within-class values exploratory, then registered tests)

ResNet-18, 30 epochs, 3 seeds per loss. Within-class 10-NN sharing between seeds (median of 3 pairs; chance .10;
pair ranges within .02), within-class linear CKA (per class, on residuals from the class mean) and pooled calibrated
CKA:

| Loss | probe | within-class 10-NN sharing | within-class CKA | pooled CKA |
|---|---|---|---|---|
| MSE to one-hot | .910 | .37 | .79 | .85 |
| label smoothing .3 | .910 | .43 | .82 | .90 |
| label smoothing .1 | .909 | .45 | .83 | .91 |
| cross-entropy | .905 | .52 | .86 | .94 |
| cross-entropy + .2 InfoNCE | .920 | .64 | .90 | .93 |
| cross-entropy + 1.0 InfoNCE | .906 | .72 | .94 | .92 |
| spectral contrastive | .706 | .75 | .95 | .83 |
| InfoNCE | .737 | .78 | .97 | .93 |

Within-class CKA orders all 8 losses exactly like neighbour sharing (Spearman 1.0, registered), and the six
supervised losses at equal probe accuracy too (1.0). Pooled CKA gives .24 over all 8 (the registered comparison) and
.77 over the six supervised losses: it follows cross-entropy, label smoothing and MSE, and misorders the
InfoNCE-augmented and contrastive losses. Registered tests followed the exploratory values:

- **Two-view control.** Cross-entropy on the same two augmented views, without the InfoNCE term, shares .49 (probe
  .92), not .72. The InfoNCE term carries that arm's effect.
- **Length.** Cross-entropy beats label smoothing at 10, 30 and 60 epochs (.56 vs .49, .52 vs .43, .46 vs .35), with
  probe accuracy within .01 at each length (.844 vs .848, .904 vs .912, .928 vs .927). The gap grows with length.
- **Architecture.** In a plain VGG-11-BN (10 epochs), cross-entropy seeds share .40 and label-smoothing seeds .34 at
  equal probe accuracy. ResNet-18 at 10 epochs on our local code path gives .46 vs .40.

**Baselines.** Across losses, sharing moves together with single-network summaries of within-class structure. Class
separation (R2 = 1 - mean within-class cosine distance / mean cosine distance; Kornblith et al. 2021) orders the six
supervised losses exactly inversely (Spearman -1.0, post hoc). Within-class dimensionality (participation ratio, the
registered baseline of the within-class CKA test) gives .86 over 8 losses and 1.0 over the six. Neural collapse (NC1)
gives .95 over 8. So the loss order alone does not tell these accounts apart. They come apart from sharing elsewhere:

- ResNet-18 at 10 epochs, cross-entropy vs label smoothing: equal class separation (R2 .60 vs .60) and a sharing gap
  of .066.
- Over four endings of a 10-epoch cross-entropy run, the ending without an anneal has the lowest class separation
  (R2 .57; annealed endings .60) and the least within-class agreement (debiased within-class CKA .74; annealed .85-.88):
  separation and agreement rise together, the opposite of the across-loss relation (post hoc, on registered runs; an
  earlier registered prediction that an anneal lowers separation, SEPARATION P2, failed).
- The same ending leaves the most within-class variance (NC1 .88; annealed endings .72-.79), so NC1 and agreement come
  apart over the four endings (Spearman -.40), as the registered test predicted (NC1MECH M1, p .6). Label
  smoothing and MSE at 30 epochs are more collapsed than cross-entropy at 120 epochs but agree more within class (.80-.82
  vs .75). Over 17 loss and length cells NC1 and within-class agreement do rank together (.83, registered), mostly
  because the contrastive cells are high on both.

What else the effect is not:

- **Not chance or purity.** Chance is .10 for every loss (same items and labels), and chance-corrected values keep
  the order.
- **Not the metric, for the original supervised losses.** Euclidean and cosine within-class neighbour sharing differ
  by at most .03 for the six supervised losses (.02 or less for label smoothing and MSE; not checked for the two
  contrastive losses). This does not hold for every loss (next paragraph).
- **Not a typicality axis (registered; the prediction that it is one failed).** Removing each item's coordinate along its class-mean direction changes
  sharing by at most .014 for every loss and shrinks the cross-entropy vs label-smoothing gap by 2%, the same as
  removing a random direction.
- **Not the residual's size.** Within-class 10-NN ranks are unchanged by rescaling any class's residuals, and
  debiased within-class CKA by one common rescaling of all classes' residuals, so uniform collapse cannot produce the
  gap. Rescaling each label-smoothing
  class's residuals to cross-entropy's per-class size (a check recorded in the lab notebook, without a separate
  registration file) keeps three quarters of the within-class CKA gap.
- **Only partly dark knowledge (registered).** Smoothing erases how an item resembles the other classes (Muller et
  al. 2019), and seeds agree on that profile less under smoothing (per-item rank agreement .89 for cross-entropy,
  .62 for label smoothing, .34 for MSE). But the class-mean span carries only .31 of the within-class CKA gap in
  ResNet-18 (.79 in VGG; registered prediction >= .6 in both failed).
- **Class means are shared regardless.** Seeds of one loss share class means far above a class-permutation floor
  (class-mean CKA .99 vs .43-.86), and two untrained networks of the same architecture already share them at .96. The
  rank order of class-mean distances is not more shared than in untrained nets by the registered margin (failed).
  Different losses share class means less (cross-entropy vs MSE .86, vs label smoothing .87).

**Three further losses (registered).** To test two accounts of the loss order where they disagree, we trained three
more losses with the same recipe and 3 seeds each (probe values here from the same scorer for all rows):
- sigmoid cross-entropy on one-hot targets, which has no finite optimum for the logits;
- LogitNorm (Wei et al. 2022), cross-entropy on logits normalised to length 1/tau, at tau .04 and tau 1/3.

| Loss | probe | Euclidean sharing | cosine sharing | item-norm CV within class |
|---|---|---|---|---|
| cross-entropy | .904 | .52 | .54 | .21 |
| sigmoid cross-entropy | .912 | .46 | .50 | .28 |
| LogitNorm tau .04 | .888 | .49 | .52 | .26 |
| LogitNorm tau 1/3 | .910 | .38 | .50 | .47 |
| label smoothing .3 | .911 | .43 | .44 | .07 |

The two accounts and how they fared:
- **A finite attractor for fitted items lowers sharing.** It predicted sigmoid at least .49 (within .03 of
  cross-entropy); sigmoid shares .46. That prediction failed. Its two predictions for LogitNorm held: tau 1/3 at most
  .03 above label smoothing, and tau .04 at least .04 above tau 1/3.
- **Class separation sets sharing (Kornblith et al. 2021).** A line through the six original supervised losses
  (residuals up to .04) predicted .63 for LogitNorm tau .04, which separates classes as little as cross-entropy +
  .2 InfoNCE; observed .49. Failed. Sigmoid and LogitNorm tau 1/3 fell within .05 of the line. LogitNorm tau .04 is
  the least accurate arm (probe .888; one seed at .874, the value of the arm-mean accuracy gate).

Every new loss shares fewer neighbours than cross-entropy at matched accuracy. In this setup cross-entropy shares more
than every supervised loss tested that has no InfoNCE term. The new losses also break two regularities of the
original 8:
- Their item norms vary more within a class (coefficient of variation .26-.47 against .21 for cross-entropy; most for
  LogitNorm tau 1/3), and Euclidean neighbours see that variation: cosine sharing is .03-.12 higher.
- Debiased within-class CKA tracks Euclidean sharing over all 9 supervised arms at only .67 (Spearman), against 1.0
  over the original six. LogitNorm tau 1/3 has cross-entropy's within-class CKA but MSE-level Euclidean sharing.

Over the 9 supervised arms, class separation still ranks Euclidean sharing best (Spearman -.88), then item-profile
agreement (the dark-knowledge readout above; .80, and .90 against cosine sharing), then within-class CKA (.67);
exploratory, computed after the data. The registered dark-knowledge check (item-profile agreement against sharing,
Spearman at least .8) landed exactly on its threshold: the squared rank differences sum to 24, which gives .80 exactly,
while the scorer printed .7999 and "fail" from floating-point error. It is not counted as support.

## 2. CIFAR-100: registered replication

Registered before training (REPLICATE, amendments 1-3): ResNet-18, OneCycle, 30 epochs, 3 seeds, 5,000 test images
(50 per class; chance .204). Prediction R5: within-fine-class sharing orders cross-entropy + InfoNCE > cross-entropy >
label smoothing .3, each step at least .02 (p .6). R5b: cross-entropy trained on the 20 superclasses shares less within
fine classes than cross-entropy on the 100 classes (p .55).

| Loss | probe | within-class 10-NN sharing (3 pairs) | within-class CKA | pooled linear CKA | class-mean CKA | class separation R2 |
|---|---|---|---|---|---|---|
| cross-entropy + 1.0 InfoNCE | .684 | .714 (.713-.714) | .945 | .90 | .99 | .34 |
| cross-entropy | .685 | .651 (.647-.653) | .914 | .88 | .99 | .39 |
| CE on 20 superclasses | .558 | .632 (.630-.633) | .885 | .91 | .99 | .50 |
| label smoothing .3 | .701 | .592 (.592-.594) | .872 | .77 | .97 | .43 |
| spectral contrastive | .312 | .727 (.618-.730) | .934 | .88 | .97 | .20 |

R5 passed (steps .062 and .059; seed-pair ranges do not overlap). R5b passed. Label smoothing has the highest probe
accuracy and the lowest sharing, so accuracy does not explain the order. Over the 5 losses, within-class CKA follows
sharing (Spearman .90, reported) and so does class separation, inversely (-.90). Pooled linear CKA orders the three
registered losses correctly, with a larger label-smoothing gap than within-class CKA (.77 vs .88), but misorders the
other two (Spearman .30 over 5; exploratory). With 100 classes, class means carry less of the pooled similarity
than with 10, so pooled CKA sees more of the within-class change.

## 3. Not end-of-training noise; in one step schedule, written where the learning rate drops

*At a constant learning rate, seeds do jitter (registered).* We trained ResNet-18s for 5 epochs, reset the
optimizer, and continued 5 more epochs at the same rate (lr 2e-3) or at one eighth of it, with Adam's momentum fixed.
Within-class CKA between seeds is .74 at the constant rate and .83 at the lower one. Averaging the weights over the
last 40% of the constant-rate half (16 snapshots, BatchNorm recomputed; Izmailov et al. 2018) raises it to .91 at
equal probe and head accuracy. Recomputing BatchNorm alone gives .78. One network agrees with itself at .80 about two
thirds of an epoch later, close to the .74 between seeds: by the registered rule, most of the seed disagreement at the
constant rate (79%) is fluctuation that each network also shows over time.

*Late smoothing does not add fluctuation (registered).* From the same cross-entropy midpoints, a network trained with
label smoothing for the low-rate second half agrees with itself across 125 steps as closely as a cross-entropy
network does (.922 vs .916; registered prediction difference <= .01, passed; same-seed 10-NN agreement .579 for
both). Weight averaging lifts both by about the same amount and leaves the gap (within-class CKA .893 vs .860, gap
.034 averaged vs .030 unaveraged; 10-NN .486 vs .463, gap .023 vs .016). That averaging comparison is descriptive:
its registered test was unreadable, both because averaging raised label smoothing's head accuracy by .026 (beyond
the .02 gate) and because the unaveraged 10-NN gap (.016) was below the readability bar (.03). These nets carry only
the late part of the loss effect. For nets smoothed from the start, the evidence is the CIFAR-100 OneCycle runs: a
network's features at one third and two thirds of the last epoch agree with each other and its final features at
within-class CKA .999-1.000 (.998-.999 across one epoch), and the cross-entropy vs label-smoothing gap is unchanged
after averaging the last six snapshots (.079; registered). At a near-zero final learning rate this is expected; it
rules out end-of-training noise, not a wider fluctuation in the high-rate phase that the anneal then freezes.

*When the loss writes it (registered).* From shared 5-epoch midpoints we crossed the loss in each half (cross-entropy
or label smoothing .3; second half at one eighth of the rate). Within-class 10-NN sharing between seeds:

| first half \ second half | cross-entropy | label smoothing .3 |
|---|---|---|
| cross-entropy | .400 | .384 |
| label smoothing .3 | .360 | .331 |

The first half's loss carries .046 of the .069 gap (67%), the second half's .023, and the switch itself costs
nothing measurable (-.007). On within-class CKA the split is .027 vs .020 (57%). The registered predictions that the
second-half loss would reproduce the gap (>= .03) and carry more than half of it both failed. Five late epochs of
smoothing collapse the classes (NC1 .81 to .57) and move within-class CKA by .03 but move neighbour sharing by only
.016. Five late epochs of cross-entropy restore 42% of what five early epochs of smoothing removed. The first half is
both earlier and at a higher learning rate, and it holds about 88% of the learning-rate dose (sum of rates over
steps); per unit of dose, the second half contributes more than its share.

*Which first-half epochs (registered).* Two further arms smooth only part of the high-rate half and use
cross-entropy for the rest of it, then continue with cross-entropy at the low rate. Before these runs we registered a
paired verdict with three branches (a critical period, learning-rate dose, or "the loss before the rate drops") and
predicted that the late arm would leave at least as large a mark as the early one (p .6). That prediction held, and
the verdict was "the loss before the rate drops". The original predictions of an early mark (E1, E2) failed.

| first-half loss (lr 2e-3), then cross-entropy at lr/8 | 10-NN sharing |
|---|---|
| cross-entropy, epochs 1-5 | .400 |
| label smoothing epochs 1-2, cross-entropy 3-5 | .402 |
| cross-entropy 1-3, label smoothing epochs 4-5 | .363 |
| label smoothing epochs 1-5 | .360 |

Smoothing the first two epochs leaves no mark on cross-seed sharing. Smoothing the last two high-rate epochs gives
nearly all of what five smoothed high-rate epochs give (paired difference between the two arms -.043, negative in all
three seed pairs). That is about half of the gap between nets smoothed throughout and cross-entropy nets (.069); the
low-rate loss carries most of the rest (table above). Neither dose normalisation fits (predicted .384/.379 by
learning-rate dose and .381/.381 by step count). The mark is not yet visible when the rate drops. At that point the
nets smoothed in epochs 4-5 share more than cross-entropy nets (.321 vs .283), and their deficit appears during the
low-rate phase. In this schedule, the high-rate loss that acts just before the drop shapes what the low-rate phase
converges to. An earlier high-rate loss is washed out of cross-seed sharing, though not out of each net: the
early-smoothed nets keep only .52 of the neighbours of their same-seed cross-entropy twins, against .65-.67 for the
late-smoothed ones.

*High-rate neighbourhoods turn over fast (registered verdict: faster drift, not a frozen cloud).* The rival left open
above, a wider high-rate fluctuation that the rate drop freezes, was tested directly (HIJIT) on the nets smoothed in
all five high-rate epochs. At the high rate (lr 2e-3, epoch 5), one network's within-class 10-NN sets a third of an
epoch apart agree at .33 (cross-entropy) and .31 (label smoothing). The registered prediction, a difference of at most
.01 (p .5), failed: it is .024. The original rule read a difference of at least .023 as a frozen cloud, so it was met
narrowly. An amendment registered before scoring added two conditions: label smoothing's weights must move at least as
much as cross-entropy's, and its self-agreement must have saturated with lag. Both failed. Its weights move less
(relative displacement per third of an epoch .130 vs .146), and its self-agreement is still falling. So the
registered reading is "faster drift, not a frozen cloud". Descriptively, two seeds agree at .25-.28 at that point, so a
network disagrees with itself a third of an epoch later 92-93% as much as two seeds disagree (83% on within-class
CKA). These are the five-epoch label-smoothing nets, not the nets smoothed in epochs 4-5. If the latter turn over as
fast, the mark they carry across the drop cannot be stored as neighbourhoods; it must be a property of the state that
the low-rate phase turns into neighbourhoods.

*Where the mark sits (registered).* At the rate drop we swapped parts between a net smoothed in epochs 4-5 and a
cross-entropy net of the same seed. Both nets share the initialisation, the data order and the first three epochs.
Each hybrid then continued with cross-entropy at the low rate. Every hybrid starts inside or below its parents'
range of training loss, so there is no starting shock.
- The smoothed backbone with the cross-entropy head shares .372: .027 of the .037 deficit, short of the .03
  registered for "the backbone carries it".
- The cross-entropy backbone with the smoothed head shares .394, a deficit of .006.
- The registered reading is "partial". Descriptively, about three quarters of the mark is in the backbone and a sixth
  in the head, and the two parts add up to the whole (.027 + .006 vs .037). Cosine neighbours give a similar split;
  on within-class CKA the backbone holds more (.045 of .049).
- Logit scale and within-class norm spread are both mostly properties of the backbone here. At the switch the smoothed
  backbone's features are smaller (mean norm 17 vs 24) and half as variable in norm within a class.
- Is the backbone's part geometry or logit scale? A third hybrid used the smoothed backbone with the cross-entropy
  head rescaled by the ratio of mean feature norms (1.39-1.42). This restores the cross-entropy net's starting loss
  (.58 vs .61) but closes only about 60% of the hybrid's gap in mean maximum logit (2.8 to 4.0, against 4.75).
  - It shares .384, a deficit of .015 against the backbone's .027. Per seed pair the retained fraction is .59, .37
    and .69.
  - The rule, registered after the swap verdict and before any value for this hybrid, read geometry if all three
    were at least .7 and scale if all were at most .4. The reading is partial. Cosine neighbours give the same (.34,
    .33, .67).
  - Within-class CKA keeps most of the deficit (.038 of .045).
  - An identity hybrid (the cross-entropy net passed through the same swap code) reproduces the cross-entropy arm bit
    for bit.
- So whether the backbone's part is within-class geometry or logit scale is undetermined. Rescaling removes 44% of
  its Euclidean deficit, 66% of its cosine deficit and 15% of its within-class CKA deficit. The per-pair ratios are
  uncertain by about +-.2.
- The deficits are complete one low-rate epoch after the drop and do not grow afterwards. At epoch 6, against .430
  for cross-entropy, they are .038 for the net smoothed in epochs 4-5, .034 for its backbone with the cross-entropy
  head, .021 for the rescaled version and .005 for the swapped head. Before the drop, the smoothed nets shared more.
  The rule registered this timing in advance as the pattern expected under the scale account (an epoch-6 value of
  at least .42 for cross-entropy). On its own it does not decide between the accounts.
- Fit does not explain the mark (exploratory, after review). The three nets with the smoothed backbone fit
  identically (final training loss .574 and head test accuracy .821, against .557 and .844 for cross-entropy; their
  linear-probe accuracy matches cross-entropy's, .85), yet their deficits are .037, .027 and .015. Nets smoothed in all
  five high-rate epochs fit as well as cross-entropy nets (.552 vs .557) and still share only .360.

*Which neighbours (exploratory).* Two nets resumed from one midpoint with different second-half losses keep .58 of
their neighbours in common. The same seed (same initialisation, data and augmentation order) under different
first-half losses keeps .42, more than two seeds trained identically (.37). The loss changes how reproducible
within-class neighbourhoods are across seeds, not a fixed set of neighbours.

*Switching objectives (registered).* Switching from cross-entropy to spectral contrastive at epoch 10 of 30 leaves
agreement with pure spectral-contrastive seeds at .45 and with cross-entropy seeds at .11; the reverse switch gives
.31 with cross-entropy and .13 with spectral contrastive (stage-4 mutual 10-NN, 2 seeds; both registered predictions
passed). At epoch 20 the first loss persists more (registered, passed), and for the contrastive-to-cross-entropy switch
neither objective dominates (.21 vs .21; the registered prediction that the last loss dominates failed).

## 4. Training length

Each loss was also trained with full OneCycle schedules of 10, 30, 60 and 120 epochs. Within-class 10-NN sharing
between seeds (chance .10), with within-class CKA in brackets:

| Pair of lengths | cross-entropy | spectral contrastive | InfoNCE |
|---|---|---|---|
| 10 x 10 | .56 (.88) | .74 (.94) | .78 (.96) |
| 30 x 30 | .52 (.86) | .75 (.95) | .78 (.97) |
| 60 x 60 | .46 (.81) | .70 (.90) | .77 (.96) |
| 120 x 120 | .41 (.76) | .64 (.86) | .73 (.95) |
| 10 x 30 | .39 (.71) | .40 (.70) | .62 (.87) |
| 30 x 60 | .45 (.78) | .61 (.82) | .69 (.92) |
| 10 x 120 | .27 (.48) | .27 (.41) | .45 (.72) |

Seeds of different lengths share fewer neighbours than seeds of equal length, increasingly so as the lengths differ
(cross-entropy 30 x 60, .45 against .46 for 60 x 60, is the exception). Within-class CKA ranks the ten length cells
like within-class sharing (Spearman 1.0, .98, 1.0; registered). Pooled CKA ranks them too (.96-1.0), but through its
within-class share: for cross-entropy, seeds' class-mean CKA stays at .994-.998 at every length. The registered
prediction that the decline with length lives in the dimensions longer training adds failed: restricted to each
net's own top principal components, 95% (spectral contrastive) and 91% (cross-entropy) of the decline remains, and
for InfoNCE the restricted decline is twice the full one. The 10, 60 and 120 within-length cells are single seed
pairs, and 10-epoch nets are less accurate (cross-entropy probe .85 vs .90), so length is not separated from
convergence. At a fixed 10-epoch length, a learning-rate anneal makes seeds more alike (seed mutual 10-NN .27 without
an anneal, .38-.43 with), and nets with different endings agree with each other as much as nets with the same ending
(the registered prediction that an anneal starting early in training would select a different solution failed).

## 5. A ratio measure that does not generalise

Split a network's 512 stage-4 units into two random halves, project each onto its top 32 principal components, and
measure calibrated CKA and chance-corrected mutual 10-NN agreement between the halves. Repeating with fewer units
traces how neighbourhood agreement falls as global agreement falls. For a pair of seeds, the observed neighbour
agreement divided by what each seed's own curve predicts at the pair's CKA is "obs/pred". On CIFAR-10 the registered
predictions passed: label smoothing .55 (<= .67), cross-entropy + InfoNCE .92 (>= .85), and Spearman(within-class
variance fraction, obs/pred) .76 over 8 losses. On CIFAR-100 all four registered ordering predictions failed, as did
the registered class-separation account of the ratio: cross-entropy .88, label smoothing .90, cross-entropy +
InfoNCE .97, spectral contrastive .79, superclass cross-entropy .77. The ratio's loss ordering is a CIFAR-10
property; the within-class sharing order is not.

## 6. Public ImageNet models: recipes, not seeds

Eight public ResNet-50s (five supervised recipes: timm A1, A2, A3, torchvision V1, V2; three self-supervised: DINO,
Barlow Twins, VICReg), compared on Imagenette (10 classes), Imagewoof (10 dog breeds) and 300 ImageNet-V2 classes.
Measures are debiased, reliability-corrected CKA within class (dwc) and pooled (dpc), and R = dwc/dpc; predictions
registered, replication sets chosen before download.

| Set | dpc sup / SSL | dwc sup / SSL | R sup / SSL (ranges) |
|---|---|---|---|
| Imagenette | .97 / .97 | .82 / .95 | .87 (.81-.93) / .98 (.97-1.00) |
| Imagewoof | .96 / .95 | .87 / .93 | .89 (.81-.93) / .98 (.98-.99) |
| ImageNet-V2, 300 classes (exploratory, 10 images per class) | .86 / .80 | .83 / .89 | 1.00 / 1.10 |

Supervised recipes agree less within class than their pooled agreement implies, and self-supervised models do not.
But five AlexNets that Mehrer et al. (2020) trained on ImageNet with one recipe and different seeds show no deficit (R
.97, .97, 1.00; the registered prediction that they would failed). Without torchvision V1 the supervised within-class
gap falls to .03-.08. At equal class separation it shrinks (.112 to .059 on Imagenette, .075 to .053 on Imagewoof)
but survives (the registered prediction that it would vanish failed). In public models the within-class differences
track recipes (augmentation, mixup, cutmix, length, label smoothing), and we do not attribute them to the supervised
objective. The objective-only evidence is the CIFAR experiments above.

## Setup

CIFAR ResNet-18 (3x3 stem, no max-pool), AdamW (lr 2e-3, weight decay .05), batch 512, OneCycle (10% warm-up, cosine
anneal), SimCLR-style augmentation for every loss, 30 epochs unless stated, seeds 0-2. Stage-4 average-pooled
features of 2,000 CIFAR-10 test images (within-class analyses on a fixed 1,000-image half) or 5,000 CIFAR-100 test
images. Linear probe on 5,000 training images. Losses: cross-entropy; MSE to one-hot; label smoothing .1 and .3;
cross-entropy + InfoNCE (weights .2, 1.0); spectral contrastive; InfoNCE (temperature .2); for the three further losses, sigmoid cross-entropy (head bias initialised at -log 9) and LogitNorm (tau .04 and 1/3). Within-class 10-NN sharing:
for each test image, the 10 nearest images of the same class (Euclidean, stage 4) in each of two networks; the shared
fraction, averaged over images. The constant-rate, loss-crossing and averaging experiments (section 3, except the
CIFAR-100 endpoint check, and including the timing arms, the high-rate snapshots and the swapped nets) used a local
Apple-silicon run: ResNet-18, batch 256, 10 epochs (5 + 5) with an optimizer
reset at the midpoint and a cosine warm-up over the first epoch.

## Pre-registration

Every test called registered was written down, with predictions and probabilities, before the data it scores were
computed or looked at;
the files are in files/prereg with their sha256 in files/prereg/SHA256SUMS. One file, CTRL.md, was edited after its
hash was first recorded (wording only; the hash listed is of the current file). SWAP amendment 2 was registered after
the SWAP verdict was known and while the first rescaled net had finished training; its training log line (loss,
probe, drift) had been seen, its features had not been scored. SWAP amendment 1 was registered while two swapped nets
had finished training (log lines only), and EARLYLS amendment 2 after the midpoints' loss and probe had been printed. Exploratory results are labelled.
Failed or unreadable registered predictions that bear on the claims above: the second-half loss reproducing the gap
and carrying most of it (LOSSSPAWN L1, L3); the last loss dominating a late switch (SWITCH W3); the ratio's order and
its separation account on CIFAR-100 (REPLICATE R1-R4, P3, P3b); dark knowledge's share (DARKKNOW K1) and the radial
axis carrying the remainder (DARKKNOW R1); the radial axis carrying half the gap (RADIAL); an anneal lowering class
separation (SEPARATION P2); the class-mean distance order (NC1MECH C2); the decline with length living in added dimensions (SUBSPACE U1, U2);
an early-starting anneal selecting a different solution (COOLING X); the same-recipe AlexNet deficit (ALEXSEED M1); the public-recipe gap
vanishing at equal separation (PUBSHRINK P1); the averaging test (AVGLOSS A1, unreadable); an early
mark (EARLYLS E1, E2); no difference in high-rate self-agreement (HIJIT prediction, .024 against at most .01); a
frozen high-rate cloud (HIJIT I2, I3, which by the amendment override the original rule, met narrowly at .024 against
.023); the backbone carrying the mark by the .03 margin (SWAP, .027, read as partial); a clean split of the backbone's
part into within-class geometry or logit scale (SWAP amendments 1 and 2, both partial); and, for the further losses,
the bounded-optimum account on sigmoid cross-entropy (BOUNDED B1; B2 and B3 held) and the class-separation line on
LogitNorm tau .04 (BOUNDED A). BOUNDED's dark-knowledge check (C) landed exactly on its threshold (Spearman .80) and
is not counted as support. One registered test was not run: LOSSSPAWN L2 (child-pair agreement), dropped for SWAP.

## Limits

- Small CIFAR networks: ResNet-18 at 10, 30, 60 and 120 epochs and VGG-11-BN at 10 epochs. One optimiser setting,
  not tuned per loss.
- The CIFAR-10 within-class values are exploratory; the registered evidence for the loss order is CIFAR-100 (R5) and
  the CIFAR-10 controls.
- The loss order is matched by class separation, within-class dimensionality and neural collapse; the paper does not
  claim that within-class CKA is the mechanism, only that it is the similarity measure that tracks the effect over
  the original 8 losses.
- Three seeds per loss, two per switch arm, single seed pairs for some length cells.
- The timing results use one step schedule (5 epochs at lr 2e-3, then 5 at lr/8 with a fresh optimizer, batch 256)
  and one second loss (label smoothing .3). The OneCycle runs of sections 1, 2 and 4 have no discrete drop. In this
  design "the last high-rate epochs" and "the epochs just before the drop" coincide; moving the drop would separate
  them. The no-noise evidence for nets smoothed from the start is an endpoint check at a
  near-zero rate.
- The three further losses show that the CKA-sharing correspondence and the Euclidean-cosine agreement are not
  general; which property of a loss predicts its sharing is open.
- Public ImageNet models differ by recipe, not objective alone.

## Reproduction

files/code holds the scoring scripts (files/code/local: the Apple-silicon training scripts, including noise2.py for
section 3; make_swap.py builds the swapped nets, swap_score.py and hijit_score.py score section 3's registered
tests, and lossspawn_score.py the timing arms; files/code/exploratory: exploratory analyses, including the starting-loss
check swap_shock.py and swap_first50.py). files/jobs holds the GPU job definitions: CIFAR-10 losses (lr1, collapse;
bounded for the three further losses, scored by bounded_score.py), controls (ctrl), CIFAR-100 (replicate), switching (switch), lengths (converge, schedule; scored by
budget.py and stratum.py, with the within-class values in the length table from withincka.py). files/data holds the result JSONs behind the tables and main numbers; files/prereg holds
the registrations. The figure is made by files/code/fig_loss_note3.py.

## References

Huh, Cheung, Wang, Isola (2024), The Platonic Representation Hypothesis, ICML. Kornblith, Chen, Lee, Norouzi (2021),
Why do better loss functions lead to less transferable features?, NeurIPS. Mehrer, Spoerer, Kriegeskorte, Kietzmann
(2020), Individual differences among deep neural network models, Nature Communications 11:5725. Muller, Kornblith,
Hinton (2019), When does label smoothing help?, NeurIPS. Wei, Xie, Cheng, Feng, An, Li (2022), Mitigating neural
network overconfidence with logit normalization, ICML. Kornblith, Norouzi, Lee, Hinton (2019), Similarity of neural
network representations revisited, ICML. Izmailov, Podoprikhin, Garipov, Vetrov, Wilson (2018), Averaging weights
leads to wider optima and better generalization, UAI. Papyan, Han, Donoho (2020), Prevalence of neural collapse during
the terminal phase of deep learning training, PNAS.
