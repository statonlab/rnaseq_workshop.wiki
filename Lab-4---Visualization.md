After running an alignment tool, you may be interested in visualizing how your reads align with your genome of interest. A popular tool for this job is Broad Institute's [Interactive Genome Viewer (IGV)](https://software.broadinstitute.org/software/igv/), a Java-based desktop application for viewing large, integrated genomics datasets. IGV supports a wide variety of data types, including the results of STAR Alignment. This Lab will teach you how to download IGV, how to load your data into IGV, and how to use IGV.

# Step 1: Index BAM files

IGV requires that any BAM files loaded into IGV must be sorted and indexed. You have already completed the first step, as part of Jiali's segment on alignment, so we will focus on indexing a file.

A BAM Index file, or BAI for short, is an external table of contents for its respective BAM file. This file contains no actual sequence data, instead containing the chromosome names for your organism of interest. On its own, a BAI file is useless, but with a corresponding BAM file, it allows programs to jump to a specific point in the BAM file without having to go through every other sequence in the file.

To index our bam files, run the following command:

```
module load samtools

for bam in /lustre/haven/courses/EPP531-2019Su/analysis/3_star/*.sorted.bam
do
 samtools index $bam
done
```

This process takes only a few seconds. You will only get a message if there are any errors, so the job will simply stop running if everything runs smoothly.

# Step 2: Download IGV

Go to IGV's [Download page](https://software.broadinstitute.org/software/igv/download), located in the menu on the left of the page, and download the IGV app for your brand of computer.

# Step 3: Copy Sequences, BAM, and Index Files

Since IGV is a desktop program, you will need to copy all of your files from the ACF to your personal computer. This is accomplished using the Secure Copy Protocol command, `scp`. Based on the Secure Shell Protocol (SSH) that allows you access to the ACF, SCP allows you to transfer files from one secure server to another, and back again.

## Copy Genome Sequence - SCP

Let's start by copying our sequence of interest from the ACF to your computer. In a new terminal window, I highly recommend going to a directory you can easily access, and running the above command within it. I usually create a new directory in my Downloads folder, and load the files there. If you aren't sure where this is in relation to your default folder on terminal, you can access it by doing this:

```
cd ~/Downloads
```

Once you are within your Downloads folder, run the following commands:

```
mkdir IGV_files
cd IGV_files

scp your_username@duo.acf.tennessee.edu:/lustre/haven/courses/EPP531-2019Su/genome/Ppersica_v2.0_chr1.fa .
```

## Copy Gene Annotation

It is a good idea to copy your genome's annotation file, as a way to contextualize your expression data with the location of the coding sequences:

```
scp your_username@duo.acf.tennessee.edu:/lustre/haven/courses/EPP531-2019Su/genome/Ppersica_2.0_chr1.genes.gff3 .
```

## Copy BAM files

Finally, we will copy the BAM files, and their corresponding index files, to this directory:

```
scp your_username@duo.acf.tennessee.edu:/lustre/haven/courses/EPP531-2019Su/analysis/3_star/*.bam*
```

This command uses two wildcard characters (*) to copy every file that contains ".bam", including the index files.