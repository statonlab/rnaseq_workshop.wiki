# Counting mapped reads
After mapping the reads, we need to know how many reads are mapped to each gene (i.e. what is the gene expression?) 

## Software
[HTSeq Count](https://htseq.readthedocs.io/en/release_0.11.1/count.html) - HTSeq is actually a python package that provides functions to process data from high-throughput sequencing in all sorts of interesting ways. It also comes with a few scripts for common tasks, including this one.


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

## Clean up your directory 
```
mkdir STAR
mv *sam STAR
mv *Log* STAR
ls
```

## 
### Required and optional arguments in htseq

* Required: `htseq-count [options] alignment_file gff_file`

* Options: 
  * `--format`: type of alignment_file data
  * `--order`: sorting order of alignment_file
  * `--stranded`: whether the data is from a strand-specific assay
  * `--type`: feature type (3rd column in gff_file) to be used
  * `--idattr`: GFF attribute to be used as feature ID


### To extract counts from one sorted bam file

```
module load htseq

htseq-count --format=bam \
--order=pos \
--stranded=no \
--type=gene \
--idattr=gene_id \
../../RNASeq_lab_I/analysis/alignment_STAR/alignment_output/DRR016140_Aligned.sortedByCoord.out.bam \
../../RNASeq_lab_I/raw_data/Arabidopsis_thaliana.TAIR10.28.gtf \
> DRR016140.counts.txt
```
