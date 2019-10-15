# Statistics Material

(Special material for EPP 531 Statistical Genomics 2019)

* [[RNASeq Statistics Day 1]] - project design, normalization, exploring data
* [[RNASeq Statistics Day 2]] - testing for differential gene expression



# Welcome to the RNAseq short course!

The purpose of this wiki page is to provide a resource for students and instructors in the RNASeq workshop. 

Catalog Information: EPP 531-005 85366

Dates: July 29th-August 2nd, 9am-12pm

Location: Ag Campus, PBB 113

For enrolled students, please read **[the syllabus](https://github.com/statonlab/rnaseq_workshop/blob/master/2019/EPP531-2019-RNASeq-syllabus-version1.pdf)**, which includes important information on **attendance and grading**.

## Videos

[Day 1](https://youtu.be/4BvnTdAbAVc)

[Day 1 Linux Review](https://youtu.be/oTkpBQKkJAM)

[Day 2](https://youtu.be/WJ3KSwy_Cw0)

[Day 3](https://youtu.be/IHMR79XZsLc)

[Day 4](https://youtu.be/OJWpys1ATog)

[Day 5](coming soon)



## Introduction
This workshop is designed to provide a general overview to RNA sequencing data analysis.  Our goal is to provide you with sufficient knowledge to start from raw next generation RNA sequencing data and perform trimming, mapping, visualization, assembly tasks and to identify differentially expressed genes between data sets.  The course runs for 5 days.  Topics covered includes: basics of RNASeq, transcriptome project design, quality assessment of reads, trimming of the data, mapping to a reference genome, transcriptome assembly, visualizing read alignments, functional annotation of genes, counting  reads per gene, and differential gene expression.

## Software
As we will discuss in the course, there are many viable options for almost every step of processing RNA reads. We've picked what we consider to be respected community standards with solid results for eukaryotic mRNA sequenced by an Illumina platform.

* [FastQC](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/) - Examine read quality metrics
* [Skewer](https://github.com/relipmoc/skewer) - Trim adapters and low quality bases from reads
* [STAR](https://github.com/alexdobin/STAR) - Map reads to reference genome
* [samtools](http://www.htslib.org/) - Manipulate sam/bam files, light weight alignment viewer
* [IGV](https://www.broadinstitute.org/igv/) - Sophisticated alignment viewer
* [HTseq-count](http://www-huber.embl.de/users/anders/HTSeq/doc/count.html) - Quantify reads per feature (ie gene)
* [DESeq2](http://www.bioconductor.org/packages/release/bioc/html/DESeq2.html) - Statistical testing of differential gene expression
* [BLAST](http://www.ncbi.nlm.nih.gov/BLAST/blast_program.shtml) - Search reads against a sequence database for sequence similarity 

## Prerequisites
It is recommended that everyone have basic linux experience and a basic understanding of RNA from a biological perspective and RNA sequencing from a laboratory perspective.

**Students are responsible for bringing their own laptop to class each day.**

## Instructors
This course has been designed and will be taught by a group of students, staff and faculty at UT:
* [Meg Staton](http://taes.utk.edu/dynamic/show_person.asp?which=6491), Assistant Professor, Entomology and Plant Pathology
* [Nicholas Csercsevits](https://www.jics.utk.edu/personnel?name=nickcser), Joint Institute for Computational Sciences (JICS)
* Abdullah Almsaeed, Research Associate in Web and Mobile Development, Entomology and Plant Pathology
* Matt Huff, Research Associate in Bioinformatics, Entomology and Plant Pathology
* Fang Liu, PhD student in Entomology and Plant Pathology
* Jiali Yu, PhD student in Genome Science and Technology

## Code of Conduct
This workshop is a community event intended for networking and collaboration as well as learning. We value the participation of every member of the scientific community and want all attendees to have an enjoyable and fulfilling experience. Accordingly, all attendees are expected to show respect and courtesy to other attendees throughout the workshop. To make clear what is expected, everyone taking part —instructors, helpers, organizers, and learners—is required to conform to the [[Code of Conduct]]. Any concerns should be emailed directly to Meg Staton. 

## Course data
This demo will use some reads from Jiali Yu's PhD project, which centers around the understanding of how trees enter, maintain and exit winter dormancy. This data is not yet in a public database. If you are following the materials outside the course sessions, feel free email Meg for a copy.

## Schedule


### Monday

Goals for Monday
* to understand grading and learning environment for the course
* to understand the power and utility of high performance computational systems by seeing a BLAST example
* for everyone to have a working account on the ACF and access to the class project directory
* to develop (or review) basic usage of the Linux command line

| Material | Instructor |
| ---       | --- |
| 9:00am - [Introduction (Slides)](https://github.com/statonlab/rnaseq_workshop/blob/master/2019/2_basics.pdf) and [Syllabus](https://github.com/statonlab/rnaseq_workshop/blob/master/2019/EPP531-2019-RNASeq-syllabus-version1.pdf) | Meg Staton |
| 9:30am - Overview of the ACF | Nick Csercsevits |
| 10:00 - [[Log onto the ACF (Lab)]] | Meg Staton |
| 10 minute Break | | 
| 10:30 - [[BLAST (Lab)]] | Meg Staton |
| 11:00 - [[Linux Review]] | Abdullah Almsaeed |

HW: Send me the first ten lines of the `cow_vs_human_medium_blast_results.tab` file from the end of the blast lesson.

**1:30pm - Bonus help session for anyone still struggling with linux command line. PBB 154**

### Tuesday
Goals for Tuesday
* Understand why quality assessment of reads matters and what metrics are important.
* Understand the reasons why read trimming may be needed and when it isn't.
* Learn to perform quality assessment and trimming of reads.
* Become comfortable moving around in a Linux filesystem.

| Material | Instructor |
| ---       | --- |
| 9:00 - Finish [[BLAST (Lab)]] | Meg Staton |
| 9:20 - [Slides - Workflow Overview and Quality Assessment](https://github.com/statonlab/rnaseq_workshop/blob/master/2019/3_workflow_QC.pdf) | Meg Staton |
| 9:50 - [[Lab 1 - Directory set up, quality assessment, transferring files]] | Meg Staton  |
| 10 minute break | | 
| 10:45 - [Slides - Trimming](https://github.com/statonlab/rnaseq_workshop/blob/master/2019/3.5_trimming.pdf) | Meg Staton |
| 11:00 - [[Lab 2 - Trimming reads]] | Fang Liu |
| 11:30 - [Filesystem practice slides](https://github.com/statonlab/rnaseq_workshop/blob/master/filesystem.pdf) and [lab](https://github.com/statonlab/rnaseq_workshop/wiki/Filesystem-practice-lab-material.md) | Fang Liu |

HW: Email your 8-400 fastqc file to mstaton1@utk.edu.

### Wednesday
Goals for Wednesday
* Understand the general algorithm behind read mapping and how to use a read mapping software program on the command line
* Apply basic principles of experimental design to evaluate a transcriptome project
* Visualize reads mapped to a genome and use that visualization to evaluate if read mapping was successful

| Material | Instructor |
| ---       | --- |
| 9:00 [Slides - Read Mapping](https://github.com/statonlab/rnaseq_workshop/blob/master/2019/4.5_readMapping.pdf) | Meg Staton | 
| 9:30 [Slides - When Read Mapping Fails](https://github.com/statonlab/rnaseq_workshop/blob/master/RNASeqPowerpoint.pptx) | Matt Huff |
| 9:40 [[Lab 3 - Read Mapping]] | Meg Staton |
| while waiting for mapping [Slides - Sam, Bam, Cram Formats](https://github.com/statonlab/rnaseq_workshop/blob/master/2019/5_sambamcram.pdf) | Meg Staton |
| 10 minute break | | 
| 11:00 [Slides - Visualization](https://github.com/statonlab/rnaseq_workshop/blob/master/Lab4_Visualization.pptx) | Matt Huff |
| 11:30 [[Lab 4 - Visualization]] | Matt Huff |

HW:

_Enrolled students: Take a screen shot of a gene with mapped reads in IGV and email to mstaton1@utk.edu_

Paper from Class:
[The fractured landscape of RNA-seq alignment: the default in our STARs](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6007662/)

### Thursday
| Time     | Material | 
| ---      | ---       | 
| Possible answer to different bam size file riddle? | | 
| 9:00 - [Slides - Counting Reads, Reproducibility and Bash Scripts](https://github.com/statonlab/rnaseq_workshop/blob/master/2019/HTSeq%20Slides.pdf) | Meg Staton | 
| 9:30 - [[Lab 5 - Counting Reads]] | Meg Staton | 
| 10:15 [Slides - Transcriptome Project Design ](https://github.com/statonlab/rnaseq_workshop/blob/master/2019/4_projectDesign.pdf) | Meg Staton |
| Break | | 
| [Slides - Differential Gene Expression](https://github.com/statonlab/rnaseq_workshop/blob/master/5_DEG.pdf) | Fang Liu | 
| [[Intro to R]] | Meg Staton |

_Enrolled students: Email a screenshot of RStudio.

**Bonus Lessons:**
* [Slides for Transcriptome Assembly](https://github.com/statonlab/rnaseq_workshop/blob/master/6_TranscriptomeAssembly.pdf)
* [[Lab 7 - Transcriptome Assembly]]
* Introduction to R: [part I](https://github.com/statonlab/rnaseq_workshop/blob/master/R-intro-MC/R-intro-I.Rmd)
* Introduction to R: [part II](https://github.com/statonlab/rnaseq_workshop/blob/master/R-intro-MC/R-Intro-II.Rmd)

### Friday
| Time     | Material | Instructor |
| ---      | ---       | --- |
| [[Lab 7 - Differential Gene Expression]] | Meg Staton |
| [[Lab 8 - Scaling Up: how to run batch jobs]] | Matt Huff |
| [Slides - Scaling Up: How to Run Batch Jobs](https://github.com/statonlab/rnaseq_workshop/blob/master/Lab8_ScalingUp.pptx) | Matt Huff |
| [Lab 9 - GO Enrichment](https://github.com/statonlab/rnaseq_workshop/blob/master/2019/9_GOenrichment.pdf) | Jiali Yu |

_Enrolled students: Email the PCA plot from DESeq2 to mstaton1@utk.edu_

## Log in Info

Log in to ACF:

   `   ssh yourusername@duo.acf.tennessee.edu`

---

Qsub to the Debug Queue:

`qsub -I -A ACF-UTK0085 -q debug -l walltime=1:00:00,nodes=1:ppn=1,naccesspolicy=singleaccount`

---

Change to your directory for the class on ACF:

`cd /lustre/haven/courses/EPP531-2019Su/youruserid`

---

After qsub, if you have problems with line wrappings, try

`resize`


## Previous semester materials

[[2017 course home page]]
