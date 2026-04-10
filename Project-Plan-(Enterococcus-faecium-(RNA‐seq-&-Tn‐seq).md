**1. Aim of the Project **

This project investigates which genes E. faecium needs to survive in human serum. Two methods are combined: RNA-seq reveals which genes are switched on or off in serum, while Tn-seq identifies which genes are essential for growth under those conditions. Using both together gives a fuller picture than either method alone. 

**2. Research Questions **

Which genes are differentially expressed when E. faecium grows in human serum compared to rich laboratory medium (BHI)? 

Which genes are essential for survival specifically in serum, based on transposon insertion profiling? 

Which biological pathways drive pathogenicity in a host environment? 

**3. Data Description **

Three data types are used, all retrieved from the NCBI Sequence Read Archive (SRA): 

* **RNA-seq data:** captures the transcriptional response to serum conditions 
* **Tn-seq data:** maps transposon insertions to reveal gene fitness contributions 
* **Reference genome:** used for read alignment and gene annotation 

**4. Analysis Workflow **

**Step 1: Data Download **

Raw reads are downloaded from NCBI SRA using the SRA Toolkit and saved as FASTQ files. Samples are separated by condition (serum vs. BHI) and data type (RNA-seq vs. Tn-seq) from the start. File integrity is verified using checksums before moving forward. 

**Step 2: Quality Control and Preprocessing **

FastQC is run on all raw files to detect adapter contamination, low base quality, or other issues. Trimmomatic then removes adapters and low-quality reads. A second FastQC pass confirms the cleaned reads meet quality standards before alignment. 

**Step 3: Genome Preparation **

The E. faecium reference genome and its annotation file (GFF/GTF) are downloaded from NCBI. An alignment index is built using BWA or Bowtie2; both are reliable, well-validated tools for short-read bacterial genomics. 

**Step 4: Read Mapping **

Cleaned reads from both experiments are aligned to the reference genome. RNA-seq reads are mapped to measure expression, and Tn-seq reads are mapped to pinpoint insertion locations. SAMtools converts and sorts the output into indexed BAM files. Mapping rates are checked here to catch any low-quality samples early. 

**Step 5: RNA-seq Differential Expression Analysis **

featureCounts assigns RNA-seq reads to annotated genes, producing a count matrix. DESeq2 in R then normalizes these counts and tests for differential expression between serum and BHI conditions. Genes with an adjusted p-value < 0.05 and a meaningful fold change are considered significantly differentially expressed and carried forward. 

**Step 6: Tn-seq Essential Gene Analysis **

Insertion sites are extracted from the Tn-seq BAM files and counted per gene, normalized by gene length and library size. Genes showing strong depletion of insertions in serum, compared to a rich medium control, are flagged as likely essential for serum survival. Established Tn-seq statistical methods are applied to separate genuine essentials from background noise. 

**Step 7: Integration of Results **

The DEG list from RNA-seq and the essential gene list from Tn-seq are compared. Genes that appear in both (meaning they are both actively regulated and functionally required) are the highest-priority candidates for biological follow-up. 

**Step 8: Biological Interpretation **

Three functional categories receive focused attention based on prior literature: 

* **Purine biosynthesis:** these genes are linked to E. faecium virulence and may be critical when purine availability is low in serum 
* **Carbohydrate metabolism:** the bacterium must adapt to the carbon sources available in the host 
* **Stress response:** genes in this category may be activated in response to complement proteins, reactive oxygen species, or other host defenses 

**5. Input and Output Summary **

| Step | Input | Output |
|------|------|--------|
| Quality Control | Raw FASTQ reads | Clean trimmed FASTQ reads |
| Read Mapping | Cleaned reads + indexed genome | Sorted BAM files |
| RNA-seq Analysis | RNA-seq BAM files | Normalized counts + DEG list |
| Tn-seq Analysis | Tn-seq BAM files | Essential gene candidates |
| Integration | DEG list + essential genes | Prioritized candidates + pathway insights |

**6. Software and Tools **

| Tool | Purpose |
|------|--------|
| FastQC | Read quality assessment |
| Trimmomatic | Adapter trimming and quality filtering |
| BWA / Bowtie2 | Read alignment to reference genome |
| SAMtools | BAM file processing and indexing |
| featureCounts | Gene-level read counting |
| DESeq2 | Differential expression analysis (R/Bioconductor) |

**7. Time Plan and Bottlenecks **

The alignment step is the most computationally demanding, especially for large Tn-seq libraries. Tn-seq analysis also requires careful tuning of essentiality thresholds to avoid false positives. Differential expression analysis is more routine but the biological interpretation needs time. 

Three checkpoints are planned: 

* After trimming: confirm read quality and sequencing depth 
* After alignment: review mapping rates, flag low-quality samples 
* After differential expression: review the DEG list before moving to integration 

**8. Data Organization **

* `raw_data/` # Original FASTQ files from SRA
* `trimmed_data/` # Cleaned reads post-Trimmomatic
* `alignment/` # BAM files and mapping statistics
* `results/` # Count matrices, DESeq2 output, essential genes, integrated results

**9. Expected Results **

By the end of the project, the analysis should deliver: 
A curated list of genes essential for E. faecium growth in human serum 
A statistically supported set of differentially expressed genes with fold change values 
An integrated view connecting expression changes to essentiality, with pathway-level annotations pointing to the most relevant biological mechanisms 

**10. Reproducibility **

All analyses will run on UPPMAX (Uppsala Multidisciplinary Center for Advanced Computational Science). The full pipeline, scripts, parameters, and software versions will be tracked on GitHub