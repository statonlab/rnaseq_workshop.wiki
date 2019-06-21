# Welcome to the RNAseq short course!

The purpose of this wikipedia page is to provide a resource for students and instructors in the RNASeq workshop. 

Dates: June 12th-16th, 9:00am - 11:30am

Location: PBB 113

For enrolled students, please read **[the syllabus](https://github.com/statonlab/rnaseq_workshop/blob/master/EPP531-2017syllabus.pdf)**, which includes important information on **attendance and grading**.

## Videos
Thanks to all who attended the course. Unfortunately we had a failure in recording on the fourth day, but here are the videos for days 1-3 and the last day.

[Day 1 Video](https://youtu.be/-vQWMngAn1Q)

[Day 2 Video](https://youtu.be/-QLAw9Apdf0)

[Day 3 Video](https://youtu.be/1b2CCluEoiQ)

[Day 5 Video](https://youtu.be/fcr3Y7ZaUcw)



## Introduction
This workshop is designed to provide a general overview to RNA sequencing data analysis.  Our goal is to provide you with sufficient knowledge to start from raw next generation RNA sequencing data and perform trimming, mapping, visualization, assembly tasks and to identify differentially expressed genes between data sets.  The course runs for 5 days.  Topics covered includes: basics of RNASeq, transcriptome project design, quality assessment of reads , trimming of the data, mapping to a reference genome, transcriptome assembly, visualizing read alignments, functional annotation of genes, counting  reads per gene, and differential gene expression.

## Software
As we will discuss in the course, there are many viable options for almost every step of processing RNA reads. We've picked what we consider to be respected community standards with solid results for Illumina mRNA sequences derived from a eukaryote. 

* [FastQC](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/) - Examine read quality metrics
* [MultiQC](http://multiqc.info/) - Combine read quality metrics across libraries
* [Skewer](https://github.com/relipmoc/skewer) - Trim adapters and low quality bases from reads
* [STAR](https://github.com/alexdobin/STAR) - Map reads to reference genome
* [samtools](http://www.htslib.org/) - Manipulate sam/bam files, light weight alignment viewer
* [IGV](https://www.broadinstitute.org/igv/) - Sophisticated alignment viewer
* [HTseq-count](http://www-huber.embl.de/users/anders/HTSeq/doc/count.html) - Quantify reads per feature (ie gene)
* [DESeq2](http://www.bioconductor.org/packages/release/bioc/html/DESeq2.html) - Statistical testing of differential gene expression
* [Trinity](https://trinityrnaseq.github.io/) - Assemble reads into consensus transcripts
* [BLAST](http://www.ncbi.nlm.nih.gov/BLAST/blast_program.shtml) - Search reads against a sequence database for sequence similarity 

## Prerequisites
It is highly recommended that everyone have basic linux experience and a basic understanding of RNA from a biological perspective and RNA sequencing from a laboratory perspective.

**Students are responsible for bringing their own laptop to class each day.**


## Instructors
This course has been designed and will be taught by a group of students, staff and faculty at UT:
* [Meg Staton](http://taes.utk.edu/dynamic/show_person.asp?which=6491), Assistant Professor, Entomology and Plant Pathology
* [Bobby Whitten](https://www.nics.tennessee.edu/staff?name=whittenr), Group Leader of the User Assistance Group, National Institute for Computational Sciences (NICS)
* Abdullah Almsaeed, Research Associate in Bioinformatics, Entomology and Plant Pathology
* Ming Chen, PhD student in Genome Science and Technology
* Fang Liu, PhD student in Entomology and Plant Pathology
* Miriam Payá Milans, Post Doctoral Associate in Bioinformatics, Entomology and Plant Pathology
* Jiali Yu, PhD student in Genome Science and Technology

## Code of Conduct
This workshop is a community event intended for networking and collaboration as well as learning. We value the participation of every member of the scientific community and want all attendees to have an enjoyable and fulfilling experience. Accordingly, all attendees are expected to show respect and courtesy to other attendees throughout the workshop. To make clear what is expected, everyone taking part —instructors, helpers, organizers, and learners—is required to conform to the [[Code of Conduct]]. Any concerns should be emailed directly to Meg Staton. 

## Course data
This demo will use some reads from Jiali Yu's PhD project, which centers around the understanding of how trees enter, maintain and exit winter dormancy. This data is not yet in a public database but will be available on the NICS beacon system. If you are following the materials outside the course sessions, feel free email Meg for a copy.

## Logging in
Be sure to always move from the login node to an interactive session, so that we are not using too many resources on the login node. To begin each day, start by logging into the login node
```
ssh youruserid@beacon.nics.utk.edu
```
And then request an interactive session
```
qsub -I -A UT-TNEDU0031 -l walltime=2:30:00,nodes=1:shrdacc
```
## Schedule
Class ends at 11:30, but the instructors will have office hours until 12 to help students with their questions.

### Monday
| Time     | Material | Instructor |
| ---      | ---       | --- |
| 9:00am | [Slides - Introduction](https://github.com/statonlab/rnaseq_workshop/blob/master/1_welcome.pdf) and [Syllabus](https://github.com/statonlab/rnaseq_workshop/blob/master/EPP531-2017syllabus.pdf) | Meg Staton |
| 9:20am | NICs account set up | Bobby Whitten |
| 9:50am | [NICs Introduction](https://github.com/statonlab/rnaseq_workshop/blob/master/UT-TNEDU0031.pptx) | Bobby Whitten |
| 10:20am | [[Linux Review]] | Meg Staton and Abdullah Almsaeed |
 
**2pm - Bonus help session for anyone still struggling with linux command line. 118 PBB**

### Tuesday
| Time     | Material | Instructor |
| ---      | ---       | --- |
| 9:00am | [Slides - Basics of RNASeq](https://github.com/statonlab/rnaseq_workshop/blob/master/2_basics.pdf) | Meg Staton |
| 9:20am | [Filesystem Game](https://github.com/statonlab/rnaseq_workshop/blob/master/fsa.pdf) | Miriam Payá Milans |
| 9:50am | [Slides - Software Overview](https://github.com/statonlab/rnaseq_workshop/blob/master/SoftwareSlides.pdf) | Miriam Payá Milans |
| 10:10am | [[Lab 1]] - Directory set up, quality assessment, transferring files and trimming | Meg Staton and Fang Liu |

_Enrolled students: Email your multiqc file to mstaton1@utk.edu_

### Wednesday

| Time     | Material | Instructor |
| ---      | ---       | --- |
| 9:00am | [[Finish up Lab 1]] | Fang |
| 9:20am | [Slides - Transcriptome Project Design](https://github.com/statonlab/rnaseq_workshop/blob/master/4_projectDesign.pdf) | Meg Staton |
| 9:40am | [[Lab 2]] - Read Mapping, Visualization and Quantification | Meg Staton and Jiali Yu |


_Enrolled students: Take a screen shot of a gene with mapped reads in IGV and email to mstaton1@utk.edu_

### Thursday
| Time     | Material | Instructor |
| ---      | ---       | --- |
| 9:00am | [[Finish Up Lab 2]] - HTSeq | Meg Staton |
| 9:30am | Introduction to R: [part I](https://github.com/statonlab/rnaseq_workshop/blob/master/R-intro-MC/R-intro-I.Rmd) | Ming Chen |
| 10:45am | [[Lab 4]] - _In silico_ Functional Annotation | Meg Staton |

_Enrolled students: Email the contents of peach10_vs_Araport11_results.e5best.tab to mstaton1@utk.edu_

**Bonus Lessons:**
* [Slides for Transcriptome Assembly](https://github.com/statonlab/rnaseq_workshop/blob/master/6_TranscriptomeAssembly.pdf)
* [[Lab 3]] - Transcriptome Assembly 
* Introduction to R: [part II](https://github.com/statonlab/rnaseq_workshop/blob/master/R-intro-MC/R-Intro-II.Rmd)

### Friday
| Time     | Material | Instructor |
| ---      | ---       | --- |
| 9:00am | [Slides - Differential Gene Expression](https://github.com/statonlab/rnaseq_workshop/blob/master/5_DEG.pdf) | Meg Staton |
| 9:30am | [Lab 5](https://github.com/statonlab/rnaseq_workshop/blob/master/deseq2/DESeq2.Rmd) - Differential Gene Expression | Miriam Payá Milans |
| 11:00am | [[Lab 6]] - Scaling Up: how to run batch jobs | Meg Staton |

_Enrolled students: Email the PCA plot from DESeq2 to mstaton1@utk.edu_

## A thank you to our previous instructors:
* Arkadipta Bakshi, PhD student in Genome Science and Technology
* Jack Davitt, Research Associate in Bioinformatics, Entomology and Plant Pathology
* Ben Ernest, PhD Graduate Student, Genome Science and Technology
* Nathan Henry, Research Associate in Bioinformatics, Entomology and Plant Pathology
* Qidong Jia, PhD Graduate Student, Genome Science and Technology
* Thomas Lane, Research Associate in Bioinformatics, Entomology and Plant Pathology
* Punita Manga, PhD Graduate Student, Genome Science and Technology
* Geri Ragghianti, Newton System Administrator, Office of Information Technology
* Sagar Utturkar, PhD Graduate Student, Genome Science and Technology
* Ann Wells, PhD Graduate Student, Genome Science and Technology

## And special thanks to
[Albrecht von Arnim](http://gst.tennessee.edu/faculty/vonarnim.php), Associate Director of the Genome Science and Technology program and Associate Professor of Biochemistry and Molecular Biology, for conceiving of this course and providing leadership.

## Previous semester materials

[[2017 course home page]]
