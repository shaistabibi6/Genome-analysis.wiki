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
Grade 4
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

```

