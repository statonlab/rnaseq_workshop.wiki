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
# get results
res <- results(dds, alpha = 0.05, lfcThreshold = 1)
summary(res)


# A plot that can be useful to exploring our results is the MA plot. 
# The MA plot shows the mean of the normalized counts versus the log2 
# foldchanges for all genes tested. The genes that are significantly 
# DE are colored to be easily identified. This is also a great way to 
# illustrate the effect of LFC shrinkage.
plotMA(res, ylim=c(-6,6))

# For easy access to the genes of interest, let's create a dataframe 
# with only the genes with an adjusted p value less than 0.05.

res_sig <- as.data.frame(res[ which(res$padj < 0.05),])

# Lets sort the dataframe so we can see the most significant genes:

res_sig <- res_sig[order(res_sig$padj),]

# To see the 6 most significant genes, we can do a head command:

head(res_sig)

# To see the 10 most significant genes, we can do a head and request 10 lines:

head(res_sig, n=10)


# A great bit of code to print individual gene expression levels
gene <-'Prupe.1G028500.v2.1'
data <- plotCounts(dds, gene=gene,intgroup=c("Timepoint","Genotype"), returnData=TRUE)
plot <-
  ggplot(data, aes(x=Timepoint, y=count, color=Genotype, group=Genotype)) +
  geom_point(size=2) + geom_smooth(se = FALSE, method = "loess") +
  scale_y_continuous(limits = c(10,10000), trans = "log10") + 
  theme(text = element_text(size=10), 
        plot.margin = unit(c(2, 2, 2, 2), "cm")) + 
  labs(title = gene) + scale_color_manual(values=c("#0033FF","#FF3333","#FF9999","#99CCFF"))
print(plot)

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