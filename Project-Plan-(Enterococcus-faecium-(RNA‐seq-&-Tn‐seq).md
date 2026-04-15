# Project plan

## Aim
To assemble and analyse the genome of *Enterococcus faecium* E745 and identify genes associated with growth in human serum using genomic and transcriptomic analyses. The project aims to integrate genome assembly, annotation, RNA-seq analysis, and comparative approaches to understand key metabolic pathways, gene expression changes, and factors contributing to bacterial adaptation and survival.

---

## Read preprocessing & QC
- Illumina reads quality control (FastQC) (~20–40 min)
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