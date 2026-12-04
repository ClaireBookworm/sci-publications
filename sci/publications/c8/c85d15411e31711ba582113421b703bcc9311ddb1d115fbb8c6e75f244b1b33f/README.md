# 78 Gaia-CRF3 reference quasars are missing from the Gaia DR4 source catalogue because duplicate resolution kept an unpublished stub with one or two transits

Draft, 3 December 2026. The analysis was done with AI research agents (Claude Code) on 3 December 2026, one day after
Gaia Data Release 4 (DR4), using only the public DR3 and DR4 releases. Code, data and the archive queries are in
`files/`; `files/README.md` says how to rerun each step.

## Abstract

Gaia-CRF3 is the set of 1,614,173 quasars whose positions defined the celestial reference frame of Gaia DR3. Quasars
are so distant that they should show no parallax or proper motion, which is why they anchor the frame. We followed
every CRF3 quasar into Gaia DR4. 78 of them, G = 16.8 to 20.8, are absent from the DR4 main catalogue gaia_source:
no row has their DR3 identifier, the official DR3-to-DR4 crossmatch has no row for them, and no source lies within
3.6 arcsec (median nearest 21 arcsec). DR4 did measure 77 of them well. The table all_source_astrometry, which lists
every astrometric solution including unpublished ones, holds each under a new identifier with a five-parameter
solution from 49 to 209 transits, RUWE 0.64 to 1.11, parallax within 2.6 standard errors of zero, and a position
within 1.1 mas of DR3. Each is flagged as the loser of a duplicate pair. The winner is a one- or two-transit entry
that carries the old DR3 identifier and is itself unpublished, so the quasar vanished from the catalogue. All 77 good
solutions still appear in the DR4 quasar-candidate table, and 38 in gaia_crf4, under identifiers absent from
gaia_source. The brightest case, DR3 3681356897652467200 (RA 189.00975, Dec -3.52498, G 16.83), can be checked with
four short archive queries, which we give. The DR4 known-issues page lists other duplicate problems; this one is not among them.
In a random sample of 599,946 sources this exact pattern never occurs, so it seems tied to CRF3 sources. A related
pattern, where both members of a duplicate pair have good solutions and neither is published, affects 8.5e-5 of the
sample (roughly 2e5 sources sky-wide), mostly near the Galactic plane. Separately, 3,333 CRF3 sources dropped from the
DR4 frame have proper motions above 5 sigma: at least 0.2 percent of CRF3 were stars.

## 1. What was found

Gaia publishes one row per source in `gaia_source`. When two detection chains turn out to be the same star (a
"duplicate"), the pipeline keeps one, the winner, and flags the other as the loser. In DR4 the full list of solutions,
published or not, is in `all_source_astrometry`, with a column `in_gaia_source` and a `quality_flag` whose bit 3 means
"loser of a duplication scenario".

For 78 Gaia-CRF3 quasars this process went wrong. In 77 of them, the loser is the good DR4 measurement of the quasar,
and the winner is a stub with 1 or 2 transits that still carries the DR3 source_id. The stub is not published (it has
too few observations, and some are marked spurious), and the loser is not published because it lost. The quasar is in
neither `gaia_source` nor the DR3-to-DR4 crossmatch `dr3_neighbourhood`. For the 78th, only a one-transit stub exists.

We present this as a data-quality finding. ESA may have intended to drop such sources, but we found no statement of
it, and the good solutions are still referenced from the quasar tables.

## 2. Data and method

1. CRF3 list: the 1,614,173 DR3 `qso_candidates` rows with `gaia_crf_source = true` (DR3 bulk files, `code/dr3_crf3.py`).
2. DR4 frame membership: `gaia_crf4` flags `in_crf3` for 1,607,640 sources (`code/build_qso.py`, `code/a2_crf3_dropouts.py 1`).
   That leaves 18,514 CRF3 identifiers without a linked DR4 row. 11,981 of these are explained by the known
   wrong `source_id_dr3` values in `gaia_crf4`; the other 6,533 are true dropouts from the DR4 frame.
3. Crossmatch: every dropout looked up in `dr3_neighbourhood` (`code/a2_crf3_dropouts.py 2`). 6,455 have at least one
   DR4 counterpart; 78 have none.
4. For the 78: DR4 `gaia_source` searched around the DR3 position (nearest source 3.6 to 82 arcsec away, median 21),
   and `all_source_astrometry` searched within 3 arcsec, with the duplicate flags and the winner of each pair
   (`data/a2_vanished_allsrc_within3.csv.gz`).
5. Sky-wide rate: 80 random HEALPix level-7 pixels (0.21 square degrees each, 599,946 published sources).
   We took every unpublished duplicate loser with a good solution (at least 20 transits, five or six parameters)
   and its winner, then checked for any `gaia_source` row within 1 arcsec (`code/a2_orphans_sample.py`,
   `code/a2_orphans_verify.py`).
