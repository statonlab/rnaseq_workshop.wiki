# BLAST
BLAST is one of the most common bioinformatic tools out there, and many biology students learn to run BLAST for individual or small sets of sequences via a web interface: [you can find a quick overview of web BLAST here](http://www.bradfordcondon.com/2017/05/03/remoteBlast/). You can scale up your BLAST runs significantly on an HPC.  Most wet-lab scientists use NCBI's web-based BLAST:  

## Get data

Lets set up a new analysis inside our analysis folder.
```
mkdir 07_blast
cd 07_blast
```

Lets use some peach genes to run BLAST. Lets start with some proteins. We'll start with a set of 10 proteins to make it fast:
```
head -95 /lustre/medusa/proj/UT-TNEDU0031/genome/Ppersica_298_v2.1.protein_primaryTranscriptOnly.fa > peach10.fasta
```

What should we blast them against? One option might be Arabidopsis proteins, since Arabidopsis is one of the best annotated and molecularly characterized plants. We can use the wget command to download data from a web address, in this case, all the Arabidopsis proteins from TAIR (The Arabidopsis Information Portal).
```
wget https://www.arabidopsis.org/download_files/Sequences/Araport11_blastsets/Araport11_genes.201606.pep.fasta.gz
```

This file is compressed. We can easily decompress it with gunzip:
```
gunzip Araport11_genes.201606.pep.fasta.gz
```
Take a look at the head of each file and count the sequences in each file:
```
head Araport11_genes.201606.pep.fasta
grep -c '^>' Araport11_genes.201606.pep.fasta
head peach10.fasta
grep -c '^>' peach10.fasta
```
---	
> Grep?
> Grep is short had for "globally search a regular expression and print". So what exactly is a regular expression? Well, its a formal language to define search patterns. In this case, we are asking to search for lines that begin with (the ^ symbol) a greater than sign. Regular expressions (also known as regex) are extremely powerful, and if you are going to be doing a lot of file manipulation and data science, worth learning more about!
---


## Protein vs Protein on the command line

BLAST has a number of possible programs to run depending on whether you have nucleotide or protein sequences:
* nucleotide query and nucleotide db - blastn
* nucleotide query and nucleotide db - tblastx (includes six frame translation of query and db sequences)
* nucleotide query and protein db - blastx (includes six frame translation of query sequences)
* protein query and nucleotide db - tblastn (includes six frame translation of db sequences)
* protein query and protein db - blastp

You can find out more about the parameters for each with the `-help` flag:
```
/lustre/medusa/proj/UT-TNEDU0031/software/ncbi-blast-2.6.0+/bin/blastp -help
```

Now we can blast these ten peach sequences against the full set of Arabidopsis sequences. First, BLAST needs to do some pre-work (indexing) on the database file prior to searching. This helps to make the software work a lot faster. Use the `makeblastdb` command:
```
/lustre/medusa/proj/UT-TNEDU0031/software/ncbi-blast-2.6.0+/bin/makeblastdb -in Araport11_genes.201606.pep.fasta -dbtype prot
ls
```	
Note that this makes a lot of extra files, with the same name as the database plus new extensions (.pin, .psq, etc). To make blast work, these files, called index files, must be in the same directory as the fasta file.

Now we can run the blast job. We will use blastp, which is appropriate for protein to protein comparisons.
```
/lustre/medusa/proj/UT-TNEDU0031/software/ncbi-blast-2.6.0+/bin/blastp -query peach10.fasta -db Araport11_genes.201606.pep.fasta -out peach10_vs_Araport11_results.txt
```	
Take a look at the results in nano. Note that there can be more than one match between the query and the same subject. These are referred to as high-scoring segment pairs (HSPs).
	
We've used the bare minimum of parameters, but there are many to consider. To scroll through the help pages slowly
```
/lustre/medusa/proj/UT-TNEDU0031/software/ncbi-blast-2.6.0+/bin/blastp -help | less
```	
To quit the less screen, press the q key.

Parameters of interest: `-evalue` ( Default is 10 - very lax!) and `-outfmt`

Lets get only very meaningful matches and a different output format:
```
/lustre/medusa/proj/UT-TNEDU0031/software/ncbi-blast-2.6.0+/bin/blastp \
-query peach10.fasta \
-db Araport11_genes.201606.pep.fasta \
-out peach10_vs_Araport11_results.e5.tab \
-evalue 1e-5 \
-outfmt 7
```

Check out the results with nano.

Tab delimited output has these default columns:

|Column name| Description| 
| --- | --- |
|qseqid|Query sequence ID|
|sseqid|Subject (ie DB) sequence ID|
|pident|Percent Identity across the alignment|
|length |Alignment length|
|mismatch |# of mismatches|
|gapopen |Number of gap openings|
|qstart |Start of alignment in query|
|qend |End of alignment in query |
|sstart |Start of alignment in subject|
|send|End of alignment in subject|
|evalue |E-value|
|bitscore|Bit score|
	
Lets run the blast again, but this time lets not have the comment lines, lets add some extra columns to the output, and lets return only the best hit for each query. 
```
/lustre/medusa/proj/UT-TNEDU0031/software/ncbi-blast-2.6.0+/bin/blastp \
-query peach10.fasta \
-db Araport11_genes.201606.pep.fasta \
-out peach10_vs_Araport11_results.e5best.tab \
-evalue 1e-5 \
-outfmt "6 std stitle" \
-max_target_seqs 1
```	
---
>HPC BLAST
>
>We have a newly developed software package available through Beacon - 
>[hpc blast](https://github.com/tpofofnt/HPC-BLAST). It will
>run thousands of query sequences against millions (or more) of database sequences utilizing 
>the computational resources in a very efficient way. However, its not quite ready for scientists
>to on their own. If you are interested in using, please contact the developers:
>
>Mitch Horton <mhorton5@utk.edu>
>
>Chad Burdyshaw <chadburdyshaw@utk.edu>
---
