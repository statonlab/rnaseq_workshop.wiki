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

### Required and optional arguments in htseq

* Required: `htseq-count [options] alignment_file gff_file`

* Options: 
  * `--format`: type of alignment_file data
  * `--order`: sorting order of alignment_file
  * `--stranded`: whether the data is from a strand-specific assay
  * `--type`: feature type (3rd column in gff_file) to be used
  * `--idattr`: GFF attribute to be used as feature ID


### To extract counts from one sorted bam file

Load HTSeq.
```
module load htseq
```
```
module load pysam
```

And run the htseq-count script on one of your bam files:

```
htseq-count \
--format=bam \
--order=pos \
--stranded=no \
--type=gene \
--idattr=ID \
8-400Aligned.sortedByCoord.out.bam \
../genome/Ppersica_2.0_chr1.genes.gff3 \
> 8-400.counts.txt
```

Lets look at the output:
```
head 8-400.counts.txt
nano 8-400.counts.txt
```
The reads that aren't mapped to features are in special categories listed at the end of the file. How many reads are not mapped to a feature?

What reasons can you think of that reads map outside a gene feature?


### Turn it into a script

We are going to open a file for editing with nano. Bash scripts usually have a .sh suffix. Lets do another of our sequence files.
```
nano htseq.sh
```

In this file we are going to put our command.
```
htseq-count \
--format=bam \
--order=pos \
--stranded=no \
--type=gene \
--idattr=ID \
8-800Aligned.sortedByCoord.out.bam \
../genome/Ppersica_2.0_chr1.genes.gff3 \
> 8-800.counts.txt
```

Save the file with Ctrl-O and then exit with Ctrl-X. To execute our script, we can use bash.
```
bash htseq.sh
```

Did you get the expected results?

You can also put comments in a scripts. These are super useful! Its basically a note back to yourself or another person that the computer will ignore. Comments in bash shell scripts are denoted by putting a # at the front of the line. Lets add some comments to our script.

```
nano htseq.sh
```

Let's add this to the top of the file.
```
# This script runs htseq-count on the 8-800 file
```

Save and exit, then run again. Does it do anything differently?

### For Loop to do all the files!
```
module load htseq
module load pysam

for f in *bam
do
base=$(basename $f | sed 's/Aligned.sortedByCorrd.out.bam//g')
echo $base
htseq-count \
--format=bam \
--order=pos \
--stranded=no \
--type=gene \
--idattr=ID \
$f \
../genome/Ppersica_2.0_chr1.genes.gff3 \
>$base.counts.out
done
```

For loops can also be put in files! Lets alter our htseq.sh script by replacing the single file htseq command with this for loop.