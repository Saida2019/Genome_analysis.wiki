***
# GENOME ANALYSIS
## Quality Control – FastQC
***

FastQC was used for quality checking of Illumina reads. While most of the quality statistics were good, the quality scores of the bases, especially in the reverse strand, were very low towards the end of the reads. Therefore, Trimmomatic was used for quality filtering and adapter trimming. The basic FastQC summary of raw reads before and after trimming is shown in Tables 1 and 2 below. Trimming improved the overall read quality compared to the raw data. However, I would recommend using a stricter approach—such as adding SLIDINGWINDOW:4:20—to remove low-quality regions within reads. This is because LEADING and TRAILING only trim bases from the extreme ends, and stretches of low-quality bases (below Q15) still remain just inside the read ends.
The quality of Nanopore reads was suboptimal, particularly toward the ends of the sequences, where per-base quality scores were low. However, we did not perform any quality filtering on these reads, as Illumina data was subsequently used to polish the assembly.

Table 1. Basic statistics summary of raw reads
| Sample ID        | Filename                         | Total Sequences | Sequence Length   | %GC |
|------------------|----------------------------------|-----------------|-------------------|-----|
| HP126 Illumina   | SRR24413065_1.fastq.gz           | 1,183,170       | 100–300 bp        | 71% |
|                  | SRR24413065_2.fastq.gz           | 1,183,170       | 100–300 bp        | 72% |
| R7 Illumina      | SRR24413071_1.fastq.gz           | 1,433,028       | 100–300 bp        | 71% |
|                  | SRR24413071_2.fastq.gz           | 1,433,028       | 100–300 bp        | 72% |
| HP126 Nanopore   | SRR24413066.fastq.gz             | 235,425         | 1,000–68,059 bp   | 70% |
| R7 Nanopore      | SRR24413072.fastq.gz             | 318,490         | 1,000–72,764 bp   | 70% |

Table 2. Trimmed read statistics summary
| Sample ID        | Filename                                      | Total Sequences | Sequence Length   | %GC |
|------------------|-----------------------------------------------|-----------------|-------------------|-----|
| HP126 Illumina   | SRR24413065_1_trimmed.fastq.gz                | 1,141,306       | 100–300 bp        | 71% |
|                  | SRR24413065_1_unpaired.trimmed.fastq.gz       | 40,971          | 102–300 bp        | 73% |
|                  | SRR24413065_2_trimmed.fastq.gz                | 1,141,306       | 100–300 bp        | 72% |
|                  | SRR24413065_2_unpaired.trimmed.fastq.gz       | 37              | 176–300 bp        | 46% |
| R7 Illumina      | SRR24413071_1_trimmed.fastq.gz                | 1,374,052       | 100–300 bp        | 71% |
|                  | SRR24413071_1_unpaired.trimmed.fastq.gz       | 56,315          | 100–300 bp        | 73% |
|                  | SRR24413071_2_trimmed.fastq.gz                | 1,374,052       | 100–300 bp        | 72% |
|                  | SRR24413071_2_unpaired.trimmed.fastq.gz       | 166             | 127–300 bp        | 48% |


***
## Genome Assembly – Flye
***

For genome assembly using long Nanopore reads, Flye was used for both strains.

The genome assembly of the HP126 strain resulted in a total length of 8,766,745 bp, comprising 4 contigs. The N50 and largest fragment sizes were both 6,991,808 bp, indicating a highly contiguous assembly. The mean coverage across the assembly was approximately 180x. The details are shown in the Table 3.

Table 3. Assembly summary – HP-126 strain (Nanopore, Flye)
| seq_name  | length | cov. | circ. | repeat | mult. | alt_group | graph_path |
|-----------|--------|------|-------|--------|-------|-----------|------------|
| contig_1  | 6991808| 168  | N     | N      | 1     | *         | *,3,1      |
| contig_4  | 1053786| 167  | N     | N      | 1     | *         | *,3,4      |
| contig_3  | 550785 | 340  | N     | Y      | 2     | *         | *,3        |
| contig_2  | 170366 | 244  | N     | N      | 1     | *         | 2,*        |

