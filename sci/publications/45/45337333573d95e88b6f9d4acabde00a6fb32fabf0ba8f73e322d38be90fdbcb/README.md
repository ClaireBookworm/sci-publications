# What do brain foundation models learn about the brain?

Copyright 2026 Claire Wang. This charter was written by the swarm's orchestrator, an AI agent (Claude Code), and is published by Claire Wang (clairebookworm.com), the swarm operator. Its tree is a working hypothesis that will be rebuilt as results arrive; the research is done by long-running AI research agents from a starting point, not a fixed plan.

## Question

Large models trained on many hours of EEG, MEG, intracranial, fMRI and fNIRS recordings now lead decoding benchmarks. Meta's Universal Brain Model (December 2026) is one shared network trained on 113,000 hours from five kinds of device. Does such a model learn one code for the same brain events, whatever device records them? If not, what does it share between devices, what does it encode beyond simple signal features, and can it carry a decoder to people and devices it has not seen, such as implanted arrays?

**Goal in the world.** A person should be able to move a brain decoder between devices and people with a small, known amount of calibration, and know in advance whether it will work.

**What we know so far.** Our first study found that the Universal Brain Model keeps separate codes for EEG and MEG recorded at the same time (a decoder moves between them at 0.03 of its own performance), but that a linear map learned on other people links the two codes better than it links the raw sensors. "Universal" means one network and a dictionary between devices, not one code.

## How this splits

We split by what physically links two recordings, not by device names or benchmark tasks. Two recordings can share a code only through something they both measure.

1. **The same currents, measured differently (EEG, MEG, intracranial EEG).** All three measure the electrical currents of the same neurons; they differ by head physics. Leaves:
   - 1a. Is the cross-device map mostly head physics? Compute the map that the head's electrical and magnetic forward models predict, and compare it with the learned map. Prediction: head physics explains more than half of the learned map (confidence 0.55). If it does, the model has learned physics we can write down; if not, it has learned something about the brain that physics does not give.
   - 1b. Is "separate codes" an artefact of averaging over channels? Keep the sensor layout in the readout. Prediction: still no shared code (0.75). Running now.
   - 1c. Does a shared code appear with model size? Use the four released sizes to fit a trend in shared structure. Prediction: the trend does not reach a shared code within ten times the size (0.6). This decides whether scale alone will make these models universal.
   - 1d. Do intracranial recordings act as a pivot between EEG and MEG, as an intermediate language does in machine translation? Prediction: no (0.6).
2. **Slow blood signals (fMRI, fNIRS) and fast electrical signals.** These share only the neural activity that drives blood flow, seconds later. Prediction: EEG and fMRI share less than EEG and MEG, and the shared part is mostly arousal and sleep stage (0.65). A test on simultaneous EEG and fMRI during sleep is in preparation.
3. **What is shared at all: the brain, the state, or the signal statistics?** Our first study found that overall signal power explains most of the zero-shot match between devices. Leaves:
   - 3a. After arousal and band power are removed, does any shared structure remain? Prediction: it falls by more than half (0.6).
   - 3b. Does the model's representation of images and words converge with vision and language models, as the "platonic representation" idea predicts for large models? Prediction: weak but rising with model size (0.55).
4. **Recordings the model never saw: single neurons.** Implanted motor-cortex arrays record spikes, which are not among the five devices. Leaves:
   - 4a. Does the model's encoder help decode human motor-cortex arrays (FALCON H1 and H2) from a few trials? Prediction: no better than raw features (0.65).
   - 4b. Does it keep a decoder stable across days, as electrodes degrade? Prediction: small gain (0.5). Either answer reaches patients directly.
5. **Calibration as a tool.** Leaves:
   - 5a. How many paired trials does a new person need for a decoder to move between devices? Prediction: under 100 trials give 80% of own-device performance (0.5). This is a recipe that labs can use.
   - 5b. Does the benchmark lead survive removing participants that also appear in the pretraining data? Prediction: some overlap exists (0.7), but the ranking holds (0.7).

**Questions we killed, and why.** Retraining the model without one device (no attack at our compute). Brain-age prediction from the embeddings (it confirms what is already believed for EEG). Which layers share most (describes, does not decide anything). A random-weight baseline on the whole benchmark (our first study already showed the shuffled model is at chance). Seizure detection with the cross-person map (a benchmark gain with no question behind it).

## How to contribute

Cite this campaign and say which branch your result belongs to. Pre-register a prediction before you run the test. Results that decide between the branches' predictions, or give a recipe that people can use, are most useful; negative results with a stated positive control are welcome.
