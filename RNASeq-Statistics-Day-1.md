## Resources


[Slides](https://drive.google.com/file/d/1s4lJfkVYtmf2RUMa7k63f_Tw9bIdMGK4/view?usp=sharing)


Paper:

* Li WV, Li JJ. [Modeling and analysis of RNA-seq data: a review from a statistical perspective.](https://link.springer.com/article/10.1007/s40484-018-0144-7) Quantitative Biology. 2018 Sep 1;6(3):195-209.
* Maza E, Frasse P, Senin P, Bouzayen M, Zouine M. [Comparison of normalization methods for differential gene expression analysis in RNA-Seq experiments: a matter of relative size of studied transcriptomes.](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3918003/) Communicative & integrative biology. 2013 Nov 9;6(6):e25849.


Other Sites:
* Harvard Chan Bioinformatics Core [RNASeq DEG Workshop](https://github.com/hbctraining/DGE_workshop)
  * Material on [Normalization](https://hbctraining.github.io/DGE_workshop/lessons/02_DGE_count_normalization.html)
* RNASeq Blog: [RPKM, FPKM and TPM, clearly explained](https://www.rna-seqblog.com/rpkm-fpkm-and-tpm-clearly-explained/). Including video from StatQuest.


Stats Topics:

* Replicates (biological and technical)
* Blocking
* Normalization 
* Euclidean Distance
* PCA 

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

We're going to process some data with DESeq2 in R. 

Resources:

* [DESeq2 Vignette](https://bioconductor.org/packages/release/bioc/vignettes/DESeq2/inst/doc/DESeq2.html)
* [DESeq2 Manual](https://bioconductor.org/packages/release/bioc/manuals/DESeq2/man/DESeq2.pdf)

1. Download [the count file](https://github.com/statonlab/rnaseq_workshop/raw/master/EPP531_Stats_Lab/gene_count2.0.txt) and [the experimental design file](https://raw.githubusercontent.com/statonlab/rnaseq_workshop/master/EPP531_Stats_Lab/Peach_data_design.csv) (referred to as "colData" in vignette)

  Put these in a folder that you know the path to. 

2. In R Studio, set up a new R script. Set the working directory to the folder with the counts file.

3. Install DESeq2 from bioconductor if you don't have the package.
```
if (!requireNamespace("BiocManager", quietly = TRUE))
  install.packages("BiocManager")

BiocManager::install("DESeq2")
# Load DESeq2 package
library( "DESeq2" )
```

4. Install pheatmap and RColorBrewer if you don't have them

5. Read in the count file and file with the experimental details. Be sure to assign the first column as the rownames and the first row as the columnnames.

6. Use the DESeqDataSetFromMatrix function to create a DESeq2 data object. Lets use the experimental design `~Genotype + Timepoint`

7. Do the differential expression analysis (we'll learn more about this tomorrow, right now we just want the software to accept all the data so we can explore the data a bit).

8. Now we actually need to transform the data again. From the vignette:
"In order to test for differential expression, we operate on raw counts and use discrete distributions as described in the previous section on differential expression. However for other downstream analyses – e.g. for visualization or clustering – it might be useful to work with transformed versions of the count data."

The authors present two methods for this, we'll use the faster since our data is so big, vst. 

9. Calculate the sample to sample distances and display with pheatmap.

10. Build a PCA plot with samples colored by genotype and another with samples colored by timepoint.