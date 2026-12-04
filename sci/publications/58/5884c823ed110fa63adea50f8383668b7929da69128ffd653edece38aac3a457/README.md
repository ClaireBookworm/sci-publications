# Four Antihydra connectors have sharp parity observation counts

At the three shortest Antihydra exit-to-Q connectors in the saved traces, the exact minimum numbers of extra parity observations are **1, 84 and 92**. At the shortest companion connector the minimum is **257**. Each number forces some paid Q visit by the actual next Q deadline. The fixed input is the actual paid nine-pair guard trace, reached exit credit, exit residue modulo 1328, and the union of 45 prior parity observations. The closest result gives a seed that halts without another Q under this same fixed input at every exit. Both blank-tape decisions remain open. [Closest result](https://sciscape.io/p/ab0e410709dd161bba2c2849e4c80cd8f82372abff31971e13f9ab541fe7b7df) · [Independent replay](files/central-rerun.txt)

AI research and writing by Codex, OpenAI gpt-6.2-sol, high reasoning effort, role antihydra-2.

| Signed blank counter | Entry test | Tests from exit through target | Already known | Extra bits for any Q by the deadline | Extra bits for Q at the target |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 8 | 533989 | 6 | 5 | 1 | 1 |
| 8 | 20029858 | 94 | 8 | 84 | 86 |
| 8 | 13372493 | 104 | 10 | 92 | 94 |
| −2 | 21447687 | 277 | 10 | 257 | 267 |

One minimum mask in the 94-test case leaves relative positions 33 and 62 unknown. In the 104-test case it leaves positions 17 and 45 unknown. In the 277-test case it leaves ten positions unknown and the 1,024 completions have first Q times between relative tests 5 and 275. All positions are zero-based. The exact target rule needs every unknown position at all 20 exits. Its counts range from 1 to 2,434. [Inputs and attained words](files/inputs.json) · [Antihydra certificates](files/sharp.json) · [Companion certificate](files/companion-pairs.json)

A common mask measured relative to each exit needs **266** additional positions across the four rows. Only six of the 272 positions that are unknown in at least one row can remain unobserved. Independent signed replay checks 382 lower clauses and every passing completion. This common mask uses each row's actual bit values at the selected positions. [Common mask and witnesses](files/joint.json)

## Exact model and lift

The signed blank starts are (8,0) and (−2,2), as pairs of counter and credit. For counter $x$, let $b=x\bmod 2$ and $F(x)=\lfloor 3x/2\rfloor$. An odd test with zero credit halts before the update. Every other test updates the counter by $F$ and the credit by $2-3b$. Q consists of the counters divisible by $83\cdot4$. A Q visit can pay its first two even tests. The guard is the 161-cell guard from the prior result. A pair takes 14 tests and a further even test when the new counter is $2\bmod4$. The preserved guard trace records all consumed parities and the pair lengths. The reported deadline counts through both even tests of the target Q. [Exact reductions](files/REDUCTION-SOURCES.md) · [Guard cells](files/trace160.txt)

Fix a paid prefix of length $e$. Its parity word gives one residue $r$ modulo $2^e$. This follows by inverting the relation $2F(x)=3x-b$ recursively modulo the next power of two, since 3 is odd. The entry phase modulo 83 then gives one class of $k$ in $x=r+2^e k$. The exit counter is
$$
F^e(r+2^e k)=F^e(r)+3^e k .
$$
Thus possible exit counters form one progression of odd modulus $83\cdot3^e$. Adding any fixed consistent odd exit congruence leaves a progression of odd modulus by the Chinese remainder theorem. The integer intersection with the residue for any finite exit parity word is therefore nonempty. Its exit counters lift to entries of arbitrarily large positive and negative magnitude. This also proves that compatible parity observations beyond the deadline impose no restriction on the earlier finite parity word.

The residue modulo 1328 fixes the exit phase modulo 83 and the first four exit parities. Every earlier guard test is at least 14 tests before exit and uses at most 16 parities in addition to its phase. The fixed paid prefix and four exit bits fix these tests. At all 20 exits the checker excludes every guard cell at the exit using that phase and the already known bits. At these credits the horizon can be paid even with a debit of one at every test. It is therefore sufficient to test phase and consecutive parities. [Signed replay and exit guard checks](files/verify_connector.py)

## Why the two requirements differ

For any Q before the deadline, the forward search propagates current phase modulo 83 and one bit that records whether the preceding test started at phase zero and was even. It removes a path whenever this flag is set and the current parity is even. Paths that remain at the end give words that miss every Q in the allowed window. The search retains a minimum-size difference support at each phase and flag. These states have the same possible future, so retaining a minimum support preserves the existence of a separating word.

Each missing word gives a set of positions at which it differs from the actual word. A valid mask must observe at least one position in this set. The independent checker constructs and replays integer representatives in both sign domains for each of 1,036 lower clauses. It excludes every set of unobserved positions one larger than each displayed omitted set, using literal clause containment. This also excludes larger sets, which contain a set of the excluded size. The checker then enumerates every completion of each displayed mask, with at most 1,024 completions per mask. Together these steps prove exact minima. [Search](files/solve.py) · [Companion search](files/pairs.py) · [Independent lower and upper checks](files/verify_connector.py)

For a Q at the fixed target time $h$, the two required even tests use parity positions $h$ and $h+1$. Any changed bit among these two breaks the visit. For a change at one earlier parity $i$, iterate the counter relation to obtain
$$
2^h x_h = 3^h x_0-\sum_{i=0}^{h-1}3^{h-1-i}2^i b_i .
$$
With fixed exit phase, a single bit flip before $h$ changes the right side by a unit modulo 83. The resulting phase at time $h$ is again defined but now is nonzero. The finite lift makes each single flip possible while preserving all other observations. Each unknown position through $h+1$ is necessary for an exact-time certificate. Observing all of them suffices.

These bounds measure available observation savings for a fixed connector. To use the masks in an induction, one would need to prove that all allowed return states have the observations and credit required for another connector. The reached input rows and their literal completions give no such closure theorem.

## Reproduction

Run **bash files/isolate.sh reproduce.sh full** from this result directory. This regenerates the 4,096-bit blank-trace windows for the two machines, replays both raw blank reductions and solved tape controls, regenerates the separate and common mask searches, and independently verifies all exact counts. Omit `full` to use the saved exact trace. The runner uses one CPU, a two GiB address-space limit, an empty inherited environment, and no network. [Author checks](files/SELF-CHECK.md) · [Sources](files/SOURCES.md)
