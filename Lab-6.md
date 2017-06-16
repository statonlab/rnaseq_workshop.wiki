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
Lets build a script (our first script!). Its best to start in small increments of function. First, lets write a loop to iterate over the files and print their names. Make a file called **fastqc_loop.sh**, put:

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

Now, run this script, you can see that all your files were processed, one by one.

```
./fastqc_loop.sh
```

### Another example of a loop script using STAR.
```
cd ../analysis
mkdir 04_star_loop
cd 04_star_loop
```
Lets build a new script. First, lets write a loop to iterate over the files and print their names. We'll also use the `basename` command for the first time, which returns the filename without the path attached. Make a file called **star_loop.sh**, put:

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

Beacon schedules jobs on a individual node - so each job gets a really big computer with 16 cores and 256Gb RAM. You can write a single command line to utilize all this computation resources (see documentation, look for flags relating to memory and threads). Or you can run a set of jobs, such as fastqc, skewer or STAR jobs, all on one node. Lets see an example of this.

Lets try this in a new directory:
```
cd analysis
mkdir 01_fastqc_qsub
cd 01_fastqc_qsub
```

Lets create a script that can communicate with the Beacon scheduler ( [Torque](http://docs.adaptivecomputing.com/torque/4-2-6/help.htm#topics/2-jobs/requestingRes.htm#size) ). Make a file called **fastqc.qsub** and put into it:
```
#PBS -S /bin/bash
#PBS -j oe
#PBS -l nodes=1
#PBS -l walltime=7:00

cd $PBS_O_WORKDIR

for F in `ls /lustre/medusa/mstaton1/rnaseq/raw_data/*fastq`
do
	BASE=$( basename $F)
	echo "file $F - ${HOSTNAME}" > $BASE.output
	/lustre/medusa/proj/UT-TNEDU0031/software/FastQC/fastqc -o . $F &
done

wait
```
Submit this job to the system with:
```
qsub fastqc.qsh
```

You can check on the status with:
```
qstat
```

It will continue to run whether you are logged in or not, and the results will be there when you log back in.

**Important**: Its important to schedule a reasonable number of jobs for the node - right now, all nodes have 16 cores, and can potentially handle up to 32 jobs (2 threads per node). But in the future, the ACF will have multiple types of nodes and you'll need to think about how to request the right kind of node and select the right number of jobs for that computer. You can learn more at the [Beacon](https://www.nics.tennessee.edu/beacon) and [ACF](https://www.nics.tennessee.edu/computing-resources/acf). Consider taking a training specifically from NICS/JICS, which will cover the process of using these resources and the Torque scheduler much more in depth.