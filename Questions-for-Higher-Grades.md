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
