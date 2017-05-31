Inside analysis folder
```
mkdir 2_skewer
cd 2_skewer
```

Run Skewer for each file. We'll provide a fasta file with adapter sequences.
```
cd ../raw_data
for file in *
do
        echo $file
        /lustre/medusa/proj/UT-TNEDU0031/software/skewer/skewer \
        -l 30 \
        -o ../analysis/02_skewer/$file \
        -x /lustre/medusa/proj/UT-TNEDU0031/software/adapters.fa \
        $file \
        >& \
        ../analysis/$file.out
done
```
Move skewer output file from raw_data directory to 02_skewer directory
```

```



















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