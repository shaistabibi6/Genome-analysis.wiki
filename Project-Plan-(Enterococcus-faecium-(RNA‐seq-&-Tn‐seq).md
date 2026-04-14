**Project Overview**

Goals:Assemble the genome of the vancomycin-resistant clinical isolate Enterococcus faecium E745 and identify genes essential for its growth in human serum using transcriptomic (RNA-seq) and transposon mutant library (Tn-seq) profiling.

**Type of sample**: 

E. faecium E745 cultured in Brain Heart Infusion (BHI) broth and heat-inactivated human serum.

**Type of Data:**

Illumina, PacBio, and MinION reads for genome assembly.
Illumina HiSeq 100 bp paired-end reads for RNA-seq.
Illumina single-end reads for Tn-seq.

**Analyses & Software**

Read Preprocessing (QC & Trimming)

**Input**: Raw Illumina reads.

**Software**: FastQC (Quality Check) -> Trimmomatic (Trimming) -> FastQC.

**Output**: Clean, high-quality reads.

**Genome Assembly**

**Input**: PacBio, MinION, and Illumina reads.

**Software**: Celera (PacBio assembly), SPAdes (gap closing), and BWA (Illumina correction).

**Output**: Complete assembled genome (chromosome and plasmids).

**Assembly Evaluation & Annotation**

**Input**: Assembled contigs.

**Software**: QUAST/BUSCO (Evaluation) -> Prokka (Annotation).

**Output**: Annotated genome (.gff/.gbk files).

**RNA-Seq Mapping & Differential Expression**

**Input**: Clean RNA-seq reads and annotated reference genome.

**Software**: Bowtie2 / BWA (Mapping) -> Rockhopper / DESeq2 (Differential Expression).

**Output**: List of significantly up/down-regulated genes (BHI vs. Serum).

**Tn-Seq Analysis**

**Input**: Clean Tn-seq reads.

**Software**: Bowtie 2 (Mapping) -> IGV / Custom scripts (Counting) -> Cyber-T (Statistical analysis).

**Output**: List of conditionally essential genes for serum survival.

Time Frame

Week 1: Data retrieval, Quality Control, and Read Trimming.

Week 2: Hybrid Genome Assembly (PacBio/Illumina) and Assembly Evaluation.

Week 3: Structural and functional genome annotation (Prokka), Synteny comparison.

Week 4: RNA-seq mapping and Differential Expression Analysis.

Week 5: Tn-seq mapping, statistical analysis, and biological interpretation.

Week 6: Finalizing wiki documentation and presentation.


**Data Management Plan**

```bash
project_directory/
├── metadata/
│   └── sample_information.csv
├── raw_data/
│   ├── genome_reads/        # PacBio, MinION, Illumina
│   ├── rnaseq_reads/
│   └── tnseq_reads/
├── trimmed_data/
│   ├── rnaseq_trimmed/
│   └── tnseq_trimmed/
├── results/
│   ├── assembly/
│   ├── annotation/
│   ├── differential_expression/
│   └── tnseq_analysis/
└── scripts/
    └── pipeline_scripts.sh
```