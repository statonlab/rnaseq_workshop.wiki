## Resources
Paper:

Li WV, Li JJ. [Modeling and analysis of RNA-seq data: a review from a statistical perspective.](https://link.springer.com/article/10.1007/s40484-018-0144-7) Quantitative Biology. 2018 Sep 1;6(3):195-209.

Other Sites:
* Harvard Chan Bioinformatics Core [RNASeq DEG Workshop](https://github.com/hbctraining/DGE_workshop)
  * Material on [Normalization](https://hbctraining.github.io/DGE_workshop/lessons/02_DGE_count_normalization.html)
* RNASeq Blog: [RPKM, FPKM and TPM, clearly explained](https://www.rna-seqblog.com/rpkm-fpkm-and-tpm-clearly-explained/). Including video from StatQuest.


Stats Topics:

* Replicates (biological and technical)
* Blocking
* Normalization 

## Lab

### Exercise 1:

Determine the normalized counts for your gene of interest, PD1, given the raw counts and normalization factors below. (Step 4 from median of ratios procedure described in the lecture)

NOTE: You will need to run the code below to generate the raw counts dataframe (PD1) and the normalization factor vector (normalization_factors), then use these objects to determine the normalized counts values:

```
# Raw counts for PD1
PD1 <- c(21, 58, 17, 97, 83, 10)
names(PD1) <- paste0("Sample", 1:6)
PD1 <- data.frame(PD1)
PD1 <- t(PD1)

# Size factors for each sample
normalization_factors <- c(1.32, 0.70, 1.04, 1.27, 1.11, 0.85)

```

### Exercise 2:

* [DESeq2 Manual](https://bioconductor.org/packages/release/bioc/vignettes/DESeq2/inst/doc/DESeq2.html#rich-visualization-and-reporting-of-results)

First, download [the count file](https://github.com/statonlab/rnaseq_workshop/raw/master/EPP531_Stats_Lab/gene_count2.0.txt). 

Put this in a folder that you know the path to. 

We'll be using R Studio.

1. Set the working directory to the folder with the counts file.

2. Install DESeq2 from bioconductor if you don't have the package.
```
if (!requireNamespace("BiocManager", quietly = TRUE))
  install.packages("BiocManager")

BiocManager::install("DESeq2")
# Load DESeq2 package
library( "DESeq2" )
```

3. 