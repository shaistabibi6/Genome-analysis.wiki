# Project plan

## Aim
To assemble and analyse the genome of *Enterococcus faecium* E745 and identify genes associated with growth in human serum using genomic and transcriptomic analyses. The project aims to integrate genome assembly, annotation, RNA-seq analysis, and comparative approaches to understand key metabolic pathways, gene expression changes, and factors contributing to bacterial adaptation and survival.

---

## Read preprocessing & QC
- Illumina reads quality control (FastQC) (~20–40 min)
- input: input illumina data, transcriptomica data
- Read trimming (Trimmomatic) (~30–90 min)
- Post-trimming quality check (FastQC) (~20–40 min)
- Long-read quality assessment (Nanopore/PacBio using NanoPlot/NanoFilt) (~30–60 min)

---

## Genome assembly
- Genome assembly with PacBio reads (Canu) (~6–24 hours)
- Hybrid genome assembly with Nanopore + Illumina (SPAdes, extra analysis) (~4–12 hours)

---

## Genome evaluation & annotating
- Assembly evaluation (QUAST) (~20–40 min)
- Assembly completeness assessment (BUSCO) (~30–90 min)
- Genome annotation (Prokka) (~20–60 min)
- Functional annotation refinement (EggNOG / KEGG) (~1–3 hours)
- Synteny comparison with related genome (MUMmer) (~30–60 min)

---

## RNA mapping
- RNA-seq quality control & trimming (FastQC → Trimmomatic → FastQC) (~1–3 hours)
- RNA-seq alignment against assembled genome (BWA) (~1–4 hours)
- Mapping statistics and coverage analysis (~30–60 min)

---

## Interpretation
- Read counting (HTSeq) (~30–90 min)
- Differential expression analysis (DESeq2) 
- Biological interpretation of results 
- Antibiotic resistance analysis (ResFinder, extra analysis) 

---

## Finalization
- Finalize wiki 
- Prepare presentation 


## 📂 Project Structure

```
project_e_faecium/
│
├── metadata/
│   └── sample_info.csv
│
├── raw_data/
│   ├── genome_reads/
│   │   ├── illumina/
│   │   ├── pacbio/
│   │   └── nanopore/
│   │
│   ├── rnaseq_reads/
│   │
│   └── tnseq_reads/          # optional
│
├── qc/
│   ├── illumina_before/
│   ├── illumina_after/
│   └── long_reads/
│
├── trimmed_data/
│   ├── genome/
│   └── rnaseq/
│
├── assembly/
│   ├── canu_assembly/
│   ├── hybrid_spades/
│   └── final_assembly/
│
├── assembly_evaluation/
│   ├── quast/
│   └── busco/
│
├── annotation/
│   └── prokka/
│
├── synteny/
│   └── mummer/
│
├── mapping/
│   ├── genome_mapping/
│   └── rnaseq_mapping/
│
├── expression_analysis/
│   ├── counts/
│   └── deseq2/
│
├── resistance_analysis/
│   └── resfinder/
│
├── scripts/
│   ├── qc.sh
│   ├── trimming.sh
│   ├── assembly.sh
│   ├── annotation.sh
│   ├── rnaseq.sh
│   └── extra_analysis.sh
│
└── results/
    ├── figures/
    └── tables/
```
## Time Plan (3 Weeks – Parallel Workflow)

### Week 1 – QC, Preprocessing & Start Assembly
- Organize project structure and link data (~1–2 hrs)  
- Illumina QC + trimming (FastQC → Trimmomatic → FastQC) (~2–4 hrs)  
- Submit PacBio genome assembly (Canu) (~30 min setup, runs 6–24 hrs)  

**Parallel:**
- RNA-seq QC and trimming (~2–4 hrs)  

---

### Week 2 – Assembly Evaluation, Annotation & RNA-seq
- Validate assembly output (~30 min)  
- Assembly evaluation (QUAST, BUSCO) (~1–3 hrs)  
- Genome annotation (Prokka) (~1 hr)  

**Parallel:**
- RNA-seq mapping (BWA) (~1–4 hrs)  
- Mapping statistics and coverage (~1 hr)  
- Read counting (HTSeq) (~1 hr)  

---

### Week 3 – Expression Analysis & Extra Analyses
- Differential expression analysis (DESeq2) (~1–2 hrs)  
- Biological interpretation (~2–4 hrs)  
- Synteny analysis (MUMmer) (~1 hr)  

**Extra analyses:**
- Hybrid genome assembly (SPAdes) (~4–12 hrs)  
- Antibiotic resistance analysis (ResFinder) (~30 min)  

---

### Finalization (End of Week 3)
- Integrate all results (~2–4 hrs)  
- Prepare figures and tables (~3–5 hrs)  
- Finalize GitHub wiki (~3–5 hrs)  
- Prepare presentation (~4–6 hrs, may vary)  