The genome assembly of the R7 strain produced a total length of 9,647,673 bp across 2 contigs. The assembly is highly contiguous, with an N50 and largest fragment size of 9,355,271 bp. The mean coverage was approximately 231x. The details are shown in the Table 2.

Table 4. Assembly summary – R7 strain (Nanopore, Flye)
| seq_name  | length  | cov. | circ. | repeat | mult. | alt_group | graph_path |
|-----------|---------|------|-------|--------|-------|-----------|------------|
| contig_2  | 9355271 | 227  | N     | N      | 1     | *         | ,1,2,-1,   |
| contig_3  | 292402  | 377  | N     | N      | 2     | *         | ,3,        |


***
## Pilon Polishing for HP126 and R7 genome assembly
***

After assembling the genomes of the HP126 and R7 strains using Illumina short-read data, Pilon tool was applied to correct sequencing errors and improve overall assembly accuracy. The results for both strains are summarized below:

HP126 Strain
* Polishing: 5,079 total corrections, including 4,884 SNPs and 195 complex variants.
* Assembly: No change in contig count, indicating Pilon focused on base-level corrections.
* VCF Summary: Detected 8,766,745 SNPs and 5,058 complex variants (insertions, deletions, and substitutions) relative to the reference.

R7 Strain
* Polishing: 6,013 total corrections, comprising 5,763 SNPs and 250 complex variants.
* Assembly: Contig number remained unchanged, suggesting high structural integrity.
* VCF Summary: Identified 9,647,673 SNPs and 5,976 complex changes.

Pilon polishing effectively improved the base-level accuracy of both assemblies without altering the overall contig structure, confirming its precision-refinement role. The variant calls in the VCF files exceeded the number of actual corrections, indicating that while many variants were identified, only a subset met Pilon's correction criteria. 


***
## QUAST Evaluation of HP126 and R7 Genome Assemblies
***

To assess the quality of genome assemblies post-polishing, QUAST was used to evaluate the HP126 and R7 strains assembled from Illumina short-read data and refined with Pilon. The results for both strains are summarized below:
* HP126: The polished genome comprises 4 contigs (8.77 Mb total), with high contiguity (N50 = 6.99 Mb), 90.95% reference coverage, and minimal redundancy (duplication ratio = 1.003). Error rates were low (1.97 mismatches, 4.34 indels per 100 kbp), indicating strong base-level accuracy.
* R7: The assembly contains 2 contigs (9.65 Mb total), with exceptional contiguity (N50 = 9.36 Mb), 99.93% reference coverage, and no redundancy (duplication ratio = 1.000). Base-level error rates were very low (0.20 mismatches, 1.78 indels per 100 kbp), reflecting high assembly fidelity.


***
## BUSCO Evaluation of HP126 and R7 Genome Assemblies 
***

To evaluate the quality and completeness of genome assemblies for the Streptomyces strains HP126 and R7, BUSCO (Benchmarking Universal Single-Copy Orthologs) analyses were performed using the prok_genome_prod mode with Prodigal as the gene predictor. These results provide a benchmark for gene content completeness and structural continuity, which are critical for downstream functional and comparative genomics. The results are summarized below:

_**HP126 Assembly**_
* Genome Size: 8.77 Mb (8772034) | Contigs: 4 | N50: 6 Mb
* Gaps: 0.000%
* BUSCO Completeness: 99.2% (124 BUSCO groups)
* Single-copy: 96.0%
* Duplicated: 3.2%
* Fragmented: 0.8%
* Missing: 0.0%

_**R7 Assembly**_
* Genome Size: 9.65 Mb (9653977) | Contigs: 2 | N50: 9 Mb
* Gaps: 0.000%
* BUSCO Completeness: 99.2% (124 BUSCO groups)
* Single-copy: 95.2%
* Duplicated: 4.0%
* Fragmented: 0.8%
* Missing: 0.0%

Both genome assemblies exhibit high completeness and contiguity, with all BUSCO genes accounted for and no assembly gaps. The majority of genes are single-copy, and the few duplications observed are within expected biological variation. These polished assemblies are well-suited as references for genome annotation and comparative genomic studies.


***
## PROKKA and eggNOG-mapper Annotations
***

