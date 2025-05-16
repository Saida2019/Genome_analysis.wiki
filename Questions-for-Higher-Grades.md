# To get a 4:

## Reads quality control

### 1.	What is the structure of a FASTQ file? How is the quality of the data stored in the FASTQ files and how are paired reads identified?

A FASTQ file is a file format which stores DNA sequence data along with quality scores. It contains data formatted in 4 lines:
* Line 1: Starts with @, contains the read ID
* Line 2: The nucleotide sequence (A, T, C, G, N)
* Line 3: Starts with +, may repeat the line 1 or be blank
* Line 4: Quality scores as ASCII characters, one per base

Each quality character encodes a Phred score (Q = -10 × log₁₀(P)), where higher scores indicate better quality. The common encoding is Phred+33.
@SRR24413065.3 3 length=300
CCCCCGGCCGAGGTCGTGGAGCGCCCGGCGTTCCCGGTCAACCGGGGCTCCCTGTTCGGCAAGGGCCTCACCGCCGCCGAACTGCTCGCACCGTGGGCCCGGCTGACCGAGCCGCTGTTACGGGACACGGCGACCGGCCGCCTCGTACCGGCGGACTGGGAGACGGCGCTGCGCCGGGTTGCCGACGTCCTGGCCCGTACCGGCTCCGCGTACTGCAAGGACTCGGTGGGCGTCTTCGGCGGGGGCGGTCTTACTTACGCTAAGTCTTCCCCTCTGGGCCACTTCCCCCCGGTTGTGCTT

+SRR24413065.3 3 length=300
BCCCC:+@CBCC@FFEG7--;C+@@@++6+@FCEC7+@@,,CC++++8+:?CF,C,C,+7+++++88+:,:A+=>+4@7++8B,=B<+3+8@+,,++:85++5@*,88***>>*5>**8,<****4*8**1**4<*/::*2:CC*;*//**/***2:****/*2**2*::*:*/;***2**/<**2**2:;++2/:*:*2;8*:*2;*;*:*/*02++0**:+:**1***1)955<0**1))))).))1.0**/*)**))((()10*1)-(.(-.))(,(((.))).(,(-(-,(-(-.)

Paired-end reads are stored in two FASTQ files. They are also identifiable by their read names.
sample_R1.fastq for forward reads
sample_R2.fastq for reverse reads

### 2.	What is read preprocessing?

Read preprocessing is a critical step in cleaning raw sequencing data to enhance its quality for downstream analysis. The key preprocessing steps are:

* 1.	Quality filtering: Removing low-quality reads or bases.
* 2.	Trimming: Removing adapter sequences or trimming low-quality ends of reads.
* 3.	Contaminant removal: Filtering out unwanted sequences such as adapters.
* 4.	Merging: Combining overlapping paired-end reads, if applicable
* 5.	And etc.

### 3.	What parameters are of interest when looking into read quality?

When evaluating read quality, twe are interesting mainly he following parameters:

* •	Per Base Sequence Quality: Quality scores for each base across all reads.
* •	Per Sequence Quality Scores: Distribution of quality scores across all reads.
* •	GC Content: Examines whether GC content distribution meets expectations.
* •	Adapter Content: Identifies residual adapter sequences.
* •	Overrepresented Sequences: Flags duplicated or contaminant sequences.
* •	Read Length Distribution: Ensures reads meet expected length standards.
* •	Duplicated Reads: Flags an excess of duplicated reads
FastQC is commonly used to assess raw read quality. Based on FastQC results, trimming tools such as Trimmomatic (for Illumina reads) or Porechop (for long reads) are employed to improve data quality. 
