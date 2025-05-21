## Reads quality control

### 1. How is the quality of your data?

FastQC was used for quality checking of Illumina reads. While most of the quality statistics were good, the quality scores of the bases, especially in the reverse strand, were very low towards the end of the reads. Therefore, Trimmomatic was used for quality filtering and adapter trimming. 
The quality of Nanopore reads was "suboptimal", particularly toward the ends of the sequences, where per-base quality scores were low. However, we did not perform any quality filtering on these reads, as Illumina data was subsequently used to polish the assembly.

### 2. How important is read preprocessing for downstream analyses and why?

Read preprocessing is a critical step in cleaning raw sequencing data to enhance its quality for downstream analysis. It is essential as it removes low-quality bases, adapters, and errors, improving alignment accuracy and reducing noise. This leads to faster processing and more reliable downstream results such as variant calling and assembly. 



### 3. What can generate the “fails” in FastQC that you observe in your data? Can these cause any problems during subsequent analyses?

"Fails” in FastQC reports are usually caused by issues like low base quality, adapter contamination, overrepresented sequences, or GC content bias. These problems can lead to poor read alignment or inaccurate variant calling in downstream analyses. Addressing them with preprocessing helps ensure cleaner, more reliable data.

In my data i observed mainly Per base sequence quality errors, Per base sequence content error, Overrepresented sequence error, Sequence duplication level error and GC content error.

Example: SRR24413065_2.fastq.gz

<img width="297" alt="image" src="https://github.com/user-attachments/assets/8ea72231-4d5d-4d5f-8e70-d6f93338c631" />


SRR24413066.fastq.gz

<img width="302" alt="image" src="https://github.com/user-attachments/assets/dae28390-011e-4dc9-93c6-06cecc091794" />


## Reads preprocessing

### 4.	How many reads have been discarded after trimming?

Basic statistics before and after trimming are given in Table 1 and 2 below:

Table 1. Basic statistics summary of raw reads

| Sample ID          | Filename               | Total Sequences | Sequence Length | %GC |
|--------------------|------------------------|-----------------|-----------------|-----|
| HP126 Illumina     | SRR24413065_1.fastq.gz | 1,183,170       | 100–300 bp      | 71% |
|                    | SRR24413065_2.fastq.gz | 1,183,170       | 100–300 bp      | 72% |
| R7 Illumina        | SRR24413071_1.fastq.gz | 1,433,028       | 100–300 bp      | 71% |
|                    | SRR24413071_2.fastq.gz | 1,433,028       | 100–300 bp      | 72% |
| HP126 Nanopore     | SRR24413066.fastq.gz   | 235,425         | 1,000–68,059 bp | 70% |
| R7 Nanopore        | SRR24413072.fastq.gz   | 318,490         | 1,000–72,764 bp | 70% |

Table 2. Trimmed read statistics summary

| Sample ID          | Filename                               | Total Sequences | Sequence Length | %GC |
|--------------------|----------------------------------------|-----------------|-----------------|-----|
| HP126 Illumina     | SRR24413065_1_trimmed.fastq.gz         | 1,141,306       | 100–300 bp      | 71% |
|                    | SRR24413065_1_unpaired.trimmed.fastq.gz| 40,971          | 102–300 bp      | 73% |
|                    | SRR24413065_2_trimmed.fastq.gz         | 1,141,306       | 100–300 bp      | 72% |
|                    | SRR24413065_2_unpaired.trimmed.fastq.gz| 37              | 176–300 bp      | 46% |
| R7 Illumina        | SRR24413071_1_trimmed.fastq.gz         | 1,374,052       | 100–300 bp      | 71% |
|                    | SRR24413071_1_unpaired.trimmed.fastq.gz| 56,315          | 100–300 bp      | 73% |
|                    | SRR24413071_2_trimmed.fastq.gz         | 1,374,052       | 100–300 bp      | 72% |
|                    | SRR24413071_2_unpaired.trimmed.fastq.gz| 166             | 127–300 bp      | 48% |

### 5. How can this affect your future analyses and results?

Preprocessing leads to faster processing and more reliable downstream results such as assembly and variant calling. Removing adapters and low-quality bases improves read alignment and data quality. Cutting off poor-quality bases at beginning and ends highly improves mapping accuracy. Also, usually, we eliminate very short reads (I have chosen MINLEN:100, for example) which prevents noise in data.

### 6.	How is the quality of your data after trimming?

Trimming improved the overall read quality compared to the raw data. However, I would recommend using a stricter approach—such as adding SLIDINGWINDOW:4:20 to remove low-quality regions within reads. This is because LEADING and TRAILING only trimmed bases from the extreme ends, and stretches of low-quality bases (below Q15) still remained just inside the read ends.

### 7.	What quality threshold did you choose for the leading/trailing/slidingwindow parameters, and why?

The following options were used: 