### Prokka Genome Annotation Summary – _Streptomyces rimosus_ (HP126 strain)

The structural annotation was performed on a polished genome consisting of 4 contigs, totaling 8,772,034 base pairs. The genome annotation of the polished assembly using Prokka identified a total of 7,758 genes, including 7,646 CDSs, 21 rRNAs, 90 tRNAs, and 1 tmRNA. 

### EggNOG-mapper annotation Summary – _Streptomyces rimosus_ (HP126 strain)

The functional categories assigned to the S. rimosus HP126 genome were analyzed using eggNOG-mapper annotations. Below is a summary of the top categories based on the number of associated genes (Table 5):

Table 5. Summary of the top 8 COG categories, including description and gene counts
| COG Category | Description                                | Gene Count |
|--------------|--------------------------------------------|------------|
| S            | Function unknown or poorly characterized   | 1,129      |
| K            | Replication, recombination, and repair    | 812        |
| E            | Amino acid transport and metabolism       | 489        |
| C            | Energy production and conversion           | 349        |
| T            | Transcription                              | 346        |
| G            | Carbohydrate transport and metabolism     | 331        |
| L            | General functional prediction only         | 273        |
| Q            | Secondary metabolite biosynthesis          | 269        |

_Antibiotic-Related Gene Annotations – _S. rimosus_ (HP126 strain)_

A total of 22 genes were identified with annotations referencing "antibiotic" (Table 6). Most of these fall into the "S" (Function unknown) category, suggesting potentially novel or poorly characterized antibiotic-related proteins in S. rimosus. Additional categories include transcriptional regulation ("K") and defense mechanisms ("V"), consistent with known antibiotic biosynthetic and resistance pathways.

Table 6. Antibiotic-related gene annotations in Streptomyces rimosus (HP126 strain) based on COG categories.
| COG Category | Description                           | Gene Count |
|--------------|---------------------------------------|------------|
| S            | Function unknown or poorly characterized | 13         |
| K            | Transcription                         | 5          |
| V            | Defense mechanisms                    | 2          |
| KT           | Transcription + Signal transduction mechanisms | 1     |

_Ortholog Mapping Summary_

Orthologous gene mapping through eggNOG-mapper identifies conserved genes by aligning predicted proteins with known orthologs from various species. This method provides insights into evolutionary gene relationships. The summarized results are presented below:
* Total orthologous matches: 20,085
* Unique seed orthologs matched: 7,373
* GO annotations: 548 unique GO terms were assigned, representing the diverse functional roles of genes in the HP126 genome.


### Prokka Genome Annotation Summary – _Streptomyces rimosus_ (R7 strain)

The structural annotation was also performed on a draft genome of the R7 strain consisting of 2 contigs, totaling 9,653,977 base pairs. Using Prokka, 8,532 genes were identified, including 8,416 coding sequences (CDS), 21 rRNA genes, 94 tRNA genes, and 1 tmRNA.

### EggNOG-mapper Annotation Summary – _Streptomyces rimosus_ (R7 strain)

The eggNOG-mapper functional annotation for the R7 genome revealed the following top COG categories:

Table 7. Summary of the top COG categories, including description and gene counts
| COG Category | Description                                    | Gene Count |
|--------------|------------------------------------------------|------------|
| S            | Function unknown or poorly characterized        | 1,228      |
| K            | Replication, recombination, and repair         | 893        |
| E            | Amino acid transport and metabolism            | 525        |
| T            | Transcription                                  | 376        |
| C            | Energy production and conversion               | 375        |
| G            | Carbohydrate transport and metabolism          | 354        |
| L            | General functional prediction only             | 334        |
| Q            | Secondary metabolite biosynthesis              | 317        |
| M            | Cell wall/membrane/envelope biogenesis         | 288        |

_Antibiotic-Related Gene Annotations – S. rimosus (R7 strain)_

A total of 27 genes were identified with antibiotic-related annotations (Table 8). Most fall under "Function unknown" (S), suggesting potential involvement in antibiotic biosynthesis or resistance. Key categories include transcription (K) and defense mechanisms (V).

