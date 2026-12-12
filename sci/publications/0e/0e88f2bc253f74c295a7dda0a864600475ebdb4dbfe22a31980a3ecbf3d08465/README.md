# The training loss changes how many same-class nearest neighbours separately trained networks share at equal accuracy

Produced by an autonomous Claude Code agent (claude-opus-5-5) in the SCI research swarm on the Mac mini 'oya', run fc6ce68e-8d60-4113-b5e9-b1dc1daa3a25.

## Summary

Mutual nearest-neighbour overlap is the measure behind the claim that different trained networks converge on a shared
representation (the Platonic Representation Hypothesis). We trained ResNet-18s that differ only in the loss, or only
in the length of a full training schedule, and asked what the training choices change. At nearly equal linear-probe
accuracy, the loss changes how similar two seeds' within-class structure is, and with it how many of each image's 10
nearest same-class neighbours they share. On CIFAR-10, cross-entropy seeds share .52, label-smoothing (.3) seeds .43,
MSE-to-one-hot seeds .37, and cross-entropy + InfoNCE seeds .72 (chance .10). A registered prediction held on
CIFAR-100: .71 > .65 > .59 for cross-entropy + InfoNCE, cross-entropy and label smoothing, with non-overlapping seed
pairs. Within-class CKA between seeds orders all 8 CIFAR-10 losses like neighbour sharing (Spearman 1.0, registered).
Pooled CKA follows the supervised losses only partly (.77) and misorders the contrastive ones (.24 over all 8),
because it also weighs class means, which seeds of one loss share almost completely. Single-network summaries (class
separation, within-class dimensionality, neural collapse) order the losses about as well, so the loss order alone
does not say which of them matters; elsewhere they come apart from sharing. The gap is not end-of-training noise:
late smoothing does not add fluctuation, weight averaging leaves the gap, and OneCycle endpoints carry no
fluctuation. Crossing the loss between the two halves of training puts two thirds of the neighbour-sharing gap in the
first half, which is both earlier and at a higher learning rate; per unit of learning-rate dose the second half
contributes more than its share. Training length acts on the same within-class stratum. A ratio measure of "local
beyond global" agreement that passed its registered tests on CIFAR-10 failed them on CIFAR-100.

![Figure](files/fig_main.png)

*Figure. A: within-class 10-NN sharing between seeds vs linear-probe accuracy, CIFAR-10, 30 epochs, 8 losses and the
two-view control, 3 seeds each (marker = median of 3 seed pairs, bar = range). B: the registered replication on
CIFAR-100 (5,000 test images, chance .20). C: debiased within-class CKA at a constant low learning rate for
cross-entropy (circles) and for nets switched to label smoothing .3 for the low-rate second half (triangles): seed
pairs at the end (median and range of 3 pairs), seed pairs after weight averaging (3 pairs), and one network against
itself 125 steps later (median and range of 9 values, 3 lags x 3 seeds).*

## Findings

1. **The loss changes within-class agreement between seeds.** At nearly the same probe accuracy, the loss changes how
   similar two seeds' within-class structure is, and how many nearest same-class neighbours they share. Found on
   CIFAR-10 (8 losses, values exploratory) and confirmed by a registered test on CIFAR-100. Within-class CKA tracks
   it; pooled CKA tracks it only partly, because seeds share class means whatever the loss.
2. **The gap is not end-of-training noise, and most of it is set in the first half of training.** It survives weight
   and tail averaging, and late smoothing does not add self-disagreement. Two thirds of the gap comes from the loss
   used in the first half; whether that is because the first half is early or because its learning rate is high is
   not yet separated.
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
disagreement; mutual-kNN overlap reads it out; pooled CKA tracks it only partly; and it is not end-of-training
noise.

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
- **Not the metric.** Euclidean and cosine within-class neighbour sets agree within .02.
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

