# Introduction

Genome annotation was performed to identify genomic features and predict the biological functions of genes present in the assembled *Enterococcus faecium* genomes.

Structural annotation was carried out using Prokka, while functional annotation was performed using EggNOG.

Two assemblies were annotated:
- Canu long-read assembly
- SPAdes hybrid assembly

---

# Annotation Tools

| Software | Purpose |
|---|---|
| Prokka | Structural genome annotation |
| EggNOG | Functional annotation and orthology assignment |

---

# Structural Annotation Results

## Canu Assembly

| Feature | Count |
|---|---|
| Contigs | 9 |
| Genome size | 3,135,564 bp |
| CDS | 3118 |
| tRNA | 70 |
| tmRNA | 1 |
| Hypothetical proteins | 1372 |

---

## SPAdes Assembly

| Feature | Count |
|---|---|
| Contigs | 34 |
| Genome size | 3,158,881 bp |
| CDS | 3079 |
| tRNA | 59 |
| tmRNA | 1 |
| Hypothetical proteins | 1331 |

---

# Functional Annotation Using EggNOG

EggNOG annotation assigned:
- orthologous groups,
- KEGG pathways,
- Gene Ontology (GO) terms,
- enzyme classifications,
- and conserved protein domains.

The annotation identified proteins involved in:
- metabolism,
- transport,
- transcription regulation,
- stress response,
- DNA replication,
- and transposition.

Examples of annotated proteins included:
- ABC transporter proteins
- glycosyl transferases
- phosphotransferase system proteins
- transcriptional regulators
- membrane proteins
- ribosomal proteins

---

# 15. What types of features are detected by the software? Would you trust the prediction of some features over others and why?

The annotation software detected:
- coding DNA sequences (CDS),
- tRNA genes,
- tmRNA,
- transport proteins,
- regulatory proteins,
- membrane proteins,
- metabolic enzymes,
- and hypothetical proteins.

Predictions for highly conserved genes such as:
- tRNAs,
- ribosomal proteins,
- housekeeping genes,
- and proteins with strong EggNOG matches

are generally considered more reliable because they show strong sequence conservation and well-characterized database matches.

Predictions labelled as hypothetical proteins are less reliable because no experimentally validated function could be assigned.

---

# 16. How can you evaluate the quality of the obtained functional annotation?

The quality of annotation can be evaluated using:
- BUSCO completeness,
- realistic gene counts,
- EggNOG orthology assignments,
- KEGG pathway annotations,
- GO annotations,
- conserved domain matches,
- and comparison with known bacterial genomes.

High BUSCO completeness and biologically meaningful functional assignments indicate good annotation quality.

Both assemblies showed:
- high completeness,
- realistic CDS numbers,
- and successful functional assignments for many bacterial proteins.

---

# 17. How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?

The assemblies contained slightly different numbers of genomic features.

| Feature | Canu | SPAdes |
|---|---|---|
| CDS | 3118 | 3079 |
| tRNA | 70 | 59 |
| tmRNA | 1 | 1 |
| Hypothetical proteins | 1372 | 1331 |

The feature counts differed slightly because:
- the assemblies had different fragmentation levels,
- assemblers use different algorithms,
- repetitive regions assemble differently,
- and fragmented contigs can split genes.

The Canu assembly recovered slightly more CDS and tRNA genes because the assembly was more contiguous.

---

# 18. How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?

A large number of genes were annotated as hypothetical proteins.

| Assembly | Hypothetical proteins |
|---|---|
| Canu | 1372 |
| SPAdes | 1331 |

These proteins were labelled as hypothetical because:
- no strong homologs were identified,
- their functions are not experimentally characterized,
- or they are poorly conserved.

Hypothetical proteins are common in bacterial genomes and may represent:
- uncharacterized proteins,
- species-specific proteins,
- or rapidly evolving genes.

This problem could be improved using:
- additional database searches,
- conserved domain analysis,
- comparative genomics,
- structural prediction,
- transcriptomic validation,
- and experimental studies.

---

# Additional Discussion

## Which assembly produced more predicted genes and why?

The Canu assembly produced more predicted genes than the SPAdes assembly.

| Assembly | CDS |
|---|---|
| Canu | 3118 |
| SPAdes | 3079 |

This is likely because the Canu assembly was more contiguous and contained fewer fragmented regions, making complete gene prediction easier.

---

## Why can fragmented assemblies affect annotation?

Fragmented assemblies can:
- split genes across contigs,
- produce incomplete proteins,
- reduce annotation accuracy,
- and cause missing gene predictions.

Longer contigs generally improve annotation quality.

---

## What are orthologous groups in EggNOG?

Orthologous groups are genes from different organisms that evolved from a common ancestral gene and usually retain similar functions.

