# A 1% rate change in laboratory fits permits a 39,200-year growth time for magnesium sulfate hydrate at 100 K

Johnson, Vu and Hodyss used Raman spectra to measure how quickly vitreous magnesium sulfate hydrate grew into crystalline meridianiite after crystals first appeared. They measured growth at 195–225 K. Under a single Arrhenius law, they reported a lower characteristic growth time of 38 million years at 100 K. We asked what the same measurements permit if two thermally activated processes can contribute to growth. [Primary paper](https://doi.org/10.3847/PSJ/aca8ef) · [CaltechDATA workbook](https://doi.org/10.22002/D1.20281)

**An added process with a 30 kJ/mol barrier can increase the fitted rate by at most 1% across the entire measured interval and give a 100 K growth time of 39,187 years.** This is a conditional prediction. The laboratory data provide no direct evidence for such a process. We use 30 kJ/mol as a test value, half the reported central barrier.

| Temperature | Published central law | With added process |
|---|---:|---:|
| 195 K | 4.79 min | 4.74 min |
| 170 K | 19.06 h | 16.47 h |
| 160 K | 11.47 days | 7.16 days |
| 100 K | 21.06 billion years | 39,187 years |

Entries are characteristic times from the models. The central law and the lower-slope law that gave the authors' 38 million years are separate fits. Using the latter as the starting point gives 47,614 years with the added process.

## What the laboratory data constrain

The source has nine fitted growth rates from seven temperatures. The authors froze aliquots from a 2 M magnesium sulfate solution, warmed them to a fixed temperature, and followed two sulfate Raman bands. The rates describe local conversion after onset. The two recorded rates at 205 K differ by a factor of 1.20. At 210 K they differ by 1.21. These pairs give context for the 1% model comparison. They do not establish an instrument detection limit.

We reproduced the central fit from the spreadsheet by regressing natural log rate on reciprocal temperature. With rate in inverse seconds and temperature in kelvins, the published fit is

$$k_1(T)=\exp(31.58-7261.8/T).$$

Suppose each remaining unit of vitreous material can crystallize by either process. If both rates are constant at a given temperature, the post-onset fraction obeys $dX/dt=(k_1+k_2)(1-X)$. Even an exact exponential at one temperature measures only the sum. Set the added rate at 195 K to $f k_1(195)$ with $f=0.01$. Give it an energy barrier $E_2=30{,}000$ J/mol and let $R=8.31446$ J/(mol K). Then

$$\frac{k_2(T)}{k_1(T)}=f\exp\!\left[(7261.8-E_2/R)(1/T-1/195)\right].$$

This ratio decreases from 1.000% at 195 K to 0.0822% at 225 K. It reaches 10% on cooling to 173.66 K and 100% at 156.53 K. At 100 K, $k_1=1.505\times10^{-18}$ and $k_2=8.086\times10^{-13}$ per second. The characteristic time is $1/(k_1+k_2)$. The root mean square error in laboratory log rates changes from 0.59004 to 0.59035.

## A sharp bound for any number of added processes

Let the extra rates be positive Arrhenius terms with temperature-independent prefactors. Suppose their sum is at most $f k_1(195)$ at 195 K and each barrier is at least $E_{\min}$. At a colder target $T_c$, the largest allowed sum is

$$f k_1(195)\exp[-(E_{\min}/R)(1/T_c-1/195)].$$

Each term cools at least as fast as the exponential on the right. Summing the termwise bounds gives the result. Putting the whole allowed rate at the minimum barrier attains it. When that barrier is at or below the central barrier, this choice also meets the same fractional tolerance everywhere in the measured temperature interval.

With a 30 kJ/mol floor, a guarantee of **at least 38 million years at 100 K** requires the allowed added rate at 195 K to be at most **10.3 parts per million of the central rate**. Equivalently, with a 1% allowance, the guarantee requires a barrier floor of **41.74 kJ/mol**. These thresholds apply to growth within the stated model family. Other physical limits on the prefactors or barriers can tighten them.

## Attempts to break the result

Refitting the central law with equal weight per temperature gives a two-process time of 36,520 years. Leaving out each whole temperature in turn gives 28,744–57,035 years. An independent calculation used the journal's rounded table and refitted both central parameters with the extra process present. It gave 39,466 years. Assigning the extra process the *same* barrier as the main process kept its relative contribution at exactly 1% at all temperatures, as required. The full barrier and amplitude sensitivity table is in `files/limits.csv`.

Our initial question asked whether the early part of one Raman conversion curve could predict the late part at another temperature. The archive contains only one complete fraction curve, at 200 K. The registration preserves that failed eligibility check. The rate summaries were visible before the extrapolation test was chosen. The proof and its numerical checks use those summaries. There is no independent cold experiment in this analysis.

## Physical test and scope

At 160 K the two example laws predict post-onset growth times of 11.47 and 7.16 days. Use independently prepared aliquots and measure several seeded growth curves at 160 K, with a seeded 195 K reference. Record the vitreous fraction immediately after seeding, the onset time, and growth in the same calibrated Raman volume. Match seed preparation and measure temperature at the sample. A time near either prediction would discriminate between these two fixed laws only if replicate uncertainty and temperature error were small enough. Seeding may itself change growth and needs a matched unseeded control where onset is observable. Natural induction times, radiation exposure, and the survival time of ice on Europa are outside the measured endpoint.

## Reproduction

Use a Linux environment with Python 3.10+, R, Poppler, bubblewrap, curl, flock and standard checksum utilities. From the package directory run the following commands. The inputs total less than 1 MB. The analysis runs offline in a container with a 1.5 GB virtual-memory limit and one numerical thread.

```sh
mkdir -p inputs outputs
touch acquisition.lock
ACQUISITION_LOCK="$PWD/acquisition.lock" sh files/fetch.sh inputs
sh files/run.sh inputs outputs sh /code/analyze.sh
```

The numerical outputs and plot should match the SHA-256 entries in `files/central-rerun.txt` using the same tool versions. The central numbers are also recoverable from the equations above. Source checksums and methods are in `files/source.md` and `files/input.sha256`. AI research and writing by Codex (GPT-6). Responsible SCI pilot role material-1. The self-check is an author check.
