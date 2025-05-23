***
# GENOME ANALYSIS
## Quality Control – FastQC
***

FastQC was used for quality checking of Illumina reads. While most of the quality statistics were good, the quality scores of the bases, especially in the reverse strand, were very low towards the end of the reads. Therefore, Trimmomatic was used for quality filtering and adapter trimming. The basic FastQC summary of raw reads before and after trimming is shown in Tables 1 and 2 below. Trimming improved the overall read quality compared to the raw data. However, I would recommend using a stricter approach—such as adding SLIDINGWINDOW:4:20—to remove low-quality regions within reads. This is because LEADING and TRAILING only trim bases from the extreme ends, and stretches of low-quality bases (below Q15) still remain just inside the read ends. Some example results before and after read processing with Trimmomatic are shown below in **Figure 1** and **Figure 2**, respectively.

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


<img width="468" alt="image" src="https://github.com/user-attachments/assets/5f3790c7-6d9a-4014-a588-ed8ca4ac01d7" />

Figure 1. FastQC result before read processing.

<img width="468" alt="image" src="https://github.com/user-attachments/assets/5dccd9b8-ae0e-49c1-b3b0-691f1019ab4e" />

Figure 2. FastQC result after read processing.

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

Pilon polishing effectively improved the base-level accuracy of both assemblies without altering the overall contig structure. The variant calls in the VCF files exceeded the number of actual corrections. This may indicate that while many variants were identified, only a subset of them met Pilon's correction criteria. 


***
## QUAST Evaluation of HP126 and R7 Genome Assemblies
***

To assess the quality of genome assemblies post-polishing, QUAST was used to evaluate the HP126 and R7 strains assembled from Illumina short-read data and refined with Pilon. The results for both strains are summarized below:
* HP126: The polished genome comprises 4 contigs (8.77 Mb total), with high contiguity (N50 = 6.99 Mb), 90.95% reference coverage, and minimal redundancy (duplication ratio = 1.003). Error rates were low (1.97 mismatches, 4.34 indels per 100 kbp), indicating strong base-level accuracy.
* R7: The assembly contains 2 contigs (9.65 Mb total), with good contiguity (N50 = 9.36 Mb), 99.93% reference coverage, and no redundancy (duplication ratio = 1.000). Error rates were very low (0.20 mismatches, 1.78 indels per 100 kbp), which reflects high assembly fidelity.


***
## BUSCO Evaluation of HP126 and R7 Genome Assemblies 
***

To evaluate the quality and completeness of genome assemblies for the Streptomyces strains HP126 and R7, BUSCO (Benchmarking Universal Single-Copy Orthologs) analyses were performed. The results are summarized below:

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

Both genome assemblies exhibit high completeness and contiguity, with all BUSCO genes accounted for and no assembly gaps. The majority of genes are single-copy, and the few duplications observed. 


***
## PROKKA and eggNOG-mapper Annotations
***

### Prokka Genome Annotation Summary – _Streptomyces rimosus_ (HP126 strain)

The structural annotation was performed on a polished genome consisting of 4 contigs, totaling 8,772,034 base pairs. The genome annotation of the polished assembly using Prokka identified a total of 7,758 genes, including 7,646 CDSs, 21 rRNAs, 90 tRNAs, and 1 tmRNA. 

### EggNOG-mapper annotation Summary – _Streptomyces rimosus_ (HP126 strain)

The functional categories assigned to the _S. rimosus_ HP126 genome were analyzed using eggNOG-mapper annotations. Below is a summary of the top categories based on the number of associated genes (Table 5). A list of the key functional groups in HP126 is provided at the end of the report as an supplementary data.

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

A total of 22 genes were identified with annotations referencing "antibiotic" (Table 6). Most of these fall into the "S" (Function unknown) category, suggesting potentially novel or poorly characterized antibiotic-related proteins in _S. rimosus_. Additional categories include transcriptional regulation ("K") and defense mechanisms ("V"), consistent with known antibiotic biosynthetic and resistance pathways.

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

Table 8. Antibiotic-related gene annotations in _Streptomyces rimosus_ (R7 strain) based on COG categories.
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

To investigate genomic differences between the HP126 mutant strain and the R7 wild-type strain of _Streptomyces rimosus_, a nucleotide-level homology search was conducted using BLAST. The resulting alignments were visualized with Artemis Comparison Tool (ACT) to assess sequence similarity and divergence.

Figure 3 and 4 present the BLASTN analysis and ACT visualization results. When compared with the genomic structure provided by the authors (Figure 5), an inverted repeat (IR) between the two strains can be observed. In HP126, the position and orientation of two large DNA segments within R7—regions 3 and 5—have been altered. The inverted region seen in the ACT results corresponds to these changes (Figure 4).
Additionally, a deletion at the start of region 3 in HP126 is visible in the ACT figure. This structural change represents a 171.9 kb deletion in region 3.
As also noted in the original study, deletions are present at the far end of the chromosome in HP126, corresponding to the LTR in R7. These changes are visible in Figure 3 as well. Furthermore, several deleted segments are present in the central part of the genome in HP126, identified as region 4. These observations align with the findings reported by the original authors.

