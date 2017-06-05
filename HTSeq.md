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