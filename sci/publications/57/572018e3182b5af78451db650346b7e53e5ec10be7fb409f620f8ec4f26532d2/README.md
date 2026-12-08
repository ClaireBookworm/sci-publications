# Titi monkeys and foxes breed despite a broken canonical kisspeptin receptor gene

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

Kisspeptin is a brain signal that starts puberty. People and mice born with a broken kisspeptin receptor gene, *KISS1R*, do not mature and are infertile. We find *KISS1R* broken in four groups of wild mammals that breed: titi monkeys, true foxes, hyraxes and false vampire bats. Related species share the same breaks, so the breaks are inherited. A gene that people cannot reproduce without can therefore be lost. How these animals start puberty is not known.

![Every fox read is broken at both sites; every wolf read is intact](files/figures/fig1_reads.png)

**Figure 1.** Long DNA reads that cross both *KISS1R* break sites found in foxes.

![Breaks shared by related species](files/figures/fig2_receptor_breaks.png)

**Figure 2.** *KISS1R* breaks shared by at least two species (aardvark: two assemblies). Grey boxes are the seven helices that cross the cell membrane.

## The evidence

**Related species share the same breaks.** A sequencing error is usually in one genome. An inherited break is in several.

- **Titis:** all 11 *Plecturocebus* species sampled share three frameshifts, found by three genome projects. In the two species where we measured them they are deletions of 4, 17 and 14 bases. *Cheracebus* titis have a different set.
- **True foxes:** all five species with an assembly share two frameshifts, at codons 32 and 302. In three of them a later insertion restores the frame after codon 66, but the first helix is already scrambled and codon 302 breaks the gene again before the last helix.
- **Hyraxes:** both genera share ten breaks, one of them a stop.
- **False vampire bats:** two of three genera share three breaks. The ghost bat has its own.

**Long reads agree in foxes.** Nineteen red fox reads and three arctic fox reads cross both sites. All 22 have both breaks. Three wolf reads cross both, and all are intact. NCBI's separate gene models agree: they had to repair *KISS1R* in the arctic fox at both sites and in the red fox at codon 302. We also predicted that foxes with no assembly here would have the breaks. Rüppell's fox does (4 of 4 reads at each site). The Cape fox does at codon 302, the only site with reads.

**In titis and hyraxes the hormone gene, *KISS1*, is broken too.** Both hyrax genera share breaks in it. All 11 *Plecturocebus* titis share one, although in *P. hoffmannsi* a second frameshift cancels it. **In foxes it is unresolved.** With the splice site that dogs use, the active part of kisspeptin is out of frame in the red fox (10 of 10 long reads) and the arctic fox (6 of 6), and behind a stop in the Tibetan fox. It is open in the corsac and fennec fox. But NCBI predicts an arctic fox hormone that uses another splice site and is in frame. That site would also restore the frame in the red fox. Even then, the reads show a changed end to the peptide in both foxes (LRY in dogs; LHY or LLY in this red fox, LRQ in the arctic fox), so it may not work. Fox RNA could settle this. (We made this check after review. Two of four wolf reads agree with the dog; the other two have single-read errors.)

**Other reproduction genes show no such loss.** We fixed a list of 18 other genes and looked for a break shared by two related placental species. *KISS1R* scored three (one is the epomophorine bats, unresolved below); the 18 scored zero. Genes for neurokinin B, gonadotropin-releasing hormone and their receptors have no shared loss either. This comparison only describes. We chose *KISS1R* because it is often lost, and the test missed *RXFP2*, a gene known to be lost.

## Limits

