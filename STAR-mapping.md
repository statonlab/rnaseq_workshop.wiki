STAR genome mapping

Basic STAR workflow consists of 2 steps: 
1. Generating genome indexes files 
2. Mapping reads to the genome 


### Generate genome indexes:
We need:   
-reference genome fasta: Ppersica_298_v2.0.fa   
-annotation file GFF/GTF: Ppersica_298_v2.1.gene_exons.gff3    
Reference downloaded from [Phytozome](https://phytozome.jgi.doe.gov/pz/portal.html) peach genome v.2.0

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

Our peach genome is ~230Mb, takes about 10 min to get the indexes files done.


### Map reads to genome:

```
cd ../2_skewer/

for f in *fastq 
do ../software/STAR-2.5.3a/STAR \
--genomeDir ../genome/genomeDir \
--readFilesIn ./$f \
--runThreadN 2 \
--outFileNamePrefix ../4_star/$f.
done
```
### Generate bam for visualization

We used samtool to convert and sorted alignment file `.sam` to a binary file `.bam`.   
```
mkdir sorted_bam
for i in *.sam
do /lustre/medusa/proj/UT-TNEDU0031/software/samtools-1.4.1/samtools sort ./$i -o ./sorted_bam/$i.sorted.bam
done 

cd sorted_bam
for i in *bam
do /lustre/medusa/proj/UT-TNEDU0031/software/samtools-1.4.1/samtools index $i
done
```

Now, copy the sorted bam files to our own laptop, look at the mapping on IGV [download IGV](https://software.broadinstitute.org/software/igv/download):

Download and unzip IGV, then launch it.   

Files we need to upload to IGV:
```
Ppersica_298_v2.0.fa
Ppersica_298_v2.1.gene_exons.gff3
earlyFlower-rep1.tiny.Aligned.out.bam
earlyFlower-rep1.tiny.Aligned.out.bam.bai
```

