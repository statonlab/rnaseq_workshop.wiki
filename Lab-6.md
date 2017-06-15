### Set up
Lets get some more files to work with
```
cd raw_data
cp /lustre/medusa/proj/UT-TNEDU0031/raw_data/more_small_files/*fastq .
```

### FastQC Example - simple for loop on an interactive terminal
```
cd ../analysis
mkdir 01_fastqc_loop
cd 01_fastqc_loop
```
Lets build a script (our first script!). Its best to start in small increments of function. First, lets write a loop to iterate over the files and print their names. In a file called fastqc_loop.sh, put:

```
for F in `ls /lustre/medusa/$USER/rnaseq/raw_data/*fastq`
do
        echo "Look at file F: $F"
done
```

Save the file and then we need to make it executable
```
chmod u+x fastqc_loop.sh
```
Now you can run it and see if it is working:
```
./fastqc_loop.sh
```

Now lets add the fastqc command and run it for each file.
```
for F in `ls /lustre/medusa/$USER/rnaseq/raw_data/*fastq`
do
	# echo "Look at file F: $F"
        /lustre/medusa/proj/UT-TNEDU0031/software/FastQC/fastqc -o . $F

done
```

You can see that all your files were processed, one by one.

### Another example of a loop script using STAR.
```
cd ../analysis
mkdir 04_star_loop
cd 04_star_loop
```
Lets build a new script. First, lets write a loop to iterate over the files and print their names. We'll also use the `basename` command for the first time, which returns the filename without the path attached. In a file called star_loop.sh, put:

```
for F in `ls /lustre/medusa/$USER/rnaseq/raw_data/*fastq`
do
	BASE=$( basename $F)

	echo "F $F"
	echo "BASE: $BASE"

done
```

Save the file and then we need to make it executable
```
chmod u+x star_loop.sh
```
Now you can run it and see if it is working:
```
./star_loop.sh
```
Now we can build the command to run the STAR job for each file.

```
for F in `ls /lustre/medusa/$USER/rnaseq/raw_data/*fastq`
do
	BASE=$( basename $F)

	echo "F $F"
	echo "BASE: $BASE"

	/lustre/medusa/proj/UT-TNEDU0031/software/STAR-2.5.3a/STAR \
	--genomeDir /lustre/medusa/$USER/rnaseq/genomeDir \
	--readFilesIn $F \
	--runThreadN 1 \
	--outFileNamePrefix $BASE

done
```

### Using the qsub system

HPC grids have a grid scheduler software - this allows you to submit tens to hundreds to thousands of jobs, then close your computer (ie not interactive!). This is a powerful system that gives individual researchers access to very large computational resources when they are needed.

Beacon schedules jobs on a individual node - so each job gets a really big computer with 16 cores and 256Gb RAM. You can write your command line to utilize all this computation resources (see documentation, look for flags relating to memory and threads). This is overkill for a simple fastqc, skewer or STAR job, but at the moment, we haven't figured out any way to do this more efficiently. We're working with JICS to hopefully come up with a solution.

Lets try this in a new directory:
```
cd analysis
mkdir 01_fastqc_qsub
cd 01_fastqc_qsub
```


First, create a file called file.txt with each file name, one per line. For example:
```
/nics/d/home/mstaton1/Poa_RNASeq/raw_data/miseq/R30HR1_S1_L001_R1_001.fastq.gz
/nics/d/home/mstaton1/Poa_RNASeq/raw_data/miseq/R30HR1_S1_L001_R2_001.fastq.gz
/nics/d/home/mstaton1/Poa_RNASeq/raw_data/miseq/R30HR2_S2_L001_R1_001.fastq.gz
/nics/d/home/mstaton1/Poa_RNASeq/raw_data/miseq/R30HR2_S2_L001_R2_001.fastq.gz
/nics/d/home/mstaton1/Poa_RNASeq/raw_data/miseq/R30HR3_S3_L001_R1_001.fastq.gz
```

Submission script to run fastqc on each file:
```
#PBS -l nodes=1,walltime=01:00:00
#PBS -t 1-120
#PBS -N fastqc

cd $PBS_O_WORKDIR

# get file name
INPUT=`awk 'NR==n' n=$PBS_ARRAYID filelist.txt`

echo "command: /nics/d/home/mstaton1/software/FastQC/fastqc -o . $INPUT"
NODE=`uname -a`
echo "node: $NODE"

/nics/d/home/mstaton1/software/FastQC/fastqc -o . $INPUT
```
