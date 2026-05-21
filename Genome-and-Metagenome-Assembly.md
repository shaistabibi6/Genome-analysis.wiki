# Genome and Metagenome Assembly

## Figure 1. QUAST assembly statistics for the Canu assembly.

<img width="539" height="802" alt="Screenshot 2026-05-20 at 9 06 55 PM" src="https://github.com/user-attachments/assets/f5c339dc-4901-4f07-8ad1-364c878a51f3" />

---

## Figure 2. Nx plot of the Canu assembly.
<img width="1174" height="678" alt="Screenshot 2026-05-20 at 9 07 24 PM" src="https://github.com/user-attachments/assets/e8d01a0d-10d0-46ac-b3bd-bbf3ad6772a4" />


This figure shows contig continuity and assembly fragmentation.

---

## Figure 3. Cumulative contig length plot of the Canu assembly.
<img width="1074" height="679" alt="Screenshot 2026-05-20 at 9 07 48 PM" src="https://github.com/user-attachments/assets/c9be3089-0da1-4a37-a627-4da70de80976" />

This figure shows how quickly the assembly reaches the total genome size.

---

## Figure 4. GC content distribution of the Canu assembly.
<img width="1088" height="679" alt="Screenshot 2026-05-20 at 9 08 15 PM" src="https://github.com/user-attachments/assets/f4549fbf-94fd-4b47-a579-a792c47f6d9e" />

This figure shows GC distribution consistency across the assembly.

---

## Figure 5. QUAST assembly statistics for the SPAdes assembly.
<img width="551" height="804" alt="Screenshot 2026-05-20 at 9 08 48 PM" src="https://github.com/user-attachments/assets/4ec63e31-2d5a-4707-aa65-d5dceaa1bb47" />

---

## Figure 6. Nx plot of the SPAdes assembly.
<img width="1019" height="695" alt="Screenshot 2026-05-20 at 9 09 20 PM" src="https://github.com/user-attachments/assets/1ec38c57-2d6a-4fc3-8fc8-81abfd76f718" />

---

## Figure 7. Cumulative contig length plot of the SPAdes assembly.
<img width="1061" height="690" alt="Screenshot 2026-05-20 at 9 09 40 PM" src="https://github.com/user-attachments/assets/238de646-a267-4772-b6d2-10fbc2757313" />

---

## Figure 8. GC content distribution of the SPAdes assembly.
<img width="1024" height="665" alt="Screenshot 2026-05-20 at 9 10 03 PM" src="https://github.com/user-attachments/assets/7b030924-fe79-4f82-bbff-884b2b9a0cb5" />

---

## BUSCO Results - Canu Assembly

| Metric | Result |
|---|---|
| Complete BUSCOs (C) | 122 (98.4%) |
| Complete and single-copy BUSCOs (S) | 120 (96.8%) |
| Complete and duplicated BUSCOs (D) | 2 (1.6%) |
| Fragmented BUSCOs (F) | 2 (1.6%) |
| Missing BUSCOs (M) | 0 (0.0%) |
| Total BUSCO groups searched | 124 |

Assembly statistics:

| Metric | Result |
|---|---|
| Number of scaffolds | 9 |
| Number of contigs | 9 |
| Total length | 3,135,564 bp |
| Percent gaps | 0.000% |
| Scaffold N50 | 2 Mb |
| Contig N50 | 2 Mb |

---

## BUSCO Results - SPAdes Assembly

| Metric | Result |
|---|---|
| Complete BUSCOs (C) | 711 (99.6%) |
| Complete and single-copy BUSCOs (S) | 708 (99.2%) |
| Complete and duplicated BUSCOs (D) | 3 (0.4%) |
| Fragmented BUSCOs (F) | 1 (0.1%) |
| Missing BUSCOs (M) | 2 (0.3%) |
| Total BUSCO groups searched | 714 |

Assembly statistics:

| Metric | Result |
|---|---|
| Number of scaffolds | 34 |
| Number of contigs | 34 |
| Total length | 3,158,881 bp |
| Percent gaps | 0.000% |
| Scaffold N50 | 2 Mb |
| Contig N50 | 2 Mb |
---
#Grade 4(QUESTIONS)
---
# 7. What information can you get from the plots and reports given by the assembler?

The assembler reports and QUAST plots provided information about:

- Number of contigs
- Assembly size
- Largest contig
- N50 and N90 values
- GC content
- Assembly fragmentation
- Assembly continuity
- Distribution of contig lengths

The Canu assembly produced:

- 9 contigs
- Total length: 3,135,564 bp
- Largest contig: 2,763,566 bp
- N50: 2,763,566 bp
- GC content: 37.79%

The SPAdes assembly produced:

- 11 contigs
- Total length: 3,154,008 bp
- Largest contig: 2,057,311 bp
- N50: 2,057,311 bp
- GC content: 37.69%

BUSCO analysis also showed high completeness:

- Canu BUSCO completeness: 98.4%
- SPAdes BUSCO completeness: 99.6%

This indicates that both assemblies were highly complete with very few missing genes.

---

# 8. What intermediate steps generate informative output about the assembly?

The assembly pipeline generated informative outputs during:

- Read correction
- Trimming
- Overlap detection
- Unitig construction
- Consensus generation
- QUAST evaluation
- BUSCO analysis

The Canu report showed:

- corrected reads,
- overlap statistics,
- k-mer distributions,
- repeat structures,
- error-rate estimation,
- and unitig construction summaries.

The QUAST reports generated:

- Nx plots,
- cumulative length plots,
- GC content plots,
- and assembly statistics tables.

