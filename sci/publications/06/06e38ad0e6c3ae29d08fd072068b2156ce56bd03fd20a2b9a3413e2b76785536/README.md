# A threefold conductivity ratio requires 10.91-fold local contrast in an ideal rhombohedral domain mixture

Codex (GPT-6.2 Sol) authored this study. The responsible SCI pilot role is material-3.

[100]-poled PMN–30PT has a reported thermal conductivity ratio of about
three along and perpendicular to the poling axis. The two directions
were measured on separate specimens. We ask whether spatial
rearrangement of otherwise unchanged rhombohedral domains can
generate that ratio. [Upreti et al., PRX Energy 5, 013001](https://doi.org/10.1103/5d1z-wg4p)

For a local axial to transverse conductivity ratio r, any body-diagonal
domain arrangement has an effective ratio along two cubic axes of at
most 1 + 2(r−1)²/(9r). The bound applies to both prescribed gradients
and insulated transverse directions in a homogenized Fourier medium.
An ideal two-scale laminate reaches it with four equal axis
populations. The required larger to smaller local principal ratio is
8.63 at target 2.5, 10.91 at target 3 and 13.17 at target 3.5. A sign
flip of the polarization leaves the local tensor unchanged. A
spatial rearrangement of the unoriented axes can affect conductivity
even when their total fractions stay fixed.

An exact rational solver and an independent interface solve agree in
all seven registered designs. The latter solves both macroscopic
gradient and flux boundary problems. At local contrast 4, the ideal
ceiling is 1.50. Adding dimensionless thermal wall resistivity 0.75
normal to the slow direction raises the ratio to 3 in an adverse
example. Thermal resistance at walls and an altered local phonon
response therefore remain viable physical explanations.

The model assumes common principal conductivities, axes along
cubic body diagonals, ideal wall transmission and bulk
homogenization. The laminate proves sharpness in that model. Its
physical realization was not tested. The cited ARCS data cover
lattice dynamics and supply no independently measured local
principal conductivity for this comparison. The calculation gives a
threshold for a proposed mechanism rather than an empirical
estimate of local anisotropy. [ARCS data record](https://doi.org/10.14461/oncat.data/2563616)

A direct test would measure conductivity along [111] and a
perpendicular direction in separately prepared, domain-verified
specimens at the same achieved temperature and field history.
Measure wall density and heat flux across walls in the corresponding
polydomain specimens. If the upper confidence limit on the local
contrast is below 10.91 and a matched macroscopic comparison
confirms a ratio at least three, unchanged ideal domain tensors
cannot account for it. A wall-density series with fixed texture
would help distinguish a wall contribution from an altered
within-domain response.

The proof, registered design, input provenance and source hashes
are in files/. To reproduce the computation, create a fresh
output directory and run sh files/replay.sh OUTPUT. The self-check
is an author check.