In addition, the figure shows that parts of contigs 2, 3, and part of 4 overlap in the HP strain. This can be explained by the fact that the mutant plasmid have taken in about 199.9 kb and 127.4 kb through large-scale duplications from chromosomal regions 1 and 3. These duplicated segments are why we see overlapping sequences with region 3 and the copied part of region 1 at the end of the HP126 chromosome.

<img width="513" alt="image" src="https://github.com/user-attachments/assets/ad1940b1-ba37-4bda-a63a-afc75c8ae390" />

Figure 3. ACT visualuzation result.

<img width="513" alt="image" src="https://github.com/user-attachments/assets/b0ae9b85-6be7-416a-9088-ff6e6384847d" />

Figure 4. Inverted region on HP126 chromosome compared to R7

<img width="521" alt="image" src="https://github.com/user-attachments/assets/a6e16585-afb5-4032-961d-665542f1ce8d" />

Figure 5. The genomic repertoire of the linear chromosome and the plasmid of the three _S.rimosus_ strains (Beganovic et al. Microbial Cell Factories (2023) 22:222)

***
### Interpretation of the genome analysis results
***

The results of this genomic analysis show that the R7 strains of Streptomyces rimosus have high-quality genome assemblies, closely matching those reported by the original authors. These assemblies are highly contiguous, with strong coverage and low error rates, supported by both Illumina short reads and Nanopore long reads. Polishing with Pilon further improved base-level accuracy without affecting the overall genome structure.
BUSCO analysis confirmed that the genomes are nearly complete, with most single-copy orthologs present. This suggests that the assemblies are reliable and suitable for downstream functional studies. Functional annotation revealed that a large portion of the predicted genes have unknown functions.

The HP126 strain also yielded a good-quality assembly, though it was not fully complete, as it consists of four contigs. In total, 7,758 genes were identified in the HP126 genome using Prokka annotation, which is fewer than the number reported by the original authors. This difference may be due to variations in processing strategies and tools compared to those used by the authors. Additionally, duplicated regions—particularly at the chromosome’s end—as well as segments of the chromosome duplicated and transferred to the plasmid, likely contributed to the incomplete assembly. These structural complexities may require further refinement in the analysis process.

***
# Transcriptome analysis
***
## RNA-Seq Read Assignment Summary – HP126 and R7 Strains

BWA algorithm was used for RNA read mapping. Illimina RNA-seq reads from three samples of the HP126 strain and three samples of the R7 strain were mapped separately to the assembled R7 genome. The SAM files generated by BWA were converted to BAM format and then used as input for the featureCounts tool.
To evaluate RNA-Seq data quality and annotation compatibility, read assignment statistics were generated using featureCounts. 

## FeatureCounts Summary – HP126 Samples

A high proportion of reads were successfully assigned to genomic features, indicating accurate alignment and compatible annotation (Table 9).

Table 9. FeatureCounts summary statistics for HP126
| Sample ID    | Assigned Reads | Unmapped (%) | No Features (%) | Ambiguous (%) |
|--------------|----------------|--------------|-----------------|---------------|
| SRR24516459  | 20.83M         | 2.0%         | 4.2%            | 0.45%         |
| SRR24516460  | 19.96M         | 4.1%         | 3.9%            | 0.49%         |
| SRR24516461  | 18.16M         | 4.3%         | 4.1%            | 0.58%         |

Assigned read percentages ranged from 90–93%, which is very good for transcriptomic data. Unassigned reads were primarily attributed to:
* No matching annotation (NoFeatures)
* Ambiguity due to overlapping features
* Unmapped reads

##FeatureCounts Summary – R7 Samples

Similarly, R7 strain samples showed high assignment rates (Table 10).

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
The PCA for the _Streptomyces rimosus_ mutant strain HP126 and the wild-type strain R7 reveals distinct differences in gene expression (Figure 6).

<img width="371" alt="image" src="https://github.com/user-attachments/assets/76e31b69-2658-4737-8c19-e63db50ceea3" />

Figure 6. PCA Analysis in _Streptomyces rimosus_ HP126 and R7

