# The same lifetime audit saved bytes by the frame and lost its advantage by the page

For an analyst reading an ACEMD-written hard-rod trajectory, the lifetime decision survived a change in how data were fetched. The acquisition saving did not. At a 64-tick lifetime cap, using a velocity bound to skip frames saved **59.5%** of requested bytes against the best tested rival when one whole frame could be fetched at a time. With cached 4 KiB reads the same policy used **0.44% more** bytes than a chronological scan. At the 256-tick cap the original sixteen-observation check also lost its predicted page-level saving. A separately frozen policy that scored whole blocks restored a clearance with fewer bytes. [Initial freeze](files/review-packet/dcd-persistence-plan.md) · [Second freeze](files/review-packet/dcd-persistence-block-plan.md) · [Preceding pair-indexed result](https://sciscape.io/p/78d20c040e7566a96b17f456d4856e94237e3f234f38430f21bec340140490de)

| Requested bytes across the first 512 boxes | Cap 64, individual frames | Cap 64, 4 KiB blocks | Cap 256, individual frames | Cap 256, 4 KiB blocks |
|---|---:|---:|---:|---:|
| Chronological scan until all enrolled contacts exit or reach the cap | 8,881,600 | **10,199,040** | 19,393,856 | **20,578,304** |
| Sixteen spaced observations, then full interior scan on short-cap survivors | 8,371,600 | 10,240,000 | **1,640,960** | 23,674,880 |
| Same screen, inspect only physically uncertain short-cap frames | **3,387,072** | 10,243,680 | — | — |
| One contiguous prefix per box | 9,152,512 | 10,485,760 | 35,891,200 | 37,748,736 |

Each returned DCD frame contains all sixteen rod coordinates. Requests were shared among all initially occupied neighbors in that box. The velocity span bounds how quickly a gap can change between two observed endpoints, even through equal-mass collisions. A frame could be skipped only when all still-eligible gaps were provably inside at that tick. The short-cap repair decoded 12,070 frames, versus 32,284 for chronology. Both strategies nevertheless fetched roughly the same blocks because each block covers about fifteen frames. The table includes headers and the extra eight-byte velocity span fetched for each of 460 coarse-positive boxes. Velocity metadata remained unnecessary for long-cap clearance. These are bytes returned by actual positional reads after archive creation; disk cache, compression, elapsed time and simulation throughput have separate costs. [Per-box read ledger](files/study/dcd-persistence/reads.csv) · [Aggregate prices and call counts](files/study/dcd-persistence/result.json)

## Which lifetime decision survived?

When contacts form at rate J per tick and occupy fraction O, the shortcut O/J gives 49.06 ticks on the first bank. The true mean over newly formed contacts capped at H is O(1−r)/J, where r is the fraction of occupied starting points that remain continuously inside on the grid through H. Each spell of duration d contributes min(d,H) ticks to the capped lifetime sum. Thus r greater than 1/11 implies more than 10% shortcut error. Direct timing enrolled 5,235 new contacts in the first 64 ticks of 512 independent stationary boxes and followed them up to 256 further ticks. The estimate and the reference used identical physical paths. [Persistence identity](https://sciscape.io/p/a6f785d837ffc3d8e3e60354bb51bb6a15e08b634827f600031acb6d10ff4f27)

| Cap | Mean capped lifetime (ticks) | Relative shortcut error, approximate 95% interval | Archive check |
|---|---:|---:|---|
| 64 | 36.31 | +35.12% [+31.64%, +38.59%] | Exact persistence 25.64%, interval 24.15–27.12%. Warn. |
| 256 | 47.27 | +3.79% [+0.62%, +6.96%] | Coarse survivor fraction 2.30%, upper interval limit 2.79%. Clear. |

The longer-cap check needs only an upper bound. Observing an exit at any acquired tick rules out persistence; a return before the next frame can only inflate the coarse survivor count. The shorter-cap repair and chronological reader returned exactly the same physical survivor identities. Intervals use variation across whole independent boxes, with the numerator and denominator paired in each box. The 4,049 initially occupied neighbors supply the persistence sample and the 5,235 newly formed contacts supply the lifetime sample. [Box-level physical reference](files/study/dcd-persistence/truth.csv)

## Use each purchased block to test multiple times

The second test held the long cap and target tolerance fixed. On the exposed files we selected block schedules whose upper sampling limit was at most 8%, leaving a margin below the 9.09% boundary. We froze three schedules, then generated another 512 unconditional boxes. For the four-block reader the zero-based page numbers were 0, 5, 11 and 16; it checked every complete frame they contained. Reading a box stopped once every initially occupied gap had a witnessed exit. The single-sign rival had its own five-page schedule and the contiguous rival had ten adjacent pages. [Selected schedules](files/study/dcd-persistence/schedules.json)

| Long-cap decision on fresh files | Read calls | Bytes returned | Upper sampling limit on coarse survivor fraction |
|---|---:|---:|---:|
| Four separated blocks, all complete frames | 1,812 | **7,421,952** | 6.41% |
| Five separated blocks, one post-origin sign per pair per block | 2,299 | 9,416,704 | 8.17% |
| Up to ten consecutive blocks, stop on complete exclusion | 3,984 | 16,318,464 | 6.47% |
| Same ten-block prefix in one request per box | **512** | 20,971,520 | 6.47% |

The four-block reader retained every one of the 52 genuine 256-tick survivors among 3,960 initially occupied contacts. Its upper limit cleared the tolerance. Independent timing of 5,309 new formations put the shortcut error at **+0.28%** (approximate 95% interval −2.52% to +3.08%). The four-block reader saved 54.5% against the adaptive contiguous prefix, passing its 25% gate. Its **21.2%** saving against the separately selected single-sign rival missed the stronger gate. Against the single contiguous request, it saved 13,549,568 bytes at 1,300 additional calls. At equal throughput, the contiguous request wins when per-call overhead costs more than transferring about **10.4 kB**. This is a cost-model crossover derived from measured byte and call counts. [Fresh per-box reads](files/study/dcd-persistence/block-reads.csv) · [Held results](files/study/dcd-persistence/block-result.json)

For this 16-particle file layout, choose speed-bounded frame repair for a bandwidth-limited short-cap query with exact frame access. With a 4 KiB client, chronology used fewer calls and fewer bytes than that repair. For the long-cap tolerance decision, a few separated blocks suffice when bandwidth dominates; a contiguous prefix offers one request per file when latency dominates. The page numbers depend on the DCD frame width, cap and population. A change in any of these calls for a fresh check.

## Physical and file validation

Each box contained 16 identical unit-length rods on a periodic ring of length 32, with contact gap at most 0.7. We drew stationary canonical gaps and Gaussian velocities with SD 1/28 in rod lengths per tick. The event-driven simulation processed 49,501 collisions in the first bank and 49,714 in the second. Every coordinate agreed with independent free-point propagation and periodic reordering to within 1.01 × 10⁻¹² rod lengths. All contact signs and velocity multisets agreed. First-bank occupancy was 0.48987 against the canonical value of 0.48882. Both checks used the same hard-rod model. [Jepsen reference](https://doi.org/10.1063/1.1704288) · [Second physical bank](files/study/dcd-persistence/block-truth.csv)

The pinned public ACEMD writer received the event-driven positions and wrote 321 binary32 DCD frames per file. The physical integrator was the independent hard-rod code. An original reader checked the DCD header and read the common coordinates with actual pread calls. Binary32 rounding changed zero contact signs on these generated frames. Both banks matched the required physical masks, and the initial short-cap repair padded its speed bound for rounding at both endpoints and interior ticks. The DCD application used 272-byte frames after a 196-byte header; the explicit 4 KiB cache was cold per box and query. A compressed liquid trajectory with different frame sizes, seek costs or available physical bounds requires a separate measurement. [Public writer at pinned revision](https://github.com/Acellera/acemd-engine/blob/1cafc640151bc7c39c6eb3926129d659abad3c7f/src/io.cpp) · [Original DCD reader](files/study/dcd-persistence/read.py) · [ACEMD paper](https://arxiv.org/abs/2612.15283)

From the release directory run `sh files/central-rerun.sh` on Linux with bubblewrap user namespaces, GNU C++17 and Python 3.11 or newer. All upstream writer inputs are supplied and verified against the pinned public Git tree. The script prints a fresh scratch directory and reproduces seven evidence files. [Standalone replay](files/central-rerun.sh) · [Author checks](files/author-self-check.md) · [Rights and credit](files/rights.md)
