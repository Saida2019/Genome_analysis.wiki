# Genomic and Transcriptomic Analysis of *Streptomyces rimosus* Hyperproducer and Wild-Type Strains
 
## Overview

The biosynthesis of antibiotics involves intricate metabolic pathways, which complicates the development of strains via rational metabolic engineering. Consequently, microbial strains are often subjected to mutagenesis and subsequently selected for improved productivity. *Streptomyces rimosus* synthesizes oxytetracycline through a type II polyketide synthase (PKS) pathway, utilizing nine molecules of malonyl-CoA, which is synthesized from acetyl-CoA via carboxylation. The classical mutant *S. rimosus* HP126 produces up to 65 times more oxytetracycline than its wild-type strain, *S. rimosus* ATCC 10970 (R7), making it the primary strain used in industrial-scale oxytetracycline production. This study seeks to investigate the molecular alterations induced by classical mutagenesis in *S. rimosus*.
 
## Objectives

This study seeks to utilize genomics and transcriptomics to compare the wild-type S. rimosus (ATCC 10970, R7) and the hyperproducing mutant (*S. rimosus* HP126) strains, aiming to uncover the key genetic and regulatory factors responsible for enhanced oxytetracycline biosynthesis. Specifically, the study aims to:

 * Reconstruct the genome assembly, annotation, and transcriptomic analysis for both the wild-type (*S. rimosus* R7) and hyperproducing (*S. rimosus* HP126) strains.

 * Validate the results by identifying genomic mutations and differential gene expression patterns linked to increased oxytetracycline production in the hyperproducing strain.


## Methodology 
###### Genome Assembly
a. Quality Control of Raw Reads:

* FastQC (for assessing read quality)
* Trimmomatic (short reads preprocessing)
* Porechop (long reads preprocessing)

b. Genome Assembly Using Long Reads:

* Flye v2.9 (for assembling Nanopore long-read data)
    
c. Polishing the Assembly to Correct Errors:

* Pilon v1.22 (using illumina short reads)
    
d. Validation of the Assembly:

* MUMmerplot


###### Genome Annotation
a. Identification of Protein-Coding Genes and Regulatory Elements:

* Prokka v1.11 
* eggNOGmapper

b. Genomic Rearrangements Analysis:

* BLASTN (to compare genomes against each other)
* * Filtering criteria: 99% sequence identity
 
###### Transcriptome Analysis
a. Alignment of RNA-Seq Reads to the Assembled Genome:

* BWA (for read mapping)
* Genome: *S. rimosus* R7 (chromosome and plasmid)
    
b. Counting Reads Mapping to Gene Features:

* Htseq
* FeatureCounts v2.0.0

c. Differential Gene Expression (DGE) Analysis:

* DESeq2 (R code)

d. Functional Annotation of Differentially Expressed Genes (DEGs):

* eggNOGmapper (for gene function mapping)


## Timeline & Milestones   

| Date           | Step                                | Tool(s)            | Estimated Time                                    | Status  |
|----------------|-------------------------------------|--------------------|---------------------------------------------------|---------|
| 03 April       | Quality control                     | FastQC             | RNA: 15 min (2 cores) <br> DNA: 1 min (2 cores)    | Done |
|                | Short reads preprocessing           | Trimmomatic        | DNA: <5 min/sample <br> RNA: <15 min/sample        | Done |
|                | Long reads preprocessing            | Porechop           | 1.5 h (2 cores)                                   | Done |
| 07 April       | Genome assembly                     | Flye v2.9          | 2 h (2 cores)                                     | Done |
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



### Data Management

For this project, raw data management, code organization, and output tracking were structured to ensure smooth operations and reproducibility. The data management system used in this project is as follows:

###### Raw Data Organization: 
* Soft links to the original raw data folder are created in the working directory on UPPMAX. This ensures that the raw data remains stored in a central location while making it easily accessible for further processing and analysis in the working directory.

###### Code Management: 
* All scripts and code used for analysis are stored in the GA_codes folder within the Genome_analysis local repository. This folder includes not only the main analysis code but also the code_outputs subfolder, which contains .out files generated during the execution of each code. This approach ensures that both the code and the results of each run are organized and traceable.

###### Version Control: 
* The local repositories are linked to a remote repository on GitHub. Updates to the code and any changes made are actively pushed to the remote repository, allowing for version control and ensuring that every modification is tracked. 

###### Results Storage: 
* The actual outputs of all running codes are stored in the GA_results folder within the working directory on UPPMAX. This folder contains several subfolders that separate different analysis runs and results. These subfolders help to clearly organize the results of various analyses, making it easier to locate specific outputs associated with different experimental conditions or runs.


## Deliverables
* Assembled and annotated genome of *S. rimosus* R7 and HP126.
* List of key mutations and genomic rearrangements in the hyperproducer strain.
* Comprehensive differential expression analysis report.
* Functional pathway insights identifying key regulatory mechanisms for oxytetracycline production.
* Final research report summarizing findings and biological interpretations.


