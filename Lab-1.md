In this lab, we will do the following:
* Each student will get an interactive session on Beacon
* Each student will navigate to their own space on the Beacon file system and set up a directory to hold our course analysis
* Copy the data files into this directory
* Examine the quality of the data (FastQC, MultiQC)
* Trim the reads of adapter sequences and low quality bases (Skewer)

## Interactive session
To get your own session on Beacon, log into the head node and run this command:
```
qsub -I -l walltime=2:00:00
```
Updated
```
qsub -I -A UT-TNEDU0031 -l walltime=2:30:00,nodes=1:shrdacc
```

You can always check to see if you are on the login node by running ```uname -a```. If it returns ```beacon-login1.nics.utk.edu``` you are on the login node.

## Directory Set Up
Change to your own location for files
```
cd /lustre/medusa/$USER
mkdir rnaseq
cd rnaseq
mkdir raw_data
cd raw_data
```

Get data files - *Inside* of **raw_data** directory
```
cp /lustre/medusa/proj/UT-TNEDU0031/raw_data/*.tiny.fastq ./
ls
```

Lets explore the data a bit. Does it look like a normal fastq file?
```
head earlyFlower-rep1.tiny.fastq
head lateFlower-rep1.tiny.fastq
```

[Here is a quick refresher](http://www.bradfordcondon.com/2017/05/14/fastq_format_explained/) on fastq format if you need it.


How big are our files?
```
ls -l
ls -lh
```

How many sequences?
```
wc -l *fastq
```
How would you calculate the number of sequences from the number of lines? (What do you know about the fastq format?)

## Quality Control - fastQC

*Inside* of the **rnaseq** directory, create an **analysis** directory

(If you are still inside raw_data, back up with ```cd ..```)

```
mkdir analysis
cd analysis
```
*Inside* of the **analysis** directory create a **01_fastQC** directory
```
mkdir 01_fastQC
cd 01_fastQC
```
FastQC analysis on each file

```
/lustre/medusa/proj/UT-TNEDU0031/software/FastQC/fastqc -o . ../../raw_data/*
```

(If all those dots are confusing, you can use an absolute path instead to build the command: ```/lustre/medusa/proj/UT-TNEDU0031/software/FastQC/fastqc -o . /lustre/medusa/$USER/rnaseq/raw_data/*```)

If the command worked, you should see some output like this...
```
Started analysis of earlyFlower-rep1.tiny.fastq
Approx 5% complete for earlyFlower-rep1.tiny.fastq
Approx 10% complete for earlyFlower-rep1.tiny.fastq
Approx 15% complete for earlyFlower-rep1.tiny.fastq
...
Approx 95% complete for lateFlower-rep1.tiny.fastq
Approx 100% complete for lateFlower-rep1.tiny.fastq
Analysis complete for lateFlower-rep1.tiny.fastq
```
You can see the files that were produced with ```ls```. You should have some .html files and some .zip files.

Now you still need to be able to look at these files. FastQC produces html output files (this is pretty odd for bioinformatics software!). The easiest way to view them is to transfer them to your own computer and open them in a browser. We're going to skip this step for now, but we'll give it a try with the final QC (after trimming) in just a few minutes.

## Trimming - skewer

Inside the **analysis** directory
```
mkdir 02_skewer
cd 02_skewer
```

Run Skewer on each fastq file (stored in raw_data directory) using the provided adapter sequences. This command will take a few minutes to run for each file, so be patient.

#### earlyFlower file

```
/lustre/medusa/proj/UT-TNEDU0031/software/skewer/skewer \
-l 30 \
-o earlyFlower-rep1.tiny.fastq \
-x /lustre/medusa/proj/UT-TNEDU0031/software/adapters.fa \
../../raw_data/earlyFlower-rep1.tiny.fastq \
>& \
earlyFlower-rep1.tiny.fastq.out
```

**Parameter meaning**

``-l <integer>`` specifies the minimum read length allowed after trimming. The default value is 18.

``-o <string>`` specifies the prefix of output files.

``-x <string>`` specifies the adapter sequence. In this case, we point the adapter sequence to the fasta file **adapter.fa** 

Take a quick look at **adapter.fa**:

```
nano /lustre/medusa/proj/UT-TNEDU0031/software/adapters.fa
```

``>&`` indicate that the outputs will be stored in *earlyFlower-rep1.tiny.fastq.out*

[For the detailed Skewer manual please refer to this link](https://sourceforge.net/projects/skewer/files/skewer_manual.pdf/download)



#### lateFlower file

```
/lustre/medusa/proj/UT-TNEDU0031/software/skewer/skewer \
-l 30 \
-o lateFlower-rep1.tiny.fastq \
-x /lustre/medusa/proj/UT-TNEDU0031/software/adapters.fa \
../../raw_data/lateFlower-rep1.tiny.fastq \
>& \
lateFlower-rep1.tiny.fastq.out
```

---
> **Whoa, what are all those backslashes???**
>
> We could have written those commands above as a single giant long line, but that would be pretty difficult to read and understand. Instead, we broke the command up over different lines. To do this, we use a backslash at the end of the line. This is an "escape" character. Basically it means, ignore this newline I'm about to type, I don't actually want to return yet. 
>
> Without breaking it up, the command would look like this:
> ```
> /lustre/medusa/proj/UT-TNEDU0031/software/skewer/skewer -l 30 -o lateFlower-rep1.tiny.fastq -x /lustre/medusa/proj/UT-TNEDU0031/software/adapters.fa ../../raw_data/lateFlower-rep1.tiny.fastq >& lateFlower-rep1.tiny.fastq.out
> ```
> Normally, we add a backslash and newline in between each parameter or option flag, to help make it easier for the reader to see how the command is built.
>
---

Now that you have run the trimming, how do you know what happened? First, we can check out the output and error information, which we stored in the files ending in `.out`.
```
tail earlyFlower-rep1.tiny.fastq.out
tail lateFlower-rep1.tiny.fastq.out
```

Lets check on the number of sequences to make sure it matches
```
wc -l *fastq
```
Inside of the output log file, we will be able to see detailed parameter information for this trimming process as well as a short summary of the trimmed reads. 

Take a quick look at *earlyFlower-rep1.tiny.fastq-trimmed.log* log file:
```
nano earlyFlower-rep1.tiny.fastq-trimmed.log
```

## MultiQC analysis
The advantage of MultiQC is that it could aggregate multiple bioinformatics results from many samples into a single report. [MultiQC documentation](https://github.com/ewels/MultiQC)

*Inside* of the **analysis** directory
```
mkdir 03_multiQC
cd 03_multiQC
```
Next, we'll link the output file from fastqc and skewer to the current directory (03_multiQC). MultiQC can use the information from both programs to create a nice report, but it needs to be able to find all the files.
```
ln -s ../01_fastQC/* ./
ls
ln -s ../02_skewer/* ./
ls
```


---
> **Linking files? How does that work again?**
>
> The ```ln -s``` command creates a soft link (also called a symbolic link). Its like a shortcut that looks like a real file but its not - its just pointing to the real file. This has some great advantages - you can use the file name as though it is in the current folder even though it isn't. Also, by creating a link, it is using only a very tiny bit of storage space, instead of duplicating the whole file. [Additional reading](https://www.cyberciti.biz/faq/creating-soft-link-or-symbolic-link/)
>
> Wonder how you figure out where a soft link is pointing? Run ```ls -l``` to see.
---

Now, run multiQC analysis based on those linked files.

```
/lustre/medusa/proj/UT-TNEDU0031/software/anaconda2/bin/multiqc ./
```
**NOTE:**  Here in this command we set the search directory to current directory with ``./``


In fact, there are more parameters you can choose:

``--ignore <filename>`` can be used to ignore files you do not want multiQC to include.

``--file-list <list file>`` In this case, you can supply a file containing a list of file paths, one per row. MultiQC only search the listed files.

``--name <report_name>`` specify the filename you want the report be.

[For a detailed explanation of parameter set up please refer to this link](http://multiqc.info/docs/#running-multiqc) 


MultiQC creates a new file ```multiqc_report.html```. To view we need to move this to our local computers. 

## File Transfer
You have two options. The first is secure copy on the command line, which is more efficient and easier (once you are familiar with unix). The second is FileZilla, which is more intuitive and has a GUI interface.

### FileZilla
Transfer html output to a local computer using **fileZilla**. First, you will need to set up a site in the site manager. Here are the critical fields to enter

- Host: ``login.beacon.nics.utk.edu``
- Port: 22
- Servertype: SFTP
- Logontype: Interactive
- User: ``$USER_NAME``

And last (because it changes every 30 seconds):
- Password: ``PIN+Token``

Now you can paste in the file location on the right side and drag and drop the file to your own computer. You'll probably have to type in the PIN+TOKEN a few more times.

### Secure Copy

Open a new terminal and **do NOT** log into beacon. 
1) Figure out where you are on your computer.
```
pwd
```
2) Find your Desktop. 

- For Mac, the Desktop is typically located in your home directory.  To navigate, type
```
cd /Users/yourusername/Desktop
```

- For Windows (In my case, windows 10), it likes this:
```
cd /c/Users/UserName/Desktop/
```

3) Once you are on your desktop, you can secure copy the files. The command `scp` is structured like this if you are copying from a remote location to your local machine:

```
scp remoteuserid@remotehost:remotefilelocation localfilelocation
```
**In our case:**
```
scp USER@login.beacon.nics.utk.edu:/lustre/medusa/USER/rnaseq/analysis/03_multiQC/multiqc_report.html ./
```