BUSCO generated completeness statistics based on conserved bacterial genes.

---

# 9. How many contigs do you expect? How many do you obtain?

Because *Enterococcus faecium* is a bacterial genome with one main chromosome, ideally one complete contig is expected.

However, repeats, sequencing errors, and difficult genomic regions usually prevent complete assembly.

The obtained assemblies were:

| Assembler | Number of contigs |
|---|---|
| Canu | 9 |
| SPAdes | 11 |

The Canu assembly produced fewer contigs and therefore showed better continuity.

---

# 10. Do you expect the same result between different assemblers, for the same data? What differences do you see and why?

No, different assemblers usually produce different results even when using the same sequencing data.

Canu and SPAdes use different assembly algorithms:

- Canu is optimized for long noisy reads.
- SPAdes uses de Bruijn graph assembly based on k-mers.

Differences observed:

| Feature | Canu | SPAdes |
|---|---|---|
| Contigs | 9 | 11 |
| Largest contig | 2.76 Mb | 2.06 Mb |
| N50 | 2.76 Mb | 2.06 Mb |
| BUSCO completeness | 98.4% | 99.6% |

The Canu assembly showed:
- fewer contigs,
- larger contigs,
- higher N50,
- better continuity.

The SPAdes assembly showed:
- slightly higher BUSCO completeness,
- but more fragmented assembly.

The long PacBio reads used by Canu helped resolve repetitive regions more effectively.

---

# 11. What are the k-mers? What are the problems and benefits of choosing a small or a large k-mer?

K-mers are short DNA sequences of length k used during de Bruijn graph assembly.

Example:

For sequence:

ATCGGA

Possible 3-mers are:

- ATC
- TCG
- CGG
- GGA

Small k-mers:
- detect overlaps more easily,
- work better with low coverage,
- but create more ambiguous assembly graphs,
- and increase repeat-related errors.

Large k-mers:
- improve repeat resolution,
- reduce graph complexity,
- and improve specificity,
- but require higher coverage
- and are more sensitive to sequencing errors.

Therefore, k-mer selection strongly affects assembly quality.

---

# 12. Some assemblers can include a read-correction step before doing the assembly. What is this step doing?

The read-correction step reduces sequencing errors before assembly.

The assembler compares overlapping reads and generates consensus-corrected reads.

According to the Canu report:

- raw noisy reads were corrected,
- overlaps were detected,
- low-quality regions were trimmed,
- and corrected reads were used for unitig construction.

This improves:
- assembly accuracy,
- overlap detection,
- contig continuity,
- and repeat resolution.

The Canu correction step reduced noisy reads before final assembly construction.
-----
Grade 5
---
# 1. Which assembly is more suitable for downstream analyses? Why?

The Canu assembly appears more suitable for downstream analyses.

Reasons:
- it produced fewer contigs,
- it generated a much larger continuous contig,
- it showed a higher N50 value,
- and it produced a more contiguous genome assembly overall.

QUAST comparison:

| Metric | Canu | SPAdes |
|---|---|---|
| Number of contigs | 9 | 11 |
| Largest contig | 2,763,566 bp | 2,057,311 bp |
| N50 | 2,763,566 bp | 2,057,311 bp |
| Total length | 3,135,564 bp | 3,154,008 bp |

The Canu assembly produced a near chromosome-sized contig, indicating much higher assembly continuity.

The SPAdes hybrid assembly still performed well, but it remained more fragmented compared to Canu.

Therefore, the Canu assembly is likely more suitable for:
- genome structure analysis,
- comparative genomics,
- operon analysis,
- and large-scale genomic interpretation.

---

# 2. What is the size of the largest contig of each assembly?

| Assembly | Largest Contig |
|---|---|
| Canu | 2,763,566 bp |
| SPAdes hybrid | 2,057,311 bp |

The Canu assembly produced a substantially larger contig than SPAdes, suggesting improved long-range assembly continuity.

---

# 3. Which assembly do you think is more accurate?

The SPAdes hybrid assembly is likely more accurate at the nucleotide level.

Reason:
- SPAdes hybrid assembly uses highly accurate Illumina short reads together with long reads,
- which helps correct sequencing errors during assembly.

PacBio long reads improve assembly continuity but generally contain higher raw sequencing error rates than Illumina reads.

Therefore:
- Canu assembly is more contiguous,
- but SPAdes hybrid assembly is likely more accurate for individual base calls.

This makes SPAdes potentially better for:
- SNP-level analysis,
- precise gene prediction,
- and base-level accuracy.

Meanwhile, Canu is better for:
- structural continuity,
- genome completeness,
- and resolving repetitive regions.

---

# 4. Compare total assembly length to known/expected genome size

The expected Enterococcus faecium genome size is approximately:

```text
~2.7–3.0 Mb chromosome
```

The published paper reported:
- a chromosome size of approximately 2.76 Mb,
- together with multiple plasmids.

QUAST results:

| Assembly | Total Assembly Length |
|---|---|
| Canu | 3,135,564 bp |
| SPAdes hybrid | 3,154,008 bp |

Interpretation:
- both assemblies are slightly larger than the chromosome alone,
- which is expected because plasmid sequences are also included,
- and both assemblies fall within a biologically reasonable genome size range for Enterococcus faecium.

The assembly lengths suggest:
- relatively complete genome reconstruction,
- successful inclusion of plasmid content,
- and no major genome loss during assembly.

The Canu assembly produced a more continuous chromosome-sized contig, while SPAdes produced a slightly larger but more fragmented assembly.