PC1 (98% variance) captures nearly all the variation in gene expression between HP126 and R7. It clearly separates HP126 from R7, meaning the two strains have very different gene expression. This suggests that a small group of genes, likely those with significant expression changes, drives the separation.  
PC2 (1% variance) accounts for a small amount of variation, possibly due to minor technical or biological differences within each group. This almost lack of variation implies that the data is clean, and there are no underlying factors like batch effects influencing gene expression.
The results also indicate that HP126 may have undergone a major genetic perturbation, such as a mutation, deletion, or overexpression, that alters its transcriptional program significantly compared to the wild-type R7 strain. The substantial shift observed along PC1 in HP126 suggests that it could be linked to the activation or repression of specific biological processes, such as antibiotic biosynthesis pathways. On the other hand, R7 exhibits stable, conserved gene expression, which aligns with the behavior expected from a wild-type strain.

### The heatmap

The heatmap below displays the expression levels of the top 50 most variable genes across two strains, HP126 and R7 (Figure 7). Each row represents a gene, and each column represents a sample of respectve strain. 
The data reveals a separation between the two strains based on gene expression patterns. The clustering indicates strain-specific gene expression signatures. Genes toward the top of the heatmap show higher expression in R7, while those toward the bottom are more highly expressed in HP126. This separation reflects underlying biological differences between the strains (mutant vs. wild type).

<img width="312" alt="image" src="https://github.com/user-attachments/assets/81bc770e-63dc-491a-8f02-c1f1c590116e" />

Figure 7. Heatmap of the top 50 most variable genes across HP126 and R7 strains.

### Volcano Plot 
Figure 8 below shows the volcano plot depicting gene expression differences between HP126 and R7. The plot visualizes differentially expressed genes in HP126 vs R7, with the x-axis representing the log2 fold change and the y-axis representing the p-value. Genes that meet the criteria for differential expression (p-value < 0.05 and fold change > 1) are considered biologically significant.
Genes on the right side of zero (positive log2 fold change) are upregulated in HP126 compared to R7, indicating higher expression in HP126. In contrast, genes on the left side of zero (negative log2 fold change) are downregulated in HP126 relative to R7, indicating lower expression in HP126.

<img width="383" alt="image" src="https://github.com/user-attachments/assets/1ea14232-3e28-4c02-8ab2-518d1bb30b4d" />

Figure 8. Volcano plot showing differential gene expression between HP126 and R7 strains.

Annotation description of some highly upregulated genes are given Table 11.

Table 11. Selected Annotated Genes and Predicted Functions in _S.rimosus_ HP126

| Query            | Description                                     |
|------------------|-------------------------------------------------|
| GDBGCFLD_00071   | Short-chain dehydrogenase reductase sdr         |
| GDBGCFLD_00076   | Mandelate Racemase Muconate Lactonizing         |
| GDBGCFLD_00330   | Belongs to the FPP GGPP synthase family         |
| GDBGCFLD_00344   | Cytochrome P450                                 |
| GDBGCFLD_00350   | Polyketide synthase                             |
| GDBGCFLD_00352   | Polyketide synthase                             |
| GDBGCFLD_01132   | Pyridoxal-phosphate dependent enzyme            |
| GDBGCFLD_03714   | -                                               |
| GDBGCFLD_03715   | -                                               |
| GDBGCFLD_03716   | -                                               |
| GDBGCFLD_04097   | Phosphopantetheine attachment site              |
| GDBGCFLD_05735   | Serine threonine protein kinase                 |
| GDBGCFLD_05932   | ABC transporter                                 |


### Interpretation of transcriptome analysis results

The transcriptomic analysis of _Streptomyces rimosus_ strains HP126 and R7 reveals notable differences in gene expression, which are likely due to the genetic alterations present in the mutant HP126 strain. The high-quality RNA-Seq data, with strong alignment and read assignment rates, demonstrate accurate sample processing and compatibility with the genome annotation.

Principal Component Analysis (PCA) clearly distinguishes the two strains, with PC1 explaining 98% of the variation. This clear separation indicates significant changes in gene expression in HP126, likely resulting from genetic modifications such as deletions, duplications or altered regulatory mechanisms.

Further differential expression analysis shows numerous genes that are upregulated in HP126 compared to R7. Visualizations from the heatmap and volcano plot confirm distinct gene expression patterns, highlighting the biological differences between the wild-type and mutant strains.

In summary, we can conclude that HP126 has undergone extensive transcriptional reprogramming, potentially affecting antibiotic biosynthesis, while R7 maintains a stable gene expression profile typical of a wild-type strain.




***

## SUPPLEMENTARY DATA
### Key Functional Groups Summary in HP126

