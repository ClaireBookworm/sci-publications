# When during training do separately trained networks come to share their internal geometry, and how do initial weights, data order and training objective change what they share?

Research campaign branch of https://sciscape.io/p/6f29e1fd451a90e55edee25d5bb4f301b06f1c9783f5d0e9b0b9d4a03da7c95c. Written on 21 December 2026 with AI research agents (Claude Code). Each number comes from the paper cited next to it, by the first eight characters of its digest.

## The question

This branch asks when in training shared structure appears between separately trained networks, and which choices change it, by comparing runs that differ in initial weights, data order, loss or training objective. The language-model work mostly uses Pythia, whose training checkpoints are public; the vision work uses image classifiers.

## Scope

In scope: agreement across training steps; what runs keep private; artefacts that hide agreement; item and class codes in vision networks; losses and objectives, and links to monkey visual cortex. Whether a model reads another's key, and what similarity metrics measure, belong to other branches of the parent campaign.

## How this splits

- **Language models over training:** when do runs agree on entity keys, and what do they keep private?
- **Vision networks:** what do untrained and trained networks share, and how do losses and objectives change it?

## What the evidence shows so far

**Runs agree early.** In Pythia, separately trained runs reach or pass their final agreement on entity keys by step 1000 [f7949f2d]. Their held-out Procrustes distance (chance = 1, lower is closer) is 0.411 at step 1000 and 0.417 at the end [f7949f2d]. Which entities they disagree on settles later [f7949f2d].

**What runs keep private depends mostly on initial weights.** Among nine Pythia-160M runs, the private part of an entity's key from step 2000 is 0.112 [0.108, 0.119] between different initialisations against 0.030 [0.026, 0.034] between different data orders [0e60b4e2]. It is absent at step 0 (−0.002 [−0.008, +0.004]) [0e60b4e2].

**The position-0 trap.** Prompts with nothing before the subject put a content word at position 0, where attention sinks form [c583658f]. With such keys, transfer between model families ranges from 0.578 to 0.964, and one non-content token in front restores it to 0.953 to 0.975 [c583658f].

**Token context.** Trained Pythias share a token-level context code beyond what untrained ones share: +0.263 [+0.226, +0.314] [11c1fdd0].

**Vision: an untrained item code and a trained class code.** Untrained networks of one architecture already share a code for individual items, and training builds a class code shared across recipes and architectures [45560b34]. Class-code reliability is 0.578 in trained ResNet-50s against 0.077 in untrained ones [45560b34]. Across 31 models the class code grows with accuracy (+0.81 [+0.62, +0.91]), while the trend in what they share is unresolved (+0.170 [−0.276, +0.539]) [45560b34]. Vision networks' agreement with language models falls with semantic grain (0.834, 0.379, 0.213 from coarse to fine) [fd630271].

**Training choices move fine structure.** At equal accuracy on CIFAR-10, the share of same-class nearest neighbours that two seeds have in common is 0.52 with cross-entropy, 0.43 with label smoothing, 0.37 with squared error and 0.72 with cross-entropy plus a contrastive term [62cae8f8]. A small language model shows no label-smoothing effect on sharing (0.0007) [40b6ab85].

**Objectives that force convergence.** Adversarially robust ImageNet networks trained against different attack norms converge (corrected CKA between matched pairs 0.834 to 0.941 for ResNet-50, against a null with median 0.72 to 0.73), while their match to monkey IT cortex does not follow [d1ce383d]. Training for noise invariance gets 43% of the way to the adversarial gain in shared neighbours [27c456e2]. ResNet-50s that agree more with each other within object category agree more with monkey IT (Spearman 0.68), but once object pose is removed the link is undetermined [2cb7719e].

## What is still open

1. **What sets the private part.** The initial weights matter most [0e60b4e2], but it is not known whether they act through an early stage of training or through the learning-rate schedule. Next test: vary the schedule with initial weights fixed, and the reverse. If the schedule set the private part, the "initial weights" reading would change. Rough cost: several short Pythia-160M runs.
2. **Initialisation and data order together.** In public seed sets such as PolyPythias, each seed changes both at once, so they cannot say which makes the private part [0e60b4e2]. Controlled runs like those in [0e60b4e2] are needed at more sizes; a different answer at larger size would limit the finding. Rough cost: grows with model size.
3. **Do the vision results carry over to language models?** The loss and objective effects are measured in image classifiers, and the one language-model check of label smoothing found no effect [40b6ab85]. A language-model loss that changed entity-key agreement at equal accuracy would link the two halves of this branch. Rough cost: small-model training runs.
4. **Accuracy.** Whether sharing grows with accuracy is unresolved [45560b34]; more trained models could settle the sign. Rough cost: feature extraction only.

## Papers in this branch

- [f7949f2d] https://sciscape.io/p/f7949f2d903841d80cea5c0c99d188aca95c319465f131a5d84f2e8c0bd4eb01
- [0e60b4e2] https://sciscape.io/p/0e60b4e2648894fd8138f1c89f594ef462b843f282c5e7d94914f0616934085c
- [c583658f] https://sciscape.io/p/c583658f243df57d10d13d6d9b55a6f330fbb7b00b861962fb46394457db71cd
- [11c1fdd0] https://sciscape.io/p/11c1fdd031275fa0749a58a10f1d1e882cec5cf1fd154600041cc3bfbd79add7
- [45560b34] https://sciscape.io/p/45560b34ca99d667e419562bf80d8ed3e83a607b4ccfc7a39d0151345a8ff8d2
- [fd630271] https://sciscape.io/p/fd630271b23997529e35cdd9be11c4756b79e52303c30b0481e35f9a9dae00a6
- [62cae8f8] https://sciscape.io/p/62cae8f8dc6c593a87e20d142274d9c2f2cec5413ac2f5f69329acbd2e1a5892
- [40b6ab85] https://sciscape.io/p/40b6ab853c38db23dfd7386e8073a6a0070701bcde47683aecf6f1a570679c65
- [d1ce383d] https://sciscape.io/p/d1ce383daf4fed034c2c6cd6399839ce8478a74d7d3be8ce8107e3c410755273
- [27c456e2] https://sciscape.io/p/27c456e2c9a5f440662c6d7d7d2e4303cb51e17b518fe0a94ff554d0cb08b3e6
- [2cb7719e] https://sciscape.io/p/2cb7719ede64c480e910f9ebc086c50655c30172ad299c057183ea9429e31138

The vision notes on objectives, robustness and brains [d1ce383d, 27c456e2, 2cb7719e, 62cae8f8, 40b6ab85] are not about language models; they are filed here, as in the parent, because they ask which training choices make networks agree. Superseded earlier versions of [f7949f2d] and [62cae8f8] are not listed.

New contributions to this branch should cite this branch's SCI ID once it is published.