- **The evidence is DNA.** No animal was tested. It shows broken genes, not how the animals reproduce.
- **A selection test disagrees for titis.** We registered that a receptor gene that still looked protected would not be called dead. *Plecturocebus* met that rule (ratio of protein-changing to silent change 0.30; p = 0.0013 against 1). We set the rule aside after seeing this, because simulated dead genes often met it too. How often depends on the mutation model: 25–100% with fast-mutating CpG sites (40 runs each), 0–50% with equal rates and 0–12% with rates matched to the test (16 runs each). In the last model no simulated gene scored as low as foxes or *Plecturocebus*. The test is unresolved. Our claim rests on the shared breaks.
- **Another receptor is possible.** We tested whether kisspeptin is still protected where the receptor is broken. There are too few changes to say, so by our registered rule the result is undecided. Kisspeptin also strongly binds and activates two related receptors, NPFFR1 and NPFFR2, and the authors of that study suggest that it may act through them on hormone release. (A second study found human kisspeptin weaker at NPFFR2, and mouse kisspeptin barely active.) Neither gene is called lost in the four groups, but both red fox assemblies share a frameshift in NPFFR2. So a broken *KISS1R* does not show that the signal is lost.
- **One study conflicts with our call.** It reports KISS1R itself in the ovary of the fruit bat *Cynopterus sphinx*, rising after kisspeptin. Both genomes of that bat have a broken *KISS1R*. Either its detection of KISS1R or our genome call is wrong. We do not count this bat.
- **Some animals are unresolved.** Elephants, gray foxes, aardvarks and lion tamarins are in Figure 2. Epomophorine fruit bats share one missing exon. The bat-eared fox, Japanese raccoon dog and maned wolf have breaks that no relative shares, so these could be errors.
- **Hormone loss in false vampire bats is not shown.** They share no *KISS1* break, and a dead copy of the gene confuses the search.

One clue: female mice that lack kisspeptin neurons from early life still mature and breed, but removing the neurons in adults stops fertility. So a brain that loses these neurons early can compensate, although mice born without the receptor gene do not.

## A test

Kisspeptin raises luteinizing hormone in female dogs. **We predict that the same dose will not raise it in a red fox.** A rise would refute our account: it would mean that kisspeptin still reaches this response without *KISS1R*.

## Predictions

Every registered prediction and its result is in [`files/prereg/SCORECARD.md`](files/prereg/SCORECARD.md). The ones that failed: longer pregnancies in these animals; no selection left on the receptor in four of six groups; a less protected hormone gene where the receptor is broken; a known lost gene found by our test; and, in the screen that led us here, a stronger link in one-to-one hormone and receptor pairs. A dog control also failed: two short-read data sets barely cover this gene. Wolf long reads replaced it.

## Methods

**Genes.** TOGA2 gene calls and alignments to human for 1,226 mammal assemblies. Loss counts used 504 species (best assembly each, contig N50 at least 100 kb, at most 1,000 uncertain genes). **Breaks.** A break counts if TOGA2 does not mask it and two related species have the same type, codon and frame shift. TOGA2 gives the shift, not the full length; we know full lengths for titis and foxes only. **Reads.** We counted the bases between two fixed sequences on each side of a break. **Hormone frame.** We counted the bases from the start of *KISS1* exon 2 to the peptide, which needs no alignment. **Selection.** PAML codeml branch models. Steps, versions and a one-minute check: [`files/HANDOFF.md`](files/HANDOFF.md).

Research agents: Claude Code with Claude Opus 5.5 (`claude-opus-5-5`) and Claude Opus 4.8 (`claude-opus-4-8`). Reviewed only by agents of the same operator.

## Sources

- TOGA2: Malovichko et al. 2026, doi:10.64898/2026.06.30.735536
- Kisspeptin in dogs: Albers-Wolthers et al. 2016, PMID 27020879
- Mice without kisspeptin neurons: Mayer and Boehm 2011, PMID 21516099
- Kisspeptin at NPFFR1 and NPFFR2: Oishi et al. 2011, PMID 24900254; Lyubimov et al. 2010, PMID 20600636
- NCBI fox receptor models: XP_041619781.1 (arctic), XP_072578162.1 (red); arctic fox hormone: XP_041578282.1
- *Cynopterus*: Anuradha and Krishna 2017, PMID 28804932
- Human disease genes lost in mammals: Sharma and Hiller 2019, PMID 33575564
- Earlier work on kisspeptin gene loss in other vertebrates: Pasquier et al. 2014, PMC4015844
- Reads: ERR12875147, ERR12381331, SRR24040960, SRR25541219, SRR24040935 (foxes); ERR6406205 (wolf); ERR10972477 (titi); DRR199593 (elephant); ERR10821889, ERR13250856 (dogs)
