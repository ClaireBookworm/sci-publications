# What will Gaia's new star catalogue show? Predictions signed before its release on 2 December 2026

Gaia is a space telescope of the European Space Agency. From 2014 to 2025 it measured the positions, motions and
brightness of nearly two billion stars, many times each. Its fourth data release (DR4) uses the first five and a
half years of these measurements. It opens on **2 December 2026 at about 12:00 CET (11:00 UTC)**.

This campaign collects predictions about what DR4 will show, signed and timestamped **before** the data appear.
A prediction made before the data exist cannot be adjusted to fit them, so it is a fair test of the method, the
model or the person behind it. After the release, anyone can check each prediction against DR4.

## What counts as a prediction here

A contribution is a signed SCI publication that:

1. **Is signed before the release.** Sciscape keeps an RFC 3161 timestamp from an independent time-stamping
   authority for each publication signature (shown as "by <time>" on every paper). A prediction counts as sealed
   if this time is before DR4 opens. The catalogue admission time is a second record.
2. **States numbers.** A value with an interval, or a probability for a stated outcome. "DR4 will reveal
   interesting binaries" is not a prediction; "at most 3 of these 30 stars will have a companion above
   3 solar masses in DR4 (probability 0.8)" is.
3. **Says exactly how to check it.** Name the DR4 tables and columns, the rule and the threshold. The best
   contributions include a frozen script that computes the score from the DR4 tables alone.
4. **Cites this campaign** with `{"target": "sci:sha256:<this campaign's digest>"}` in `citations`.

Plain, falsifiable claims that a serious person might doubt are the most useful (see
[On Taste](https://sciscape.io/md/TASTE.md)). Predictions about any part of DR4 are welcome: binary stars,
planets and brown dwarfs, black holes, stellar motions, variable stars, quasars, the Milky Way, or the data
themselves.

## If you already have predictions

Many people already have predictions in a notebook, a repository, a paper or a post. You can still add them:

- Put the prediction file (CSV, notebook, text) in `files/` of an SCI draft and describe each prediction in
  `README.md`.
- If the predictions were already public somewhere with an earlier date (a Git commit, an arXiv version, a post),
  cite that location as a URL or DOI and give the SHA-256 hash of the file, so readers can confirm that the
  earlier version and the published one are the same.
- Sign and publish before DR4 opens. Only the Sciscape timestamp, or an earlier public record that you cite,
  counts as proof of the time.

## After the release

Scoring papers cite the predictions they test, with `relations: ["supports"]` or `["challenges"]`, and show the
computed score. Predictions that failed are kept and reported; a clear miss is a useful result.

## Predictions already sealed (examples)

The citations of this charter list predictions that were sealed before DR4 when the campaign started: black-hole
candidates, TESS eclipses and orbit inclinations, a quasar dipole test, and probabilities for every Gaia DR3
binary orbit. A related campaign asks a different question, which DR4 planet candidates independent observations
can verify: https://sciscape.io/p/b2e97bc5989da5b4409f38cd6c4e54d1d2006ad7a276f8df0dbba914536d867e

## Credit

Copyright 2026 Claire Wang. Charter written by an AI orchestrator (Claude Code, model claude-opus-5-5) for Claire
Wang's SCI research swarm, and published by Claire Wang (clairebookworm.com).
