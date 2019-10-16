## More Fun DESeq2 Stuff

* [Slides](https://drive.google.com/file/d/1WaBKow2hnFk4BcOX5flcAZCV5hhxdBFv/view?usp=sharing)
* GLM resources:
  * https://newonlinecourses.science.psu.edu/stat504/node/216/
  * http://www.statsoft.com/Textbook/Generalized-Linear-Models
* Wald Test:
  * https://www.statisticshowto.datasciencecentral.com/wald-test/
  * Why wald test in DESeq2?
    * https://www.biostars.org/p/308142/
    * https://support.bioconductor.org/p/121919/

## Lab from Day 1

```
setwd("~/Desktop/RNASeq_lab")
library( "DESeq2" )
library("RColorBrewer")
library("pheatmap")

colData <- read.csv(file="Peach_data_design.csv", header=TRUE, row.names=1)
countData <- read.csv(file="gene_count2.0.txt", header=TRUE, sep="\t", row.names=1)

dds <- DESeqDataSetFromMatrix(countData, colData, design = ~Genotype + Timepoint)

dds = DESeq(dds)

# rld <- rlog(dds, blind = FALSE)
# or
vsd <- vst(dds)

# sample to sample distance
sampleDists <- dist(t(assay(vsd)))

sampleDistMatrix <- as.matrix(sampleDists)
rownames(sampleDistMatrix) <- paste(vsd$Genotype, vsd$Timepoint, sep="-")
colnames(sampleDistMatrix) <- NULL
colors <- colorRampPalette( rev(brewer.pal(9, "Blues")) )(255)
pheatmap(sampleDistMatrix,
         clustering_distance_rows=sampleDists,
         clustering_distance_cols=sampleDists,
         col=colors)

# PCA plots
plotPCA(vsd, intgroup = "Timepoint")
plotPCA(vsd, intgroup = "Genotype")

```

## Final Lab
Keeping on from above...

```
```


## Reasonable Test Topics

* What are biological and technical replicates? Which is more important for RNASeq and why?
* Why is pooling samples (ie not independently barcoding samples) bad for downstream statistical analysis?
* In terms of experimental design, what is blocking? What are some examples of when you should use blocking in the lab?
* What is normalization? What are common experimental factors that need to be normalized in RNASeq data?
* Why are sophisticated normalization methods (like those implemented in DESeq2 or EdgeR) generally preferred over more simple methods like TPM or FPKM?
* What are statistical methods to explore and visualize how your RNASeq samples are related to each other? What is an eigenvector and an eigenvalue? What is a principle component?
* What are the characteristics of RNASeq data that drive statistical decisions? (IE what makes it more difficult than a simple t-test?)
* Why is the negative binomial the usual preferred distribution for RNASeq gene counts?
* DESeq2 (along with many other gene expression packages) alter the dispersion estimates for genes. Why?
* What is a generalized linear model? How is it different from linear regression?
* What is homescedasticity?
* What are the general steps in testing for gene expression differences? ( looking for 6 here...)