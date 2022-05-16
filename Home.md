This is the wiki of a genome analysis of the Durian fruit! It is inspired by the article _The draft genome of tropical fruit durian (Durio zibethinus)_ by B. Tean Teh et. al. (paper four).


README

# Durian fruit analysis

These analyses investigate what genes are differently expressed in different tissues of the Durian zibethinus Musang King fruit which is interesting to get familiar with the reason to the odour of the fruit. The analysis softwares used to do this can be seen below with a description of what each software does in the analysis. Data used for this is PacBio and Illumina reads from DNA, and Illumina reads from transcriptomes.

## FastQC
FastQC is used to check the quality of all the sequencing reads from a selected scaffold that are used for the analysis. It's also used after the trimming which can be seen below. The command for doing this is:
fastqc -t 2 -q -o PATH_TO_OUTPUT_FOLDER/OUTPUT_FILE_NAME
when standing in the folder where the reads are. 

## Trimmomatic
Trimmomatic is used for trimming untrimmed Illumina reads, used to for example remove adapters. Therefore the reads are the input.

## Canu
Canu is used to do a genome assembly on the DNA reads from PacBio with a parameter that specifies the genome size.

## BWA
BWA is used for mapping the Illumina DNA reads to the assembly of the PacBio. To do this an index is first created for the assembly file.

## Pilon
Pilon is used to correct the genome assembly from Canu, this is performed with the mapping from BWA as input. The resulting files are also converted to BAM format instead of SAM format. The purpose of this step is to increase the quality of the assembly by using both Illumina and PacBio reads.

## Quast

## RepeatMasker

## Star

## Braker

## EggNOGmapper

## HTSeq

## DeSeq2