trimmomatic PE -phred33 \
SRR244130"$i"_1.fastq.gz SRR244130"$i"_2.fastq.gz \
SRR244130"$i"_1_trimmed.fastq.gz SRR244130"$i"_1_unpaired.trimmed.fastq.gz \
SRR244130"$i"_2_trimmed.fastq.gz SRR244130"$i"_2_unpaired.trimmed.fastq.gz \
ILLUMINACLIP:$TRIMMOMATIC_HOME/adapters/TruSeq3-PE.fa:2:30:10:2:keepBothReads \
LEADING:20 TRAILING:20 MINLEN:100 \
-threads 2

LEADING:20 and TRAILING:20 are to trim bases from the start and end of each read if their quality falls below 20, and MINLEN:100 to discard reads shorter than 100 bases. However, as mentioned above, incorporating SLIDINGWINDOW:4:20 would have been beneficial to also remove low-quality regions within reads, not just at the ends. However, I also believe that this approaceh might be questionable, as we could lose a significant amount of information in the data.

## Genome and Metagenome Assembly

### 8. What are the k-mers? What are the problems and benefits of choosing a small or a large k-mer?

K-mers are small segments of a DNA or RNA sequence, each of length k. For example, with the sequence ATGCA and k = 3, the possible 3-mers are: ATG, TGC, and GCA. The optimal k-mer size depends on the sequencing depth and specific analysis goals. The choice of k affects bioinformatics tasks like sequence assembly, alignment, and variant detection.

_Benefits_

Small k-mers:
* Help find overlaps more easily, especially in data with low coverage and is better at spotting patterns in the sequence.

Large k-mers:
* More precise and resolve repetitive regions more clearly.

_Problems_

Small k-mers:
* Can be confused by repeated and complex sequences, leading to mistakes.

Large k-mers:
* Requires more data to be accurate as it miss overlaps in low-coverage data.


### 9. Some assemblers can include a read-correction step before doing the assembly. What is this step doing?

Yes, for example:
* SPAdes includes a read-correction step. It has a built-in error correction module that works well with Illumina data. It enables error correction before assembly, improving the accuracy of the final assembled sequence. It detects common substitution errors in Illumina reads. It groups similar k-mers assuming that high-frequency k-mers are correct, while low-frequency ones likely contain errors.
* Canu is designed for long-read sequencing technologies such as PacBio and Nanopore. It also includes a read-correction step to address the higher error rates found in long reads, ensuring the assembly is as accurate as possible. Canu corrects the high error rates in long reads from PacBio or Nanopore by leveraging overlapping reads to build a consensus sequence.
* Flye, however, does not include read correction step like SPAdes or Canu. It directly assembles long reads without performing any pre-assembly error correction. In such cases, tools like Pilon are used for post-assembly correction. Pilon helps fix mismatches, small indels, and other assembly errors by using tshort reads.

## Annotation

### 10. How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?

Prokka annotation of the draft genome of the R7 strain—which consists of two contigs totaling 9,653,977 base pairs—identified 8,532 genes. These included 8,416 CDSs, 21 rRNAs, 94 tRNAs, and 1 tmRNA. Similarly, annotation of the HP126 strain revealed a total of 7,758 genes, comprising 7,646 coding sequences (CDSs), 21 rRNA genes, 90 tRNAs, and a single tmRNA. 
The annotation details for the R7 and HP126 strains as reported by the authors are given in the following links:

* https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_022760195.1/
* https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_024218735.1/

Notably, the number of genes and protein-coding sequences differs between their results and ours. These differences likely stem from variations in the assembly and analysis pipelines used. For instance, the authors performed assembly using Flye v2.9 and Canu v2.1 for Nanopore long-read data, and Newbler v2.8 for Illumina short-read data. They polished their assemblies with Medaka v1.5.0 and Pilon v1.22, and used Bowtie2 for read mapping. In contrast, our pipeline involved assembly with Flye, mapping with BWA, and polishing with Pilon.

### 11. How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?

A total of 1,045 genes in HP126 and 1,182 genes in R7 lack functional annotations, indicating that no known functions could be assigned to them. These genes are commonly categorized as "hypothetical proteins," meaning they are predicted to encode proteins but have no confidently inferred function. To tackle the problem, we can undertook the following approach:

* We can compare the protein sequences of these genes against NCBI non redundant and UniProt databases using BLASTP using a relaxed e-value threshold to identify possible homologs with known functions. By this we can find weak or newly annotated homologs that EggNOG might have missed.
* We can use InterProScan and Pfam to detect conserved protein domains. Even if a full-length homolog is not found, conserved domains can hint at function.
* We can check the positional relationships of hypothetical genes to identify co-localization with known genes. Because, genes located within the same operon or genomic cluster often participate in related biological processes.

_### Binning evaluation_

_12. What is the difference between the estimates of “contamination” and “heterogeneity”?_
_13. Is it useful to have a rough ID of your assembled genome? Why?_


## Homology search

### 14. What is the e-value and the bitscore? How do they relate to your database’s size? Do we expect low or high values of e-values and bitscores for the best blast matches?

