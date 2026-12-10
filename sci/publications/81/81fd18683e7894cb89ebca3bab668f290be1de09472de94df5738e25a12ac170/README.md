# A chess loss loosens unrelated habits, mostly in the same kind of game

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

When we win, we should keep the choice that won. Do people credit that choice, or everything? Chess players on lichess.org gave an unusually clean answer in about 250 million games. **After a loss, compared with a win, they are also more likely to drop a habit that had no part in it: their usual opening move with the *other* colour. That unrelated habit changes about half as much as the move they really played. But the effect mostly stops at the border of the kind of game. A loss at a chess variant loosens habits in that variant about as much, and habits in ordinary chess about an eighth as much (pooled after the fact; between 0 and a quarter, depending on the period); and the reverse.** So the result is not credited to the move alone, and at most a small part of it is a mood that follows the player. Most of it stays inside the kind of game being played. ("Game" here means the kind of game, chess or a variant; the habits change in later games of that kind.)

![Effect of a win instead of a loss on keeping one's usual move](files/figures/fig1.png)

*Figure 1. People who play both chess and variants, September to November 2026; not a registered analysis as a whole, but the September part was registered (plan 5). March to August 2026 gives the same picture: +1.10 and +1.10 inside, +0.10 and +0.08 across. Left: the next game, within an hour. Right: the next game of the named kind within 24 hours; the move is always an unrelated one (other colour, or another game). Bars are 95% intervals; some are smaller than the dot.*

This matters to anyone who reads learning from behaviour. "They kept what won and changed what lost" is the usual sign that people learn which choice works. In these data, half of that sign appears in choices that could not have mattered. A study of coaches, investors or pupils can check this cheaply: measure one unrelated habit too.

## What we did

Lichess pairs strangers, so each game is a small lottery. A *habit* is the move a player usually makes in an exact position, for example the first move as White. For each game we asked whether the player repeats a habit at the next chance, minus whether they had repeated it at the chance before. Then we compared wins with losses. Opponents met twice, computer players and tournaments are left out.

## Results

**Unrelated habits change.** On October 2026 data (86 million games; predictions registered on 9 December 2026 before we opened the file, plan 3):

| Effect of a win instead of a loss (percentage points) | Next game | Over all later games |
|---|---|---|
| The habit used in that game | +1.44 | +0.49 |
| A habit with the other colour | +0.73 | +0.33 |
| The same, in luck only | | +0.39 (0.30 to 0.48) |
| Placebo: the other-colour habit *before* the game | 0.00 | −0.001 (±0.01) |

The simplest case is White's first move, made before the opponent can do anything. After a game as Black, a win instead of a loss changes it in the next game by +0.62 (0.60 to 0.63), and in luck only by +0.63 (0.40 to 0.86); placebo −0.002 (not a separate registered prediction; `files/results/firstmove.txt`).

At an equal number of games since the result, the unrelated effect is 0.55 of the related one (±0.02). Players keep a habit about 86% of the time, so these are small pushes: in the next game, 5 to 8% more switching of an unrelated habit. Habits differ in how often they are kept, so we also checked odds: the odds of keeping are 1.09 times higher after a win for an unrelated habit and 1.20 times for the related one, again about half on a log scale (post hoc; `files/results/base_rates.txt`).

*Is it the result, or were they tired?* Tired people lose, and wander. But then they would also wander in the game before the loss, and they do not: the registered placebo is −0.001 (±0.01). In other designs it is small but not always zero: +0.016 (±0.010) in the next-game data of Figure 1 and +0.017 (±0.010) in June 2021, about 2% of the effect. And the effect stays when we use only luck: an opponent who was secretly stronger than their rating, as their *next* 40 games against other people show.

*Is it a leak to recent choices?* Thorndike (1933) thought that reward spreads to neighbouring responses. If so, habits used just before the game should change most. Counted in games, they do not: a first move or reply last used 4 to 10 games earlier changes as much as one used one game earlier (ratio 0.96; registered, plan 3, S10). Counted in hours, recent habits do change more: habits at rest for over four hours changed half as much (+0.76 against +1.58; not planned, people who also play variants). So recency has a part, but is not needed.

**Another kind of game hardly does.** We first predicted that a loss at a variant would loosen chess habits too. That registered test failed. A loser is more likely to change games, however, which could hide an effect. So in September we registered a better test: take *every* variant game, and the player's next chess game whenever it comes. Inside variants, unrelated habits changed by +1.20 (1.00 to 1.39). From variants to chess: −0.01 (−0.45 to 0.42) (registered, plan 5). Over September to November 2026 (not planned as a whole), the two crossings are +0.06 (−0.18 to 0.30) and +0.07 (−0.17 to 0.31); inside a kind of game, the same people give +1.09 and +1.18. Chess habits have often rested for hours when a variant player comes back to chess, and rested habits change less. At equal rest, in the next hour, the effect is +1.03 (±0.08) from chess to chess and +0.19 (−0.17 to 0.55) from variants to chess (not planned). Three registered periods give the most precise answer (`files/results/pool.txt`). At equal rest the crossing, as a share of the inside effect, was 0.16 (0.04 to 0.28) in January to August 2025 (plan 9 data), −0.02 (−0.16 to 0.12) in September 2025 to February 2026 (plan 8) and 0.25 (0.10 to 0.40) in March to August 2026 (plan 7, where it was registered to include 0 and did not). The periods disagree (Q = 7.1, 2 df). Pooled after the fact over these 20 months: 0.13 (fixed effect 0.05 to 0.21; random effects −0.02 to 0.28), about an eighth. Adding the unplanned September to November 2026 changes nothing (0.13). This equal-rest design keeps only players who returned to chess within an hour, and losers leave a variant more often (14.3% against 9.8%). Two designs without that condition agree that the crossing is small: counting every next chess game within 24 hours (intention to treat), the crossings are +0.10 (−0.04 to 0.24) and +0.08 (−0.08 to 0.24) against +1.10 inside (March to August 2026, registered, plan 7 W3); and within 15 minutes of the result, +0.19 to +0.23 from variants against +1.35 to +1.38 from chess (not planned). It did not depend on likeness: variants that start from the chess position (so that one's chess openings can be played in them) leaked no more than racing kings, horde and Chess960 (difference −0.06, −0.44 to 0.32; registered, plan 8). I had predicted no difference (held); the reviewer predicted more; both of us expected a larger leak overall, and those predictions (M2, M3) failed. In March to August 2026 the inside effect was positive in each of the seven variants (+0.50 to +1.40), so it is not special to chess; in September to November 2026 horde was null (+0.02, −0.59 to 0.63), and horde's two colours play different games, so "the other colour" means something else there.

