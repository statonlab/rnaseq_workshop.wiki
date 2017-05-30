Inside analysis folder
```
mkdir 2_skewer
cd 2_skewer
```

Run Skewer for each file. We'll provide a fasta file with adapter sequences.
```
/lustre/medusa/proj/UT-TNEDU0031/software/skewer/skewer \
-l 30 \
-o earlyFlower-rep1 \
-x /lustre/medusa/proj/UT-TNEDU0031/software/adapters.fa \
../raw_data/earlyFlower-rep1.tiny.fastq \
>& \
earlyFlower-rep1.out
```

And for the late file:
```
/lustre/medusa/proj/UT-TNEDU0031/software/skewer/skewer \
-l 30 \
-o lateFlower-rep1 \
-x /lustre/medusa/proj/UT-TNEDU0031/software/adapters.fa \
../raw_data/lateFlower-rep1.tiny.fastq \
>& \
lateFlower-rep1.out
```