EggNOG uses orthology relationships to predict functions of unknown proteins.

---

## What is the difference between structural and functional annotation?

| Structural Annotation | Functional Annotation |
|---|---|
| Identifies genomic features | Predicts biological functions |
| Detects CDS, tRNA, tmRNA | Assigns pathways and protein functions |
| Performed using Prokka | Performed using EggNOG |

Structural annotation identifies where genes are located, while functional annotation predicts what the genes do.

---

# Conclusion

Genome annotation successfully identified structural and functional genomic features in both *Enterococcus faecium* assemblies.

The Canu assembly showed slightly better annotation statistics because its higher contiguity improved gene recovery and reduced fragmentation effects.

Both assemblies showed biologically meaningful functional annotations and high overall annotation quality.


---
Grade 5
---
## 3.1 Functional investigation of an EggNOG-annotated protein

One protein selected from the EggNOG annotation was:

- **Protein ID:** `AENJPLPP_00582`
- **Protein name:** `PurH`
- **Description:** Bifunctional purine biosynthesis protein PurH

The EggNOG annotation assigned this protein to the orthologous group:

- `COG0138`

COG stands for *Clusters of Orthologous Groups*.  
COG0138 corresponds to phosphoribosylaminoimidazolecarboxamide formyltransferase / IMP cyclohydrolase proteins involved in purine biosynthesis. The assignment of this conserved orthologous group strongly supports the predicted role of the protein in nucleotide metabolism.

The protein was classified into functional category:

- `F` → Nucleotide transport and metabolism

This functional category further supports its involvement in nucleotide biosynthesis pathways.

The annotation also included the KEGG orthology identifier:

- `K00602`

KEGG Orthology (KO) identifiers group proteins with conserved biological functions and connect them to known metabolic pathways.

PurH was associated with several KEGG pathways, including:

- `ko00230` → Purine metabolism
- `ko00670` → One carbon pool by folate
- `ko01100` → Metabolic pathways
- `ko01110` → Biosynthesis of secondary metabolites
- `ko01130` → Biosynthesis of antibiotics

The strongest functional association was observed for:

- `ko00230` (Purine metabolism)

which confirms the role of PurH in de novo purine biosynthesis.

Two EC numbers were assigned:

- `EC 2.1.2.3`
- `EC 3.5.4.10`

EC numbers classify enzymes according to the biochemical reactions they catalyze.

These EC numbers indicate that PurH is a bifunctional enzyme catalyzing the final two steps of inosine monophosphate (IMP) biosynthesis during purine synthesis.

The KEGG reactions:

- `R01127`
- `R04560`

represent the biochemical reactions catalyzed by the enzyme during the conversion of purine intermediates into IMP.

Biologically, PurH plays an essential role in nucleotide biosynthesis because IMP serves as the precursor for AMP and GMP synthesis, which are required for DNA, RNA, ATP, and GTP production. Therefore, this protein is likely important for bacterial growth, replication, and cellular metabolism.

## 3.2 The strain of *E. faecium* that is studied in this paper is predicted to be resistant to vancomycin. How many of the genes that belong to the operon that confers resistance to vancomycin can be found in the annotation provided by EggNOG? If you could not find all of them, which other resources could you use to do it?

The classical VanB-type vancomycin resistance operon typically contains the following genes:

```text
vanR, vanS, vanH, vanB, vanX, vanY, vanZ
```

The EggNOG annotation was searched for these resistance-associated genes using keyword searches within the annotation file.

Several important vancomycin resistance operon-associated genes were identified in the EggNOG annotation.

| Gene | Predicted function |
|---|---|
| `vanR` | Transcriptional regulatory protein |
| `vanB` | D-alanine--D-alanine ligase family protein |
| `vanY` | D-alanyl-D-alanine carboxypeptidase |
| `vanZ` | VanZ-like resistance-associated protein |
| `aad` (vanX-like) | D-alanyl-D-alanine dipeptidase |

The `aad` annotation is functionally similar to `vanX`, since both proteins act as D-alanyl-D-alanine dipeptidases involved in eliminating normal D-Ala-D-Ala peptidoglycan precursors during vancomycin resistance.

Therefore, the EggNOG annotation identified the following major vancomycin-resistance-associated genes/functions:

```text
vanR, vanB, vanX-like/aad, vanY, vanZ
```

This corresponds to five major vancomycin-resistance-associated operon genes/functions detected directly from the EggNOG annotation.

However, not all expected operon genes were confidently identified using EggNOG alone. In particular:

```text
vanH
vanS
```

were not clearly detected through direct EggNOG gene-name searches.

To further investigate the missing genes, the Prokka annotation was additionally examined. Prokka identified:

