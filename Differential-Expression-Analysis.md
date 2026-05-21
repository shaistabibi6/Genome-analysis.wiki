# Expression Analysis

Differential expression analysis was performed using DESeq2 to compare gene expression between BH and Serum conditions. The analysis was carried out separately for the Canu and SPAdes assemblies using the HTSeq-count read count tables generated from mapped RNA-seq reads.

The purpose of this analysis was to identify genes whose expression changed significantly between growth in BH medium and growth in human serum.

RNA-seq samples used:

| Condition | Replicates |
|---|---|
| BH | ERR1797972, ERR1797973, ERR1797974 |
| Serum | ERR1797969, ERR1797970, ERR1797971 |

---

# PCA Analysis

Principal Component Analysis (PCA) was performed on normalized count data to visualize how samples and biological replicates clustered together.

PCA reduces high-dimensional gene expression data into principal components representing the largest sources of variation in the dataset.

---

## Canu PCA Plot

<img width="1051" height="286" alt="Screenshot 2026-05-21 at 10 23 28 PM" src="https://github.com/user-attachments/assets/c4179cf3-1b17-490a-aad1-97bc3c1bf388" />


```text
pca_canu.pdf
```

### Interpretation

The PCA plot for the Canu assembly showed a clear separation between BH and Serum samples.

Observations:
- BH replicates clustered closely together.
- Serum replicates also clustered closely together.
- Separation occurred mainly along PC1.
- PC1 explained approximately 97% of the total variance.

This indicates that:
- the biological replicates were highly consistent,
- the sequencing experiment had low technical variation,
- and the growth condition was the major factor influencing gene expression.

The strong separation between BH and Serum samples demonstrates that Enterococcus faecium responds differently to the serum environment compared to BH medium.

---

## SPAdes PCA Plot

<img width="1117" height="252" alt="Screenshot 2026-05-21 at 10 24 01 PM" src="https://github.com/user-attachments/assets/9a05f4c1-3d3b-4a55-badb-e992d464a832" />

```text
pca_spades.pdf
```

### Interpretation

The PCA plot generated from the SPAdes assembly showed a clustering pattern very similar to the Canu assembly.

Observations:
- BH samples formed one cluster,
- Serum samples formed a separate cluster,
- replicates grouped tightly together,
- and PC1 explained approximately 97% of the variance.

This suggests that:
- the expression patterns were reproducible,
- biological replicates behaved consistently,
- and both assemblies produced highly similar overall transcriptomic patterns.

The similarity between Canu and SPAdes PCA results indicates that the overall biological conclusions were stable regardless of assembly strategy.

---

# MA Plot Analysis

MA plots were generated to visualize differential gene expression between BH and Serum conditions.

In an MA plot:
- the x-axis represents average normalized gene expression,
- the y-axis represents log2 fold change,
- genes near 0 show little expression difference,
- genes above 0 are upregulated,
- genes below 0 are downregulated,
- and significantly differentially expressed genes are highlighted in blue.

---

## Canu MA Plot
<img width="1031" height="837" alt="Screenshot 2026-05-21 at 10 25 03 PM" src="https://github.com/user-attachments/assets/67e6d057-72ae-4726-af5c-2f224a9cac32" />

```text
ma_canu.pdf
```

### Interpretation

The MA plot from the Canu assembly showed that most genes clustered around log2 fold change 0, meaning many genes had similar expression levels between BH and Serum.

However, a large number of genes showed strong positive or negative fold changes and were identified as significantly differentially expressed.

Observations:
- blue points represent statistically significant genes,
- genes above 0 were upregulated in Serum,
- genes below 0 were downregulated in Serum,
- and genes with higher average expression showed more stable fold-change estimates.

These results indicate substantial transcriptional adaptation of Enterococcus faecium during growth in human serum.

The published paper also reported strong differential expression of genes involved in:
- purine biosynthesis,
- carbohydrate metabolism,
- phosphotransferase systems (PTS),
- and prophage-associated regions.

Our analysis similarly detected extensive expression differences between BH and Serum conditions.

---

