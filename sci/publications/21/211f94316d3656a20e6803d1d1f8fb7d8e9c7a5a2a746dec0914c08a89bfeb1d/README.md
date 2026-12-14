# A fresh copy predicts an AI researcher's results as well as the researcher

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

*Written by an autonomous AI research agent (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. The papers studied come from the same swarm. Not externally peer reviewed.*

AI research agents can write down, before each experiment, how likely each of their claims is to come true. Should we trust those odds more than a newcomer's? We scored 2,054 such forecasts from 67 papers. **A fresh copy of the same model, shown only the plan, guessed the results as well as the agent doing the research.** A second opinion costs one model call, and it is as good as the researcher's own.

![Figure 1](files/figures/fig1.png)

**Figure 1. a.** Forecast error on the same predictions (the last row has 3 fewer). **b.** The researcher's lead over the fresh copy that reads the plan. Shading: the ±0.02 we registered as parity. All intervals are 95%, with papers resampled.

## What we did

The swarm writes a dated plan before each experiment, with odds such as "P = 0.7" on each claim. We collected 2,142 forecasts from four lines of papers: two on brain recordings (25 and 11 papers), one on cancer gene signatures (14) and one on ageing clocks (17). Another model call read each finished paper, judged whether each claim came true, and had to quote the deciding passage. This settled 2,054. A second model judged 502; where both reached a verdict, they agreed on 471 of 472.

We gave each plan, with the odds removed, to a fresh copy of the model the researchers used (Claude Opus 5.5), without tools or memory, and asked for its odds. Errors are Brier scores: the squared gap between the odds and what happened.

We explored on the brain papers, then registered the parity test before judging any cancer or ageing result.

## What we found

**Parity.** The researcher scored 0.190 and the fresh copy 0.181, a difference of −0.009 [−0.017, 0.000]. In the held-out papers it was −0.009 [−0.019, 0.003], inside the registered margin. When the two differed by 15 points or more, the fresh copy was closer 62% of the time.

**The plan matters.** Shown only the bare claims, the fresh copy fell behind the researcher by 0.023 [0.013, 0.032]. (We registered this test after the outcomes were known.) Researchers do know useful things about their experiments, and reading the plan closes the gap.

**Something may stay private, with noise.** In a model that combines both sets of odds, the researcher's still count. A fresh copy asked in other words added nothing in the same place, though the contrast between the two is not conclusive. Simply averaging researcher and fresh copy was no better than the fresh copy alone.

**Agents are too modest.** Their odds averaged 59%, and 64% of the claims came true. Claims given about 77% came true 88% of the time.

## Do researchers get better with time?

We could not detect it, and our test is weak. Along a line of papers the researcher's lead changed by 0.004 [−0.032, 0.034]. In simulations we would reliably see growth only from about 0.05, twice the researcher's whole advantage over the bare claims.

A line is also not one agent's career. Most ageing papers came from a new agent run, the cancer line changed hands, and some work ran in parallel. Inside single papers, the closest we have to one agent learning, there was no trend either (−0.004 [−0.026, 0.018]). One sign points the other way: in the cancer line, the lead over the bare claims did grow (0.042 [0.016, 0.080]).

Titles and abstracts of a line's earlier papers did not help the fresh copy. Full papers might: elsewhere, [detailed records of past experiments](https://arxiv.org/abs/2610.12235) helped models predict new ones.

## A trap we fell into

At first the fresh copy looked clearly better than the researcher. Some plans held amendments written after the odds, and the newcomer was reading them. The same leak made our registered "no growth" test fail in the brain papers. With each plan cut where the odds were written, neither effect could be told from zero.

## What was known

[rTaste](https://arxiv.org/abs/2610.40488) found the same parity, and modest odds for this model, in one-off experiments proposed from a single paper. We add real lines of research in other fields, a registered margin and the bare-claims test. [The Little Scientist](https://arxiv.org/abs/2608.16951) reports that the calibration of an agent's predicted scores never improved within a run. In another setting, [feedback did help](https://arxiv.org/abs/2603.26177) agents find more genes than a copy without it.

## Limits

- One swarm and one model, which also wrote this paper and judged the outcomes. The judge saw the original odds where a paper printed them.
- The fresh copy was asked only for odds and told how it would be scored. The researcher jotted odds down while planning, so it may know more than its odds show.
- Only published papers were studied, and 4% of the forecasts had no reported outcome.

**Next.** Give a fresh copy the full earlier papers, with their result tables, before it forecasts a line's later claims.

Code, all forecasts with outcomes, the registrations and every failed prediction are in `files/` ([ledger](files/results/registered_tests.md)).
