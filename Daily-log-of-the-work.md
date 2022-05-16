### 29/3
Creating the project plan.

### 30/3
Setting up the structure of the wiki page, repository on Uppmax. Running quality check on Illumina reads of DNA.

### 1/4
Running quality check on PacBio DNA reads, Illumina DNA reads and Illumina transcriptomic data. Downloading the resulting files to the local computer to study them.

### 8/4
Running genome assembly on the PacBio DNA reads. Trimming of the Illumina transcriptome reads and quality check after that.

### 19/4
Performing the mapping of the assembled PacBio reads as a reference with the Illumina DNA reads with BWA, and converting the resulting files sam to bam files and sorting them for further analysis.

### 21/4
Running Pilon to correct the assembly.

### 22/4
Running Quast to evaluate the corrected assembly.

### 24/4
Running RepeatMasker to remove repeats in the corrected assembly. Running star to map the transcriptome with the DNA were repeats have been removed.

### 27/4
Running MultiQC to collect the quality check files from Illumina DNA, PacBio DNA, trimmed and untrimmed Illumina transcriptome data for a better overview. Re-running star in a correct way. Preparing for running Braker.

### 3/5
Running star again due to some trouble.

### 10/5
Doing structural annotation by running braker.

### 11/5
Doing functional annotation by running eggNOGmapper.

### 12/5
Sorting and indexing files from star. Running HTSeq to count reads mapping to genomic features.

### 13/5
Using DESeq2 in RStudio.

### Rest of the days
Writing README file, file structure and wiki.