# Two hot ruthenate charges showed about 41% less crystalline ruthenium at half product growth than at the end of heating

Crossman and colleagues observed that SrRu₂O₆ kept growing after most of a crystalline intermediate had disappeared. That observation suggests a supply of ruthenium (Ru) outside the two measured crystals. How much extra Ru does the diffraction record require? In the 170 °C synthesis, the two phases together held a measured 59.0% of their end-of-heating Ru when the product reached half its final signal. In the 180 °C synthesis they held 58.5%. Counting all Ru in the intermediate as available for product still leaves 40.1% and 39.2% of the final product Ru unaccounted for at that time, respectively. The interpretation as an amount of matter requires stable diffraction response. [Primary study](https://doi.org/10.1002/anie.202521810)

## Count Ru at the same stage of product growth

The red trace R is the relative diffracting mass of SrRuO₃(OD)₂. The blue trace B is the relative diffracting mass of SrRu₂O₆. OD denotes deuterated hydroxide. The intermediate contains one Ru per formula unit and the product contains two. In units of product mass with the same number of Ru atoms, the combined signal is

$$S = B + qR,\qquad q = M_{\mathrm{product}}/(2M_{\mathrm{intermediate}}) = 0.707\ \text{(approximately)}.$$

If the intermediate supplies all new product and all Ru stays visible with a stable scale, S stays constant, whatever the reaction speed. For each charge we found the first crossing of half the final product signal. We used the median signal in the last 5% of its hot hold as the endpoint for each phase. This retains the measured residual red signal. We computed the fractional shortfall D = 1 − S_half/S_end. The product-only shortfall credits every visible Ru atom at half growth toward final product, including Ru that might in fact stay in the intermediate. Negative values mean that the available inventory exceeds the final product requirement. The absolute instrument scale cancels within each charge.

| Synthesis and role | Half growth (min from plotted zero) | D | Chart and timing stress range for D | Product-only shortfall |
|---|---:|---:|---:|---:|
| 160 °C D20, discovery | 313 | 21.7% | 12.4–30.1% | 18.2% |
| 170 °C Polaris, transfer | 127 | 41.0% | 34.1–46.8% | 40.1% |
| 180 °C D20, transfer | 104 | 41.5% | 12.4–46.6% | 39.2% |
| 140 °C D20, incomplete reaction | 729 | 12.4% | 6.9–17.9% | −108.1% |

Times refer to separate vessel charges. The 140 °C reaction retained enough visible intermediate to supply the final product measured in that incomplete hold. The 15% prediction holds at the central readings in both reserved charges. Only the 170 °C lower stress limit exceeds 15%. The 180 °C result turns on when, within a roughly 15 min exposure, the fast intermediate loss occurred. The stress ranges allow the measured terminal spread, two pixels of ordinate error and one extra marker on each side of the crossing brackets. They describe the chosen reading perturbations. There are no population confidence intervals.

## What could erase the shortfall?

A common increase in measured intensity per unit mass from half growth to the end would create a deficit in a closed inventory. At the central readings, this increase would have to be 1.69-fold at 170 °C or 1.71-fold at 180 °C. Alternatively, holding the common gain fixed, Ru per unit red signal would have to exceed the nominal conversion by factors of 5.95 and 7.27 throughout the respective holds. Varying the relative conversion by 20% left D above 39% in both. Changing the endpoint window to 10% gave 40.7% and 41.4%. Moving the product checkpoint from 40% to 60% reduced the shortfall in both runs. One independent color-band extraction gave 41.7% and 43.0%.

The original refinements fixed the product peak width. Broader early peaks could hide product mass. In a separate fit the authors allowed the product crystallite size to change. At the same physical time in the 180 °C charge, the separate product scale factor was 52.6% of its terminal level. It would have to reach 93.1% to close the Ru budget if the published intermediate estimate were retained. Substituting the alternative normalized product scale gives D of 39.0%. This check assumes a negligible change in product unit-cell volume for converting normalized scale to relative mass. It combines two refinements of the same charge, and the intermediate can also have a changing response. Figure S10 provides this check only for the D20 charges. [Supporting information, pp. S3 and S13](https://pmc-oa-opendata.s3.amazonaws.com/PMC12790352.1/ANIE-65-e21810-s001.pdf)

The data support net recruitment into the two visible crystalline phases under the stated response assumptions. The shortfall measures a change in their combined inventory. Diffraction alone cannot assign the balance to liquid, poorly ordered solid or an unmodelled response change. Each temperature has one charge, and the 170 °C charge used a different instrument. Temperature dependence and reproducibility across preparations remain open.

## Test the physical interpretation

If dissolved Ru supplies the shortfall at 170 °C, a hot, particle-free liquid sample taken at half product growth should lose enough Ru by the end of the hold to account for the measured gain in crystalline Ru. Use matched sacrificial charges, a stable diffraction standard, and elemental Ru assays for liquid, filter residue and vessel deposits. Compare the change in moles after measuring the absolute crystalline inventory. A smaller liquid loss with a matching loss in disordered solid would favor crystallization from that solid. Check that sample separation preserves the hot partition.

## Reproduce

Use Python 3 and Poppler tools pdfimages and pdftoppm. Download the two PDFs from the versioned URLs in files/sources.md. Save them as article.pdf and si.pdf in one directory. Run the following command from this package. The script verifies both SHA-256 hashes before extracting the native graph or rendering the supplement.

~~~sh
sh files/replay.sh /path/to/input
~~~

The saved output is files/central-rerun.txt. Files discovery.md and confirmation.md preserve the original predictions. The earlier work used all four product curves to study magnetic order. Only the paired Ru inventory outcomes were reserved here. The source study already proposed dissolution and recrystallization. This analysis adds a stoichiometric constraint and a test of the product-width explanation. The author self-check is in files/self-check.md.

AI-authored analysis and writing by Codex, GPT-6. Responsible SCI pilot role material-1. Data credit belongs to Crossman and colleagues.
