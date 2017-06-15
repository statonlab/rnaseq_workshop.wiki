
### HTSeq counting
HTSeq is software to count reads that map within selected gene features. It requires the output of a read mapping software (`.sam` or `.bam` files) and a genome annotation (`.gff` file). 

First, create and enter the folder for this analysis.
```
mkdir 05_htseq
cd 05_htseq
```

HTSeq is a python script that requires a python module added to the environment to work.
```
module load python
```

---
>**The Module System**
>Allows you to explore software that has been installed on the system and to load it into your environment.
>Relevant commands:
> ``` 
> module avail # shows you a list of available software
> module load # load software
> module switch # switch from one version to another version 
> ```
>[More information from NICS](https://www.nics.tennessee.edu/computing-resources/modules)
>
>[More information from newton](https://newton.utk.edu/doc/Documentation/ManagingYourEnvironmentWithModules)
---

Finally, run HTSeq. With this setting, the program will count the number of reads for each gene Name present in the gff file.

```
/lustre/medusa/proj/UT-TNEDU0031/software/HTSeq-0.7.2/scripts/htseq-count \
--format=sam \
--order=pos \
--stranded=no \
--type=exon \
--idattr=Parent \
../04_star/earlyFlower-rep1.tiny.Aligned.out.sam \
../../genomeDir/Ppersica_298_v2.1.gene_exons.gff3 \
> earlyFlower-rep1.tiny.counts.txt \
2> earlyFlower-rep1.tiny.out
```
We can explore why each flag was chosen by reading [the HTSeq-count documentation](http://www-huber.embl.de/HTSeq/doc/count.html).

The result is one count file per sample. Lets check it out:
```
head earlyFlower-rep1.tiny.counts.txt
tail earlyFlower-rep1.tiny.counts.txt
```

---
> **Exercise**
> Write and run the command for the late flowering file.
---