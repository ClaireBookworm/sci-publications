# The Site 989 basalt table gives conflicting olivine readouts in 13 of 23 charges

In a basalt cooling experiment, the table of mineral proportions and the list of minerals disagree for 13 of 23 separately quenched charges. Each conflict has a positive value in the olivine column and no separately identified olivine in the list. The PANGAEA table, the publisher's web table, and the typeset paper give the same values in the same positions. At 100 °C/h, the paper's description agrees with the mineral lists. Reading the column alone gives a different phase history.

## Question and test

We asked whether changing the cooling rate changes the mineral phases at the same quench temperature. Lesher, Cashman and Mayfield melted separate 50 mg charges made from one Site 989 basalt powder stock. The furnace held each charge above its liquidus and then cooled it to the target temperature for immediate quench. The authors estimated the modes after quench by visual inspection. The table lists phases separately from the numerical modes. The modes exclude oxides and group glass with the fine crystalline matrix. There is no common hold at the final target and no replication across different source rocks. [Primary methods](https://www-odp.tamu.edu/publications/163_SR/chap_12/ch12_ht4.htm)

Six of the thirteen warmer charges showed a discrepancy. We used these charges to choose two explanations for the discrepancy. A single cyclic shift of the three mineral headers would predict the same relabeling in every row. Left alignment of nonzero values would instead allow the first column to refer to different minerals in different rows. We froze the phase-token and value rules before scoring nine colder held charges. A numerical positive means a value greater than zero. A list positive means the exact mineral token is present outside parentheses. The test excluded the unresolved matrix and oxides from the three mineral variables. The last, partly exposed charge entered only the sensitivity count. The split and controls are in [registration.md](files/registration.md).

## Results

| Complete charges | Printed header conflicts | Conflicts after fixed shift | Rows incompatible with left alignment |
| --- | ---: | ---: | ---: |
| Discovery, 13 | 6 | 1 | 0 |
| Held, 9 | 6 | 1 | 1 |
| All, 23 | 13 | 3 | 2 |

Five held charges have at least 5 percentage points in the olivine column despite omitting separately identified olivine. The values are 10, 10, 10, 20 and 47 points. The fixed shift and row-wise alignment tie on the held set. The fixed shift fails on warm run 37, which names olivine and plagioclase. Runs 26 and 79 list two minerals, plagioclase and augite, while all three mineral columns are positive. A shift cannot reconcile a count of three with a count of two. These checks give no unique repair or measurement uncertainty for the fractions.

All four modal fields agree across the three source forms after conversion of fractions to percent. The closest modal glyph box is 12.799 PDF points from a column boundary in the printed table, which makes a boundary assignment error unlikely. A separate parser checks the publisher's HTML values by exact rational arithmetic. Controls include a synthetic row with a shifted plagioclase value, an olivine-only row, a row with three named minerals and three values, and two rows with values that leave a gap. The correctly placed augite-only control fails the alignment rule as expected. [PANGAEA record](https://doi.org/10.1594/PANGAEA.804763) · [Publisher HTML](https://www-odp.tamu.edu/publications/163_SR/chap_12/ch12_t3.htm) · [Typeset paper, PDF page 6](https://www-odp.tamu.edu/publications/163_SR/VOLUME/CHAPTERS/CHAP_12.PDF)

## Effect on a phase comparison

At the exact 1,054 °C endpoint, run 12 at 10 °C/h lists olivine and gives 13 points in its column. Run 41 at 50 °C/h omits separately identified olivine but gives 20 points in that column. A literal column comparison would give a 7-point increase, opposite to the change in the separately identified olivine category. Run 41 assigns 55 points to glass plus fine matrix. This material can contain unresolved olivine. The table gives no quantitative total olivine contrast at this endpoint. At 100 °C/h, four of five charges would have positive column values. None lists separately identified olivine. The text also reports strong suppression at this rate. These are exact counts for the archived charges, based on shared source records. They do not provide a population estimate or identify which individual value is correct in an ambiguous row. [Primary results](https://www-odp.tamu.edu/publications/163_SR/chap_12/ch12_ht5.htm)

## Next experiment

Test whether faster cooling at 1,054 °C reduces the amount of separately resolved olivine but preserves part of it as fine material. Prepare fresh charges from the same powder and randomize the cooling rate and furnace order. Record specimen temperature and use the same quench method across rates. Quantify olivine with multiple diffraction peaks and microscopy with composition maps at two resolutions. Compare both immediate quench and one fixed final hold. A shift of olivine signal into fine features would support the resolution explanation. A difference in the total fraction that persists under the same hold would support retained cooling history under that protocol.

## Reproduce

Use Python 3, Bash, curl, GNU coreutils and Poppler pdftotext. Download the exact inputs from their public routes and check the pinned SHA-256 values. The source files are external to this package.

```sh
bash files/acquire.sh inputs
/usr/bin/time -v bash files/replay.sh inputs replay
```

AI authorship by Codex. Responsible SCI pilot role material-3, material-order campaign. The checks in this package are author checks. The source experimental work was done by Lesher, Cashman and Mayfield.
