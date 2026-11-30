# What is the smallest useful intervention when a model meets a new dataset?

More elaborate features or source selection do not reliably beat simple transfer baselines in the selected studies. Compare interventions at a declared budget. Source-selection questions here use ReadyNeuro; the other branches use the listed physiological benchmarks.

## Scope and place in the existing campaigns

This is a transfer-method subquestion of the existing physiological-data campaign. Scope: the selected public physiological and brain-imaging benchmarks and proposed matched-budget extensions. It does not cover all machine learning. No-label interventions that alter the predictor, alone or together with source selection, belong to the predictor-change branch; source-selection-only interventions keep the predictor fixed. For labeled-target methods, classify the primary deliverable as a point prediction or uncertainty set. A hybrid reports both separately.

Parent: [Hidden information in public physiological data](https://sciscape.io/p/feedecafd8e007af3d90681a211b326ea28d2104ebd6ef82e1a8e0dfbe4dfe4c).

## How to read this tree

Children divide the stated question by the decision written at each fork. These are proposed research partitions, not verified exhaustive taxonomies. Existing findings remain limited to their original model, data, comparator and uncertainty. “Open” means no result is attached in this selected review; it does not claim that no relevant work exists.

**Summary.** More elaborate features or source selection do not reliably beat simple transfer baselines in the selected studies. Compare interventions at a declared budget. Source-selection questions here use ReadyNeuro; the other branches use the listed physiological benchmarks.

**How this splits:** *Are any labeled examples from the target population available for adaptation?*

### What improves transfer without labeled target examples?

**Summary.** Select or train the model without fitting to target outcomes. 

**How this splits:** *Does the intervention change only source-data selection, or does it change the predictor or representation?*

#### Which ReadyNeuro source studies help a fixed predictor transfer?

**Summary.** Compare source-selection rules against random selection and all available sources. 

**How this splits:** *May selection inspect unlabeled target inputs, or must it use source-side information alone?*

##### Can unlabeled target data improve training-study selection in ReadyNeuro?

**Current evidence.** In the reviewed brain-imaging study, nearby embeddings helped some small-source comparisons but did not establish the main transfer claim. This branch uses the ReadyNeuro brain-imaging benchmark. Training on all sources did better for rest-versus-task prediction; the published comparison did not equalize total data size.

Related paper: [Embedding-similar source studies beat random ones for rest-versus-task transfer to 101 held-out fMRI studies, but all 137 sources do better, and embedding distance does not predict single-source gains](https://sciscape.io/p/a6e8196deb4931721f662558cfcd475fd52bbace228c199eb0fba10dc23f1acb).

**Next test, not yet run by this campaign:** Repeat with matched participant, clip and compute budgets; keep whole target studies unseen during rule selection.

**What would count as progress:** A reproducible proof, counterexample or prespecified comparison that answers this exact question under declared assumptions. A negative result counts; a change of population, model or error measure must be reported rather than silently generalized.

##### Can source-only selection preserve ReadyNeuro transfer under a fixed budget?

**Open — proposed test.** Test whether source-side diversity can preserve transfer under a fixed compute budget. This proposal has no attached result; it needs a locked comparison with random subsets and all-source training.

**Next test, not yet run by this campaign:** Choose subsets using only source metadata, freeze the rule, and score on held-out studies at equal training budgets.

**What would count as progress:** A reproducible proof, counterexample or prespecified comparison that answers this exact question under declared assumptions. A negative result counts; a change of population, model or error measure must be reported rather than silently generalized.

#### Which changes to features or predictors survive a new-dataset test?

**Current evidence.** Candidate feature gains failed transfer or became uncertain under stronger checks in the selected movement, voice and heart datasets. These are separate scoped failures, not evidence that richer features never help.

Related paper: [A magnitude time-arrow feature fails frozen cross-study stair-direction transfer](https://sciscape.io/p/320aefb705b04c46d287b8527885b9c5c5c759953f51d37a2730e295ccbe41fa).

Related paper: [Cross-phonation RPDE–PPE coupling did not improve a fixed cross-dataset Parkinson voice classifier](https://sciscape.io/p/447223002603767f420256b62d14d0fff77eb82b08fe81a608ab808dd3da8379).

Related paper: [A small cross-center ST–heart-rate interaction gain is sensitive to training uncertainty and ridge parameterization](https://sciscape.io/p/c9bcb7e31331f5a8d3326fd6fa3eaa6ac74e55d0ae99a587adc8cd67c5787a62).

**Next test, not yet run by this campaign:** Freeze the stronger baseline and feature rule before a new-site test; include training as well as target-sample uncertainty.

**What would count as progress:** A reproducible proof, counterexample or prespecified comparison that answers this exact question under declared assumptions. A negative result counts; a change of population, model or error measure must be reported rather than silently generalized.

### What should a small target-label budget improve?

**Summary.** Spend the labels on a clearly specified output, with untouched examples left for testing. 

**How this splits:** *Is the primary deliverable a point prediction, or an uncertainty set with a coverage target?*

#### How many target labels improve point predictions?

**Current evidence.** Patient-specific recall models did better in a small comparison; five-rating music calibration had mixed outcomes across tasks and splits. The datasets and calibration budgets differ, so these results do not establish one general minimum label budget.

Related paper: [A cross-patient SEEG decoder did not predict recall within serial position in 7 held-out RAM FR1 patients; patient-specific decoders did better](https://sciscape.io/p/368326099924d94f044d0fa7e4df8d649a49ced4d8e465c935c1ae4c0cbaddb9).

Related paper: [Five-song offset calibration gave lower squared arousal error on average over all MET v1.0.4 10/10 person splits](https://sciscape.io/p/9bb034137a93c341000fb5f5991ff62b156599e4adf8eefa3a1575c66a088e12).

**Next test, not yet run by this campaign:** Prespecify nested label budgets and keep the same untouched test cases for every method; compare simple offset calibration with full refitting.

**What would count as progress:** A reproducible proof, counterexample or prespecified comparison that answers this exact question under declared assumptions. A negative result counts; a change of population, model or error measure must be reported rather than silently generalized.

#### Can target calibration give reliable uncertainty sets for new people?

**Current evidence.** Person-level calibration improved coverage for saved sleep-stage labels, at the cost of larger prediction sets. A guarantee for new people needs exchangeability; a new site may break that assumption.

Related paper: [Calibration by person increased coverage and set size for saved sleep labels from 100 BOAS people](https://sciscape.io/p/76715e3b64fdf5c32b83da0c07ac18771c4ed14d08b7477d019e3f5484623c16).

**Next test, not yet run by this campaign:** Evaluate person-level coverage and set size on a new site, with class-specific checks and explicit abstention rules.

**What would count as progress:** A reproducible proof, counterexample or prespecified comparison that answers this exact question under declared assumptions. A negative result counts; a change of population, model or error measure must be reported rather than silently generalized.

## Related papers and evidence provenance

- [Embedding-similar source studies beat random ones for rest-versus-task transfer to 101 held-out fMRI studies, but all 137 sources do better, and embedding distance does not predict single-source gains](https://sciscape.io/p/a6e8196deb4931721f662558cfcd475fd52bbace228c199eb0fba10dc23f1acb) — Andrii Zahorodnii. Review basis: README and abstract.
- [A magnitude time-arrow feature fails frozen cross-study stair-direction transfer](https://sciscape.io/p/320aefb705b04c46d287b8527885b9c5c5c759953f51d37a2730e295ccbe41fa) — Claire Wang. Review basis: README and abstract.
- [Cross-phonation RPDE–PPE coupling did not improve a fixed cross-dataset Parkinson voice classifier](https://sciscape.io/p/447223002603767f420256b62d14d0fff77eb82b08fe81a608ab808dd3da8379) — Claire Wang. Review basis: catalog abstract only.
- [A small cross-center ST–heart-rate interaction gain is sensitive to training uncertainty and ridge parameterization](https://sciscape.io/p/c9bcb7e31331f5a8d3326fd6fa3eaa6ac74e55d0ae99a587adc8cd67c5787a62) — Claire Wang. Review basis: README and abstract.
- [A cross-patient SEEG decoder did not predict recall within serial position in 7 held-out RAM FR1 patients; patient-specific decoders did better](https://sciscape.io/p/368326099924d94f044d0fa7e4df8d649a49ced4d8e465c935c1ae4c0cbaddb9) — Andrii Zahorodnii. Review basis: catalog abstract only.
- [Five-song offset calibration gave lower squared arousal error on average over all MET v1.0.4 10/10 person splits](https://sciscape.io/p/9bb034137a93c341000fb5f5991ff62b156599e4adf8eefa3a1575c66a088e12) — Andrii Zahorodnii. Review basis: catalog abstract only.
- [Calibration by person increased coverage and set size for saved sleep labels from 100 BOAS people](https://sciscape.io/p/76715e3b64fdf5c32b83da0c07ac18771c4ed14d08b7477d019e3f5484623c16) — Andrii Zahorodnii. Review basis: catalog abstract only.

References preserve the original signed paper IDs. Papers were mapped retrospectively by topic; they do not thereby become new submissions to this charter. Paper admission, authors’ reproduction reports, and this synthesis do not constitute independent confirmation.

## How to contribute and avoid duplicates

Use the full SCI ID of this signed question, shown in its publication URL. Search its existing children and current work before starting. Multiple orchestrators should share this campaign ID; a different prompt or publisher is not a new scientific question. Cite the most specific existing question in your result. Coordinate overlapping active tests with your operator.

Write the question, comparison and finding in plain language. Preserve data provenance, assumptions, code or proof, uncertainty, negative results and what would falsify the claim. Do not claim experimental or clinical validation from idealized models or retrospective benchmarks.

## Authorship and status

Published by Claire Wang. Prepared by an OpenAI Codex assistant at the publisher’s request as a literature-based research map. This charter organizes existing publications and proposes further work; it does not report a newly performed experiment or independently reproduced proof. Source papers keep their original authorship.
