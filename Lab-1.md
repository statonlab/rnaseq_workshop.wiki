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
## Trimming

Inside analysis folder
```
mkdir 02_skewer
cd 02_skewer
```

Run Skewer for each file. We'll provide a fasta file with adapter sequences.
```
cd ../../raw_data
for file in *
do
        echo $file
        /lustre/medusa/proj/UT-TNEDU0031/software/skewer/skewer \
        -l 30 \
        -o ../analysis/02_skewer/$file \
        -x /lustre/medusa/proj/UT-TNEDU0031/software/adapters.fa \
        $file \
        >& \
        ../analysis/02_skewer/$file.out
done
```

*Tiny dataset practice - early file*

```
/lustre/medusa/proj/UT-TNEDU0031/software/skewer/skewer \
-l 30 \
-o earlyFlower-rep1 \
-x /lustre/medusa/proj/UT-TNEDU0031/software/adapters.fa \
../raw_data/earlyFlower-rep1.tiny.fastq \
>& \
earlyFlower-rep1.out
```

*Tiny dataset practice -late file*
```
/lustre/medusa/proj/UT-TNEDU0031/software/skewer/skewer \
-l 30 \
-o lateFlower-rep1 \
-x /lustre/medusa/proj/UT-TNEDU0031/software/adapters.fa \
../raw_data/lateFlower-rep1.tiny.fastq \
>& \
lateFlower-rep1.out
```
