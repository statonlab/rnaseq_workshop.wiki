
Trimming using skewer  
---

Author      |  Date
----------  |  ---------
Fang Liu    |  07/26/2019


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
-o 8-400.chr1 \
/lustre/haven/courses/EPP531-2019Su/raw_reads/8-400.chr1.fq 
```

## For loop code if you are interested

```
```

