_A section for each analysis you run (quality control, assembly, RNA mapping, etc) with explanations on:_
* _methods you are using_
* _the results you got_
* _a short discussion about them_
* _etc_

# Illumina DNA reads
## Quality Check - Illumina DNA reads
The software FastQC were run when standing in the folder with illumina sequences with the following command:

fastqc -t 2 -q -o /home/ellens/Durian_fruit/Analyses/01_qualitycontrol_illumina *

The resulting files are then downloaded to the local computer and opened in the web browser for visualisation.
## Trimming - Illumina DNA reads

## Quality Check - Illumina DNA reads

# PacBio DNA reads
## Quality Check - PacBio DNA data
In a similar way as for the Illumina DNA reads the quality check of PacBio DNA reads were performed by using this command when standing in the folder with PacBio DNA reads:

fastqc -t 2 -q -o /home/ellens/Durian_fruit/Analyses/02_qualitycontrol_pacbio *

## Genome Assembly  - PacBio DNA reads

## Mapping - PacBio and Illumina DNA reads

## Correct Assembly - DNA

## Remove Repeats - DNA

## Assembly Evaluation - DNA

# Illumina Transcriptome reads
## Quality Check - Illumina Transcriptome data
The quality check were performed with this command when standing in the folder with Illumina reads of the transcriptome:

fastqc -t 2 -q -o /home/ellens/Durian_fruit/Analyses/03_qualitycontrol_transcriptome *

## Trimming - Illumina Transcriptome data

## Quality Check - Illumina Transcriptome data

## Mapping - Transcriptome and DNA

## Structural Annotation

## Function Annotation

## Differential Expression Analysis

# Loading modules
Module load bioinfo-tools
Module load FastQC