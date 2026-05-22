# RNA-seq Quality Control and Preprocessing

# Introduction

RNA-seq quality control and preprocessing were performed prior to downstream transcriptomic analyses in order to evaluate sequencing quality, identify potential technical biases, and improve read reliability.

Quality assessment of both raw and trimmed RNA-seq reads was carried out using FastQC and summarized using MultiQC. Trimming and preprocessing were independently reproduced using Trimmomatic and compared with the course-provided trimmed dataset.

The dataset consisted of paired-end Illumina RNA-seq reads from two experimental conditions:

- Brain Heart Infusion (BH)
- Human Serum (Serum)

Each condition contained three biological replicates, resulting in six biological samples and twelve paired-end read files.

---

# RNA-seq Dataset

| Condition | Biological Replicates |
|------------|----------------------|
| BH | 3 |
| Serum | 3 |

Total biological replicates: 6

---

# Software Used

| Software | Purpose |
|-----------|---------|
| FastQC | Quality assessment of RNA-seq reads |
| MultiQC | Aggregation and visualization of FastQC reports |
| Trimmomatic | Read trimming and preprocessing |

---

# Quality Assessment of Raw and Trimmed RNA-seq Reads

The overall RNA-seq data quality was generally high across all samples both before and after preprocessing. Most reads showed Phred quality scores above Q30 throughout the majority of the read length, indicating low sequencing error rates and reliable base calling.

The raw RNA-seq reads contained several FastQC warnings and failures, particularly for:

- Sequence duplication levels
- Adapter contamination
- Overrepresented sequences
- Per-base sequence content bias
- GC-content variation in several samples

These issues are commonly observed in RNA-seq datasets due to transcript abundance differences, PCR amplification bias, residual adapter sequences, and ribosomal RNA contamination.

High sequence duplication levels were observed across all samples. In transcriptomic datasets, duplication often reflects highly expressed transcripts rather than technical sequencing failure alone.

Adapter contamination increased toward the 3′ ends of reads in the raw dataset, which can negatively affect mapping accuracy and transcript quantification if not removed during preprocessing.

Bias in nucleotide composition was also observed at the beginning of reads, which is commonly associated with random hexamer priming during cDNA synthesis in RNA-seq experiments.

After trimming with Trimmomatic, overall sequence quality improved substantially. Adapter contamination and low-quality trailing regions were reduced, while per-base quality became more stable across read positions.

Although some FastQC warnings remained after trimming, particularly for sequence duplication and sequence composition bias, these are commonly retained in RNA-seq datasets and are frequently associated with highly abundant transcripts rather than poor sequencing quality.

Only a subset of reads was discarded during preprocessing, indicating that the original sequencing quality was already relatively high. Trimming improved the suitability of the dataset for downstream analyses such as read mapping, transcript quantification, and differential gene expression analysis.

---

# Read Preprocessing Using Trimmomatic

RNA-seq preprocessing was independently reproduced using Trimmomatic in order to remove low-quality bases and adapter contamination before downstream analyses.

The following trimming parameters were used:

```bash
SLIDINGWINDOW:4:20
MINLEN:36
```

The `SLIDINGWINDOW:4:20` parameter trims reads when the average quality score within a 4-base sliding window drops below Q20, while `MINLEN:36` removes reads shorter than 36 bp after trimming.

A Q20 threshold was selected because it corresponds to approximately 99% base-calling accuracy and provides a balance between maintaining sequencing depth and improving read reliability.

Although trimming slightly reduced the total number of reads, the improvement in read quality outweighed the small loss in sequencing depth by reducing alignment errors and improving transcript quantification accuracy.

---

# Figures

## Figure 1. MultiQC summary statistics of raw RNA-seq reads.
<img width="880" height="436" alt="Screenshot 2026-05-20 at 8 04 34 PM" src="https://github.com/user-attachments/assets/cc8d1fe4-b908-4ded-9e1a-46aa3275f994" />


---

## Figure 2. MultiQC summary statistics after trimming and preprocessing.

<img width="875" height="437" alt="Screenshot 2026-05-20 at 8 05 04 PM" src="https://github.com/user-attachments/assets/ade9587c-3f90-4840-b024-555931c99d6b" />

---

## Figure 3. Sequence count distribution and duplicate read levels before and after trimming.

<img width="870" height="447" alt="Screenshot 2026-05-20 at 8 05 57 PM" src="https://github.com/user-attachments/assets/fac044ed-9eb2-413e-9bd5-79f700e513a7" />
<img width="865" height="456" alt="Screenshot 2026-05-20 at 8 06 10 PM" src="https://github.com/user-attachments/assets/5543f121-e2ed-4b0a-908d-f8299ca5ecee" />

