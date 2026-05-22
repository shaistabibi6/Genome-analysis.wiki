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
Grade 4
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

---
Grade 5

---
# 2. Assembly evaluation extra methods (BUSCO and Mummerplot/ACT)

## 1. Which BUSCO dataset did you use in your analysis and why?

The BUSCO dataset used in this analysis was:

```text
enterococcaceae_odb12
```

This dataset was selected because the assembled genome belongs to *Enterococcus faecium*, which is a member of the Enterococcaceae family. Using a lineage-specific BUSCO dataset improves the accuracy of genome completeness assessment because it contains conserved single-copy orthologs expected to occur in closely related enterococcal genomes.

---

## 2. Identify one BUSCO gene marked as “Fragmented”. Why do you think it was marked as fragmented?

One fragmented BUSCO gene identified in the Canu assembly was:

```text
1719at81852
```

The BUSCO output showed:

```text
1719at81852	Fragmented	tig00000001
```

A fragmented BUSCO means that only part of the expected conserved gene sequence was detected in the assembly instead of the full-length gene.

Possible reasons include:

- local assembly fragmentation,
- sequencing errors,
- repetitive genomic regions,
- contig boundaries interrupting the gene,
- or insufficient read coverage in that region.

This suggests minor assembly incompleteness rather than complete absence of the gene.

---

## 3. Identify one BUSCO gene marked as “Multi-copy.” How many copies are present, and what is the function of this gene?

One duplicated (multi-copy) BUSCO gene identified was:

```text
1360at81852
```

The BUSCO output showed two copies:

```text
1360at81852	Duplicated	tig00000001
1360at81852	Duplicated	tig00000002
```

Therefore, the gene was present in:

```text
2 copies
```

The BUSCO identifier `1360at81852` corresponds to a highly conserved bacterial housekeeping gene involved in essential cellular maintenance functions required for bacterial survival and genome stability. BUSCO genes are expected to occur as single-copy conserved orthologs in most bacterial genomes.

The duplicated detection may indicate:

- assembly redundancy,
- unresolved repetitive regions,
- overlapping contigs,
- or a true biological duplication event.

---

## 4. How did you filter the alignments for your synteny plot?

The genome alignments were filtered after NUCMER alignment before generating the final MUMmerplot synteny plot.

Filtering retained only high-confidence alignments and removed short or ambiguous matches that could introduce noise into the visualization. This improved the clarity of the synteny plot and allowed easier interpretation of large-scale genome similarity.

The filtering step was performed using the filtered delta alignment files generated during the MUMmer workflow.

---

## 5. What type of rearrangements can you see in your synteny plot?

The synteny plots mainly showed strong forward diagonal alignments between the assemblies and the reference genome, indicating that most genomic regions are highly conserved and maintain the same orientation.

No major inversions were observed because reverse diagonal alignment patterns were not detected.

However, small discontinuities and fragmented alignment blocks were visible, particularly in the hybrid SPAdes assembly. These likely represent:

- minor structural variations,
- assembly fragmentation,
- unresolved repetitive regions,
- or small local rearrangements.

The Canu assembly produced larger continuous alignment blocks, indicating better assembly continuity and fewer fragmented regions compared to the SPAdes assembly.

