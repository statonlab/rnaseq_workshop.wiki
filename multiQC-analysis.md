Inside of analysis folder

```
mkdir 03_multiQC
cd 03_multiQC
```

Link fastQC and skewer output inside this folder

```
ln -s ../02_skewer/ ./
ln -s ../01_fastQC/ ./
```

multiQC analysis inside of analysis

```
/lustre/medusa/proj/UT-TNEDU0031/software/anaconda2/bin/multiqc .
```
transfer multiQC output file onto local computer using **fileZilla**

- Host: ``login.beacon.nics.utk.edu``
- Username: ``$USER_NAME``
- Passward: ``PIN+Token``