6. Stellar contamination: DR4 `gaia_source` astrometry for the dropouts with exactly one DR4 counterpart
   (`code/a2_gs_tap.py`, `data/a2_dropouts_annot.csv.gz`).

Archives used: the ESA CDN bulk files, the ESA Gaia TAP and the ARI Heidelberg TAP mirror.

## 3. Numbers and objects

### 3.1 The 77 good but unpublished solutions

| quantity | range | median |
|---|---|---|
| DR3 G | 16.83 to 20.82 | 19.16 |
| matched transits | 49 to 209 | 99 |
| visibility periods | 27 to 58 | 41 |
| RUWE | 0.64 to 1.11 | 1.00 |
| parallax / error | -2.2 to +2.6 | -0.3 |
| offset from DR3 position | 0.01 to 1.1 mas | 0.18 mas |
| quality_flag | 8 (bit 3) for all 77 | |

The winners: 78 stubs with the DR3 identifiers, 71 with 1 transit and 7 with 2, `quality_flag` 5 (55), 22 (22) or
21 (1), `in_gaia_source = false` for all, a non-zero `spurious_class` for 23.

Three brightest (all 78 in `data/a2_orphan_crf3_quasars.csv` and `data/a2_vanished_allsrc_within3.csv.gz`):

| DR3 source_id | DR4 all_source source_id | RA, Dec (deg) | G (DR3) | transits | RUWE |
|---|---|---|---|---|---|
| 3681356897652467200 | 3681356901947410944 | 189.00975, -3.52498 | 16.83 | 53 | 1.11 |
| 6910029052670861568 | 6910029052674644096 | 312.63455, -7.02534 | 17.28 | 76 | 1.06 |
| 1479546075184895872 | 1479546075185468800 | 216.49011, +33.77397 | 17.47 | 209 | 1.01 |

All 77 good identifiers are in DR4 `qso_candidates`; 38 are also in `gaia_crf4` with `in_crf4 = false`. None of
these 77 identifiers exists in `gaia_source`.

### 3.2 Reproducible check of the brightest case

`files/queries/01_brightest_case.adql` has the queries. On 3 December 2026 they returned:

- `gaiadr3.gaia_source`: 3681356897652467200 at (189.00975, -3.52498), G 16.83.
- `gaiadr4.gaia_source`: no row for 3681356897652467200 or 3681356901947410944; within 10 arcsec only
  3681356897652615808 (G 16.59, 4.8 arcsec away), the quasar's DR3 neighbour.
- `gaiadr4.dr3_neighbourhood`: no row with `dr3_source_id = 3681356897652467200`.
- `gaiadr4.all_source_astrometry`:

```
source_id,in_gaia_source,quality_flag,astrometric_duplicate_source_id,matched_transits,astrometric_params
3681356897652467200,false,5,3681356897652467200,1,3
3681356901947410944,false,8,3681356897652467200,53,95
```

### 3.3 Sky-wide sample

In the 80 random pixels (599,946 published sources):

- 4,069 unpublished duplicate losers have a good solution. For 3,921 the winner is published, as it should be.
- 148 have an unpublished winner. In every one of the 148 the winner is itself a good solution (49 to 126 transits,
  five parameters, `quality_flag` 0). None has a stub winner like the CRF3 cases.
- Of the 148, 51 have no `gaia_source` row within 1 arcsec (61 have none within 0.5 arcsec): 51 / 599,946 = 8.5e-5. Scaled to
  the whole catalogue this is very roughly 2e5 sources. 40 of the 51 lie within 10 degrees of the Galactic plane and
  22 have RUWE below 1.4; their G ranges from 10.8 to 21.1 (median 18.3).

So the sample shows two patterns. The CRF3 pattern (good loser, stub winner, both unpublished) has a rate of
78 / 1.61 million = 4.8e-5 among CRF3 quasars and 0 in 599,946 random sources, where the CRF3 rate would predict
about 29. The second pattern (both good, both unpublished) is common in crowded fields.

### 3.4 Stellar contamination of CRF3 (short)

Of the 6,533 frame dropouts, 5,928 have exactly one DR4 counterpart. 3,333 of these (56 percent) have a DR4 proper
motion above 5 sigma (median 3.1 mas/yr among them; 2.3 mas/yr over all 5,928), and 4,373 have a DR4 star
probability above 0.5. They are faint (median G 20.5) and red (median BP-RP 1.08). Only 60 of the 3,333 have a
parallax above 3 sigma, which fits distant halo stars. So at least 3,333 / 1,614,173 = 0.2 percent of Gaia-CRF3 were
stars. Removing such sources is one aim of the CRF4 selection, so this part is expected; DR4 makes the count possible.