The e-value (Expectation value) represents the statistical significance of a sequence match in homology searches like BLAST. It is calculated using the query sequence's size, the database size, and the alignment score. A low e-value indicates a highly significant match that is unlikely to be a random occurrence, whereas a high e-value suggests a weaker match that might be due to chance.
The size of the database influences the e-value. In larger databases, the chance of finding a match increases, leading to higher e-values, even for good hits. However, a high e-value in a large database could still be significant.
The bitscore measures the alignment quality between the query and subject sequences. A higher bitscore indicates a better alignment, with fewer gaps and more matches. Bitscore is independent of the database size. It is calculated from the raw alignment score and converted into bits.
In homology searches, the goal is to find matches with low e-values and high bitscores. 

## Mapping

### 15. What can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects?

Several factors can prevent mRNA reads from mapping properly to genes in the chromosome. For example:
* If the reference genome is incomplete, incorrect, or poorly annotated, mRNA reads may fail to map or align properly.
* Errors in reads, like as base-calling mistakes or low-quality reads, can cause misalignments or mapping failures.
* Contamination with genomic DNA or other RNA types can interfere with proper mapping, especially if these sequences dominate the sample.
* In eukaryotes, splicing can make mapping challenging, as reads spanning splice sites may not align properly without specialized tools like STAR or HISAT2.
* Different mRNA isoforms due to alternative splicing may not map correctly if the reference genome lacks these variants.

The challenges of mRNA read mapping differ between prokaryotic and eukaryotic for several reasons. For example:
* Eukaryotic genomes are larger and more variable. Prokaryotic genomes are smaller and less complex.
* Eukaryotic genomes have introns and exons, requiring special handling of splicing. Prokaryotes lack introns, simplifying mapping.
* Eukaryotes have complex transcriptional structures, including alternative splicing and multiple isoforms, complicating mapping. 


### 16. Why can there be reads that don’t align to genes? How does that relate to the type of sequencing data you are mapping?

In total RNA-seq sequencing, more non-coding or structural RNA reads are expected. In contrast, poly(A)-selected RNA-seq focus on coding mRNAs. Reads may not align to genes for several reasons, and the likelihood depends on the type of sequencing data:

* Sequencing errors can prevent correct alignment.
* Some reads come from intergenic or intronic regions, especially in whole transcriptome data, not just protein-coding genes.
* If the reference genome or annotation is outdated or incomplete, gene regions may be missing, causing valid reads to remain unaligned to annotated genes.
* Especially in eukaryotes, reads from new isoforms or unannotated genes may not align to known gene models.

## Expression analyses

### 17. What effect and implications does the p-value selection have on the expression results?

The p-value in gene expression analysis helps determine whether the changes in gene expression between different conditions are real or just happened by chance. The choice of p-value affects how many genes are found and how trustworthy the results are.

* A low p-value (p < 0.01) reduces the chance of finding false positives. But it increases the chance of false negatives. So, stricter cutoffs give more reliable results but may miss important genes.
* A higher p-value makes it easier to call genes differentially expressed, which can lead to more false positives. But it also reduces the chance of missing real changes. This means we may find more true differences, but also include some that are not real.

Because RNA-seq looks at thousands of genes at once, we need to adjust p-values to avoid too many false positives. Methods like Benjamini-Hochberg FDR correction are used to fix this. Without correction, using a normal cutoff (like p < 0.05) could lead to many false discoveries. Therefore, the corrected p-value (ex.FDR < 0.05) are recommended in order to balance true findings with false ones.


### 18. What is the q-value and how does it differ from the p-value? Which one should you use to determine if the result is statistically significant?

In gene expression analysis, both p-values and q-values help us to assess whether differences in expression are statistically meaningful, but they have different roles:
The p-value shows the likelihood that the observed difference happened just by chance, assuming there is no actual difference between conditions. It is used for evaluating individual tests. For example, a p-value of 0.01 means there's a 1% chance that the result happened by random chance.
The q-value is a p-value that has been adjusted to account for multiple comparisons, using methods like the False Discovery Rate (FDR). As we noted in the previous questions, as RNA-seq experiments involve testing thousands of genes, some low p-values can occur just by chance. The q-value estimates how many of the results called “significant” might actually be false positives. For example, a q-value of 0.05 suggests that 5% of the significant genes might be false discoveries.
When analyzing large datasets like RNA-seq, the q-value is the more reliable measure for deciding statistical significance, because it corrects for the increased risk of errors that come with testing many genes at once.

### 19. What would you do to increase the statistical power of your expression analysis?

To increase the statistical power of gene expression analysis, we need to maximize the ability to detect true differences in gene expression while minimizing the risk of false negatives. To enhance statistical power we should:

* Control experimental variables: Minimize batch effects.
* Increase sample size: More samples mean better statistical power and more reliable results.
* Use biological replicates: At least three per condition help capture natural variation.
* Improve sequencing depth: More reads help detect low-abundance transcripts and reduce errors.
* Boost coverage for low-expressed genes: Higher read depth increases sensitivity to subtle gene expression.
* Ensure data quality: Filter out low-quality reads and contaminants.
* Normalize properly: Correct normalization removes bias and highlights true biological differences.
* Use suitable statistical tools: DESeq2 or EdgeR, for example.
* Apply multiple testing corrections: FDR or q-values reduce false positives and enhance reliability.