```text
vanH_1
vanH_2
vanX
```

This suggests that some resistance genes were present in the genome but were not clearly assigned or named by EggNOG annotation alone.

The `vanS` gene was still not confidently identified. Although several sensor histidine kinase proteins were present in the annotation results, none could be conclusively assigned as `vanS`.

Several factors may explain why some vancomycin resistance genes were not fully recovered using EggNOG alone:

- resistance genes may evolve rapidly and diverge from reference sequences,
- orthology-based annotation may fail for highly variable antimicrobial resistance genes,
- some genes may be fragmented or partially assembled,
- or gene naming may differ between annotation databases.

Additional resources that could be used to identify missing vancomycin resistance genes include:

- BLAST searches against known vancomycin resistance operons,
- CARD (Comprehensive Antibiotic Resistance Database),
- AMRFinderPlus,
- ResFinder,
- KEGG,
- UniProt,
- NCBI protein database.

These databases and tools are specifically designed for antimicrobial resistance gene detection and may identify genes missed by orthology-based annotation methods such as EggNOG.

Overall, EggNOG identified several important vancomycin resistance genes, while Prokka recovered additional operon components. Most major vancomycin resistance operon-associated genes were therefore identified, although `vanS` could not be confidently confirmed.

## 3.3 KEGG Mapper analysis of pathway completeness

KEGG Mapper was used to evaluate the completeness of metabolic pathways based on KEGG Orthology (KO) identifiers obtained from the EggNOG annotation.

The pathway selected for detailed inspection was:

```text
ko00230: Purine metabolism
```

This pathway was selected because the EggNOG annotation identified the gene:

```text
AENJPLPP_00582
```

annotated as:

```text
purH — Bifunctional purine biosynthesis protein PurH
```

The EggNOG annotation for this protein included:

| Annotation field | Result |
|---|---|
| Orthologous group (OG) | `COG0138` |
| Functional category | `F` (Nucleotide transport and metabolism) |
| KEGG Orthology (KO) | `K00602` |
| EC numbers | `2.1.2.3`, `3.5.4.10` |
| KEGG pathways | `ko00230`, `ko00670`, `ko01100`, `ko01110`, `ko01130` |
| KEGG reactions | `R01127`, `R04560` |

The KEGG Mapper analysis showed that multiple enzymes in the purine metabolism pathway were present in the genome and highlighted in pink on the pathway map.

The PurH-associated enzyme activities:

```text
EC 2.1.2.3
EC 3.5.4.10
```

were both detected in the pathway map.

These reactions correspond to the final steps of de novo purine biosynthesis:

```text
AICAR → FAICAR → IMP
```

IMP (inosine monophosphate) is an important precursor for:

- AMP synthesis,
- GMP synthesis,
- ATP production,
- GTP production,
- DNA and RNA biosynthesis.

Therefore, the presence of PurH suggests that the strain possesses a functional core purine biosynthesis pathway.

However, the KEGG pathway map was not completely filled. Several enzymes in the reference pathway remained uncoloured, indicating that some pathway components were not detected in the EggNOG annotation.

This may have several explanations:

- some genes may genuinely be absent,
- some enzymes may be replaced by alternative proteins,
- some genes may not have been annotated correctly,
- or the proteins may be too divergent for EggNOG to confidently assign.

Importantly, KEGG reference maps combine reactions from many different organisms, so a bacterial strain is not expected to contain every enzyme shown in the complete reference pathway.

To investigate the apparently missing genes, additional methods could be used, including:

- Prokka annotation searches,
- BLAST searches against known purine metabolism genes,
- HMMER or Pfam domain searches,
- KEGG Orthology comparisons with closely related *Enterococcus* strains,
- UniProt searches,
- NCBI protein database searches.

For example, missing genes could be searched using commands such as:

```bash
grep -i "gene_name" canu_eggnog.emapper.annotations
```

or

```bash
grep -i "gene_name" ../../../prokka/canu/prokka_canu_output/*.tsv
```

The pathway is still likely functional because the central enzymes of de novo purine biosynthesis were detected, including PurH and several surrounding reactions in the pathway.

The absence of some enzymes in the KEGG Mapper analysis does not necessarily mean that the pathway is completely non-functional. Bacteria may compensate through alternative enzymes, salvage pathways, or uptake of metabolites from the environment.

Comparison with the closely related strain *Enterococcus faecium* DO in the KEGG database also showed absence of some thiamine biosynthesis genes, such as `thiE`, suggesting that partial pathway reduction may occur in related *Enterococcus* strains as well.

Overall, the KEGG Mapper analysis suggests that the pathway is partially complete and may still function through alternative metabolic strategies, although additional annotation and homology-based analyses would be required to confirm the presence or true absence of the missing genes.
```

