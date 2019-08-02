# Set Up

Go to your analysis directory, and create a new directory to hold your second FastQC results:

```
cd /lustre/haven/courses/EPP531-2019Su/your_username
mkdir fastQC_qsub
```

# Creating a batch script to submit to the queue

Previously, you have created a simple loop to be run during an interactive session. In this lab, we will create a script that schedules a job to run on one of the ACF's compute resources. This type of job will run until either the task is completed or the wall time is reached, and will continue to run even if you log out of the ACF.

Create the following script, which we will save as `fastQC_queue.qsh`:

```
#!/bin/bash
#PBS -N qsub_example
#PBS -A ACF-UTK0085
#PBS -j oe
#PBS –l nodes=1
#PBS -l walltime=0:10:00

cd $PBS_O_WORKDIR
./script

module load fastqc

for f in /lustre/haven/courses/EPP531-2019Su/raw_reads/*.fastq
do
        echo $f
        BASE=$( basename $f |  sed ‘s/.fastq//g’)
        mkdir $BASE.fastQC

        fastqc -o $base.fastQC $f >& $base.fastQC.out &
done
wait
```

Unlike a script we can launch in an interactive session, we do not need to alter permissions on this job; simply launch it as follows:

```
qsub fastQC_queue.qsh
```

Upon launching this job, you will be given a job ID. We will discuss what you can do with this number very soon.

## Additional qsub options

If you want to charge the standard error and output files to a custom name, rather than the default names, add the following lines to your `#PBS` header:

```
#PBS -o Out
#PBS -e Error
```

You can also combine the two standard files into a single file. To write all outputs to only a standard error file, use `#PBS -j eo`, or to write only a standard output file, use `#PBS -j oe`.

By default, the ACF will email you if your job is Terminated due to the walltime failing. If you want to be notified if your job is aborted (`a`), and when your job begins (`b`) and ends (`e`), add the following lines to your header:

```
#PBS -m a
#PBS -m b
#PBS -m e
```

You will also need to supply your email:

```
#PBS -M <your_email>
```

# Altering, Deleting, and Tracking Submitted Jobs

Once you submit a job, you are given a task ID. While you cannot interact with this job in the same way as you could in an interactive session, you are still able to make changes to your submission.

## Tracking Jobs

To check the status of all jobs you have submitted, run the following command:

```
qstat
```

This will display every job you have submitted to the queue that is either waiting to run (`Q`), currently running (`R`), or has completed within 10 minutes of running `qstat` (`C`). Note that a job marked as "completed" does not necessarily have to have run successfully; always check your standard error/output files, and the output files themselves, to make sure the job completed as expected.

If you are interested in when your job will begin, copy the process ID and run this:

```
showstart <process_ID>
```

`showstart` gives you an estimate of when your job will begin, as well as when it will end (based on the wall time). Note that this estimate can change dramatically as new jobs with higher priority are submitted, so take these estimates with a grain of salt.

Finally, to see all jobs currently in the queue, run `showq`. Within showq, there are three "classes" of job:

* Running - the job is currently in progress.
* Eligible - the job is queued, and will run once resources are available
* Blocked - the job was queued, but it will not be run.

You can pipe the `showq` command to `grep` to pull only the results relating to your jobs. For instance, if you want to search by your UTK username, run:

```
showq | grep <user_ID>
```

## Altering Jobs

The `qalter` command allows you to make changes to the PBS header options in our script. For example, if you set your job to run for 4 hours, but feel that it may be closer to 6 hours, run the following command to correct the wall time:

```
qalter -l walltime=6:00:00 <job_id>
```

This can also be run to change the number of requested nodes:

```
qalter -l nodes=2 <job_id>
```

And the name of the process:

```
qalter -N fastQC_rename <job_id>
```

## Removing a Process from the Queue

Finally, you can remove your job from the queue using the `qdel` command:

```
qdel <job_id>
```

This is useful if, for example, you catch a typo in a script you have already submitted to the queue.

# (OPTIONAL) Advanced Options - Job Arrays

The ACF has a maximum wall time of 24 hours; this presents a problem for many tasks that can take more than a day. Fortunately, certain tasks can be split into what are known as "Job Arrays." We can use the qsub system to launch multiple jobs using a single script. An example of a process that benefits from a job array is NCBI's Basic Local Alignment Search Tool (BLAST), a common way of determining where two sequences overlap.

Return to the main course directory, and make the following directory:

```
mkdir BLAST
cd BLAST
```

We have provided both the "query" fasta file - split into 200 smaller fasta files - and the "database" file. Within the `BLAST` directory, create a new directory - `splits` - and copy the query files into it. The database files will remain in the library directory. Finally, staying within the `BLAST` directory, create an `output` directory to store your results.

Write the following script, saving it as `blast.qsub`:

```
#PBS –N blast_example
#PBS –S /bin/bash
#PBS -A ACF-UTK0011
#PBS -t 1-200
#PBS –l nodes=1, walltime=2:00:00

cd $PBS_O_WORKDIR

module load blast

blastx \
 -query /lustre/haven/courses/EPP531-2019Su/BLAST/splits/input.fa.$PBS_ARRAYID \
 -db /lustre/haven/courses/EPP531-2019Su/library/uniprot/uniprot_sprot.fasta \
 -out /lustre/haven/ courses/EPP531-2019Su/BLAST/output/blast_example.$PBS_ARRAYID.xml \
 -evalue 1e-5 \
 -outfmt 6
```

Adding the `-t 1-200` option to the PBS header allows us to run this script 200 times. You will notice that our input fasta files have numbers, going from 1 to 200, in their names. When you write a code that uses a job array, you replace those numbers with `$PBS_ARRAYID`, which corresponds to each number in the array. So, for example, job #1 will run BLAST on `input.fa.1`, with all output located in `blast_example.1.xml`.

By splitting these files and running them in a job array, we are able to run a job that, otherwise, would go well beyond 24 hours by running a large number of smaller jobs that can be completed in under 24 hours.