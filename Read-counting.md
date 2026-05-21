# Distribution of Read Counts per Gene

Histograms of read counts per gene were generated for both assemblies in order to visualize the overall expression distribution across the RNA-seq dataset.

These plots show:
- how many genes have low expression,
- moderate expression,
- or very high expression levels.

---

# Canu Assembly Histogram
<img width="1114" height="830" alt="Screenshot 2026-05-21 at 10 03 15 PM" src="https://github.com/user-attachments/assets/7a0ebe93-05b1-40ac-980d-eeacef047b9c" />


## Interpretation

The Canu histogram showed a strongly right-skewed distribution of read counts per gene.

Most genes were concentrated at low read count values, while a smaller number of genes showed very high expression levels. This pattern is expected in RNA-seq experiments because only a subset of genes are highly transcriptionally active under specific growth conditions.

The long tail toward high read counts represents highly expressed genes that produced large numbers of RNA transcripts.

Several peaks appeared at low count values because RNA-seq data consist of discrete integer counts such as 1, 2, 3, and 4. Since the x-axis was displayed on a logarithmic scale, these low integer values became visually separated.

Overall, the Canu assembly produced a biologically realistic expression distribution.

---

# SPAdes Assembly Histogram
<img width="1124" height="833" alt="Screenshot 2026-05-21 at 10 00 00 PM" src="https://github.com/user-attachments/assets/a2839f83-c9ab-44ca-b06b-f01dcca1fecf" />

## Interpretation

The SPAdes histogram showed a very similar distribution compared with the Canu assembly.

Again, most genes showed low to moderate expression levels, while fewer genes displayed very high read counts.

The histogram also showed a long right tail representing highly expressed genes, which is typical for transcriptomic datasets.

The similarity between the Canu and SPAdes histograms indicates that both assemblies generated consistent RNA-seq quantification results and captured similar transcriptomic patterns.

Overall, both assemblies produced biologically realistic RNA-seq count distributions.

---

# 22. What is the distribution of the counts per gene? Are most genes expressed? How many counts would indicate that a gene is expressed?

The read count distributions for both assemblies were strongly right-skewed:
- most genes had low to moderate counts,
- while a smaller number of genes showed very high expression levels.

Most genes appeared to be expressed because the majority of genes had non-zero read counts.

However, genes with extremely low counts may represent:
- weak transcription,
- background noise,
- or unreliable measurements.

In RNA-seq analysis:
- genes with fewer than 5 counts are often considered very weakly expressed,
- genes with approximately 5–10 counts indicate low expression,
- while genes with counts above 10 are generally considered reliably expressed.

Genes with very low counts are commonly filtered before differential expression analysis because low-count genes can introduce statistical noise and reduce analysis reliability.