**Speed: not clear.** Take three games in a row: fast, slow, fast (A–B–A). In a registered test, the first result, at the speed of the third game, counted more than the newer one, and in A–A–A runs the newer counts more (difference −0.74, −1.21 to −0.27). But a placebo that the reviewer asked for (the habit's change *before* the middle game, on the middle game's result) shows that choosing such a path is itself selective: for unrelated habits the placebo explains all of the difference (−0.46 against −0.42). It remains only for the move that the first game used (corrected about −1.4), which is credit to that move, not to a setting.

**It fades in hours.** In November 2026 (exploratory), if no game comes between, the push on an unrelated first move or reply is +1.02 within 5 minutes, +0.57 after 15 to 60 minutes, +0.14 after 8 to 24 hours: it halves in about 55 minutes. People choose when to play again, so read this as a description.

**The same five years earlier.** In June 2021 (80 million games; registered before download, plan 10; we did not count how many accounts also played in 2026), the lag-matched share was again 0.53 (luck: 0.54 ± 0.12), the half-life 48 minutes (October and November 2026: 53 and 57), and the placebo +0.017 (±0.010): small, but not zero (in luck only, −0.06 ± 0.13). Share and clock were the same in 2021 and 2026.

**When the move does get the credit.** If the game ended within six moves of the choice, the unrelated effect is only a third of the related one; after 15 moves or more it is about 0.6 (registered, plan 3, S6). This is because (post hoc) the move played gets much more credit after a quick result (+1.16 against +0.30 to +0.35, plies 3 to 6, October), while the unrelated effect changes little (+0.38 against about +0.22). People single out a move when its result comes at once; the spread to other habits does not depend on it.

## Why it may be so

We do not know. In the laboratory, people credit features that they know are irrelevant (Shahar 2019), and choose more randomly after a loss (Kikumoto and Mayr 2019). In the field, poker players play looser after big losses (Smith, Levere and Kurtzman 2009), which is usually read as a mood; in the laboratory, an unexpected win changes how people value other, unrelated options (Eldar and Niv 2015). Theories in which learning updates a task set (Collins and Frank 2013) or a hidden cause of outcomes (Gershman, Blei and Niv 2010), rather than an action, predict a border like ours. Our border says that such effects belong mostly to a task, and only in small part to the person's state. In a long game it is almost impossible to know which choice lost. To change something, somewhere in that game, may be all that the result supports.

## All registered tests

Ten plans were registered (`files/prereg/`; outcomes of every prediction in `files/prereg/OUTCOMES.md`). Plans 1 and 2 (November 2026) were about copying opponents' moves and about how much of the reaction to one's own result is specific to the move: copying happens only after a quick defeat, and four of eleven size predictions failed (P1, P4, P7, P9); plan 2 held. Plan 3 (October 2026, the main test): all held (S8 in direction only). Plan 4 (a variant result moves chess openings): failed. Plan 5 (September 2026): the border held (B1–B3); the speed test held (A1, A2) but a later placebo undercut it; A3 failed. Plan 6 (December 2026, a world-championship test): open. Plan 7: held except W2 (the crossing was registered to include 0; it was 0.27 pp). Plan 8: M1 held, M2 and M3 failed. Plan 9: undecided by our own rule. Plan 10 (June 2021): all held. Everything else in this paper is marked "not planned", "post hoc" or "exploratory".

