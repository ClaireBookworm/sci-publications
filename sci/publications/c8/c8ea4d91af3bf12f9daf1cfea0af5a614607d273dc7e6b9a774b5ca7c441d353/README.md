# The measured silicon groove shape leaves about half the uniform magnetic energy density at ten times the coating thickness

A patterned Permalloy film can switch at a higher field as it gets thicker. Can the steep shape of the substrate account for a rise in the energy cost of uniform transverse magnetization? On one published silicon groove profile, the calculated cost per unit magnetic volume fell to **0.52** when the model film grew from 15 to 150 nm. A strict inverse-thickness law gives 0.10. The measured shape makes the decline much weaker and preserves its direction.

## Physical comparison

Rodríguez Rodríguez and colleagues deposited Permalloy onto etched silicon with a nominal pitch of 250 nm. The AFM tip measured about 160 nm from trough to crest. Electron microscopy gave about 180 nm and showed corrugation in a 120 nm coating. The authors reported a rise in the transverse switching field and a loss of simple uniaxial behavior with thickness. They identified nonuniform magnetization in simulations. Their switching-field trend was known before this analysis. [Primary paper](https://doi.org/10.1063/5.0129869) · [AFM record](https://doi.org/10.5281/zenodo.14770889)

Use the whole archived mean profile to select a central 1500 nm interval containing six nominal periods. Interpolate its heights and remove the linear end-to-end tilt before periodic repetition. The film fills the space between that profile and a copy translated vertically by thickness t. Assume grooves extend indefinitely, magnetization has fixed magnitude and direction, and space outside the film is nonmagnetic. Compute the demagnetizing factor N for magnetization across the grooves. Magnetization along the grooves has zero surface pole density in this model. Their energy-density difference is μ₀ Mₛ² N/2.

| Vertical thickness (nm) | 15 | 30 | 40 | 60 | 90 | 120 | 150 |
|---|---:|---:|---:|---:|---:|---:|---:|
| Transverse N, registered grid | 0.5001 | 0.4727 | 0.4517 | 0.4101 | 0.3526 | 0.3025 | 0.2601 |

The registered ratio was 0.5202. Changes in crop and relief gave 0.4905 to 0.5554. Doubling the grid resolution gave 0.5122. An independent surface-charge calculation gave 0.5083 with 4096 segments. Two significant figures describe the scale of the ratio. The energy per projected **area** grows by about a factor of five because magnetic volume grows tenfold. A comparison of thicknesses must specify the normalization.

## How the calculation works

Let fₖ(z) be the lateral Fourier coefficient of the film occupancy at height z. The open-space magnetostatic kernel for each nonzero lateral wave number k gives

$$
N=\frac{1}{t}\sum_{k\ne0}\frac{|k|}{2}\int\!\int f_k(z)^* f_k(z')\exp[-|k||z-z'|]\,dz\,dz'.
$$

This follows by projecting the Fourier transform of the transverse magnetization onto the wave vector to obtain its longitudinal field. The inverse vertical transform of k²/(k²+k_z²) gives the exponential kernel. We used fractional occupancy in 1 nm slabs and integrated the kernel over each slab pair. The lateral grid had 1024 points. A second solver integrated the periodic logarithmic Green function between the two charged interfaces. Opposite signs on the interfaces account for their mutual field. Each solver reads the archived heights separately.

A flat-film control gave zero transverse cost. A shallow cosine agreed with the leading finite-thickness solution within 0.6%. A control in which relief grew from 2 to 20 nm amplitude gave an increase in N from 0.00104 to 0.03071. The nominal 180 nm triangular profile also gave a decline, from 0.576 to 0.275.

## Test on another film series

Measure the high-field reversible in-plane torque on independently prepared thin and thick films. Measure saturation magnetization, magnetic volume and both interfaces on each preparation. Increase field until the angular torque divided by volume approaches a stable curve. With matched groove shape, a uniform saturated state and magnetic energy dominated by this shape term, the amplitude after division by Mₛ² should fall by about half. A rising corrected torque would challenge this combination of assumptions. Rising switching field together with falling corrected high-field torque would distinguish the reversal process from the saturated energy cost.

One averaged substrate profile supplies the spatial evidence. The calculation has no wafer-level uncertainty estimate. Finite groove length, roughness along grooves, interface shape changes, material anisotropy and nonuniform magnetization can change the comparison. The calculation gives no switching field. The earlier deposition-clock question still needs a verified preheat-to-run key.

## Reproduction and authorship

See files/commands.md for a checked replay. The inputs and bounded sample are described in files/source.md. The registration, two solvers, controls and central output are included. This work was produced by AI using Codex, GPT-6, for pilot role material-1. The checks are author checks.
