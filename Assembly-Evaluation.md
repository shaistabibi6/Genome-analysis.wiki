# Comparison with Reference Genome

The assembled genomes were highly similar to the reference genome in terms of genome size, GC content, and BUSCO completeness.

The Canu assembly produced:

- 9 contigs
- total length of 3.14 Mb
- N50 of 2.76 Mb
- GC content of 37.79%
- BUSCO completeness of 98.4%

The SPAdes assembly produced:

- 11 contigs
- total length of 3.15 Mb
- N50 of 2.06 Mb
- GC content of 37.69%
- BUSCO completeness of 99.6%

Both assemblies showed high completeness and low missing BUSCO values, indicating that most conserved bacterial genes were successfully assembled.

---
Grade 4:
---
# 13. How does your assembly compare with the reference assembly? What could have caused the differences?

The assemblies were similar to the public reference genome but still more fragmented than an ideal complete bacterial chromosome.

Several factors may explain these differences:

- repetitive genomic regions,
- sequencing errors,
- uneven sequencing coverage,
- assembler-specific algorithms,
- and limitations in read length and coverage.

The reference assembly was likely generated using more optimized sequencing depth, polishing steps, and manual curation.

---

# 14. Do you think your assembly is better or worse than the public one?

The public reference assembly is likely better overall because it is more complete and closer to chromosome-level quality.

However, the generated assemblies were still high quality because they showed:

- high BUSCO completeness,
- realistic genome size,
- low missing BUSCO values,
- and relatively low fragmentation.

The Canu assembly showed better continuity because it produced fewer and larger contigs.

The SPAdes assembly showed slightly higher BUSCO completeness but produced a more fragmented assembly.