First, we need to get the htseq files transferred over. Open a terminal and go to your Desktop. Create a folder called gene_counts and cd into it. Use scp to copy the htseq files over to your laptop.

```
scp mstaton1@duo.acf.tennessee.edu:/lustre/haven/courses/EPP531-2019Su/mstaton1/*counts.txt .
```

Here is the R code we'll be using. We'll be pasting this into R Studio.

First we need to set the working directory.

```
setwd("~/Desktop/gene_counts")
```

## install DESeq2 from bioconductor if you don't have the package.
```
if (!requireNamespace("BiocManager", quietly = TRUE))
  install.packages("BiocManager")

BiocManager::install("DESeq2")
# Load DESeq2 package
library( "DESeq2" )
```

Next we need to get the filenames. This function will return them as a character vector.
```
fileName <- list.files(path = "./counts/", pattern = "*.txt")
fileName
```

Next we need to get sample names into a character vector.
```
sampleName <- sapply(strsplit(fileName, "[.]"), "[[", 1)
sampleName
```

This is a complex way to get the sample names out of the file names. If you are just learning R, here is a much easier way to set up a character vector of sample names:

```
sampleName <- c("10-400", "10-800", "8-400", "8-800", "9-400", "9-800")
```

If you do this, **it is very important that the sample names are in the same order as the file names in the fileName vector **.

In our case, the fileName vector has this order:
```
[1] "10-400.counts.txt" "10-800.counts.txt" "8-400.counts.txt" 
[4] "8-800.counts.txt"  "9-400.counts.txt"  "9-800.counts.txt" 
```

And the sampleName vector has the same order:
```
[1] "10-400" "10-800" "8-400"  "8-800"  "9-400"  "9-800"
```


Next, we will generate a sample table, containing sample information
```
mySampleTable <- data.frame(sampleName, fileName, timepoint = c( "400", "800","400","800","400","800"))
mySampleTable
```

**Its important to make sure the columns all have consistent data all the way across!**

## Load deseq data
dds <- DESeqDataSetFromHTSeqCount(sampleTable = mySampleTable, 
                                          directory = './counts', design = ~individual + timepoint)

## Filtering out low-count genes
dim(dds)
# 5883 genes and 6 samples
dds <- dds[ rowSums(counts(dds)) > 1, ]
dim(dds)
# 5307 genes and 6 samples
## Run DESeq function to identify differential expression genes
dds = DESeq(dds)

# PCA plot
# log transformation to the raw counts
rld <- rlog(dds, blind = FALSE)
pcaData <- plotPCA(rld, intgroup = "timepoint", returnData=TRUE)
percentVar <- round(100 * attr(pcaData, "percentVar"))

# Use ggplot to make a better looking graph
ggplot(subset(pcaData), aes(PC1, PC2, color=timepoint)) +
  geom_point(size=3) +
  xlab(paste0("PC1: ",percentVar[1],"% variance")) +
  ylab(paste0("PC2: ",percentVar[2],"% variance")) + 
  coord_fixed() +
  theme_classic(base_size = 14)

# Get DEGs
res <- results(dds, alpha = 0.05, lfcThreshold = 1)
summary(res)
res_sig.df <- as.data.frame(res[ which(res$padj < 0.05),])

## Add gene annotation info
# read annotation info file in
annotat <- read.csv("../Apricot/Ppersica_298_v2.1.annotation_info.txt", header = TRUE, comment.char = '', sep='\t')
# keep first row for each unique gene in locusName, removing transcript isoforms
annotat <- annotat[!duplicated(annotat[,2]),]
head(annotat)
# remove '.v2.1' in the gene name to match the locus name in the annotation file
rownames(res_sig.df) <- gsub('.v2.1','',rownames(res_sig.df))

# Merge annotation content to DEGs
res.anno <- merge(res_sig.df, annotat, by.x = "row.names", by.y = "locusName", all.x = TRUE, all.y = FALSE)
## write annotated results to table
write.table(res.anno, file="DEG_sig.txt", sep = "\t", row.names = F)

