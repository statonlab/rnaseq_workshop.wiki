# BLAST
BLAST is one of the most common bioinformatic tools out there, and many biology students learn to run BLAST for individual or small sets of sequences via a web interface. You can scale up your BLAST runs significantly on an HPC.

## Log in and get data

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

BLAST has a number of possible programs to run depending on whether you have nucleotide or protein sequences:
* nucleotide query and nucleotide db - blastn
* nucleotide query and nucleotide db - tblastx (includes six frame translation of query and db sequences)
* nucleotide query and protein db - blastx (includes six frame translation of query sequences)
* protein query and nucleotide db - tblastn (includes six frame translation of db sequences)
* protein query and protein db - blastp

You can find out more about the parameters for each with the -help flag:
~~~
/lustre/medusa/proj/UT-TNEDU0031/software/ncbi-blast-2.6.0+/bin/blastp -help
~~~

## Protein vs Protein on the command line

Take a look at the head of each file and count the sequences in each file:
~~~
head Araport11_genes.201606.pep.fasta

head peach10.fasta
~~~	

Note that the files are in fasta format, even though they end if ".faa" instead of the usual ".fasta". This NCBI's way of denoting that this is a fasta file with amino acids instead of nucleotides.
	
How many sequences are in each one?
~~~
	grep -c '^>' cow.1.protein.faa
	grep -c '^>' human.1.protein.faa 
~~~
This grep command uses the c flag, which reports a count of lines with match to the pattern. In this case, the pattern is a regular expression, meaning match only lines that begin with a >.

This is a bit too big, lets take a smaller set for practice. Lets take the first two sequences of the cow proteins, which we can see are on the first 6 lines
~~~
	head -6 cow.1.protein.faa > cow.small.faa
~~~	
Now we can blast these two cow sequences against the set of human sequences. First, we need to tell blast about our database. BLAST needs to do some pre-work on the database file prior to searching. This helps to make the software work a lot faster. Use the makeblastdb  command:
~~~
	makeblastdb -in human.1.protein.faa -dbtype prot
	ls
~~~	
Note that this makes a lot of extra files, with the same name as the database plus new extensions (.pin, .psq, etc). To make blast work, these files, called index files, must be in the same directory as the fasta file.

Now we can run the blast job. We will use blastp, which is appropriate for protein to protein comparisons.
~~~
	blastp -query cow.small.faa -db human.1.protein.faa -out cow_vs_human_blast_results.txt
~~~	
Take a look at the results in nano. Note that there can be more than one match between the query and the same subject. These are referred to as high-scoring segment pairs (HSPs).

Lets also take a look at the help pages. Unfortunately there are no man pages (those are usually reserved for shell commands, but some software authors will provide them as well), but there is a text help output
~~~
	blastp -help
~~~	
To scroll through slowly
~~~
	blastp -help | less
~~~	
To quit the less screen, press the q key.

Parameters of interest: `-evalue` ( Default is 10?!?) and `-outfmt`

Lets get only very meaningful matches with a different output format:
~~~
	 blastp \
	 -query cow.small.faa \
	 -db human.1.protein.faa \
	 -out cow_vs_human_blast_results.tab \
	 -evalue 1e-5 \
	 -outfmt 7
~~~
Check out the results with nano.

Tab delimited has these default columns:
~~~
	qseqid 		Query sequence ID
	sseqid		Subject (ie DB) sequence ID
	pident		Percent Identity across the alignment
	length 		Alignment length
	mismatch 	# of mismatches
	gapopen 	Number of gap openings
	qstart 		Start of alignment in query
	qend 		End of alignment in query 
	sstart 		Start of alignment in subject
	send		End of alignment in subject
	evalue 		E-value
	bitscore	Bit score
~~~
I find it very useful to add in the subject sequence description to the tabular output. If you go through help some more, you will find that you can decide which types of output you would like in the tab delimited file and what order they should be in. For example:
~~~
	blastp \
	-query cow.small.faa \
	-db human.1.protein.faa \
	-out cow_vs_human_blast_results.tab \
	-evalue 1e-5 \
	-outfmt "7 std stitle" 
~~~
Lets try a medium sized data set next
~~~	
	head -203 cow.1.protein.faa > cow.medium.faa
~~~	 
What size is this db?
~~~
	grep -c '^>' cow.medium.faa 
~~~	
Lets run the blast again, but this time lets not have the comment lines, and lets return only the best hit for each query. 
~~~
	blastp \
	-query cow.medium.faa \
	-db human.1.protein.faa \
	-out cow_vs_human_blast_results.tab \
	-evalue 1e-5 \
	-outfmt "6 std stitle" \
	-max_target_seqs 1
~~~	
##Protein vs Protein - submitting a job to Newton with threads

Lets write a script to submit a large BLAST job on newton. Since it is large and we don't want to wait for it to finish, we can write a newton submission script

	nano newton_threaded_blast.qsh

Inside this file put:
~~~
#$ -N blast
#$ -q medium*
#$ -cwd
#$ -pe threads 8
#$ -S /bin/bash
module switch intel-compilers/2016u3
module load blast
blastp \
-query cow.medium.faa \
-db human.1.protein.faa \
-out cow_vs_human_blast_results.THREADED.tab \
-evalue 1e-5 \
-outfmt "6 std stitle" \
-num_threads 8
~~~	

Now run:

~~~
	qsub newton_threaded_blast.qsh
~~~

Note - this is limited by the number of cores per node. Check out the [newton technical details page](https://newton.utk.edu/doc/Documentation/Systems/). You can't request more threads than there are cores in a single machine.
	
As soon as we learn some biopython, we can split the query file into multiple segments and run this as a parallel job instead of a threaded job! That's coming up soon.