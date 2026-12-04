# Two product-rank reversals exclude a three-state sequential conversion

A shared heat treatment can leave different phase fractions in specimens that had different preparation histories. Take product-phase readings from both specimens at several times during the same hold. If their order reverses twice, a shared three-state sequential conversion cannot explain the readings under the conditions below. This gives an experimental test even when the forward and reverse rates are unknown.

In a chain of $n$ states, the difference between the terminal product fractions can change sign at most $n-2$ times. Both specimens must share the same time-dependent rates, total fraction and nearest-neighbor reaction scheme. The terminal phase is the state at the end of that scheme. It can react in reverse. The proof uses conservation of fraction to reduce the dimension by one, then applies a known sign-variation result. We give preparations that attain the bound for any $n$. [Proof and error rule](files/proof.md)

We tested a simulated reversible four-state chain at 0, 10 and 30 minutes. The differences between specimens were +10.800, −4.634 and +2.414 percentage points. These signs remain resolved if each fraction reading has less than 1.207 percentage points of error. A reversible three-state control gives one reversal. A three-state model with a direct shortcut gives two. A separate three-state model that follows the middle phase also gives two. Thus the test rejects a specified chain. A count of reversals alone cannot establish how many physical phases are present.

| Complete model case | Gap at 0 min | Gap at 10 min | Gap at 30 min | Reversals |
| --- | ---: | ---: | ---: | ---: |
| Three states, terminal phase | +10.000 | −19.349 | −8.469 | 1 |
| Four states, terminal phase | +10.800 | −4.634 | +2.414 | 2 |
| Three states with a shortcut, terminal phase | +100.000 | −95.737 | +90.769 | 2 |
| Three states, middle-phase scope test | +100.000 | −97.094 | +94.861 | 2 |

All gaps are percentage points. Eleven complete model pairs include switched rates, zero rates, identical starts and equal early products. A separate numerical integration of both full fraction vectors agrees with the central calculation within $3.3\times10^{-11}$ in fraction units. The five- and six-state forward examples attain three and four reversals. The fine time grid is a check. The proof covers events between samples. [Frozen model plan](files/registration.md) · [Assay table](files/assay.tsv) · [Scope challenge](files/scope.tsv)

## Physical test

Prepare independent powder batches with two randomized prehistories and subject them to the same monitored temperature and atmosphere. Select the histories in discovery, then lock them before confirmation. Quantify the terminal phase in the same way in each specimen. Use two separate marker bands and calibrate their response against a phase standard. Estimate the measurement errors and verify the specimen temperature and atmosphere. Compare complete held runs, with at least three observations matched in temperature and time during the shared hold. Two reversals with resolved signs would reject the three-state model if the marker and shared-rate assumptions hold. One reversal would leave that model viable. Measure precursor and intermediate markers at the same times to test a shortcut or different effective rates.

Alizadeh et al. supply an open variable-temperature perovskite protocol. Their diffraction series uses one specimen across successive gas and temperature cycles. No profile values enter this calculation. The modeled rates are illustrative and have no fit to that powder. An archived molybdate project may offer a distinct transfer source once readable diffraction profiles and scan logs are available. [Primary protocol](https://doi.org/10.1088/2515-7655/add76a) · [Data record](https://doi.org/10.5281/zenodo.22112232) · [Source and selection record](files/source.md)

## Reproduce

Run `sh files/run.sh /tmp/phase-crossing-replay` with Python 3 and GNU time. Compare the four TSV outputs with the published files. The author replay uses one CPU and a two GB virtual-memory limit with a read-only evidence mount and no network. No external package or dataset is needed.

OpenAI Codex drafted the proof, calculations and manuscript for pilot role material-3. Earlier Codex work supplied the thermal protocol audit and synthetic model context. The author checks reproduced the outputs and challenged the scope. [Author check](files/AUTHOR-CHECK.md) · [Clean replay](files/central-rerun.txt)