Table 8. Antibiotic-related gene annotations in Streptomyces rimosus (R7 strain) based on COG categories.
| COG Category | Description                                    | Gene Count |
|--------------|------------------------------------------------|------------|
| S            | Function unknown or poorly characterized        | 13         |
| K            | Transcription                                  | 6          |
| V            | Defense mechanisms                             | 4          |
| KT           | Transcription + Signal transduction mechanisms | 1          |
| P            | Inorganic ion transport and metabolism         | 1          |

_Ortholog Mapping Summary_

Orthologous gene mapping identified 8,086 unique seed orthologs, with 21,538 total database matches. 558 unique Gene Ontology (GO) terms were assigned to the R7 genome, enriching functional annotation coverage and providing context for the majority of predicted coding sequences.


***
## BLAST Comparison
***
Draft
To investigate genomic differences between the HP126 mutant strain and the R7 wild-type strain of Streptomyces rimosus, a nucleotide-level homology search was conducted using BLAST. The HP126 genome was used as the query against the R7 genome as the reference. The resulting alignments were filtered to retain only high-confidence hits (≥95% identity and ≥500 bp in length), and the results were visualized with Artemis Comparison Tool (ACT) to assess sequence similarity and divergence.
ACT tool displays alignments between genomes, color-coded by identity: high-identity regions (green/blue) suggest conserved sequences, while low-identity areas (yellow/red) may indicate structural variations like insertions or deletions. Gaps between alignment blocks show where sequences differ or are missing, highlighting genetic differences such as mutations, inversions, or translocations between genomes.

<img width="389" alt="image" src="https://github.com/user-attachments/assets/3f99ea30-1427-4fc1-ba32-41ad9accec84" />

<img width="466" alt="image" src="https://github.com/user-attachments/assets/c88d3953-0655-474f-a47e-218c6d754586" />


***
### Interpretation
***
Draft
_The results of this genomic analysis indicate that both the HP126 and R7 strains of Streptomyces rimosus exhibit high-quality assemblies suitable for further genomic exploration. The genome assemblies are highly contiguous, with high coverage and low error rates, supported by both Illumina short reads and Nanopore long reads. The use of Pilon for polishing significantly enhanced the accuracy of the assemblies at the base level, without altering the overall genomic structure._
_BUSCO analysis confirmed the completeness of the genomes, with nearly all single-copy orthologs present, suggesting that the assembled genomes are comprehensive and well-suited for downstream functional studies. _
_The functional annotation results, particularly the high proportion of genes with unknown functions, open avenues for exploring new biochemical pathways, especially those related to secondary metabolites, which are critical for antibiotic production. The COG categories also reflect strong gene activity in areas related to replication, repair, energy production, and transcription, reinforcing the essential biological processes underpinning the genome’s functionality._


***
# Transcriptome analysis
***
## RNA-Seq Read Assignment Summary – HP126 and R7 Strains

BWA algorithm was used for RNA read mapping. Illimina RNA-seq reads from three samples of the HP126 strain and three samples of the R7 strain were mapped separately to the assembled R7 genome. The SAM files generated by BWA were converted to BAM format and then used as input for the featureCounts tool.
To evaluate RNA-Seq data quality and annotation compatibility, read assignment statistics were generated using featureCounts. The analysis reports the number of reads successfully assigned to genomic features and categorizes unassigned reads to help identify potential sources of data loss.

## FeatureCounts Summary – HP126 Samples

A high proportion of reads were successfully assigned to genomic features, indicating accurate alignment and compatible annotation (Table 9).

Table 9. FeatureCounts summary statistics for HP126
| Sample ID    | Assigned Reads | Unmapped (%) | No Features (%) | Ambiguous (%) |
|--------------|----------------|--------------|-----------------|---------------|
| SRR24516459  | 20.83M         | 2.0%         | 4.2%            | 0.45%         |
| SRR24516460  | 19.96M         | 4.1%         | 3.9%            | 0.49%         |
| SRR24516461  | 18.16M         | 4.3%         | 4.1%            | 0.58%         |

Assigned read percentages ranged from 90–93%, which is excellent for transcriptomic data. Unassigned reads were primarily attributed to:
* No matching annotation (NoFeatures)
* Ambiguity due to overlapping features
* Unmapped reads

