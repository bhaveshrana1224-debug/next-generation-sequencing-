# next-generation-sequencing-
Report for next generation sequencing .

#INTRODUCTION - NEXT GENERATION SEQUENCING - Next-Generation Sequencing (NGS), also called high-throughput sequencing, is a set of technologies that determine the order of nucleotides (A, T, C, G) in DNA or RNA at massive scale.
Uses massively parallel sequencing—thousands to millions of DNA molecules are sequenced at once.
Much faster and cheaper compared to traditional Sanger sequencing. Basics of DNA Sequencing - DNA sequencing is a laboratory technique used to identify the precise sequence of nucleotides (adenine, thymine, cytosine, guanine) in DNA .
Provides a “genetic blueprint” of organisms, allowing researchers to study genes, mutations, and regulatory regions.
Essential for genomics, medical diagnostics, biotechnology, and evolutionary biology.

#In this workshop we covered different topics -
CENTRAL DOGMA - - The central dogma explains how genetic information flows inside a cell.
Pathway: DNA to RNA to Protein We also practised some hands-on activities - All the work was done using Galaxy an open source, web-based platform for data intensive biomedical research. For data download we used https://zenodo.org/records/4249555 We used Raw mouse mammary RNA-Seq data (fastq) , uploaded the 4 files on galaxy and used certain tools

-<img width="764" height="417" alt="Screenshot 2026-01-30 170026" src="https://github.com/user-attachments/assets/5795def4-8f39-4ef1-b50a-04e84dd025ca" />

1.FASTQC on dataset and webpage - FastQC aims to provide a simple way to do some quality control checks on raw sequence data coming from high throughput sequencing pipelines.

<img width="652" height="395" alt="Screenshot 2026-01-30 170108" src="https://github.com/user-attachments/assets/1f982d4e-a164-4118-b9da-2f2b301c0e83" />

2.TRIM GALORE is a wrapper script to automate quality and adapter trimming as well as quality control, with some added functionality to remove biased methylation positions for RRBS sequence files.

<img width="379" height="139" alt="Screenshot 2026-01-30 170139" src="https://github.com/user-attachments/assets/1fddbf43-dd96-420d-97a9-8577cf60abe9" />

3.BOWTIE 2 is an ultrafast and memory-efficient tool for aligning sequencing reads to long reference sequences.

<img width="289" height="96" alt="Screenshot 2026-01-30 170206" src="https://github.com/user-attachments/assets/09600c66-a09e-4b41-ad43-0234db2ce486" />

4.FeatureCounts is a light-weight read counting program written entirely in the C programming language. It can be used to count both gDNA-seq and RNA-seq reads for genomic features in in SAM/BAM files. FeatureCounts is part of the Subread package.

<img width="636" height="386" alt="Screenshot 2026-01-30 170244" src="https://github.com/user-attachments/assets/1a65339a-b7a2-4cff-9a90-b6694fbe2381" />

5.Uses DESeq2 version 1.40.2 to estimate variance-mean dependence in count data from high-throughput sequencing assays and test for differential expression based on a model using the negative binomial distribution.

<img width="800" height="243" alt="Screenshot 2026-01-30 170313" src="https://github.com/user-attachments/assets/b2dc770f-e6d3-48fb-ae87-a0a3a276deea" />

We also worked on a pathway called - KEG PATHWAY It is a huge, visual database (like a biological "wiring diagram") showing how genes, proteins, and chemicals work together in cells for things like metabolism, disease, and drug response, using colorful maps with boxes for genes/proteins and circles for molecules to help scientists understand complex biological systems easily.

<img width="799" height="470" alt="Screenshot 2026-01-30 170344" src="https://github.com/user-attachments/assets/e0796cfe-0367-44e0-9a00-8d8abc21e1c3" />






