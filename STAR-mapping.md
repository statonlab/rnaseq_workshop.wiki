STAR genome mapping

Basic STAR workflow consists of 2 steps: 
1. Generating genome indexes files 
2. Mapping reads to the genome 


### Generate genome indexes:
We need:   
-reference genome fasta: Ppersica_298_v2.0.fa   
-annotation file GFF/GTF: Ppersica_298_v2.1.gene_exons.gff3    
Reference downloaded from Phytozome peach genome v.2.0

```
cd $working dir
mkdir genomeDir
mkdir runDir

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
cd path/to/raw_data/

for f in *fastq
do ../software/STAR-2.5.3a/STAR \
--genomeDir ../genome/peach/ \
--readFilesIn ./$f \
--runThreadN 2 \
--outFileNamePrefix path/to/runDir/$f.
done
```