---

## Figure 4. Per-base sequence quality scores before and after trimming.

<img width="855" height="510" alt="Screenshot 2026-05-20 at 8 06 39 PM" src="https://github.com/user-attachments/assets/ceed4790-cba5-4e86-8792-a5d847382ddd" />


<img width="855" height="503" alt="Screenshot 2026-05-20 at 8 06 53 PM" src="https://github.com/user-attachments/assets/5f6b903c-4f1b-4d53-8bff-c77c781c15a1" />

---

## Figure 5. Per-sequence quality score distributions before and after trimming.
<img width="854" height="493" alt="Screenshot 2026-05-20 at 8 07 26 PM" src="https://github.com/user-attachments/assets/28c425a0-ef24-43ce-a964-56cad65da559" />

<img width="853" height="502" alt="Screenshot 2026-05-20 at 8 07 44 PM" src="https://github.com/user-attachments/assets/28a5b33f-fa5d-432d-bff7-90ce2fa02b76" />


---

## Figure 6. Per-base sequence content before and after trimming.
<img width="869" height="351" alt="Screenshot 2026-05-20 at 8 08 38 PM" src="https://github.com/user-attachments/assets/739c697e-f3bf-4e79-9020-d2fb5440b2a1" />

<img width="873" height="326" alt="Screenshot 2026-05-20 at 8 08 12 PM" src="https://github.com/user-attachments/assets/a5dfaa71-6d66-42ec-881d-7c79dfe2fce1" />

---

## Figure 7. GC-content distributions before and after trimming.
<img width="848" height="505" alt="Screenshot 2026-05-20 at 8 09 25 PM" src="https://github.com/user-attachments/assets/78479bb6-3ba0-4f55-a142-7fa24f566ac0" />

<img width="867" height="509" alt="Screenshot 2026-05-20 at 8 09 37 PM" src="https://github.com/user-attachments/assets/41dff33b-200e-49e8-8f4b-5846bf92a576" />


---

## Figure 8. Sequence duplication levels before and after trimming.
<img width="859" height="517" alt="Screenshot 2026-05-20 at 8 10 29 PM" src="https://github.com/user-attachments/assets/1d12234e-c63e-4623-a4ef-34870c3f0a01" />


<img width="865" height="509" alt="Screenshot 2026-05-20 at 8 10 04 PM" src="https://github.com/user-attachments/assets/731cae84-3863-480d-939f-1a36f1dbc0be" />

---

## Figure 9. Adapter contamination before and after trimming.
<img width="858" height="502" alt="Screenshot 2026-05-20 at 8 11 08 PM" src="https://github.com/user-attachments/assets/f6549f7c-fdb9-4d70-84ee-6c78898f4ec2" />
<img width="855" height="509" alt="Screenshot 2026-05-20 at 8 11 23 PM" src="https://github.com/user-attachments/assets/85df9669-560f-4613-b610-9903c45bc9d5" />


---

## Figure 10. FastQC status summaries before and after trimming.
<img width="836" height="707" alt="Screenshot 2026-05-20 at 8 12 13 PM" src="https://github.com/user-attachments/assets/af938209-8bfd-4845-bd3e-7c2d69076852" />


<img width="848" height="700" alt="Screenshot 2026-05-20 at 8 11 57 PM" src="https://github.com/user-attachments/assets/dd943aee-99da-4c11-b80a-97a3426c75b2" />

---

# Biological Replicates

The experiment included three biological replicates for both BH and Serum conditions. Biological replicates are essential for estimating biological variability and increasing statistical reliability during downstream differential expression analysis using DESeq2.

---
Grade 4
---
# Reads Quality Control

## Question 1. How is the quality of your data?

The overall quality of the RNA-seq dataset was high both before and after preprocessing. Most reads showed Phred quality scores above Q30 across the majority of the read length, indicating low sequencing error rates and reliable base calling.

The raw reads contained several FastQC warnings and failures, mainly related to:

- Sequence duplication levels
- Adapter contamination
- Overrepresented sequences
- Per-base sequence content bias
- GC-content variation in some samples

Despite these warnings, the sequencing quality itself remained generally strong. The per-base quality plots showed that most bases were located within the green high-quality region, and GC-content distributions were centered around expected values for *Enterococcus faecium*.

After trimming with Trimmomatic, the overall data quality improved substantially. Adapter contamination decreased, low-quality regions were removed, and per-base quality became more stable across the read length. The trimmed dataset was therefore considered suitable for downstream analyses such as mapping, transcript quantification, and differential gene expression analysis.

