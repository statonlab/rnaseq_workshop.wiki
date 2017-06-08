## STAR genome mapping

The basic STAR workflow consists of 2 steps: 
1. Generating genome index files 
2. Mapping reads to the genome 

This 2 step process is very typical for short read mapping software.

### Generate genome indexes:
We need:   
* reference genome fasta: `Ppersica_298_v2.0.fa`   
* annotation file GFF/GTF: `Ppersica_298_v2.1.gene_exons.gff3`    

The reference was downloaded from [Phytozome](https://phytozome.jgi.doe.gov/pz/portal.html), and we put the peach genome v.2.0 in directory `/lustre/medusa/proj/UT-TNEDU0031/genome`. It turns out that peach is close enough to apricot to serve as a very good reference.

If you aren't already in your project directory, go there now.
```
cd /lustre/medusa/$USER/rnaseq
mkdir genomeDir
cd genomeDir
```

And now lets get a copy of the peach genome fasta file and the gff file.
```
ls /lustre/medusa/proj/UT-TNEDU0031/genome
cp /lustre/medusa/proj/UT-TNEDU0031/genome/Ppersica_298_v2.0.fa .
cp /lustre/medusa/proj/UT-TNEDU0031/genome/Ppersica_298_v2.1.gene_exons.gff3 .
```

Its always a good idea to take a peek at any file you've downloaded and make sure it meets your expectations as far as size and format. (Also, yes, we're aware that one file says v2.1 and one file says v2.0. I've checked phytozome twice and this appears to be the correct naming and the files match up.)
```
ls -lh *
head Ppersica_298_v2.0.fa
head Ppersica_298_v2.1.gene_exons.gff3
```

We will use the STAR package with the mode "genomeGenerate" to create our index files. Our peach genome is ~230Mb, and takes about 10 min to generate the index files.
```
/lustre/medusa/proj/UT-TNEDU0031/software/STAR-2.5.3a/STAR \
--runMode genomeGenerate \
--genomeDir . \
--genomeFastaFiles Ppersica_298_v2.0.fa \
--runThreadN 1 \
--sjdbGTFfile Ppersica_298_v2.1.gene_exons.gff3 \
--sjdbGTFtagExonParentTranscript Parent \
--sjdbOverhang 49
```

What do all those flags mean?
* `runMode genomeGenerate` - We want to generate index files for a genome.
* `genomeDir .` - We want to generate those new files in the current directory.
* `genomeFastaFiles Ppersica_298_v2.0.fa` - This is the name of the fasta file that holds the genome in fasta format.
* `runThreadN 1` - Use a single thread (ie CPU core) to run this job. (Increase if you have more resources!)
* `sjdbGTFfile Ppersica_298_v2.1.gene_exons.gff3` - This is the name of the gff file that holds the gene annotations.
* `sjdbGTFtagExonParentTranscript Parent` - For GFF3 formatted annotations we need to use this flag. If the annotation is in GTF format, we don't need it.
* `sjdbOverhang 49` - This should be set to read length - 1

For all software, its a good idea to read the manual and see which parameters should be used for your dataset. [Here's the STAR manual](https://github.com/alexdobin/STAR/blob/master/doc/STARmanual.pdf).



### Map reads to genome:
Lets create another analysis directory. From the analysis folder:
```
mkdir 04_star
cd 04_star
```

Now lets map the reads
```
/lustre/medusa/proj/UT-TNEDU0031/software/STAR-2.5.3a/STAR \
--genomeDir /lustre/medusa/$USER/rnaseq/genomeDir \
--readFilesIn ../02_skewer/earlyFlower-rep1.tiny.fastq-trimmed.fastq \
--runThreadN 1 \
--outFileNamePrefix earlyFlower-rep1.tiny.
```

This can be slow for large files. We are only using one processor. If you request more processors, this can be much faster! See NICS documentation for how to do this (or ask a TA). *Because our resources are limited for this workshop, please stick to one processor for today*.


This creates a lot of output files, check them out with ```ls```. A brief description of each can be found in the manual. For our purposes there are two important files. First, look at the `log.final.out` file:
```
cat earlyFlower-rep1.tiny.Log.final.out
```

Also, you'll notice the `.sam` file is much larger than the others. This is the file that holds the actual alignment information for each read.

At this point you would normally run each individual read file and generate the alignments for each. To save time, we are going to move on with just this file as an example. 


### Generate bam for visualization
At this point we get a SAM (Sequence Alignment/Map) format file which is a generic format for storing large nucleotide sequence alignments. SAM Tools provide various utilities for manipulating alignments in the SAM format, including sorting, merging, and indexing. [Here is the samtools manual](http://www.htslib.org/doc/samtools.html).
 
We need to use samtools to convert and sort the alignment file `.sam` to a binary file `.bam`. This is much smaller (saves space!) and easier for other software packages to quickly look up information.
```
/lustre/medusa/proj/UT-TNEDU0031/software/samtools-1.4.1/samtools sort \
earlyFlower-rep1.tiny.Aligned.out.sam \
-o earlyFlower-rep1.tiny.sorted.bam
```

Check out how much smaller the bam file is than the sam file:
```
ls -lh
```

And finally generate an index for sorted bam file:

```
/lustre/medusa/proj/UT-TNEDU0031/software/samtools-1.4.1/samtools index \
earlyFlower-rep1.tiny.sorted.bam
```

This creates an index file, which ends in `.bai` (**ba**m **i**ndex).

### Visualize with IGV

[IGV](https://www.broadinstitute.org/igv/) (Integrative Genomics Viewer), from the Broad Institute, is a high-performance visualization tool for interactive exploration of large, integrated genomic datasets. 

It can read in different file formats, [details are available on this web page](https://www.broadinstitute.org/software/igv/RecommendedFileFormats)

In this case, we will use:
* the reference genome (peach)
* a special index file for the reference genome
* the annotations for the reference genome in gff3 format
* the read alignment file, which must be a sorted BAM file
* an index file for the sorted BAM file  

To transfer the files, you have the same two options as earlier, FileZilla or scp. Here are the file locations if you are using FileZilla:
```
/lustre/medusa/$USER/rnaseq/genomeDir/Ppersica_298_v2.0.fa
/lustre/medusa/$USER/rnaseq/genomeDir/Ppersica_298_v2.1.gene_exons.gff3
/lustre/medusa/$USER/rnaseq/analysis/04_star/earlyFlower-rep1.tiny.sorted.bam
/lustre/medusa/$USER/rnaseq/analysis/04_star/earlyFlower-rep1.tiny.sorted.bam.bai
```

For secure copy, here are example commands to run on your terminal (after you have navigated to your Desktop or another location you would like the files to be):
```
scp yourusername@login.beacon.nics.utk.edu:/lustre/medusa/$USER/rnaseq/genomeDir/Ppersica_298_v2.0.fa .
scp yourusername@login.beacon.nics.utk.edu:/lustre/medusa/$USER/rnaseq/genomeDir/Ppersica_298_v2.1.gene_exons.gff3 .
scp yourusername@login.beacon.nics.utk.edu:/lustre/medusa/$USER/rnaseq/analysis/04_star/earlyFlower-rep1.tiny.sorted.bam .
scp yourusername@login.beacon.nics.utk.edu:/lustre/medusa/$USER/rnaseq/analysis/04_star/earlyFlower-rep1.tiny.sorted.bam.bai .
```

Now, we will visualize the mapping on IGV [download IGV](https://software.broadinstitute.org/software/igv/download):

Download and unzip IGV, then launch it.   

Files we need to upload to IGV:
```
Ppersica_298_v2.0.fa
Ppersica_298_v2.1.gene_exons.gff3
earlyFlower-rep1.tiny.Aligned.out.bam
earlyFlower-rep1.tiny.Aligned.out.bam.bai
```

### HTSeq counting
HTSeq is software to count reads that map within selected gene features. It requires the output of a read mapping software (`.sam` or `.bam` files) and a genome annotation (`.gff` file). 

First, create and enter the folder for this analysis.
```
mkdir 05_htseq
cd 05_htseq
```

HTSeq is a python script that requires a python module added to the environment to work.
```
module load python
```

Finally, run HTSeq. With this setting, the program will count the number of reads for each gene Name present in the gff file.

```
/lustre/medusa/proj/UT-TNEDU0031/software/HTSeq-0.7.2/scripts/htseq-count \
--format=sam \
--order=pos \
--stranded=no \
--type=gene \
--idattr=Name \
../04_star/earlyFlower-rep1.tiny.Aligned.out.sam \
../../genomeDir/Ppersica_298_v2.1.gene_exons.gff3 \
> earlyFlower-rep1.tiny.counts.txt 2> earlyFlower-rep1.tiny.out
```

The result is one count file per sample. Lets check it out:
```
head earlyFlower-rep1.tiny.counts.txt
tail earlyFlower-rep1.tiny.counts.txt
```