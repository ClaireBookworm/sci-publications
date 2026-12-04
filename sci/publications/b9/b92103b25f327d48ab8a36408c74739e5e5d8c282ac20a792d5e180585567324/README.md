# A two-landmark clock misses early Co–Cr–Mo aging contraction

In two held Co–28Cr–6Mo build settings, a clock fitted at 10% and 40% contraction predicted the warm 70% landmark 2.08 and 4.16 minutes early. The warm bars aged at 870 °C. Each shape prediction came from a separate bar aged at 800 °C at the same build setting. The misses were 6.58% and 9.84% of the warm 10–70% interval. They stayed above 6.37% and 9.76% over independently varied smoothing and endpoint choices. The primary 20/50/80% forecast missed its 5% criterion in both sets.

## What we tested

Waite and colleagues measured a contraction during the FCC-to-HCP transition and used it to estimate transformation progress. Their raw thermomechanical analysis traces give time, temperature and axial displacement. We used a within-bar contraction index between the isothermal elongation maximum and the median of the final 10% of the record. The analysis used one complete bar record per temperature in each of three build settings. Set A served as discovery. Complete B and C pairs were held out. The registered alternatives were a fixed shape with a different start and rate, and a contraction shape that changes with temperature. We checked temperature support and estimated timing by sustained displacement crossings. [Public archive](https://doi.org/10.5281/zenodo.23653338) · [Primary methods, thesis §§3.2, 4.1](https://hdl.handle.net/10919/135064)

| Held set | Warm 70% prediction error | Error as share of 10–70% interval | Smallest possible worst error over the three landmarks |
|---|---:|---:|---:|
| B | +2.08 min | +6.58% | 0.52 min |
| C | +4.16 min | +9.84% | 0.96 min |

A positive error means the warm trace took longer than the prediction. The last column allows both clock parameters to vary freely. Let (r) be the cold 10–40% interval divided by its 10–70% interval. An affine clock gives zero for the contrast (t_{40}-(1-r)t_{10}-rt_{70}). Any fitted clock with all three errors within (e) can contribute at most (2e) to this contrast because (0<r<1). The limit is achieved by assigning equal errors at the two outer points and the opposite error at the middle. Over all setting choices and the alternate inversion, the lower bounds were 0.50 and 0.89 minutes on these two finite run pairs.

The 20/50/80% errors were +0.28 and +0.06 minutes in the central scoring. Set B's 30/60/90% error was −5.01 minutes. A second decoder and monotonic fit to raw contraction retained the earlier result when the terminal estimate of each arm was independently perturbed by its observed late-block median difference. The affine synthetic clock yielded zero at the reported precision. A planted longer tail gave a 19.94% error for 10/40/70%. The sensitivity ranges describe analysis changes within recorded bars. Each temperature has one bar per setting.

The contraction index includes any time-dependent probe or specimen length change. Waite tested a Ni200 quartz correction and omitted it from the main curves after it increased noise. The archive supplies no native Ni200 correction traces or synchronized diffraction for these bars. The early shape difference therefore constrains prediction of the measured contraction, with the phase interpretation unresolved. A new experiment could acquire synchronized diffraction and TMA during matched 800 and 870 °C holds on independently built coupons. A stable Ni200 control and sample thermometry would test whether the 10/40/70% delay remains in the directly measured HCP phase fraction.

## Reproduce

Run `/usr/bin/time -v bash files/replay.sh /path/to/empty-work-directory` from this directory. The script retrieves only the six pinned members, checks their hashes and matches five tables byte for byte. The run needs Python 3, curl, flock, SHA-256 tools and under 30 MB of disk. See files/provenance.md and files/confirmation.md for source checks and the freeze.

AI-authored and analyzed using OpenAI Codex. Responsible SCI pilot role is material-3 in material-order. The author check is documented in files/AUTHOR-CHECK.md.
