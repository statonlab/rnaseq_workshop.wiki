STAR genome mapping

Basic STAR workflow consists of 2 steps: 
1. Generating genome indexes files 
2. Mapping reads to the genome 


### Generate genome indexes:
We need:   
-reference genome fasta: Ppersica_298_v2.0.fa   
-annotation file GFF/GTF: Ppersica_298_v2.1.gene_exons.gff3    
Reference downloaded from [Phytozome](https://phytozome.jgi.doe.gov/pz/portal.html) peach genome v.2.0 is ready in directory `/lustre/medusa/proj/UT-TNEDU0031/genome`


```
cd $working dir
mkdir genomeDir

../software/STAR-2.5.3a/STAR \
--runMode genomeGenerate \
--genomeDir genomeDir \
--genomeFastaFiles genome/Ppersica_298_v2.0.fa \
--runThreadN 2 \
--sjdbGTFfile Ppersica_298_v2.1.gene_exons.gff3 \
--sjdbGTFtagExonParentTranscript Parent \
--sjdbOverhang 49
```

For GFF3 formatted annotations we need to use --sjdbGTFtagExonParentTranscript Parent. If the annotation is in GTF format, we don't need `--sjdbGTFtagExonParentTranscript Parent`

Our peach genome is ~230Mb, takes about 10 min to get the indexes files done.


### Map reads to genome:

```
mkdir 4_star
cd 2_skewer/

../../software/STAR-2.5.3a/STAR \
--genomeDir ../../genome/genomeDir \
--readFilesIn earlyFlower-rep1.tiny.fastq-trimmed.fastq \
--runThreadN 2 \
--outFileNamePrefix ./4_star/earlyFlower-rep1.tiny.

```
### Generate bam for visualization

We used samtool to convert and sorted alignment file `.sam` to a binary file `.bam`.   
Next we generated an index for bam file with `samtools index`
```
cd ../4_star
mkdir sorted_bam

/lustre/medusa/proj/UT-TNEDU0031/software/samtools-1.4.1/samtools sort ./earlyFlower-rep1.tiny.Aligned.out.sam -o ./sorted_bam/earlyFlower-rep1.tiny.sorted.bam

cd sorted_bam

/lustre/medusa/proj/UT-TNEDU0031/software/samtools-1.4.1/samtools index earlyFlower-rep1.tiny.sorted.bam

```
Take a look at the directory `sorted_bam`
```
ls 
```
There are two files in `sorted_bam`
```
earlyFlower-rep1.tiny.sorted.bam
earlyFlower-rep1.tiny.sorted.bam.bai
```

For Windows users, used FileZilla to copy these files in your own laptop:
```
/genome/Ppersica_298_v2.0.fa
/genome/Ppersica_298_v2.1.gene_exons.gff3
/analysis/4_star/sorted_bam/earlyFlower-rep1.tiny.sorted.bam
/analysis/4_star/sorted_bam/earlyFlower-rep1.tiny.sorted.bam.bai
```

For Mac users, secure copy the above files by running command on your terminal:
```
scp yourusername@login.beacon.nics.utk.edu:/lustre/medusa/proj/UT-TNEDU0031/genome/Ppersica_298_v2.0.fa Desktop
scp yourusername@login.beacon.nics.utk.edu:/lustre/medusa/proj/UT-TNEDU0031/genome/Ppersica_298_v2.1.gene_exons.gff3 Desktop
scp yourusername@login.beacon.nics.utk.edu:/lustre/medusa/proj/UT-TNEDU0031/analysis/4_star/sorted_bam/earlyFlower-rep1.tiny.sorted.bam
scp yourusername@login.beacon.nics.utk.edu:/lustre/medusa/proj/UT-TNEDU0031/analysis/4_star/sorted_bam/earlyFlower-rep1.tiny.sorted.bam.bai
```

Now, we will visualize the mapping on IGV [download IGV](https://software.broadinstitute.org/software/igv/download):

Download and unzip IGV, then launch it.   

Files we need to upload to IGV:
```
Ppersica_298_v2.0.fa
Ppersica_298_v2.1.gene_exons.gff3
earlyFlower-rep1.tiny.Aligned.out.bam
earlyFlower-rep1.tiny.Aligned.out.bam.bai
```

### HTSeq counting
HTSeq is software to count reads that map within selected gene features. It requires the output of a read mapping software (.sam or .bam files) and a genome annotation (.gff file). 

First, create and enter the folder for this analysis.
```
mkdir 5_htseq
cd 5_htseq
```

Then, add the HTSeq module to the environment.
```
export MODULEPATH=$MODULEPATH:/lustre/medusa/whittenr/Staton/modulefiles
module load htseq
```

Finally, run HTSeq. In this case, the program will count the number of reads for each gene ID present in the gff file.

```
htseq-count \
--format=sam \
--order=pos \
--stranded=no \
--type=gene \
--idattr=ID \
earlyFlower-rep1.tiny.fastq-trimmed.fastq.Aligned.out.sam \
../../genome/Ppersica_298_v2.1.gene_exons.gff3 \
> earlyFlower-rep1.counts.txt 2> earlyFlower-rep1.out
done
```

The result is one count file per sample.