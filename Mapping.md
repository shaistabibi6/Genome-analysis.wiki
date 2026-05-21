# RNA-seq Mapping

RNA-seq reads from both BH and Serum conditions were mapped separately against the Canu and SPAdes assemblies using paired-end alignment.

Samples used:

| Condition | Sample ID |
|---|---|
| BH | ERR1797972 |
| BH | ERR1797973 |
| BH | ERR1797974 |
| Serum | ERR1797969 |
| Serum | ERR1797970 |
| Serum | ERR1797971 |

---

# RNA-seq Mapping Against Canu Assembly

## Mapping Statistics Summary

| Sample | Total Reads | Mapped Reads (%) | Properly Paired (%) |
|---|---|---|---|
| BH_ERR1797972 | 27,538,352 | 98.59% | 96.75% |
| BH_ERR1797973 | 27,418,670 | 98.65% | 96.82% |
| BH_ERR1797974 | 24,849,674 | 98.64% | 96.82% |
| Serum_ERR1797969 | 26,172,315 | 98.25% | 96.08% |
| Serum_ERR1797970 | 29,422,980 | 98.35% | 96.23% |
| Serum_ERR1797971 | 28,111,999 | 98.30% | 96.39% |

The RNA-seq reads mapped efficiently to the Canu assembly, with mapping rates above 98% for all samples. Properly paired reads were also consistently high, indicating good assembly quality and transcriptome representation.

Only a very small number of singleton and discordantly mapped reads were observed.

---

# RNA-seq Mapping Against SPAdes Assembly

## Mapping Statistics Summary

| Sample | Total Reads | Mapped Reads (%) | Properly Paired (%) |
|---|---|---|---|
| BH_ERR1797972 | 27,538,610 | 99.11% | 97.26% |
| BH_ERR1797973 | 27,418,898 | 99.16% | 97.31% |
| BH_ERR1797974 | 24,849,877 | 99.16% | 97.33% |
| Serum_ERR1797969 | 26,172,714 | 99.05% | 96.84% |
| Serum_ERR1797970 | 29,423,450 | 99.17% | 97.03% |
| Serum_ERR1797971 | 28,112,404 | 99.06% | 97.13% |

The SPAdes assembly showed slightly higher RNA-seq mapping rates compared to the Canu assembly. All samples achieved mapping rates above 99%, indicating very good representation of expressed genomic regions.

Proper pairing percentages were also slightly higher for SPAdes, suggesting accurate short-read reconstruction.

---

# Comparison of RNA-seq Mapping Performance

| Assembly | Average Mapping Rate | Average Properly Paired |
|---|---|---|
| Canu | ~98.46% | ~96.52% |
| SPAdes | ~99.12% | ~97.15% |

The SPAdes assembly showed slightly better RNA-seq mapping statistics overall. This is expected because SPAdes incorporates Illumina short reads during assembly, which improves local sequence accuracy and supports transcript alignment.

The Canu assembly still demonstrated excellent mapping performance and provided better long-range continuity due to the use of long PacBio reads.
---
#Grade 4
## 19. What percentage of your reads map back to your contigs? Why do you think that is?

The RNA-seq reads showed very high mapping rates against both the Canu and SPAdes assemblies.

### Canu assembly
- Mapping percentage: approximately **98.2–98.7%**
- Properly paired reads: approximately **96–97%**

### SPAdes assembly
- Mapping percentage: approximately **99.0–99.2%**
- Properly paired reads: approximately **97%**

These high mapping percentages indicate that both genome assemblies represent the genome well and contain most regions present in the RNA-seq data. The slightly higher mapping rate for the SPAdes assembly may suggest better assembly completeness or improved correction of sequencing errors.

The high proportion of properly paired reads also suggests:
- good assembly quality,
- low contamination,
- and correct organization of contigs.

---

## 20. What do you interpret from your read coverage differences across the genome?

Read coverage was not uniform across the genome.

Some genomic regions showed:
- high read coverage,
- while other regions showed low coverage.

This is expected in RNA-seq experiments because different genes are expressed at different levels. Highly expressed genes produce many RNA transcripts, resulting in high sequencing coverage, whereas lowly expressed or inactive genes generate fewer reads.

Coverage differences may also result from:
- transcriptional regulation,
- operon organization in bacteria,
- GC-content bias,
- and sequencing bias.

Regions with very high coverage likely correspond to strongly expressed genes, while regions with little or no coverage may represent genes that are inactive under the experimental conditions.

---

## 21. Do you see big differences between replicates?

No major differences were observed between biological replicates.

The mapping statistics were highly similar across all BH and Serum samples:
- Canu mapping rates remained around **98.5%**
- SPAdes mapping rates remained around **99.1%**

Properly paired percentages were also very consistent between replicates.

This indicates:
- good reproducibility between samples,
- stable sequencing quality,
- and reliable experimental conditions.

Small differences between replicates are expected and may result from:
- biological variability,
- differences in sequencing depth,
- or minor technical variation during library preparation.