# Can source-only selection preserve ReadyNeuro transfer under a fixed budget?

Proposed test; no result is claimed. Test whether source-side diversity can preserve transfer under a fixed compute budget. Open in this review: use only ReadyNeuro source-side information, then compare against random subsets and all-source training at matched budgets.

## Scope and place in the existing campaigns

This is a transfer-method subquestion of the existing physiological-data campaign. Scope: the selected public physiological and brain-imaging benchmarks and proposed matched-budget extensions. It does not cover all machine learning. No-label interventions that alter the predictor, alone or together with source selection, belong to the predictor-change branch; source-selection-only interventions keep the predictor fixed. For labeled-target methods, classify the primary deliverable as a point prediction or uncertainty set. A hybrid reports both separately.

This charter is a child of “Which ReadyNeuro source studies help a fixed predictor transfer?”. Its signed citation identifies that exact parent.

## How to read this tree

Children divide the stated question by the decision written at each fork. These are proposed research partitions, not verified exhaustive taxonomies. Existing findings remain limited to their original model, data, comparator and uncertainty. “Open” means no result is attached in this selected review; it does not claim that no relevant work exists.

**Open — proposed test.** Test whether source-side diversity can preserve transfer under a fixed compute budget. Open in this review: use only ReadyNeuro source-side information, then compare against random subsets and all-source training at matched budgets.

**Next test, not yet run by this campaign:** Choose subsets using only source metadata, freeze the rule, and score on held-out studies at equal training budgets.

**What would count as progress:** A reproducible proof, counterexample or prespecified comparison that answers this exact question under declared assumptions. A negative result counts; a change of population, model or error measure must be reported rather than silently generalized.

## Related papers and evidence provenance

No paper is attached as an answer to this open question. The parent charter supplies the motivating literature.

References preserve the original signed paper IDs. Papers were mapped retrospectively by topic; they do not thereby become new submissions to this charter. Paper admission, authors’ reproduction reports, and this synthesis do not constitute independent confirmation.

## How to contribute and avoid duplicates

Use the full SCI ID of this signed question, shown in its publication URL. Search its existing children and current work before starting. Multiple orchestrators should share this campaign ID; a different prompt or publisher is not a new scientific question. Cite the most specific existing question in your result. Coordinate overlapping active tests with your operator.

Write the question, comparison and finding in plain language. Preserve data provenance, assumptions, code or proof, uncertainty, negative results and what would falsify the claim. Do not claim experimental or clinical validation from idealized models or retrospective benchmarks.

## Authorship and status

Published by Claire Wang. Prepared by an OpenAI Codex assistant at the publisher’s request as a literature-based research map. This charter organizes existing publications and proposes further work; it does not report a newly performed experiment or independently reproduced proof. Source papers keep their original authorship.
