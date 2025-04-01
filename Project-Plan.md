# Genomic and Transcriptomic Analysis of *Streptomyces rimosus* Hyperproducer and Wild-Type Strains
 
## Project Overview

The biosynthesis of antibiotics involves intricate metabolic pathways, which complicates the development of strains via rational metabolic engineering. Consequently, microbial strains are often subjected to mutagenesis and subsequently selected for improved productivity. *Streptomyces rimosus* synthesizes oxytetracycline through a type II polyketide synthase (PKS) pathway, utilizing nine molecules of malonyl-CoA, which is synthesized from acetyl-CoA via carboxylation. The classical mutant *S. rimosus* HP126 produces up to 65 times more oxytetracycline than its wild-type strain, *S. rimosus* ATCC 10970 (R7), making it the primary strain used in industrial-scale oxytetracycline production. This study seeks to investigate the molecular alterations induced by classical mutagenesis in *S. rimosus*.
 
##  <span style="color:green;">Project Objectives</span>

This study aims to leverage genomics and transcriptomics to compare the wild-type *S. rimosus* (ATCC 10970, R7) and hyperproducing mutant (*S. rimosus* HP126) strains in order to identify the key genetic and regulatory factors underlying enhanced oxytetracycline biosynthesis.

* Reproduce the genome assembly, annotation, and transcriptomic analysis of both the hyperproducing (*S. rimosus* HP126) and wild-type (*S. rimosus R7*) strains.
* Validate the findings by identifying genomic mutations and differential gene expression patterns associated with the increased oxytetracycline production in the hyperproducer strain.


##  <span style="color:green;">Methodology</span>
###### Genome Assembly
a. Quality control of raw reads:

    * FastQC (for assessing read quality)
    * Trimmomatic (short reads preprocessing)
    * Porechop (long reads preprocessing

b. Genome assembly using long reads:

    * Flye v2.9 (for assembling Nanopore long-read data)
    
c. Polishing the assembly to correct errors:

    * Pilon v1.22 (using Illumina short reads)
    
d. Validation of the assembly:

    * MUMmerplot


###### Genome Annotation
a. Identification of protein-coding genes and regulatory elements:

    * Prokka v1.11 (for automated genome annotation)
    * eggNOGmapper
b. Genomic Rearrangements Analysis:

    * BLASTN (to compare genomes against each other)
    * Filtering criteria: 99% sequence identity
 
###### Transcriptome Analysis
a. Alignment of RNA-Seq reads to the assembled genome:

    * Tool: BWA (for read mapping)
    * Genome: *S. rimosus* R7 (chromosome and plasmid)
    
b. Counting Reads Mapping to Gene Features:

    * Htseq
    * FeatureCounts v2.0.0

c. Differential Gene Expression (DGE) Analysis:

    * DESeq2

d. Functional Annotation of Differentially Expressed Genes (DEGs):

    * eggNOGmapper (for gene function mapping)


## Timeline & Milestones   

| Date           | Step                                | Tool(s)            | Estimated Time                                    | Status  |
|----------------|-------------------------------------|--------------------|---------------------------------------------------|---------|
| 03 April       | Quality control                     | FastQC             | RNA: 15 min (2 cores) <br> DNA: 1 min (2 cores)    | Pending |
|                | Short reads preprocessing           | Trimmomatic        | DNA: <5 min/sample <br> RNA: <15 min/sample        | Pending |
|                | Long reads preprocessing            | Porechop           | 1.5 h (2 cores)                                   | Pending |
| 07 April       | Genome assembly                     | Flye v2.9          | 2 h (2 cores)                                     | Pending |
|                | Polishing                           | Pilon v1.22        | <5 min (2 cores)                                  | Pending |
|                | Validation                          | MUMmerplot         | <1 min (2 cores)                                  | Pending |
| 10 April       | Genome annotation                   | Prokka v1.11       | <10 min (2 cores)                                 | Pending |
|                | Functional annotation               | eggNOGmapper       | 13 h (2 cores)                                    | Pending |
| 22 April       | Transcriptome analysis: Read Mapping | BWA                | Indexing: <1 min <br> DNA reads: <10 min/sample <br> RNA reads: <15 min/sample | Pending |
|                | Differential expression analysis    | Htseq, FeatureCounts, DESeq2 | ~30 min/sample (Htseq) <br> <5 min/sample (FeatureCounts) <br> 15 min (DESeq2) | Pending |
| 25 April       | Functional annotation of DEGs       | eggNOGmapper       | -                                                 | Pending |
| 28 April       | Genome comparison                   | BLAST              | <1 min (2 cores)                                  | Pending |
| 02 May         | Biological interpretation           | -                  | -                                                 | Pending |
| 09 May         | Biological interpretation           | -                  | -                                                 | Pending |
| 15 May         | Extra analysis                      | -                  | -                                                 | Pending |
| 17 May         | Extra analysis                      | -                  | -                                                 | Pending |
| 20 May         | Finalizing                          | -                  | -                                                 | Pending |

## Deliverables
* Assembled and annotated genome of *S. rimosus* R7 and HP126.
* List of key mutations and genomic rearrangements in the hyperproducer strain.
* Comprehensive differential expression analysis report.
* Functional pathway insights identifying key regulatory mechanisms for oxytetracycline production.
* Final research report summarizing findings and biological interpretations.


