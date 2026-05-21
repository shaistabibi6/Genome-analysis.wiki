# Comparison with Reference Genome

The assemblies were compared against the closest reference genome using QUAST, BUSCO, BLAST, and MUMmer comparative genomics analyses.

The closest reference genome identified for both assemblies was:

| Assembly | Closest Reference Genome | Accession |
|---|---|---|
| Canu | *Enterococcus faecium* strain E745 | CP014529.1 |
| SPAdes | *Enterococcus faecium* strain E745 | CP014529.1 |

---

# Assembly Comparison Summary

| Feature | Canu Assembly | SPAdes Assembly | Reference Genome |
|---|---|---|---|
| Organism | *Enterococcus faecium* E745 | *Enterococcus faecium* E745 | *Enterococcus faecium* strain E745 |
| Number of contigs | 9 | 11 | Complete chromosome |
| Genome size | 3.14 Mb | 3.15 Mb | ~3.0 Mb |
| GC content | 37.79% | 37.69% | ~38% |
| N50 | 2.76 Mb | 2.06 Mb | Chromosome-level |
| BUSCO completeness | 98.4% | 99.6% | Expected near-complete |

---

# Synteny Comparison Using MUMmer

MUMmerplot analysis showed strong synteny between both assemblies and the reference genome.

The Canu MUMmer plot showed:
- long continuous diagonal alignments,
- fewer fragmented alignment blocks,
- and strong structural agreement with the reference genome.

The SPAdes MUMmer plot also showed high similarity to the reference genome, but the alignments were more fragmented because the assembly contained more contigs.

The diagonal alignment patterns in both plots indicate:
- conserved genome structure,
- high sequence similarity,
- and absence of major large-scale rearrangements.

The Canu assembly showed better assembly continuity, while the SPAdes assembly showed slightly higher completeness but greater fragmentation.

---

# 13. How does your assembly compare with the reference assembly? What could have caused the differences?

The assemblies were highly similar to the public reference genome but still more fragmented than an ideal complete bacterial chromosome.

QUAST, BUSCO, and MUMmer analyses showed:
- realistic genome sizes,
- correct GC content,
- high BUSCO completeness,
- and strong synteny with the reference genome.

Several factors may explain the remaining differences:

- repetitive genomic regions,
- sequencing errors,
- uneven sequencing coverage,
- assembler-specific algorithms,
- and limitations in read length and sequencing depth.

The reference assembly was likely generated using additional polishing, optimization, and manual curation steps.

---

# 14. Do you think your assembly is better or worse than the public one?

The public reference assembly is likely better overall because it is closer to chromosome-level quality and has undergone additional refinement.

However, both generated assemblies were still high quality because they showed:

- high BUSCO completeness,
- realistic genome size,
- strong synteny with the reference genome,
- low missing BUSCO values,
- and relatively low fragmentation.

The Canu assembly showed better continuity because it produced fewer and larger contigs.

The SPAdes assembly showed slightly higher BUSCO completeness but produced a more fragmented assembly.

---

# Figures

## Figure 1. MUMmer synteny comparison between the Canu assembly and the reference genome (*Enterococcus faecium* strain E745, CP014529.1).



<img width="853" height="801" alt="Screenshot 2026-05-21 at 8 25 27 PM" src="https://github.com/user-attachments/assets/275ea595-7436-46b4-8e9a-c49c0a03e225" />


---

## Figure 2. MUMmer synteny comparison between the SPAdes assembly and the reference genome (*Enterococcus faecium* strain E745, CP014529.1).

<img width="863" height="816" alt="Screenshot 2026-05-21 at 8 26 06 PM" src="https://github.com/user-attachments/assets/907b538e-f26f-46ac-8119-e2fe2e3a35a9" />

