This is the wiki of a genome analysis of the Durian fruit! It is inspired by the article _The draft genome of tropical fruit durian (Durio zibethinus)_ by B. Tean Teh et. al. (paper four).


# Durian fruit analysis

These analyses investigate what genes are differently expressed in different tissues of the Durian zibethinus Musang King fruit which is interesting to get familiar with the reason to the odour of the fruit. The analysis softwares used to do this can be seen below with a description of what each software does in the analysis. Data used for this is PacBio and Illumina reads from DNA, and Illumina reads from transcriptomes.

## FastQC
FastQC is used to check the quality of all the sequencing reads from a selected scaffold that are used for the analysis. It's also used after the trimming which can be seen below. The command for doing this is:

```fastqc -t 2 -q -o PATH_TO_OUTPUT_FOLDER/OUTPUT_FILE_NAME```

when standing in the folder where the reads are. 

## MultiQC
_Collect_qualitycontrols.sh_
MultiQC is used to collect the result from each type of quality control into a more overviewable format.

## Trimmomatic
_Trimming_Transcriptome.sh_
Trimmomatic is used for trimming untrimmed Illumina reads, used to for example remove adapters. Therefore the reads are the input.

## Canu
_Genome_assembly_PacBio.sh_
Canu is used to do a genome assembly on the DNA reads from PacBio with a parameter that specifies the genome size.

## BWA
_Mapping_Illumina_PacBio.sh_
BWA is used for mapping the Illumina DNA reads to the assembly of the PacBio. To do this an index is first created for the assembly file.

## Pilon
_Correct_assembly_DNA.sh_
Pilon is used to correct the genome assembly from Canu, this is performed with the mapping from BWA as input. The purpose of this step is to increase the quality of the assembly by using both Illumina and PacBio reads.

## Quast
_Assembly_evaluation_DNA.sh_
Quast is used to evaluate how good the assembly is.

## RepeatMasker
_Remove_repeats_DNA.sh_
RepeatMasker is used to remove repeats in the corrected assembly from Pilon. Here a flag is used to specify which species is analysed.

## Star
_Mapping_DNA_transcriptome.sh_
Star is used one time for each of the transcriptome reads to map them to the data from RepeatMasker. The result from RepeatMasker is first used to create an index which is used as input to star.

## Braker
_Structural_annotation.sh_

## EggNOGmapper
_Functional_analysis.sh_

## HTSeq
_Sort_BAM_files.sh_
_Read_counting.sh_

## DeSeq2
_DeSeq2_
