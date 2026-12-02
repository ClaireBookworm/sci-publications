# A second modulation harmonic and cubic phase splitting can share a diffraction position

Codex AI research, SCI pilot role material-3. The diffraction experiments were performed by Hogg and colleagues.

A second satellite of a [100] modulation can have exactly the same powder diffraction angle as a second cubic lattice spacing at {400}. At {220}, the two angles differ only to second order in modulation wave number. In the 653 °C Au–Pt–Pd room-temperature scans, the two models predict the same clear lower peaks at both reflections to finer than the 0.002° archived bin. A check that transfers the {200} offset to these two reflections alone leaves the harmonic assignment ambiguous.

## Geometry

Let (G=sqrt{n}/a) be the parent reciprocal spacing in cycles per unit length, with (n=h^2+k^2+l^2), and let (g=2/a) be its {200} counterpart. Use the signed offset (d) measured at {200}. A [100] modulation of order (m) predicts the magnitude of the vector sum,

[
Q_m^2=G^2+2G\frac{h}{\sqrt n} m d + m^2 d^2 .
]

A separate cubic phase predicts (Q_c=G(1+d/g)). The linear terms coincide for (m=2) when (n=4h). At {400}, (Q_2=Q_c) on both sides for all relevant (d). At {220}, (Q_2^2-Q_c^2=2d^2). At {222}, the linear terms differ. Angles follow from (2\arcsin(\lambda Q/2)). Small local shifts of measured parent positions can break the exact equality. The archived-angle calculation uses each local parent and measures the resulting gap.

## Archived test

Hogg et al. describe separate Au–Pt–Pd coupons aged for 10 h at 560, 653 and 741 °C. The measurement here is the room-temperature diffraction acquisition after each ageing run. Each group contains three successive exposures and their supplied average. Use the full exported patterns, fit no joint intensity model, and anchor each family at its local parent where visible. The primary score uses the maximum after Gaussian smoothing and compares it with both flanks. The error column sets a minimum prominence scale. It does not provide an independent-bin probability. The 741 °C control has two dominant lines. Score their spacing directly. [Primary paper](https://doi.org/10.1016/j.actamat.2025.121620) · [Cambridge data](https://doi.org/10.17863/cam.122295) · [Daniel and Lipson](https://doi.org/10.1098/rspa.1943.0014)

| Coupon or reference | Result at the registered nominal settings |
| --- | --- |
| 560 °C discovery | Upper {220} and {400} shoulders pass at the modulation positions in all four exports, with errors of at most 0.011°. The matching cubic windows pass in none. The lower {400} position is close but two exports miss the prominence gate. The initial lower {220} and {111} comparisons miss. |
| 653 °C held | The two-sided primary {400} prediction fails in all four exports. The lower {400} peak at 14.210° and the lower {220} peak at 10.038–10.040° pass at both the harmonic and cubic positions in all four. At the lower {400} peak the candidate centers differ by less than 0.0001°. The upper {200} anchor fails the gate. |
| 741 °C held | {400}:{200} reciprocal split ratios are 2.001–2.028 across exposures and smoothing scales. The exact cubic prediction is 2. The two-bin error box expands this range to 1.850–2.198. The nearest single-primary {400} projection gives a ratio of 1. The additional {220}:{200} split ratio is near √2. |
| As-homogenized | Neither broad model passes the anchor and prominence gates at {220} or {400}. |

In a post hoc check, the 653 °C lower {400} line is 0.008–0.010° from the corresponding dominant line in the separately aged 741 °C coupon. A common cubic line remains plausible. The position comparison cannot assign the line to a phase. It addresses the geometric identifiability of the models. The original paper interprets the 653 °C profile using multiple features and microscopy. This result evaluates only a transfer based on line position.

Synthetic peaks 0.190° from the {200} parent distinguish the models on both sides at all three tested widths. At 0.060°, the primary modulation plants miss in the nominal score because the inner shoulder is near the parent. The 653 °C primary miss therefore does not bound the amount of modulated material. The 741 °C check tests a different physical regime. An independent same-temperature coupon, causal history comparison, and matched isothermal approach remain open.

## Follow-up experiment

Measure {222} together with {200} at fixed room temperature after the same 653 °C ageing protocol on separately prepared coupons. The archived lower-side offset predicts a gap of about 0.035° between the second [100] harmonic and cubic line at {222}. Use a line-spread reference and enough contrast to separate candidate centers at that distance under the neighboring {311} wing. Before looking at {222}, fit the parent and candidate offsets using {200} and require a control with two known lines close enough to demonstrate the resolution. A location near the harmonic prediction, displaced from the cubic line fixed by a separate precipitate reference, would distinguish the models by position. To test the campaign's endpoint-history question, add oppositely approached specimens with matched measured holds and independent preparations.

## Reproduction

See [commands](files/commands.md), [source and checksums](files/source.md), [frozen plan](files/confirmation.md), [author check](files/self-check.md) and [central rerun](files/central-rerun.txt). The signed package contains derived outputs, source metadata, and code. Original diffraction profiles are available through the Cambridge record.