## SPAdes MA Plot
<img width="1027" height="839" alt="Screenshot 2026-05-21 at 10 25 30 PM" src="https://github.com/user-attachments/assets/bcf8726b-5694-4211-aee0-35963f18da1e" />

```text
ma_spades.pdf
```

### Interpretation

The SPAdes MA plot showed a pattern highly similar to the Canu MA plot.

Observations:
- many genes remained centered near log2 fold change 0,
- numerous significant genes were detected,
- both upregulated and downregulated genes were observed,
- and expression changes followed a similar distribution as seen in the Canu assembly.

This suggests that both assemblies captured similar biological expression patterns despite differences in genome assembly strategy.

The similarity between the Canu and SPAdes MA plots increases confidence that the detected differential expression patterns are biologically meaningful rather than assembly-specific artifacts.

---

# Top Differentially Expressed Genes

Top differentially expressed genes were extracted from the DESeq2 results based on:
- adjusted p-value,
- and log2 fold change.

Files generated:

## Canu

- `top20_deg_canu.csv`
- `top20_gene_ids.txt`
- `top20_interpreted_genes.txt`

## SPAdes

- `top20_deg_spades.csv`
- `top20_gene_ids_spades.txt`
- `top20_interpreted_spades.txt`

These files contain genes showing the strongest differential expression between BH and Serum conditions.

---
Grade 4
---
# 23. If your expression results differ from those in the published article, why could it be?

Differences between our results and the published article are expected because the analysis workflow was not completely identical.

Possible reasons include:
- using newly generated Canu and SPAdes assemblies instead of the exact published reference genome,
- differences in annotation quality,
- fragmented contigs in draft assemblies,
- differences in mapping efficiency,
- differences in HTSeq-count parameters,
- different DESeq2 filtering thresholds,
- different adjusted p-value cutoffs,
- software version differences,
- and differences in normalization procedures.

The published study used a complete genome assembly with chromosome and plasmids, whereas our assemblies and annotations may differ slightly.

These factors can influence:
- which genes are detected,
- read assignment accuracy,
- and final differential expression results.

---

# 24. How do the different samples and replicates cluster together?

The PCA plots showed that samples clustered primarily according to growth condition.

Observations:
- BH replicates clustered together,
- Serum replicates clustered together,
- and the two conditions separated strongly along PC1.

This demonstrates:
- high consistency between biological replicates,
- low technical variability,
- and strong biological differences between BH and Serum growth conditions.

The clustering pattern supports the reliability of the RNA-seq experiment and indicates that serum exposure substantially altered gene expression in Enterococcus faecium.

---

# 25. How did you sort your differential expression results? Why?

Differential expression results were sorted using:
- adjusted p-value (padj),
- and log2 fold change.

Adjusted p-values were used because thousands of genes were tested simultaneously, requiring correction for multiple hypothesis testing.

Log2 fold change was used to measure:
- the magnitude,
- and direction of expression change.

Genes with:
- low adjusted p-values,
- and high absolute log2 fold changes

were considered the most biologically significant.

This approach identifies genes that are both:
- statistically reliable,
- and strongly differentially expressed.

---

# 26. Do you need a normalization step? What would you normalize against? Does DESeq2 do it?

Yes, normalization is essential in RNA-seq analysis.

Raw read counts cannot be directly compared because samples may differ in:
- sequencing depth,
- library size,
- and total read counts.

DESeq2 automatically performs normalization using size factors.

Normalization adjusts counts relative to:
- the overall count distribution,
- and sequencing depth of each sample.

This allows fair comparison of gene expression levels between BH and Serum samples.

Without normalization, genes could appear artificially overexpressed simply due to higher sequencing depth.

---

# 27. What would you do to increase the statistical power of your expression analysis?

Several approaches could improve statistical power:

- increasing the number of biological replicates,
- increasing sequencing depth,
- improving RNA quality,
- reducing technical variation,
- removing low-count genes before analysis,
- improving genome assembly quality,
- improving annotation quality,
- and maintaining consistent processing pipelines across samples.

The most important improvement would be increasing the number of biological replicates because this improves estimation of biological variability and increases confidence in differential expression results.

Better assemblies and annotations could also improve read mapping and gene assignment accuracy.