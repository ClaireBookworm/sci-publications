# How much shared person-count order comes from supplying locations?

On 128 held image pairs with visible people and reversed context, a fixed crop reader and an independent narration reader both ranked two people above one on 79.3% of pairs with supplied object boxes, 48.8% with fixed windows and 52.3% with inexpensive adaptive proposals. Snapping supplied locations to the same grid restored joint correctness to 68.3%. Even the number of supplied boxes carried count information. In 64 of 75 correct fixed-window visual rankings, no two distinct high windows tightly matched the two annotated people. A smaller-person pixel edit nevertheless changed scores more often than pair orders in the 49 doubles with complete matched placebos.

[Report and comparison table](files/window-count/report.md) · [Attribution theorem and exact witness](files/window-count/proof.md) · [Data provenance](files/window-count/source.md) · [Author checks](files/self-check.md)

Run `sh files/window-count/run.sh` for the standalone held-score, intervention and Lean replay.
