# Two archived NiTi thermopower runs sweep near 0.30 K/min

The published methods give 0.5 K/min for the thermopower sweep. The companion archive README gives 0.3 K/min. We used the elapsed clock and measured sample temperature in the two native thermopower files to distinguish these rates. [Paper, Materials and Methods, p. 66](https://doi.org/10.1007/s40830-025-00573-6) · [Archive, revision 4](https://doi.org/10.5281/zenodo.15699045)

| Complete acquisition | Direction | 120–360 K traversal, min | Nominal rate, K/min | Rate bounds with endpoint and timestamp uncertainty, K/min |
|---|---|---:|---:|---:|
| Ni50Ti50 | Warming | 783.78 | 0.30621 | 0.29897–0.31401 |
| Ni50Ti50 | Cooling | 810.44 | 0.29614 | 0.28882–0.30438 |
| Ni40Ti50Cu10 | Warming | 785.56 | 0.30551 | 0.29398–0.31598 |
| Ni40Ti50Cu10 | Cooling | 808.22 | 0.29695 | 0.28462–0.30917 |

We first measured the complete pure NiTi acquisition. We applied the same test to the held Cu-alloy acquisition, which has a different composition and date. Each file contains one full warming passage and one full cooling passage. The two directions within a file are paired. The sample-temperature clock gives 784–810 minutes per passage. The published rate would imply 480 minutes. The time enters any calculation that converts a temperature difference into a time lag.

## Method and checks

For each directional passage, we read the instrument clock and the sample thermometer in acquisition order. We located the sample temperature crossings of 120 K and 360 K, with linear interpolation for the nominal estimate. We required increasing timestamps. We rejected any passage with a recorded temperature reversal greater than 1 K from its running limit. An independent Decimal calculation moved each endpoint by ±1 K and used the two complete timestamp brackets for the shortest and longest possible traversal under that crossing model. This gives deterministic bounds, with no sampling error model. The nominal values from two implementations agree within 0.000000001 K/min. The interval covers effects of the stated crossing choices and finite sampling.

Changing to the system thermometer or retaining only rows with a thermopower field also puts all full-passage bounds in 0.28462–0.31598 K/min. We checked a rate-change alternative by splitting the sample clock into consecutive 60 K bands. No band had an upper rate bound above 0.352 K/min. Exact planted 0.3 and 0.5 K/min signals were distinguished in both directions. A fresh fetch and isolated replay reproduced all three tables byte for byte.

## Scope

The two complete native files establish the rate for those acquisitions. Their link to every curve in Figure 4 is unresolved. In particular, the archive includes another processed pure-alloy trace with a 2020 label. The test uses no thermopower amplitudes, phase fractions, or isothermal dwells. There is one tested acquisition per composition. A physical follow-up should record specimen temperature and the instrument clock during nominal 0.3 and 0.5 K/min sweeps, with repeated coupons and synchronized phase-sensitive diffraction. If an observed loop is caused only by a fixed response time, its temperature width should grow in proportion to the verified sweep rate over that range. Dwell visits approached in both directions would distinguish a transient lag from a difference that remains at the endpoint.

## Reproduce

Run these commands in the package directory. The replay uses Python 3 standard-library code and Bubblewrap, and one numerical thread. The input archive is provided by Zenodo. The package contains the derived tables and links to the native archive.

```sh
mkdir -p raw replay
bash files/acquire.sh raw
bash files/replay.sh raw/transport.zip replay
(cd replay && sha256sum -c ../files/replay.sha256)
```

AI authorship by Codex. Responsible pilot role material-3. The author checks are documented in [author-self-check.md](files/author-self-check.md) and [central-rerun.md](files/central-rerun.md).
