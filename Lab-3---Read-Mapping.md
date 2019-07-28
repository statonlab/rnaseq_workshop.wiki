# Mapping trimmed reads to reference genome
After trimming the adaptors and cleaning up low quality reads, we want to know what genomic regions these reads are from and what genes they are aligned to. 

## Software
[STAR - Spliced Transcripts Alignment to a Reference](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3530905/)
[STAR2.5.3 manual](http://labshare.cshl.edu/shares/gingeraslab/www-data/dobin/STAR/Releases/FromGitHub/Old/STAR-2.5.3a/doc/STARmanual.pdf)

## Log in and do checks

First log in to the ACF and go to your home directory. Commands can be found at the bottom of [the course homepage](https://github.com/statonlab/rnaseq_workshop/wiki).

### Location check
Check to make sure you are in your directory by using the command for 'print working directory':

`pwd`

This should return:

`/lustre/haven/courses/EPP531-2019Su/youruserid`

### Login node check

No one should be on a login node for this exercise. See what computer you are on:
`uname -a`

If it does not say "login" anywhere in the name, you are good. Otherwise, you need to run the qsub command!

## Mapping reads with STAR
Basic STAR workflow consists of 2 steps:

1. Generating genome indexes files.       
In this step user supplied the reference genome sequences (FASTA files) and annotations (GFF file), from which STAR generate genome indexes that are utilized in the 2nd (mapping) step. The genome indexes are saved to disk and need only be generated once for each genome/annotation combination. 

2. Mapping reads to the genome.           
In this step user supplies the genome files generated in the 1st step, as well as the RNA-seq
reads (sequences) in the form of FASTA or FASTQ files. STAR maps the reads to the genome,
and writes several output files, such as alignments (SAM/BAM), mapping summary statistics,
splice junctions, unmapped reads, signal (wiggle) tracks etc.

Now, let's start mapping. Load the STAR software into your working environment
```
module load star
```
### Generate genome indexes files

First, we need to create a folder to store the index files
```
mkdir ./STAR_idx
```
Next, we use our genome `Ppersica_v2.0_chr1.fa` and annotation `Ppersica_2.0_chr1.genes.gff3`
```
STAR \
--runMode genomeGenerate \
--genomeDir ./STAR_idx \
--genomeFastaFiles /lustre/haven/courses/EPP531-2019Su/genome/Ppersica_v2.0_chr1.fa \
--runThreadN 1 \
--sjdbGTFfile /lustre/haven/courses/EPP531-2019Su/genome/Ppersica_2.0_chr1.genes.gff3 \
--sjdbGTFtagExonParentTranscript Parent \
--sjdbOverhang 49
```
_--runMode_ genomeGenerate option directs STAR to run genome indices generation job. 

_--genomeDir_ specifies path to the directory (henceforth called ”genome directory” where the
genome indices are stored. This directory has to be created (with mkdir) before STAR run
and needs to writing permissions. The file system needs to have at least 100GB of disk space
available for a typical mammalian genome. It is recommended to remove all files from the
genome directory before running the genome generation step. This directory path will have to
be supplied at the mapping step to identify the reference genome.

_--genomeFastaFiles_ specified one or more FASTA files with the genome reference sequences.
Multiple reference sequences (henceforth called chromosomes) are allowed for each fasta file.            
_--runThreadN_ option defines the number of threads to be used for genome generation, it has
to be set to the number of available cores on the server node.     
  
_--sjdbGTFfile_ specifies the path to the file with annotated transcripts in the standard GTF
format. STAR will extract splice junctions from this file and use them to greatly improve
accuracy of the mapping. While this is optional, and STAR can be run without annotations,
using annotations is highly recommended whenever they are available.   
         
_--sjdbOverhang_ specifies the length of the genomic sequence around the annotated junction
to be used in constructing the splice junctions database. Ideally, this length should be equal
to the ReadLength-1, where ReadLength is the length of the reads. For instance, for Illumina
2x100b paired-end reads, the ideal value is 100-1=99. In case of reads of varying length, the
ideal value is max(ReadLength)-1. In most cases, the default value of 100 will work as
well as the ideal value.

In addition, for GFF3 formatted annotations you need to use
--sjdbGTFtagExonParentTranscript Parent. In general, for --sjdbGTFfile files STAR only
processes lines which have --sjdbGTFfeatureExon (=exon by default) in the 3rd field (column). The exons are assigned to the transcripts using parent-child relationship defined by the
--sjdbGTFtagExonParentTranscript (=transcript id by default) GTF/GFF attribute.

You can take a look at the gff file
```
head /lustre/haven/courses/EPP531-2019Su/genome/Ppersica_2.0_chr1.genes.gff3
```
The third column defines genomic regions of gene, mRNA, exon, five_prime_UTR, CDS... `--sjdbGTFtagExonParentTranscript Parent` will only take the gene into account. 

### Mapping reads to the reference genome