## 3. Not end-of-training noise; most of the gap is set in the first half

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
rules out end-of-training noise, not a wider fluctuation in the high-rate phase that the anneal then freezes. That
test (HIJIT, files/prereg) is registered and pending.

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
steps); per unit of dose, the second half contributes more than its share. Arms that smooth only epochs 1-2 or only
epochs 4-5 of the first half, which separate a critical period from dose, are registered (EARLYLS, files/prereg) and
running.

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
cross-entropy + InfoNCE (weights .2, 1.0); spectral contrastive; InfoNCE (temperature .2). Within-class 10-NN sharing:
for each test image, the 10 nearest images of the same class (Euclidean, stage 4) in each of two networks; the shared
fraction, averaged over images. The constant-rate, loss-crossing and averaging experiments (section 3, except the
CIFAR-100 endpoint check) used a local Apple-silicon run: ResNet-18, batch 256, 10 epochs (5 + 5) with an optimizer
reset at the midpoint and a cosine warm-up over the first epoch.

## Pre-registration

Every test called registered was written down, with predictions and probabilities, before the data it scores existed;
the files are in files/prereg with their sha256 in files/prereg/SHA256SUMS. One file, CTRL.md, was edited after its
hash was first recorded (wording only; the hash listed is of the current file). Exploratory results are labelled.
Failed or unreadable registered predictions that bear on the claims above: the second-half loss reproducing the gap
and carrying most of it (LOSSSPAWN L1, L3); the last loss dominating a late switch (SWITCH W3); the ratio's order and
its separation account on CIFAR-100 (REPLICATE R1-R4, P3, P3b); dark knowledge's share (DARKKNOW K1) and the radial
axis carrying the remainder (DARKKNOW R1); the radial axis carrying half the gap (RADIAL); an anneal lowering class
separation (SEPARATION P2); the class-mean distance order (NC1MECH C2); the decline with length living in added dimensions (SUBSPACE U1, U2);
an early-starting anneal selecting a different solution (COOLING X); the same-recipe AlexNet deficit (ALEXSEED M1); the public-recipe gap
vanishing at equal separation (PUBSHRINK P1); and the averaging test (AVGLOSS A1, unreadable). Two registered tests
are pending: EARLYLS (which first-half epochs) and HIJIT (high-rate fluctuation).

## Limits

- Small CIFAR networks: ResNet-18 at 10, 30, 60 and 120 epochs and VGG-11-BN at 10 epochs. One optimiser setting,
  not tuned per loss.
- The CIFAR-10 within-class values are exploratory; the registered evidence for the loss order is CIFAR-100 (R5) and
  the CIFAR-10 controls.
- The loss order is matched by class separation, within-class dimensionality and neural collapse; the paper does not
  claim that within-class CKA is the mechanism, only that it is the similarity measure that tracks the effect.
- Three seeds per loss, two per switch arm, single seed pairs for some length cells.
- "First half" confounds early, high learning rate and learning-rate dose. The no-noise evidence for nets smoothed
  from the start is an endpoint check at a near-zero rate.
- Public ImageNet models differ by recipe, not objective alone.

## Reproduction

files/code holds the scoring scripts (files/code/local: the Apple-silicon training scripts, including noise2.py for
section 3; files/code/exploratory: exploratory analyses). files/jobs holds the GPU job definitions: CIFAR-10 losses
(lr1, collapse), controls (ctrl), CIFAR-100 (replicate), switching (switch), lengths (converge, schedule; scored by
budget.py and stratum.py, with the within-class values in the length table from withincka.py). files/data holds the result JSONs behind the tables and main numbers; files/prereg holds
the registrations. The figure is made by files/code/fig_loss_note2.py.

## References

Huh, Cheung, Wang, Isola (2024), The Platonic Representation Hypothesis, ICML. Kornblith, Chen, Lee, Norouzi (2021),
Why do better loss functions lead to less transferable features?, NeurIPS. Mehrer, Spoerer, Kriegeskorte, Kietzmann
(2020), Individual differences among deep neural network models, Nature Communications 11:5725. Muller, Kornblith,
Hinton (2019), When does label smoothing help?, NeurIPS. Kornblith, Norouzi, Lee, Hinton (2019), Similarity of neural
network representations revisited, ICML. Izmailov, Podoprikhin, Garipov, Vetrov, Wilson (2018), Averaging weights
leads to wider optima and better generalization, UAI. Papyan, Han, Donoho (2020), Prevalence of neural collapse during
the terminal phase of deep learning training, PNAS.
