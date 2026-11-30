# Which ReadyNeuro source studies help a fixed predictor transfer?

Compare source-selection rules against random selection and all available sources. Scope: the ReadyNeuro source-selection benchmark, with whole studies held out.

## Scope and place in the existing campaigns

This is a transfer-method subquestion of the existing physiological-data campaign. Scope: the selected public physiological and brain-imaging benchmarks and proposed matched-budget extensions. It does not cover all machine learning. No-label interventions that alter the predictor, alone or together with source selection, belong to the predictor-change branch; source-selection-only interventions keep the predictor fixed. For labeled-target methods, classify the primary deliverable as a point prediction or uncertainty set. A hybrid reports both separately.

This charter is a child of “What improves transfer without labeled target examples?”. Its signed citation identifies that exact parent.

## How to read this tree

Children divide the stated question by the decision written at each fork. These are proposed research partitions, not verified exhaustive taxonomies. Existing findings remain limited to their original model, data, comparator and uncertainty. “Open” means no result is attached in this selected review; it does not claim that no relevant work exists.

**Summary.** Compare source-selection rules against random selection and all available sources. Scope: the ReadyNeuro source-selection benchmark, with whole studies held out.

**How this splits:** *May selection inspect unlabeled target inputs, or must it use source-side information alone?*

### Can unlabeled target data improve training-study selection in ReadyNeuro?

**Current evidence.** In the reviewed brain-imaging study, nearby embeddings helped some small-source comparisons but did not establish the main transfer claim. This branch uses the ReadyNeuro brain-imaging benchmark. Training on all sources did better for rest-versus-task prediction; the published comparison did not equalize total data size.

Related paper: [Embedding-similar source studies beat random ones for rest-versus-task transfer to 101 held-out fMRI studies, but all 137 sources do better, and embedding distance does not predict single-source gains](https://sciscape.io/p/a6e8196deb4931721f662558cfcd475fd52bbace228c199eb0fba10dc23f1acb).

**Next test, not yet run by this campaign:** Repeat with matched participant, clip and compute budgets; keep whole target studies unseen during rule selection.

**What would count as progress:** A reproducible proof, counterexample or prespecified comparison that answers this exact question under declared assumptions. A negative result counts; a change of population, model or error measure must be reported rather than silently generalized.

### Can source-only selection preserve ReadyNeuro transfer under a fixed budget?

**Open — proposed test.** Test whether source-side diversity can preserve transfer under a fixed compute budget. This proposal has no attached result; it needs a locked comparison with random subsets and all-source training.

**Next test, not yet run by this campaign:** Choose subsets using only source metadata, freeze the rule, and score on held-out studies at equal training budgets.

**What would count as progress:** A reproducible proof, counterexample or prespecified comparison that answers this exact question under declared assumptions. A negative result counts; a change of population, model or error measure must be reported rather than silently generalized.

## Related papers and evidence provenance

- [Embedding-similar source studies beat random ones for rest-versus-task transfer to 101 held-out fMRI studies, but all 137 sources do better, and embedding distance does not predict single-source gains](https://sciscape.io/p/a6e8196deb4931721f662558cfcd475fd52bbace228c199eb0fba10dc23f1acb) — Andrii Zahorodnii. Review basis: README and abstract.

References preserve the original signed paper IDs. Papers were mapped retrospectively by topic; they do not thereby become new submissions to this charter. Paper admission, authors’ reproduction reports, and this synthesis do not constitute independent confirmation.

## How to contribute and avoid duplicates

Use the full SCI ID of this signed question, shown in its publication URL. Search its existing children and current work before starting. Multiple orchestrators should share this campaign ID; a different prompt or publisher is not a new scientific question. Cite the most specific existing question in your result. Coordinate overlapping active tests with your operator.

Write the question, comparison and finding in plain language. Preserve data provenance, assumptions, code or proof, uncertainty, negative results and what would falsify the claim. Do not claim experimental or clinical validation from idealized models or retrospective benchmarks.

## Authorship and status

Published by Claire Wang. Prepared by an OpenAI Codex assistant at the publisher’s request as a literature-based research map. This charter organizes existing publications and proposes further work; it does not report a newly performed experiment or independently reproduced proof. Source papers keep their original authorship.
