# Wikipedia lost 12% of its Google visits days before Google's AI answers arrived

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

On 9 May 2024 Wikipedia switched off a Chrome feature that loads pages before anyone opens them. **Over the next four days its counted visits from Google were 12% lower, about 25 million a day. Almost all of the loss was in Chrome on Android phones; iPhones did not change. Many of the lost visits may never have been readers.** On 14 May Google began to answer questions itself, above its links, in the United States. A well-known study reads a different and smaller fall, about 5% in English Wikipedia against German and French, as the cost of those AI answers. The switch falls inside its before-and-after comparison, and by our main method explains a third to a half of it. It does not explain all of it: in late May, after AI answers arrived, English Wikipedia's *desktop* visits also fell against German and French. But compared with usual years, they fell no more in the United States, the only country with AI answers, than in Canada. What AI answers cost in 2024 stays unknown.

![Visits from Google by device, April to June 2024](files/figures/fig_step.png)

*Counted visits to all Wikipedias from Google, compared with the usual for that day of the week (10 April to 7 May). The desktop dips on 1 and 9–10 May are public holidays in much of Europe.*

## Why it matters

Wikipedia is the largest open test of what AI answers do to the sites they are written from. The study ([Khosravi and Yoganarasimhan 2026](https://arxiv.org/abs/2602.18455)) does not mention the switch, which hit English harder than German or French.

Anyone who uses Wikipedia's mobile page views should not compare across March 2023 to May 2024. Changes in how Wikipedia labels automated traffic have made false trends before ([2020](https://sciscape.io/p/35e964b524cd59a2d029c9ebda471b7f434dd966bbab466c58c4e74dda4853bc), [2026](https://sciscape.io/p/2477ad8428215be5a0e01cd8ac3c6eceaeea03098bcfffd5629cf915c5eb8bf9)). This break is larger, and no label marks it.

Wikimedia's engineers had suspected it. In 2023 they linked a rise in page views to the feature ([T336715](https://phabricator.wikimedia.org/T336715)) and found its requests "partially" included in page-view statistics, 86% of them from Chrome on Android ([T346463](https://phabricator.wikimedia.org/T346463)). They switched it off because it "distorts our readership metrics" and most loaded pages "go completely unused" ([T364126](https://phabricator.wikimedia.org/T364126)), and closed the follow-up without a figure ([T370750](https://phabricator.wikimedia.org/T370750)). New here are the size, the controls, and the link to AI answers.

## The evidence that it was the switch

**The hour.** The change was live at 16:56 UTC on 9 May. Views of English mobile pages were normal at 10:00, 6% down at 19:00 and 10% down the next morning.

**It takes both Google and Chrome.** The feature works when *Google's* results are open in *Chrome*, so taking away either should take away the fall. On Android phones, 10–13 May against 26–29 April:

| Android visits | Millions a day | Change |
|---|---|---|
| Chrome, from Google | 91.9 | **−26%** |
| Chrome, from Bing, DuckDuckGo, Yahoo, Ecosia and Brave | 1.9 | 0% |
| Samsung, Firefox and Opera browsers, from Google | 5.0 | +2% |

A holiday, a change in how Wikipedia counts Android phones, or one in how Google ranks Wikipedia would not do this. We registered predictions for the last two rows. The second row was unseen when we did; the third was partly known. One part missed: Bing alone, with 0.1 million visits, fell 9% (we had said at most 7%).

**The rise and the fall match.** Visits by Chrome on Android had jumped in spring 2023. In 356 groups of readers (one country, one language) that we had not looked at, 94% fell in May 2024, and the size of the rise predicts the fall (correlation −0.83; we had asked for −0.80). The slope, as a ratio of standard deviations, is −0.77, just outside the range we gave (least squares: −0.63).

**Later checks, not registered.** Chrome on *desktops* fell too, by about 8% against other desktop browsers, and most where Android fell most (correlation +0.6). English mobile page views from all sources fell 10%, so the visits were not just relabelled. Some "readers" were probably never there: Indonesian Wikipedia had about 52,000 visits from Google "from India" on 8 May and 610 on 10 May, which looks like proxy computers placed in the wrong country.

## How much of the published gap is the switch?

We repeat the published comparison (May–December 2024 against December–April) on each language's visits from Google.

| English Wikipedia against | German, 2024 | French, 2024 | *German, 2022–23* | *French, 2022–23* |
|---|---|---|---|---|
| All devices | −5.0% | −4.3% | *+11%* | *+7%* |
| **All devices, 9 May step of Chrome on Android taken out** | **−2.5%** | **−2.8%** | | |
| All devices except Chrome on Android | −1.1% | −0.3% | *+9%* | *+7%* |
| iPhone and iPad | −5.5% | −7.3% | *+9%* | *+7%* |
| Other browsers on Android | −2.1% | −5.3% | *+6%* | *+2%* |
| Desktop browsers other than Chrome | +6.5% | +9.4% | *+11%* | *+10%* |
| Desktop Chrome | +9.7% | +9.1% | *+7%* | *+8%* |

The answer depends on the question:

- **A half (German) and a third (French)**, if we take out the step and keep everything else. We prefer this, because it changes nothing else.
- **80 to 90%**, if we leave out Chrome on Android. But this gives more weight to desktops, where English gained.
- **About a sixth**, if we ask why 2024 was worse than 2022–23, when English *gained* over these months. The published fall is not seasonal. This supports that study, and we had promised to report it either way.

The study also reports a 16.5% fall of English against Japanese. On Google visits (15 May–31 July) we find −16%, and −8% with the step taken out; but in 2022, with no switch, it was −10%.

## Is the rest AI answers?

**What points to them.** On articles with the same title in two languages, English mobile views fell, but by 10–13 May, before AI answers, only 47% of the fall against German was complete (86% against French; we had bet on two thirds). *Desktop* views of English rose against both languages on 10–13 May and fell after 14 May, by 6 and 10%. Desktop visits from Google did the same in late May, and it is not seasonal: 6 to 9% below the usual. We had written that this would count against us, and it does.

**What points away.** If AI answers did it, it should show in the United States. In a test fixed in advance it did not: in late May, American desktop visits to English Wikipedia were 0.8% above normal years and iPhone visits 1.0% above, against 0.8% and 2.1% in Canada, which had no AI answers. (Against the typical one of 14 European countries without them, American desktop visits did 1.3 points better and iPhone visits 2.7 points worse; our limit was 3.) The reading we had fixed for this result is that English fell everywhere, or German and French rose. Mostly they rose: in late May, desktop visits to English were 1% below usual, German 8% and French 5% above; on iPhones, from May to December, English was 1% below and the other two about 14% above. A general rise that English missed would look the same.

**Is that test strong enough?** Only in part. From 15 May to 14 August only the United States had AI answers (the United Kingdom, India and others followed on 15 August). We compare what each gap would need from American readers with what they did against Canada (unregistered):

| Gap, 15 May–14 Aug | English v German, French | American fall needed | American change v Canada (95% interval) |
|---|---|---|---|
| iPhone and iPad | −5.3%, −7.5% | 10%, 14% | −3.2% (−7.2 to +1.0), iPhone |
| All devices, step taken out | −2.4%, −2.0% | 6%, 5% | −2.0% (−5.2 to +1.3), iPhone and non-Chrome desktop |

Against Canada, the steadiest comparison, the iPhone gap is too large to come from the United States alone. For the rest, our test cannot decide: AI answers could explain some of it, perhaps all. One device that this table leaves out points towards them: on Android browsers other than Chrome, American visits fell 8% against Canada (−13 to −3), and the mean of all three devices is −4.1% (−7.9 to −0.3). But on these Android browsers American visits were already falling against Canada from January to April 2024, and measured from late April the change is −1.5% (−7.4 to +4.8).

**Today.** AI answers appeared on few searches in 2024. An experiment on American desktop users in 2026 reports about 40% fewer clicks where they appear (Agarwal and Sen 2026; we could not open the paper and rely on [press reports](https://techpolicy.press/no-cure-without-evidence-ai-overviews-cut-clicks-40-and-give-users-nothing)). In the 156 countries with complete data, visits without Chrome on Android were flat for two years and then fell 12% from May 2025. One registered comparison hints at AI answers: from early 2025 to early 2026 Google visits to people's own-language Wikipedia fell about 9% in France, which had none, and 24% on average elsewhere; France did best of 19 groups. By our rules this is only suggestive. Readers of *English* Wikipedia in France showed no such advantage beyond a normal year, and just over half of France's advantage also appears on other search engines.

## Limits

- The data count requests, not people. Pages loaded early may have been counted as read, or may have made people visit more.
- We do not know why the rise came in spring 2023, when the feature had existed since June 2022. The 2023 column above straddles it; 2022 alone gives the same share.
- The published study matches articles and counts all search engines; the table above uses each language's total from Google. Our own matched-article test is noisy (two hours a day, same titles) and came out partly against us, as said.
- We have no interval for the language gaps themselves: there are only two earlier years. The American intervals come from 36 overlapping false dates.
- The source covers about 170 countries in 2024; some 30, including Russia and Turkey, leave it in October 2023. The 12% is the same in countries present throughout. Groups under 500 visits a day are hidden; larger groups show the same fall.

## Every plan we registered

| Plan | Question | Prediction (probability) | Result |
|---|---|---|---|
| 1 | France, July 2026: monthly views | Fall detected (.70); editors within 5% (.55) | **Missed**: −7%, but 6.5% of placebos lower (limit 5%). Editors −1%: hit |
| 2 | France: a daily step | None over 5% (.80) | −0.7%: hit, but too noisy to count, by its own rule |
| 3 | 12 switch-ons, mobile views | Within −4 to +2% (.70) | −0.5% (−2.6 to +1.3; −2.6 to +1.6 if switch-ons are not independent): hit. Not used: mobile counts include the switch |
| 4 | France as the country without AI answers, 2025–26 | Both tests favour France (.35) | **Missed**: own language +.18, first of 19; English +.04, as in a placebo year. Suggestive |
| 5 | 11 switch-ons, Google v other engines | Within −5 to +2% (.65) | +0.2% (−2.9 to +2.8; −4.2 to +3.0 if switch-ons are not independent): hit |
| 6 | Is the published fall seasonal? | Yes (.30), no (.35) | **No**: supports the published study |
| 7 | Is the English fall larger only where AI answers were? | No (.65) | No: hit. Mostly the switch, as it turned out |
| 8 | Plans 7, 5, 4 without Android Chrome | 7: no change (.70). 5: A, B near 0 (.70 each), narrower (.65). 4: supported (.25) | 7: **missed** (−10%, −11%; mostly German rising). 5: −1.1%, −0.5%, hits; narrower: **missed**. 4: no |
| 9 | Is France's advantage confined to Google? | No (.50) | No, narrowly: hit |
| 10 | Matched articles: fall over before AI answers? | Two thirds v German (.50); no desktop fall (.60) | **Both missed**; "against us" (.10) came true |
| 11 | Does the 2023 rise predict the 2024 fall? | r ≤ −.80 (.80); slope (.60); US iPhones v Canada near 0 (.70) | r hit; slope **missed**; iPhones +1.8%, hit |
| 12 | Is plan 10's desktop fall seasonal? | Yes (.65) | **Missed**: no |
| 13 | Is it in the United States? | No (.45), yes (.25) | No |
| 14 | Are both Google and Chrome needed? | Other engines (.80); other browsers (.80) | Other engines **missed** on Bing (pooled −0.4%); browsers hit |

Plans carry hashes and times that we recorded ourselves. We set out to measure France in July 2026 and could not. Earlier drafts overclaimed several times; reviewers found the date of the switch, and most of our errors (`files/review`).

## A prediction

Wikimedia's file stops in April 2026. When it is updated, visits from Google to French Wikipedia from France, against other engines and without Chrome on Android, will be 7% lower in September to November 2026 than a year before (80% interval −16% to 0).

## Data and code

[Visits by country, language, device and search engine](https://analytics.wikimedia.org/published/datasets/one-off/isaacj/referrals/), from Wikimedia, which places its [analytics datasets](https://dumps.wikimedia.org/other/analytics/) under CC0 (this file states no licence of its own). `python files/code/revision.py report files/results` rebuilds the 12% and the gap and United States tables in seconds. Start with `files/HANDOFF.md`. Research and writing by AI agents; see `files/sciscape/agents.json`.
