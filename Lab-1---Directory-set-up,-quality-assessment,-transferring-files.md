## Software

[FastQC website](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/)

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

## Quality assessment of read files

Raw data is located in `/lustre/haven/courses/EPP531-2019Su/raw_reads`

Lets take a look:
` ls /lustre/haven/courses/EPP531-2019Su/raw_reads`

You should see 6 files:

* 8-400.chr1.fq - sample 8 at 400 hours of chill
* 8-800.chr1.fq - sample 8 at 800 hours of chill
* 9-400.chr1.fq - sample 9 at 400 hours of chill
* 9-800.chr1.fq - sample 9 at 800 hours of chill
* 10-400.chr1.fq - sample 10 at 400 hours of chill
* 10-800.chr1.fq - sample 10 at 800 hours of chill

Lets take one and look at the number of sequences. (Hint: There is a linux utility to count the number of characters, words, and lines in a file. Can you find it online? How would you use it to find the number of sequences in a fastq file?)
```
???
```

Next, lets look at the quality using the program fastqc. First, load the software with the module program:
```
module avail fastqc
module load fastqc
```

What happens if we run fastqc with no parameters?
```
fastqc
```

To get more useful information about the program its best to check the manual, but you can also use the -help flag.
```
fastqc -help
```

It's straightforward to run the command with a single file. We need to specify the output should be placed in this directory (the directory you are currently in.) To do this, we will use the flag '-o' and the '.' to indicate 'here'.

```
fastqc -o . /lustre/haven/courses/EPP531-2019Su/raw_reads/8-400.chr1.fq
```

Fastqc is a bit odd in the fact that it produces html output. We can't view this via terminal because it is text only. We'll need to transfer the files back to our laptops.

## Transfer files

To transfer the files, we'll be using the command SCP, which stands for secure copy.

[Slides on secure copy](https://github.com/statonlab/rnaseq_workshop/blob/master/2019/SCP.pdf)

Here's an example of an scp command, to be run from a terminal on your computer (not from the ACF terminal). IE, open a new terminal, and do not ssh. Navigate to your own laptop Desktop. Use the following command, but replace both instances of username with your own username.

```
scp username@datamover1.nics.utk.edu:/lustre/haven/courses/EPP531-2019Su/username/8-400.chr1_fastqc.html .
Open these files and see what kind of quality we have.
```

## Interpret the FASTQC output

[FASTQC homepage](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/)

[More info about random hexamer priming not being so random](https://sequencing.qcfail.com/articles/positional-sequence-bias-in-random-primed-libraries/)

## Process Multiple Files

We're going to use a for loop to run the same command on multiple files. If you are just learning Linux command line and/or programming for the first time, this might be too advanced. Thats ok! Just store it away as something you'll look up after you've got some more practice and in the meantime, copy and paste.

Let start by building a for loop that returns each fastq file.

```
for f in /lustre/haven/courses/EPP531-2019Su/raw_reads/*fq
do
echo $f
done
```

Now we can add a FastQC step and run it on each fastq file.

```
for f in /lustre/haven/courses/EPP531-2019Su/raw_reads/*fq
do
fastqc -o . $f
done
```

