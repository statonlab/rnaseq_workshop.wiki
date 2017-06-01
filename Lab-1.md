# Lab 1
In this lab, we will do the following:
* Each student will navigate to their own space on the Beacon file system and set up a directory to hold our course analysis
* Copy the data files into this directory
* Examine the quality of the data (FastQC, MultiQC)
* Trim the reads of adapter sequences and low quality bases (Skewer)


## Directory Set Up
Change to your own location for files
```
cd /lustre/medusa/$USER
mkdir rnaseq
cd rnaseq
mkdir raw_data
cd raw_data
```

Get data files

```
cp /lustre/medusa/proj/UT-TNEDU0031/raw_data/large_files .
```

*Get tiny dataset files*
```
cp /lustre/medusa/proj/UT-TNEDU0031/raw_data/*tiny.fastq .
```

## Quality Control
Create a analysis directory

```
mkdir analysis
cd analysis
```
Inside of analysis directory
```
mkdir 01_fastQC
cd 01_fastQC
```
FastQC analysis on each file

```
/lustre/medusa/proj/UT-TNEDU0031/software/FastQC/fastqc -o . ../../raw_data/*
```
*Tiny practice*
```
/lustre/medusa/proj/UT-TNEDU0031/software/FastQC/fastqc -o . ../../raw_data/earlyFlower-rep1.tiny.fastq
/lustre/medusa/proj/UT-TNEDU0031/software/FastQC/fastqc -o . ../../raw_data/lateFlower-rep1.tiny.fastq
```