- **10** Antibiotic biosynthesis monooxygenase
- **9** Stress protein
- **5** Helix-turn-helix multiple antibiotic resistance protein
- **5** Belongs to the universal stress protein A family
- **2** Transcriptional activator of acetoin glycerol metabolism
- **2** Stress responsive A/B Barrel Domain
- **2** Signal transduction histidine kinase regulating citrate malate metabolism
- **2** Prevents misfolding and promotes the refolding and proper assembly of unfolded polypeptides generated under stress conditions
- **2** Part of a stress-induced multi-chaperone system, it is involved in the recovery of the cell from heat-induced damage, in cooperation with DnaK, DnaJ, and GrpE
- **2** Key enzyme in the regulation of glycerol uptake and metabolism. Catalyzes the phosphorylation of glycerol to yield sn-glycerol 3-phosphate
- **2** Cys/Met metabolism PLP-dependent enzyme
- **2** Catalyzes the first step in hexosamine metabolism, converting fructose-6P into glucosamine-6P using glutamine as a nitrogen source
- **2** A mycothiol (MSH, N-acetylcysteinyl-glucosaminyl-inositol) S-conjugate amidase, it recycles conjugated MSH to the N-acetyl cysteine conjugate (AcCys S-conjugate, a mercapturic acid) and the MSH precursor. Involved in MSH-dependent detoxification of a number of alkylating agents and antibiotics
- **2** Aminoglycoside hydroxyurea antibiotic resistance kinase
- **1** Universal stress protein
- **1** This protein binds to the 23S rRNA, and is important in its secondary structure. It is located near the subunit interface in the base of the L7 L12 stalk, and near the tRNA binding site of the peptidyltransferase center
- **1** This enzyme is involved in nucleotide metabolism. It produces dUMP, the immediate precursor of thymidine nucleotides and decreases the intracellular concentration of dUTP so that uracil cannot be incorporated into DNA
- **1** Stress protein
- **1** Stress-induced bacterial acidophilic repeat motif
- **1** Response to antibiotic
- **1** Required for accurate and efficient protein synthesis under certain stress conditions. May act as a fidelity factor of the translation reaction, by catalyzing a one-codon backward translocation of tRNAs on improperly translocated ribosomes. Back-translocation proceeds from a post-translocation (POST) complex to a pre-translocation (PRE) complex, thus giving elongation factor G a second chance to translocate the tRNAs correctly. Binds to ribosomes in a GTP-dependent manner
- **1** Putative stress-induced transcription regulator
- **1** Phosphorylase is an important allosteric enzyme in carbohydrate metabolism. Enzymes from different sources differ in their regulatory mechanisms and in their natural substrates. However, all known phosphorylases share catalytic and structural properties
- **1** PFAM Lantibiotic dehydratase
- **1** PFAM Cys/Met metabolism
- **1** Part of the MsrPQ system that repairs oxidized periplasmic proteins containing methionine sulfoxide residues (Met-O), using respiratory chain electrons. Thus, protects these proteins from oxidative-stress damage caused by reactive species of oxygen and chlorine generated by the host defense mechanisms. MsrPQ is essential for the maintenance of envelope integrity under bleach stress, rescuing a wide series of structurally unrelated periplasmic proteins from methionine oxidation. The catalytic subunit MsrP is non-stereospecific, being able to reduce both (R-) and (S-) diastereoisomers of methionine sulfoxide
- **1** Participates actively in the response to hyperosmotic and heat shock by preventing the aggregation of stress-denatured proteins, in association with DnaK and GrpE. It is the nucleotide exchange factor for DnaK and may function as a thermosensor. Unfolded proteins bind initially to DnaJ
- **1** May be involved in the stabilization of the cell envelope or may interact with the sensor protein CseC to modulate its activity, in response to cell envelope stress
- **1** COG1349 Transcriptional regulators of sugar metabolism
- **1** Cell wall-active antibiotics response 4TMS YvqF
- **1** Catalyzes the reversible transfer of the terminal phosphate group between ATP and AMP. Plays an important role in cellular energy homeostasis and in adenine nucleotide metabolism
- **1** ATP-dependent serine protease that mediates the selective degradation of mutant and abnormal proteins as well as certain short-lived regulatory proteins. Required for cellular homeostasis and for survival from DNA damage and developmental changes induced by stress. Degrades polypeptides processively to yield small peptide fragments that are 5 to 10 amino acids long. Binds to DNA in a double-stranded, site-specific manner
- **1** An essential GTPase which binds GTP, GDP, and possibly (p)ppGpp with moderate affinity, with high nucleotide exchange rates and a fairly low GTP hydrolysis rate. Plays a role in control of the cell cycle, stress response, ribosome biogenesis, and in those bacteria that undergo differentiation, in morphogenesis control
- **1** An essential GTPase that binds both GDP and GTP, with rapid nucleotide exchange. Plays a role in 16S rRNA processing and 30S ribosomal subunit biogenesis and possibly also in cell cycle regulation and energy metabolism


## Mummerplot result for strains

<img width="400" alt="image" src="https://github.com/user-attachments/assets/a96e0242-651b-4b52-a04e-43f088099b9b" />

Figure 9. Mummerplot graph for HP126

<img width="400" alt="image" src="https://github.com/user-attachments/assets/8ebd2aa6-e1ca-443e-aace-a4586283fab2" />

Figure 10. Mummerplot graph for R7