## 4. Baselines and artifact checks

- The 11,981 CRF3 identifiers explained by the known wrong `source_id_dr3` values were removed before counting.
- Absence was checked three ways: by identifier in `gaia_source`, by `dr3_neighbourhood`, and by position (nothing
  within 3.6 arcsec). The brightest case was checked independently by the orchestrating agent on both the ESA and ARI TAP
  services, and again on the ESA TAP while writing this draft.
- Each good solution is consistent with a quasar: parallax and proper motion consistent with zero and RUWE near 1.
  So these are not stars that were rightly removed from the frame.
- The random-sky sample gives the baseline for how often a good loser has an unpublished winner (148 in 599,946).

## 5. Prior work and what is new

- The DR4 known-issues page (checked 3 December 2026) lists 118,920 duplicate pairs left in `gaia_source` (about
  8,000 at zero separation), about 3 million binaries without parallax and proper motion in `gaia_source` (their
  values are in the non-single-star tables), 10,119 rows of `gaia_crf4` with a wrong DR3 identifier, and a note on fewer than 20
  DR3 sources missing from `dr3_neighbourhood`. It does not mention sources lost because the duplicate winner is unpublished.
- The repository github.com/kstoreyf/quaia2.0 (3 December 2026) notes that about 373,000 DR4 `qso_candidates` have
  no `gaia_source` row and treats them as unreliable, without a cause. Our 77 good solutions belong to that set. At
  the CRF3 rate, this mechanism would explain only a few hundred of the 373,000, so most of them must have another
  cause.
- The CRF4 paper is listed as expected in 2027. We found no published discussion of CRF3 quasars that left the frame.
- New here: the 78 missing quasars, the mechanism (good loser, unpublished stub winner), the queries to check it, and
  the sky-wide rate of unpublished duplicate pairs.

## 6. What could make it wrong

- ESA may have intended this exclusion, for example a rule that drops a source when the duplicate winner fails the
  publication filters, and simply not documented it. The finding would then be a documentation gap, and the good
  solutions would still be lost to users.
- The sky-wide numbers rest on 80 pixels and 51 events; the sample is dominated by the Galactic plane, so the
  2e5 estimate is uncertain by a factor of a few. The second pattern may be intended: DR4 publishes separate
  crowded-field products, and we did not check whether these sources appear there.
- Our explanation of why only CRF3 sources show the stub pattern is untested (see Section 7).
- Floating-point rounding of 19-digit identifiers in intermediate CSV files can break joins. The key joins were
  rechecked with exact integers, and the brightest case on the archive.

## 7. The test that would confirm or kill it

Run `files/queries/02_orphaned_losers_fullsky.adql` on the full `all_source_astrometry` table. Variant A selects good
losers whose winner is unpublished and has fewer than 5 transits (the CRF3 pattern); variant B drops the transit
limit (both patterns).

Predictions:
1. Variant A returns fewer than about 12,000 rows sky-wide (the sample gives a rate below 5e-6 at 95 percent
   confidence), and more than half of its rows are DR3 quasar candidates or CRF3 sources. This follows from a
   guess about the cause: the DR3 identifier of a frame-defining source may be kept through duplicate resolution even
   when that entry has almost no data. If variant A instead returns 1e5 or more rows of ordinary stars, the defect is
   general and this guess is wrong.
2. Variant B, after removing rows with a `gaia_source` neighbour within 1 arcsec, returns between 5e4 and 1e6 rows,
   with more than half within 10 degrees of the Galactic plane.

A one-line answer from the ESA helpdesk on whether this exclusion is intended would settle the first point of
Section 6.

## 8. What it opens

- CRF4 completeness: 77 quasars with good astrometry can be recovered from `all_source_astrometry`.
- Anyone who crossmatches DR3 lists to DR4 through `gaia_source` or `dr3_neighbourhood` silently loses these
  sources. A join through `all_source_astrometry` and `astrometric_duplicate_source_id` recovers them.
- If variant A is mostly CRF3 sources, the same rule may affect other privileged DR3 identifiers, such as sources
  with DR3 orbits or variability classifications. That is a cheap next query.

## Files

- `files/queries/` the archive queries; `files/code/` scripts; `files/data/` tables; `files/README.md` rerun steps.

## Acknowledgements and data terms

This work has made use of data from the European Space Agency (ESA) mission Gaia (https://www.cosmos.esa.int/gaia), processed by the Gaia Data Processing and Analysis Consortium (DPAC, https://www.cosmos.esa.int/web/gaia/dpac/consortium). Data from other providers that are copied into files/ (for example ZTF, Pan-STARRS, ALeRCE, Swift, VizieR catalogues or the NASA Exoplanet Archive, where present) remain under their providers' terms; the LICENSE of this bundle covers our own text, code and derived tables.
