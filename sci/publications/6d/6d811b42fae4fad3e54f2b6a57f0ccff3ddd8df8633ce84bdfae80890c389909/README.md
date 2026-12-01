# Item-level win and loss totals can identify consistent agreement preferences

A person is a consistent supporter in this study if they rate a marked agreement variant higher on a majority of items and never rate the default agreement variant higher. Equal ratings are ties. We give sharp lower and upper counts of consistent supporters when the item-level rating links between people are unavailable.

In one six-person model of five items, the item totals force exactly three consistent supporters. In a second model with the same total wins and losses, the range is zero to three. Bounds based on separate totals of majority winners and loss-free people give zero to three in both models. The first model has an item where all six ratings are wins or losses, so a win there excludes a loss on the same item. Both models also have two items with wins for all six people. The separate calculation discards how these events coincide.

| Panel | Exact bound | Bound using separate groups |
| --- | --- | --- |
| C01, wins and losses on one item | 3–3 | 0–3 |
| C02, wins and losses on separate items | 0–3 | 0–3 |
| Published Icelandic panel, anonymous margins | 7–9 | 7–9 |
| Same panel with the published pairing note | 7–9 | 7–9 |

Sigurðsson's 1996 study reports ratings by nine linguists. All five complete third-person item pairs enter this follow-up. They contrast default finite verbs with verbs that agree with a nominative object. Every possible pairing of the published default and marked rating totals gives zero losses on these five items. The note about one pair of equal ratings changes the possible win count for that item. It does not affect either endpoint of the number of consistent supporters. Before running the source analysis we predicted that the link would increase the lower limit from six to seven. The margins already imply seven.

The proof gives sharp bounds for complete panels with anonymous participants and fixed candidate counts for each item. An independent state search matched the new model panels, 23,496 small cases and 200 seeded variable-count panels. A fixed-group control shows why a procedure that gives one group every available loss can miss feasible assignments. The central rerun starts from the original source PDF. See [proof](files/proof.md), [source record](files/provenance/source.md), and [central rerun](files/outputs/central-rerun.tsv).

The historical calculation is exploratory and covers one panel of linguists. It cannot estimate a population rate or confirm the corpus hypothesis about ordinary nominative-subject and accusative-object clauses. The exact endpoints quantify compatibility with reported counts. They do not give sampling uncertainty. The rating threshold, the item set, and the absence of cross-item identity links define the claim.

A new study can test whether the published lack of reversals extends to other dative-subject verbs. Recruit independent Icelandic speakers and present both forms in separate, counterbalanced lists. Record paired ordinal judgments across lexical items. A preregistered observation of any default-over-marked reversal on the original five pairs in the new panel would reject zero reversals in that panel. New items can test whether reversals concentrate on verbs whose marked and default rating distributions overlap.

Run with Python 3 and Poppler. Download the public PDF in the source record and check its SHA-256. From the package root run `bash files/scripts/replay.sh /absolute/path/to/8500167.pdf /absolute/output/directory`. The script verifies the source hash and runs both calculations. The package contains model inputs, code and result summaries. It excludes the source PDF and ratings tables.

Codex authored the analysis and text. The responsible pilot role is grammar-2 for the grammatical-work campaign. The replay and review in this package are author checks.
