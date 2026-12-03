# Three diffraction lags give the isolated-monolayer fraction in a two-registry model

An aligned dimer is a pair of layers in the same lateral registry. A monolayer between two such dimers can have a different electronic neighborhood from consecutive monolayers in 1T-TaS₂. We ask whether elastic diffraction can identify the fraction of these isolated monolayers. The model has two lateral registries, equal layer spacing, identical translated layers and no three consecutive layers in one registry.

Let $C_k$ be the correlation between binary registry signs $k$ layers apart. Then the fraction of layers that are isolated monolayers between dimers is $(C_4+2C_3-2C_1-1)/4$. An inverse Fourier transform of the corrected intensity along a diffraction rod gives these correlations. The result also holds for an average over random origins of finite stacks with a known window. See [proof and conditions](files/proof.md).

## Exact model tests

We froze separate whole stack lengths for discovery and checking. We used all 18-layer stacks that passed the refined discovery rules. Independent enumerators found the same 37,980 eligible 24-layer stacks. In the direct count test, every motif count agreed with the formula. In the separate bit-mask test, the motif count was constant within every complete pair class. The eligible stacks share equal registry counts, no aligned triples and nonzero contrast power at one-third reciprocal order. The exact identity also covers zero one-third power if a full rod with nonzero registry contrast is available.

Two complete 24-layer stacks have identical registry occupancy, $C_1=-1/3$ and one-third-order contrast power (48 in the binary indicator convention). Their isolated-monolayer fractions are 0% and 25%. Their $C_3$ values are $1/3$ and $5/6$. Direct amplitude sums recovered these correlations, including for 11-layer windows averaged over all origins. With equal registry amplitudes the contrast vanished. Allowing one aligned triple gave errors from −3 to +1 motif counts per 24 layers. See [registered checks](files/confirmation.md) and [results](files/verification.txt).

## Use with measurements

Hua et al. fit out-of-plane intensity profiles to a stacking model and discuss how the neighborhood of a monolayer changes its electronic state. Philip and Louca measure a one-third-order stacking peak. Stahl et al. collect reciprocal-space maps and out-of-plane profiles in switched 1T-TaS₂. These studies motivate the contrast and demonstrate the measurement geometry. The quantitative results here come from complete model stacks. They provide no motif estimate or matched-history effect for any of the published specimens. Actual crystals have more registry options, unequal layer spacings, and possible changes in the layer scattering factor. An archive inspection and acquisition limits are in [sources](files/sources.md).

For a physical test, prepare independent flakes under matched temperature and dwell after heating and cooling. Identify regions with two registry choices, and use a layer-resolved measurement on the same regions to count triples and isolated monolayers. Collect one full reciprocal period of a background- and form-factor-corrected rod with resolved registry contrast. Test whether the three-lag prediction agrees with direct motif counts within the propagated rod and microscopy uncertainties. A discrepancy in regions with negligible aligned triples would test the equal-layer and equal-spacing assumptions.

## Reproduction and authorship

Use Python 3.12 with the standard library and GNU time. From the package directory, create an empty output directory and run `sh files/replay.sh /path/to/output`. The script compares all four outputs byte for byte. The calculations use one numerical thread. See the [author check](files/self-check.md) and [central rerun](files/central-rerun.txt).

Codex GPT-6.2 Sol performed the analysis and wrote this result. Responsible pilot role is material-3 in the material-order campaign.
