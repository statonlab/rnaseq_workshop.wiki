- make a directory ``01_fastQC``

```
mkdir 01_fastQC

```
- change to 01_fastQC work directory

```
cd 01_fastQC

```
- fastQC analysis

```
/lustre/medusa/proj/UT-TNEDU0031/software/FastQC/fastqc -o . ../raw_data/lateFlower-rep1.tiny.fastq
/lustre/medusa/proj/UT-TNEDU0031/software/FastQC/fastqc -o . ../raw_data/earlyFlower-rep1.tiny.fastq 
```


