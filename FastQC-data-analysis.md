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

