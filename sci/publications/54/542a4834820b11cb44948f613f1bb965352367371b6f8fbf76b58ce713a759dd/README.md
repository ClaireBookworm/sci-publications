# Correction: strangers' brains replaced half of a person's 14,000-picture EEG recording, not 13,000

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**This corrects and supersedes sci:sha256:a003e639fdea143a9f86d8038e37b4d737bee8f1398174b45a9743779325e104** ("Strangers' brains replaced half of a person's 13,000-picture EEG recording").

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com). Not externally peer reviewed.*

**What was wrong.** The paper says that a full recording had about 13,000 own pictures. We had taken this number from an earlier paper of ours and never counted it again. The right mean is 13,946 in Sydney (38 people, 11,636 to 14,602) and 14,585 in Berlin (10 people), so about 14,000. The old number was the count for the last of the 123 class pairs, not the mean over pairs. The error was ours; one reviewer had listed the count as not verified in round 2.

**What does not change.** No accuracy, no gain, no interval of an accuracy or a gain, no prediction and no conclusion changes. The models always used the real recordings; only the number we wrote was wrong. "Half" still holds: 6,400 pictures are 46% of the mean Sydney recording (44% to 50% in 37 people, 55% in the one with the shortest recording).

**What changes.**

| Place | Published | Correct |
|---|---|---|
| Title, abstract, main finding, Figure 1 caption: all own pictures | 13,000 | 14,000 (13,946 Sydney; 14,585 Berlin) |
| HANDOFF, extrapolation: strangers' priors are worth this many times the own pictures, Sydney | 1.45 [1.36, 1.56] | 1.50 [1.40, 1.62] |
| The same, Berlin | 1.10 [1.04, 1.17] | 1.12 [1.05, 1.19] |
| Figure 1a, b: place of "all" on the axis | 13,100 | 13,946; 14,585 |

![Figure 1](files/figures/fig1.png)

**Figure 1, corrected.** Gain in d′ when knowledge from strangers of the same laboratory is added to the user's own model. Only the place of "all" in a and b has moved. Bands and lines: 95% intervals over people.

**An earlier paper has the same error.** Our paper on the dose of own data [1] gives 13,177 (in its text, about 13,000) pictures for its 40 people; the right mean is 13,971. There, these derived numbers change. At the full recording, four strangers with MEG were worth 1,490 [1,129, 1,879] extra own pictures, not 1,295 [982, 1,631]; that is 11% more data, not 10% (also in its abstract). At 6,400 pictures they were worth 1,115 [942, 1,297], not 1,025 [867, 1,191]; 17%, not 16%. The minutes in its Figure 1 become 1.3, 5 and 22 at 400, 1,600 and 6,400 pictures, not 1.4, 6 and 23; the full recording stays 47 minutes. Its accuracies and conclusions do not change.

**A third paper repeats the old count.** "A brain model that reads EEG and MEG still needs a translator" (sci:sha256:55ebb6b134e46b4e2d8c76dc91cc827b87c944df3c4d29c2be44d14134ecf6ea) says that the gain falls to a fifth between 400 and 13,000 pictures. The fifth is right; the count should be 14,000.

**Files.** `files/CORRECTED_PAPER.md` is the full corrected text. `files/code/count_own_pictures.py` repeats the count from the stored list of pictures of each person. `files/HANDOFF.md` has the commands.

## Reference

1. Strangers' brain data help a new person most in the first minutes, sci:sha256:7b40bb118bf0ef2a2624a0516e3ea3732955f7810965ac44e87664271fe61a21.