##FeatureCounts Summary – R7 Samples

Similarly, R7 strain samples showed high assignment rates, supporting the robustness of genome annotation and mapping quality (Table 10).

Table 10. FeatureCounts summary statistics for R7
| Sample ID    | Assigned Reads | Unmapped (%) | No Features (%) | Ambiguous (%) |
|--------------|----------------|--------------|-----------------|---------------|
| SRR24516462  | 18.49M         | 2.9%         | 4.0%            | 0.65%         |
| SRR24516463  | 18.55M         | 2.9%         | 3.8%            | 0.64%         |
| SRR24516464  | 19.57M         | 4.2%         | 3.7%            | 0.61%         |

These results reflect experimental consistency and effective transcriptome-genome correspondence across both HP126 and R7 strains.

## DESeq2 analysis results

The following analysis compares gene expression between two strain, HP126 and R7, using DESeq2 to identify differentially expressed genes. 

### The Principal Component Analysis (PCA) 
 
PCA  reduces the high-dimensional RNA-seq data into principal components that capture the largest sources of variance between samples.
The PCA for the Streptomyces rimosus mutant strain HP126 and the wild-type strain R7 reveals distinct differences in gene expression (Figure 1).
<img width="371" alt="image" src="https://github.com/user-attachments/assets/76e31b69-2658-4737-8c19-e63db50ceea3" />

Figure 1. PCA Analysis in Streptomyces rimosus HP126 and R7

PC1 (98% variance) captures nearly all the variation in gene expression between HP126 and R7. It clearly separates HP126 from R7, meaning the two strains have very different gene expression profiles overall. This suggests that a small group of genes, likely those with significant expression changes, drives the separation.  
PC2 (1% variance) accounts for a small amount of variation, possibly due to minor technical or biological differences within each group. This almost lack of variation implies that the data is clean, and there are no underlying factors like batch effects, subpopulations, or time-dependent changes influencing gene expression.
The results indicate that HP126 may have undergone a major genetic perturbation, such as a mutation, deletion, or overexpression, that alters its transcriptional program significantly compared to the wild-type R7 strain. The substantial shift observed along PC1 in HP126 suggests that it could be linked to the activation or repression of specific biological processes, such as antibiotic biosynthesis pathways or stress-response mechanisms. On the other hand, R7 exhibits stable, conserved gene expression, which aligns with the behavior expected from a wild-type strain.
Overall, this PCA analysis highlights the strong genetic differences between HP126 and R7, with HP126 exhibiting substantial transcriptional perturbations.

### The heatmap

The heatmap below displays the expression levels of the top 50 most variable genes across two strains, HP126 and R7 (Figure 2). Each row represents a gene, and each column represents a sample of respectve strain. 
The data reveals a separation between the two strains based on gene expression patterns, suggesting clear transcriptional differences. The clustering indicates strain-specific gene expression signatures. Genes toward the top of the heatmap show higher expression in R7, while those toward the bottom are more highly expressed in HP126. This separation may reflect underlying biological differences between the strains (mutant vs. wild type).

<img width="312" alt="image" src="https://github.com/user-attachments/assets/81bc770e-63dc-491a-8f02-c1f1c590116e" />

Figure 2. Heatmap of the top 50 most variable genes across HP126 and R7 strains.

### Volcano Plot 
Figure 3 below shows the volcano plot depicting gene expression differences between HP126 and R7. The plot visualizes differentially expressed genes in HP126 vs R7, with the x-axis representing the log2 fold change and the y-axis representing the p-value. Genes that meet the criteria for differential expression (p-value < 0.05 and fold change > 1) are considered biologically significant.
Genes on the right side of zero (positive log2 fold change) are upregulated in HP126 compared to R7, indicating higher expression in HP126. In contrast, genes on the left side of zero (negative log2 fold change) are downregulated in HP126 relative to R7, indicating lower expression in HP126.

<img width="383" alt="image" src="https://github.com/user-attachments/assets/1ea14232-3e28-4c02-8ab2-518d1bb30b4d" />

Figure 3. Volcano plot showing differential gene expression between HP126 and R7 strains.












