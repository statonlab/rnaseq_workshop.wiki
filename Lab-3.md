This is a very brief introduction to transcriptome assembly, I cover it more thoroughly in my full class with [this lecture](https://github.com/mestato/epp622/blob/master/Lesson16-TranscriptomeAssembly.pdf), in case you are interested in checking out the slides.

## Set Up
We will need slightly more memory to run a *de novo* assembly, so lets request an interactive session with 7Gb of RAM
```
  qsub -I -l mem=7gb,walltime=2:00:00
```

Navigate to our directory that holds all the analyses. Lets create a folder for this analysis
```
  cd /lustre/medusa/$USER/rnaseq/analysis
  mkdir 06_trinity
  cd 06_trinity
```

And lets link to a data file
```
  ln -s ../02_skewer/earlyFlower-rep1.tiny.fastq-trimmed.fastq .
```

Trinity needs some extra commands to set up the environment correctly to run. You'll need to run these commands to get our install to work:
```
  module load java/1.8.0_45
  PATH=$PATH:/lustre/medusa/proj/UT-TNEDU0031/software/bowtie2-2.3.2-legacy/
```
The first command tells Beacon that we need to use Java version 1.8. The second command tells your shell where to find the Bowtie2 software, which Trinity will use as part of its computation.

## Run
Lets find out more information about the software and its parameters by running it with no arguments:
```
  /lustre/medusa/proj/UT-TNEDU0031/software/Trinity-v2.4.0/Trinity
```

There are a number of required parameters.
* `--seqType`       :type of reads: ( fa or fq )
*  `--max_memory`       :suggested max memory to use by Trinity where limiting can be enabled. (jellyfish, sorting, etc)
* `--single`   :file of reads


There is also the below optional parameter.

*`--CPU`                      :number of CPUs to use, default: 2

We only have 1 CPU each, so we'll set this as well.


Now that we have figured out all our parameters, so lets run the assembly software. 
```
  /lustre/medusa/proj/UT-TNEDU0031/software/Trinity-v2.4.0/Trinity \
  --seqType fq \
  --max_memory 7G \
  --CPU 1 \
  --single earlyFlower-rep1.tiny.fastq-trimmed.fastq
```

This will take up to 30 minutes to run.

## Explore Results
The assembled sequences will be put into a Fasta file located at ```./trinity_out_dir_copy/Trinity.fasta```.  Execute this quick one line command to check the number of seqeunces in the file:
```
grep -c '^>' ./trinity_out_dir_copy/Trinity.fasta
```