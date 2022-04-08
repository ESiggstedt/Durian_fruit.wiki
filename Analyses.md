_A section for each analysis you run (quality control, assembly, RNA mapping, etc) with explanations on:_
* _methods you are using_
* _the results you got_
* _a short discussion about them_
* _etc_

# Preprocessing
One scaffold is chosen to use during the project, the scaffold labeled with "10" is chosen.

## Quality Checks
The software FastQC were run when standing in the folder with the reads that will be quality checked. The command and the folder were one stands when running the command are species for each quality check below.

### Quality Check - Illumina DNA reads
/home/ellens/Durian_fruit/Data/Raw_data/illumina_data

fastqc -t 2 -q -o /home/ellens/Durian_fruit/Analyses/01_qualitycontrol_illumina SRR6058604_scaffold_10*

### Quality Check - PacBio DNA data
/home/ellens/Durian_fruit/Data/Raw_data/pacbio_data

fastqc -t 2 -q -o /home/ellens/Durian_fruit/Analyses/02_qualitycontrol_pacbio SRR6037732_scaffold_10.fq.gz

### Quality Check - Illumina Transcriptome data
/home/ellens/Durian_fruit/Data/Raw_data/transcriptome/untrimmed

fastqc -t 2 -q -o /home/ellens/Durian_fruit/Analyses/03_qualitycontrol_transcriptome SRR6040095_scaffold_10*

After that the resulting html files were downloaded to the local computer and opened in the web browser for visualisation. The files are downloaded with the following command in the terminal of the local computer as an example for one of the resulting files of the Illumina DNA quality check.

rsync -P ellens@rackham.uppmax.uu.se:/home/ellens/Durian_fruit/Analyses/01_qualitycontrol_illumina/SRR6058604_scaffold_10.1P_fastqc.html .

# PacBio DNA reads

## Genome Assembly - PacBio DNA reads
The Genome Assembly of the scaffold with PacBio DNA reads were run with the bash script named Genome_assembly_PacBio.sh. This script uses the software Canu to do the assembly.

## Mapping - PacBio and Illumina DNA reads

## Correct Assembly - DNA

## Remove Repeats - DNA

## Assembly Evaluation - DNA

# Illumina Transcriptome reads

## Trimming - Illumina Transcriptome data
The trimming on Illumina reads of transcriptome data were performed with the script Trimming_Transcriptome.sh which uses the software Trimmomatic with default parameters.

```
#!/bin/bash -l
#SBATCH -A uppmax2022-2-5
#SBATCH -M snowy
#SBATCH -p core
#SBATCH -n 4
#SBATCH -t 2:00:00
#SBATCH -J Trimming_Transcriptome.sh
#SBATCH -o Trimming_Transcriptome.output
#SBATCH --mail-type=ALL
#SBATCH --mail-user ellen.siggstedt.1185@student.uu.se

module load bioinfo-tools
module load trimmomatic/0.39

trimmomatic PE -threads 4 \
/home/ellens/Durian_fruit/Data/Raw_data/transcriptome/untrimmed/SRR6040095_scaffold_10.1.fastq.gz \
/home/ellens/Durian_fruit/Data/Raw_data/transcriptome/untrimmed/SRR6040095_scaffold_10.2.fastq.gz \
-baseout /home/ellens/Durian_fruit/Analyses/05_Trimmed_Transcriptome/trimmed_transcriptomes_scaffold_10 \
ILLUMINACLIP:/sw/bioinfo/trimmomatic/0.39/snowy/adapters/TruSeq3-PE.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36
```

## Quality Check - Illumina Transcriptome data

## Mapping - Transcriptome and DNA

## Structural Annotation

## Function Annotation

## Differential Expression Analysis

# Loading modules
Module load bioinfo-tools
Module load FastQC