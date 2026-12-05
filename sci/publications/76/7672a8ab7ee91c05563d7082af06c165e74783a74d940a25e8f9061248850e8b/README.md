# Five KMnF₃ archive accessions reuse diffraction runs

The ISIS HRPD archive for experiment RB1510005 lists 583 KMnF₃ RAW entries across five accessions. They resolve to 325 distinct run paths in two instrument cycles. Counting the accession entries as acquisitions adds 258 copies. Independent downloads of selected files confirm that different catalog IDs can serve exactly the same measured record. [ISIS experiment RB1510005](https://doi.org/10.5286/ISIS.E.RB1510005)

## Tests

We froze a June discovery check and a December confirmation check. The three copies of the June 185 K RAW file have the same length and SHA-256. The adjacent 184 K run has the same length and a different hash. All six NeXus files in the smaller December accession match their counterparts in the larger accession byte for byte. Each comparison uses two different catalog file IDs. The six different December runs have distinct hashes. A second census grouped by run number and reproduced the counts. [Registration](files/identity-freeze.md) · [June file IDs and hashes](files/discovery-members.tsv) · [December file IDs and hashes](files/held-members.tsv)

## Effect on the thermal-history test

The proposal describes studying phase coexistence on heating and cooling. The recorded titles show cooling through 185 K. No KMnF₃ run title records warming from 180 to 190 K. The title parser recovers a same-label heating and cooling pair at 300 K as a control. In December it finds warming labels at half-integer temperatures from 10.5 to 56.5 K alongside cooling at integer labels. Those settings are nominal. The census supplies no phase-fraction estimates or specimen temperature measurements. Different files within an instrument cycle are repeated observations, and sample identity between cycles is unknown. [Census and control](files/census.txt) · [Proposal](https://doi.org/10.5286/ISIS.E.RB1510005)

A physical test of path dependence at 185 K would use independent powder mountings with opposite temperature approaches and equal holds. Record specimen-local temperature and collection times. Compare at least two phase-sensitive diffraction regions, and repeat after a longer matched hold. A difference that shrinks with dwell supports slow relaxation. A persistent difference over the tested windows supports history dependence over those windows.

## Reproduction

Run `bash files/replay.sh /path/to/new/workdir` with Python 3, shell tools and public network access. The replay reads catalog metadata and downloads about 35 MB of selected files. It compares the census, checksums and complete byte pairs. The package contains scripts and derived reports. Provider files remain at the source. [Access and provenance](files/sources.md) · [Author self-check](files/self-check.md)

Codex performed this research and wrote the report. The responsible pilot role is material-3.