---

## Question 2. What can generate the “fails” in FastQC that you observe in your data? Can these cause any problems during subsequent analyses?

Several factors can generate FastQC warnings or failures in RNA-seq datasets.

In this dataset, the main causes were:

- Adapter contamination
- High sequence duplication levels
- Overrepresented sequences
- Nucleotide composition bias
- GC-content variation

Adapter contamination occurs when sequencing adapters remain attached to reads, especially near the 3′ ends. These adapter sequences can interfere with read alignment and reduce mapping accuracy if not removed.

High duplication levels are common in RNA-seq because highly expressed transcripts generate many identical reads. Although duplication may sometimes indicate PCR amplification bias, in transcriptomic datasets it often reflects genuine biological transcript abundance.

Per-base sequence content bias at the beginning of reads is commonly caused by random hexamer priming during cDNA synthesis. This creates uneven nucleotide distributions in early read positions.

GC-content variation and overrepresented sequences may result from highly abundant transcripts, ribosomal RNA contamination, or technical sequencing biases.

These issues can affect downstream analyses by:

- Reducing mapping accuracy
- Increasing false alignments
- Biasing transcript quantification
- Affecting differential expression analysis
- Increasing noise in statistical comparisons

However, trimming and preprocessing substantially reduced these problems in the dataset. After preprocessing, adapter contamination became minimal and read quality improved, reducing the impact of these issues on downstream analyses.

---

# Reads Preprocessing

## Question 3. How many reads have been discarded after trimming?

After trimming and preprocessing with Trimmomatic, approximately 45–50% of the original reads were removed from the dataset.

The raw RNA-seq samples initially contained approximately:

- 23–27 million reads per sample

After trimming, the remaining paired reads were approximately:

- 12–14 million reads per sample

The reduction occurred because low-quality bases, adapter-contaminated reads, and reads shorter than the minimum length threshold were removed during preprocessing.

Although a substantial number of reads were discarded, the remaining sequencing depth was still sufficient for downstream RNA-seq analyses.

---

## Question 4. How can this affect your future analyses and results?

Discarding low-quality and contaminated reads generally improves the reliability of downstream analyses.

Benefits include:

- Improved mapping accuracy
- Fewer false alignments
- More accurate transcript quantification
- Reduced technical noise
- More reliable differential expression analysis

Removing poor-quality reads also decreases the likelihood of incorrect biological interpretations caused by sequencing artifacts.

However, trimming also reduces sequencing depth because fewer reads remain available for analysis. Excessive trimming could potentially decrease sensitivity for detecting lowly expressed genes.

In this dataset, the remaining read count after trimming was still sufficiently high for reliable downstream analyses. Therefore, the benefits of improved data quality outweighed the loss of sequencing depth.

---

## Question 5. How is the quality of your data after trimming?

The quality of the RNA-seq dataset improved substantially after trimming.

After preprocessing:

- Adapter contamination was strongly reduced
- Low-quality bases near read ends were removed
- Per-base quality scores became more stable
- Sequence quality remained mostly above Q30
- GC-content distributions became more consistent
- Per-base sequence content bias was reduced

Most FastQC quality metrics showed improvement after trimming, and the majority of reads remained within the high-quality regions of the FastQC plots.

Some warnings related to sequence duplication and overrepresented sequences still remained. However, these are commonly observed in RNA-seq datasets because highly expressed transcripts naturally generate duplicated reads.

Overall, the trimmed dataset showed high sequencing quality and was considered suitable for downstream analyses including read mapping, transcript quantification, and differential expression analysis.

---

## Question 6. What quality threshold did you choose for the leading/trailing/slidingwindow parameters, and why?

Trimmomatic preprocessing was performed using the following parameters:

```bash
SLIDINGWINDOW:4:20
MINLEN:36
```

The `SLIDINGWINDOW:4:20` parameter scans reads using a 4-base sliding window and trims the read when the average Phred quality score falls below Q20.

A Q20 threshold was selected because it corresponds to approximately 99% base-calling accuracy, which provides a good balance between maintaining sequencing depth and removing unreliable bases.

The `MINLEN:36` parameter removes reads shorter than 36 bp after trimming. Very short reads are more likely to map ambiguously to the genome and can reduce mapping accuracy.

These thresholds were chosen to:

- Remove low-quality regions
- Reduce adapter contamination effects
- Improve mapping reliability
- Maintain sufficient sequencing depth for downstream analyses

The selected parameters successfully improved overall read quality while retaining enough high-quality reads for reliable transcriptomic analysis.