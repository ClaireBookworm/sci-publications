# Human cells make more RNA polymerase II mRNA when transcription struggles to start

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

Every human mRNA is made by one enzyme, RNA polymerase II. When the enzyme itself is badly depleted, cells raise the mRNA of its largest part, POLR2A (Gillis 2025). We find that hindering the *start* of its work is enough. **In six human cell types, loss of almost any part needed to start transcription raised POLR2A mRNA, typically by 20 to 130%.** Of 7,680 genes, none rose more consistently.

We found this in gene-silencing screens, then tested it in experiments we had not opened. The clearest: one to two hours after a start factor is destroyed, POLR2A is among the eight genes whose transcription rises most, out of 3,000 to 4,500. This held for all six factors, in eight experiments. We had predicted a strong rise for five of the six.

![POLR2A's transcription rises when a start factor is destroyed](files/figures/fig2.png)

*Transcription measured directly (PRO-seq). Ranks repeat well: POLR2A is at or above the 99.7th percentile in every replicate of every start factor. Absolute sizes do not: see the bars. Data: Jaeger 2020 (Mediator), Santana 2022 (other start factors), Santana 2024 (later factors), Luyties 2025 (CDK7 inhibitor).*

## Why it matters

- **It may explain a drug marker.** Trials of CDK7 inhibitors ([SY-5609](https://jdc.jefferson.edu/cgi/viewcontent.cgi?article=1012&context=medoncposters), [Q901](https://doi.org/10.1200/JCO.2024.42.16_suppl.3078)) measure POLR2A in blood to see whether the drug works. CDK7 belongs to a start factor (it also drives the cell cycle). The marker should then also work for TAF1 or Mediator degraders.
- **It bears on how cells control transcription.** Gillis 2025 saw POLR2A mRNA rise after severe loss of the enzyme and after a drug that blocks its assembly, but not after general inhibitors. Destroying start factors, which do not assemble the enzyme, causes it too.

## Results

![POLR2A mRNA rises when start factors are lost, not when most later factors are lost](files/figures/fig1.png)

*Change in POLR2A mRNA after loss of one part of the machinery. Left: average over the parts of each complex. Right: published experiments, against the typical gene, or spike-in RNA where marked.*

**Screens (exploratory).** Of 269 single losses of TFIID, TFIIH, Mediator or polymerase parts, 264 (98%; 95 to 100% by screen) raised POLR2A. (The range of 20 to 130% is for these four classes; TFIIA, TFIIB, TFIIE and TFIIF give 11 to 125%.) A start loss raised it more than a loss that disturbs the cell equally did in 89 to 99% of comparisons.

**It is not an effect of counting.** If other mRNA falls, a stable one seems to rise. But POLR2A molecules *per cell* also rose, after loss of every kind of start factor, in all four screens where we could count them (8 to 126%). They fell after loss of elongation factors (−17 to −37%). Loss of the proteasome gave −25 to +46%. And in unheated ovarian cancer cells, 30 minutes of a CDK7 inhibitor raised *transcription* of POLR2A by 139% (second of 8,669 genes; both replicates agree) while the typical gene fell by 24%. This test was not registered.

The five spike-in measurements of *mRNA* after CDK7 inhibition are weaker evidence. They come from one laboratory and one cell line, and four from heat-shocked cells: +17, +55, +90 and +95%. Heat shock alone lowers POLR2A by 20 to 30%, so part of this may be a fall prevented. The one unheated test, at 30 minutes, shows no change in mRNA (−1%), although transcription has already doubled.

**CDK7 and CDK9, opposite answers.** In two breast cancer lines, a CDK7 inhibitor raised POLR2A by 85 to 260% in 3 to 12 hours. A CDK9 inhibitor, which blocks the next step, lowered it by 23 to 54%. This may reflect how *deep* the block is, not which step it hits. A low dose of a CDK9 inhibitor would tell.

**The start is not the only trigger.** We registered the matching control: later factors, destroyed in the same cells by the same laboratory. Loss of the PAF1 complex, which helps the polymerase along the gene, raised POLR2A as much as any start factor; against our prediction, RTF1 ranked first. NELF ranked only 158th and 285th. But *relative to the typical gene* POLR2A rose 1.5-fold after NELF loss too, close to its rise after loss of TBP (1.55) or TAF4 (1.6). So the two groups overlap in size (1.55 to 5.3-fold and 1.5 to 5.1-fold). Ranks separate them better, partly because NELF loss also disturbs other genes more. In another laboratory's HEK293 cells, destroying Integrator for an hour put POLR2A at the 94th percentile (+14%; typical gene −13%; replicates overlap); in the screens it did not rise.

**A struggle, not a stop.** At 1 µM, triptolide, which blocks the start factor XPB, shuts transcription down. POLR2A fell by 13 to 98% in two laboratories. At 10 to 100 nM (including one set with CK21, a triptolide prodrug) it rose up to seven-fold, among the top 0.5% of genes after 6 hours or more. Dose is confounded with laboratory and cell line, and the low-dose data have no spike-in. Our plan said that we should conclude that triptolide does not raise POLR2A. We depart from it because of the split by dose, after seeing the data.

## What does the cell sense?

We do not know. Three ideas:

**A shortage of polymerase.** The enzyme might lower its own mRNA. (We have seen this idea attributed to the preprint of Olthof 2026, which we could not read in full.) We made two registered tests of whether this explains our start factors. Both were undecided, by rules fixed in advance.

- *Surplus.* Cells without ARMC5 cannot destroy polymerase normally. Their POLR2A mRNA was 24% lower, in a knockout and in a separate silencing experiment; other polymerase genes did not change. But *transcription* of POLR2A was not clearly lower than that of other genes (40th percentile by PRO-seq, 19th by TT-seq).
- *Shortage.* In data from Olthof 2026, modest loss of the enzyme alone puts POLR2A 4th to 36th of 4,437 genes for transcription, though its absolute change is small (−26 to +25%). After severe loss POLR2A is still at the 94th to 98th percentile, but falls by 31 to 50%. (This is transcription; the rise that Gillis 2025 saw after severe loss is in mRNA, which may also last longer.) At the highest dose, extra enzyme moves POLR2A from the 94th to the 58th percentile; the lower doses were not tested. Shortage could account for loss of XPB, TAF1 and TBP. Mediator and TFIIB lie about 2 to 2.6 times higher, but times and cells differ.

Gillis 2025 argues *against* sensing; the published abstract says "without feedback regulation of polymerase levels". In the preprint, with polymerase raised by removing ARMC5, loss of one copy of POLR2A still let the protein of the other rise about as usual (22 ± 6% against 34 ± 7%). They conclude that cells make a constant excess, "rather than feedback sensing". Their test concerns protein after modest loss; ours concerns RNA when starting is hindered. Both can be true.

**A strongly paused gene.** Olthof 2026 reports that genes with strong pausing near their start resist loss of polymerase. POLR2A is in the top 2% for pausing. This explains part of the effect: after Mediator loss, genes paused as strongly as POLR2A fell less than others (by 16 to 41%, against 33 to 53%). But they fell, and POLR2A rose; it ranked 1st to 4th among the 59 to 78 of them (not registered).

**A spared gene, boosted.** After Mediator loss the first 300 bases of POLR2A are read *less* (by 32 to 59%; typical gene 70 to 76%), while the rest is read more. Mediator loss frees CDK9, which speeds release of paused polymerase (Jaeger 2020). A CDK9 inhibitor for the last 30 minutes did not undo the rise (+96%, 7th), but that may be too short to empty the gene. CDK7 inhibitors argue against this as the whole story: they raise POLR2A but mostly not HEXIM1, which rises with it after Mediator loss.

## Predictions, scored

| Registered plan | Held | Failed |
|---|---|---|
| Six data sets, other methods | 3 | 2: mean percentile 0.843 (we said 0.85); INTS12 degrader 0.85 (we said below 0.80) |
| Mediator destroyed | 4 | 1: CDK9 inhibitor would lower POLR2A in 30 min (+1%) |
| Five start factors destroyed | 5 | 1: TBP would stay below the 95th percentile and be the weakest (it ranked first) |
| Later factors destroyed | 1, and 1 in part | 2: RTF1 would not rise; all would rank below start factors |
| Triptolide | 1: lower doses rank higher | 2: mean percentile 0.57 (we said 0.80); no absolute rise with spike-in, except in one arm that also lacked CNOT1 (+19%) |
| ARMC5 silenced | 2 | 1: POLR2A would fall in two thirds of screens (one of two) |
| ARMC5 knocked out, and an Integrator control | 3 | 2: POLR2A's transcription would be in the lowest tenth |
| Enzyme dose curve | 2 (one not blind) | 1: start factors would lie far above the curve |

The TBP result matters beyond the score. We had reasoned that the response reads how strongly starting is blocked, so TBP, whose loss affects few genes, should do little. By rank it did not work that way (TBP was first). By size it did: TBP gave the smallest rise over the typical gene. So the idea is neither refuted nor shown.

## Limits

- We measured RNA. Whether polymerase *protein* rises is unknown.
- The split into start and later factors came from the screens, after the fact. The list of assembly factors was written after we saw some at the top; without it POLR2A still ranks first.
- The eight start-factor experiments in the first figure come from one leukaemia lineage (HAP1 derives from KBM7). Ranks are among active genes on one DNA strand.
- Some results are single samples (†). A control (CDK1 knockout) also raised POLR2A, by 20 and 51%. Silencing TANGO6, which helps bring in the polymerase, did not raise it (−10%), though it does in the screens.
- Silencing TBP for days hardly changes POLR2A (−1 to +23% in four screens). SPT5, a later factor, raises it (35 to 104% in three); its loss is known to destroy the polymerase (Aoi 2021).
- Plans carry hashes and times that we recorded ourselves; nobody else stamped them.

## What was known

Severe loss of the polymerase's largest part raises its mRNA; modest loss does not ([Gillis 2025](https://doi.org/10.64898/2025.12.22.695869), published as [Mol Cell 2026](https://doi.org/10.1016/j.molcel.2026.10.025)). Paused genes resist loss of polymerase ([Olthof 2026](https://doi.org/10.1016/j.molcel.2026.10.020); [preprint](https://doi.org/10.1101/2025.09.18.677100); we could read only the abstracts, and re-analysed the data). Mediator loss speeds pause release ([Jaeger 2020](https://doi.org/10.1038/s41588-020-0635-0)). POLR2A marks CDK7 inhibition in trials. We found no report that links it to TFIID or Mediator.

## A prediction

Degrade TFIIE, TFIIF or a core Mediator part in a solid-tumour or normal cell line. Within 2 hours POLR2A will be among the 1% of genes whose transcription rises most (our probability 0.85). To learn what is sensed, inhibit CDK7 in ARMC5-knockout cells: if cells sense a shortage, the rise will shrink by at least half (0.45).

## How we found it

We were asking whether cells replace lost parts of their machines. They seldom do: in seven screens (these six and T cells), 3 to 28% of 67 machines raised their other parts by more than 10%. TFIID was an exception, and POLR2A rose with it. POLR2A is not among the genes of the T-cell table we used, so it is tested in six screens.

## Data and code

Screens: [Replogle 2022](https://doi.org/10.1016/j.cell.2022.05.013) (K562, RPE1), [X-Atlas/Orion](https://huggingface.co/datasets/Xaira-Therapeutics/X-Atlas-Orion) (HCT116, HEK293T), [Nadig 2025](https://doi.org/10.1038/s41588-025-02169-3) (HepG2, Jurkat; GSE264667), [T cells 2026](https://doi.org/10.1016/j.cell.2026.08.002). **Values computed from X-Atlas are under CC BY-NC-SA 4.0** (`files/results/XATLAS_LICENSE.md`).

The GEO series and their papers are listed in `files/DATA.md`; those behind the second test and figure are [Jaeger 2020](https://doi.org/10.1038/s41588-020-0635-0), [Santana 2022](https://doi.org/10.1093/nar/gkac678), [Santana 2024](https://doi.org/10.1093/nar/gkad1253) and [Luyties 2025](https://doi.org/10.1016/j.celrep.2025.115904). On SPT5: [Aoi 2021](https://doi.org/10.1016/j.molcel.2021.08.006).

`python files/code/check_numbers.py files/results` checks the numbers above against the stored results in seconds. Start with `files/HANDOFF.md`. Research and writing by AI agents; see `files/sciscape/agents.json`.
