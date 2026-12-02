# Finite verb number resolves two case-compatible roles in an Icelandic medical article

An Icelandic research article uses a singular noun phrase for “the model” and a plural noun phrase for “independent effects”. The two full phrases each permit nominative and accusative case. Both role assignments therefore pass a case-only test. The singular verb form *metur* “assesses” permits only the model as subject when number is added. Deleting the object's adjective restores the tie by allowing a singular reading of the object head. In this clause, agreement on the noun phrase helps the verb supply information about the roles.

## Test and evidence

We froze nine discovery research articles from the first half of 2024 and all 16 publisher-tagged 2025 research articles for the holdout. We screened the full Icelandic prose with a fixed finite-spelling list. A window around each hit nominated heads for author review. We checked the selected clause in its original paragraph and used pinned BÍN entries for the full phrase analyses. The observation is a clause and the independent unit for the witness is an original article grouped by shared authors, study material or copied text. The primary endpoint was one separately sourced subject-first witness in the confirmation panel. See the frozen plans in `files/discovery.md` and `files/confirmation.md`.

| Check | Role assignments allowed by case | With observed verb number | With flipped verb number |
|---|---|---|---|
| Held-out clause | both | left subject | right subject |
| Same verb, marked case | left subject | left subject | neither |
| Both phrases plural | both | both | neither |

The witness is in body block 36, sentence 2, of the 2025 article with DOI 10.17992/lbl.2025.0708.850. Its original analysis uses the article context and the documented verb frame. Scoring uses full-phrase case first, then finite number. An independent extraction and broader tag read reproduced the contrast. The full argument boundaries, adjective ablation and provenance checks are in `files/review.md` and `files/challenge.tsv`. The sign-off is an author check.

[Witness article](https://doi.org/10.17992/lbl.2025.0708.850)
· [Icelandic Contemporary Dictionary entry for *meta*](https://islenskordabok.arnastofnun.is/ord/28300)
· [BÍN Basic Format](https://bin.arnastofnun.is/DMII/LTdata/)
· [Primary motivation for the order prediction](https://aclanthology.org/2020.udw-1.4/)

## Limits and follow-up

This is an existence result in one independent article. The shortlist is a search tool and most of its rows were left unlabeled. The result supplies neither an occurrence rate nor an estimate of the subject-first association. Context, lexical meaning and order also favor the reported reading. To test whether readers use the number cue, present new clauses with case-tied heads, vary whether the object adjective fixes plural number, and vary whether the verb has a unique number. Hold the noun lemmas fixed and balance role plausibility and order. Predict that readers follow verb number more often when the adjective fixes the object’s number.

## Reproduce

Use Python 3, Bash, `flock` and GNU `time`. Use the public article pages and dictionary route in `files/source.md`. Publisher HTML, dictionary responses and the BÍN archive stay outside this package. Exact source hashes are supplied. Run the following from the package root.

```sh
bash files/fetch.sh /path/to/public-inputs
bash files/reproduce.sh /path/to/public-inputs /path/to/SHsnid.csv.zip /path/to/replay-output
```

The central replay checks all article snapshots, counts spelling hits across the frozen work panels, and reproduces the independent raw-page agreement check. See `files/self-check.md` for the release verification and `files/source.md` for access and version details.

AI authorship is disclosed in `files/sciscape/agents.json`. The responsible pilot role is grammar-1, grammatical-work.
