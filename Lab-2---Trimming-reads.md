
Trimming using skewer  
---

Author      |  Date
----------  |  ---------
Fang Liu and Meg Staton    |  07/26/2019


## Any thoughts? 

* Why trimming? 
* How does trimming work? 
* Advantages and disadvantages?

## Available software

* **Skewer**
  * [Website](https://github.com/relipmoc/skewer)
  * [Paper](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/1471-2105-15-182)
* **Trimmomatic**
  * [Website](http://www.usadellab.org/cms/?page=trimmomatic)
  * [Paper](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4103590/)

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

## Clean up directory

What have you got in your directory right now? Is it starting to look a bit busy? We won't be using the fastqc files anymore, so lets put them in a directory to make things tidier.

```
mkdir fastqc_results
mv *html fastqc_results
mv *zip fastqc_results
ls
```

## Skewer on one file

Let's use skewer to trim the raw reads (each run will take ~5 min). Load the skewer software into your working environment

```
module load skewer
```

Lets see the flags that we can use:
```
skewer --help
```

Run skewer with one sample. (You'll need a fasta file of your adapters for this. Not sure? [Try this page.](https://support.illumina.com/downloads/illumina-adapter-sequences-document-1000000002694.html)

```
skewer \
-x /lustre/haven/courses/EPP531-2019Su/raw_reads/adapters.fasta \
-l 30 \
-o 8-400 \
/lustre/haven/courses/EPP531-2019Su/raw_reads/8-400.chr1.fq 
```

### What did skewer do?

Skewer puts out a log file, named trimmed.log by default. Lets look at it

```
cat 8-400-trimmed.log
```

We can also look at the length of the reads in the original file and in the new file, to see how it has changed. I found [this code on Biostars](https://www.biostars.org/p/72433/) and it works great! Biostars and [Seqanswers](http://seqanswers.com/) are both great resources for getting help.

New trimmed file:

```
awk 'NR%4 == 2 {lengths[length($0)]++} END {for (l in lengths) {print l, lengths[l]}}' 8-400.chr1-trimmed.fastq | sort -n
```
Does it match the log file?

Original file:

```
awk 'NR%4 == 2 {lengths[length($0)]++} END {for (l in lengths) {print l, lengths[l]}}' ../raw_reads/8-400.chr1.fq | sort -n
```
What changed?

## Running all the files with a for loop

You could run these one by one, just like we did above. But if you have many samples, that gets impractical fast. Lets try building another for loop. 

Let's start off the same way as last time, building a for loop that only finds the files we want and prints their names.

```
for f in /lustre/haven/courses/EPP531-2019Su/raw_reads/*fq
do
echo $f
done
```

The skewer command is a bit more complex than fastqc. We need to have an output file name, which is based on the input file name but slightly different. We are going to use some handy commands (basename and sed) to extract the sample name from the file name so we can build the new output file name. In this case, basename will removing the path (removes '/lustre/haven/courses/EPP531-2019Su/raw_reads/') and then sed is using a regular expression to remove the part of the file name that isn't the sample name (ie removes '.chr1.fq'). Lets see how that works.

```
for f in /lustre/haven/courses/EPP531-2019Su/raw_reads/*fq
do 
base=$(basename $f | sed 's/.chr1.fq//g')
echo "base $base"
done
```

And now we are confident we have the filename and the sample name, so we can run skewer on each one. We'll also put the output log information into a file that has the sample name, too.

```
for f in /lustre/haven/courses/EPP531-2019Su/raw_reads/*fq
do 
base=$(basename $f | sed 's/.chr1.fq//g')
echo "working on $base"
skewer -x /lustre/haven/courses/EPP531-2019Su/raw_reads/adapters.fasta -l 30 -o $base $f >& $base.log
done
```