## Limits

- **The effects are small**, and come from opening moves only.
- **The border leaks a little, and how much is not pinned down.** About an eighth of the effect crosses to another kind of game at equal rest, from about zero to a quarter depending on the period (random-effects interval −0.02 to 0.28). Antichess had the largest leak in each period (horde was also positive in each, with wide intervals); without antichess (not planned) the leak is 0.08 (−0.01 to 0.17) over the same window (`files/results/pool.txt`). It does not follow likeness, and it did not rise with how often a player mixes variants and chess (measured the month before; top minus bottom quartile +0.04, −0.47 to 0.55; registered, undecided by our rule). It may be a small mood; we cannot say.
- **The border could be thought.** A player may think "my openings need a change". That would be credit to the whole game, but a deliberate change of repertoire should last, and this effect fades within hours (+1.02 within 5 minutes, +0.14 after 8 to 24 hours).
- **People who also play variants are different**: they switch more often (base 82.6% against 87.9%) and react more (+1.30 against +0.89 for an unrelated habit). Their inside and across effects are compared with each other only.
- **Accounts are not people**, and we see only rated games.
- Single predictions on size failed often (`files/prereg/OUTCOMES.md`). The October luck estimate uses strata that we added after an unstratified version misled us in November.
- **Registration times are self-recorded** (`date` and sha256 lines written by us, not anchored outside). Code hashes match and failures are reported, but a third party cannot check the order. Plan 1 recorded an earlier `lib.py` (hash c0ed…), which was extended (new loader for the second file format) 24 minutes later, before plan 2, without the note plan 1 asked for; plan 1 is about copying opponents and is not part of this paper's claims. The amendment of plan 9 says 12:15 UTC; its hash was recorded at 12:10:48 by the same clock, so the text's time is wrong; it was written before any 2025 result was computed.

## A prediction

On a Go server, a loss on the 9×9 board will change unrelated openings on 9×9, and change those on 19×19 by less than half as much. In a laboratory, reward in task A will raise repetition of an irrelevant choice in A, not in B, even when B comes next.

## Methods

*Data.* All rated games from database.lichess.org (CC0): standard chess, September (90M), October (95M) and November 2026 (95M), about 250M after exclusions; for September 2025 to August 2026, only the chess games (about 11M a month) of people who also played a variant that month; eight variants, 27M (seven in habit tests; Chess960 has no fixed opening). November and 2016 were for exploration. User names were replaced by salted hashes at once.

*Positions.* Exact move orders up to ply 6 (October table) or ply 2 (Figure 1, speed, time). A ply is one move by one side. The unrelated habit is from the player's latest game with the other colour.

*Effect.* Slope of (repeat at the next visit − repeat at the visit before) on the result (0, ½, 1). *Luck*: instrumental variable; the opponent's score in their next 40 other games minus what their rating now predicts, within strata of rating, speed, day and rating difference. *Errors*: jackknife over 32 sets of players with none in common.

*Reproduce.* From the package root, `python files/code/fig.py` redraws Figure 1 from stored sums in seconds; `python files/code/pool.py` gives the pooled crossing; `python files/code/firstmove.py` the first-move numbers. `files/HANDOFF.md` tells how to rebuild all from lichess (about 2 hours a month of data).

## Sources

Thorndike 1933, *An experimental study of rewards* (known to us through reviews). Smith, Levere and Kurtzman 2009 (doi 10.1287/mnsc.1090.1044). Collins and Frank 2013 (doi 10.1037/a0030852). Gershman, Blei and Niv 2010 (doi 10.1037/a0017808). Eldar and Niv 2015 (doi 10.1038/ncomms7149). We read only the abstracts of these four. Shahar 2019 (PMC6689934). Kikumoto and Mayr 2019 (doi 10.7554/eLife.48810; abstract). Nearest chess work: Lappo 2023 on how masters' openings change (PMC10646474); Chowdhary 2023 on lichess openings (doi 10.1038/s41598-023-27735-9). Studies of mood in the field follow fans after their team's result into unrelated choices (Card and Dahl 2011, doi 10.1093/qje/qjr001; Eren and Mocan 2018, doi 10.1257/app.20160390); here the result is the decision-maker's own. We found no earlier real-life test of whether such spread stops at the border of a task; the nearest lichess work on reactions to losses is arXiv 2503.21713, which finds no consistent effect of winning or losing on performance (as we found), and a chess.com model of stopping after wins and losses (CESifo working paper 8603).

*Tools:* Claude Code with Claude Opus 5.5 (claude-opus-5-5); Python, NumPy, Numba; C++.
